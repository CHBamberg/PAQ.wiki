# PAQ — modular soundscape survey platform

**Only want to create a survey and check the answers? Start with the [Quick start](Quick-Start).**

PAQ is a **self-hosted web platform for soundscape listening studies**. It collects
perceived affective quality (PAQ) ratings per ISO/TS 12913-2 Method A (the eight-item
scale *or* a direct two-dimensional circumplex point), plus optional repertory-grid
(RGT) elicitation, standardized clip-step scales (Interview, PRSS-SF, ROS), free-text
comments and researcher-defined JSON questionnaires — all behind one invitation link
per group, with an admin area and an analysis/export layer.

> **Status: test version.** The repository states that it is not yet cleared for real
> data collection and lists what must be decided first — see
> [`README.md`](https://github.com/CHBamberg/PAQ/blob/main/README.md) ("Open points before real data collection") and
> [`SECURITY_REVIEW.md`](https://github.com/CHBamberg/PAQ/blob/main/SECURITY_REVIEW.md).

**Stack.** Server code is **PHP 8.1+** (`public/`, `private/lib/`, `private/setup.php`)
talking to **MySQL 8.4** (SQLite for local tests), with a static HTML + vanilla
JavaScript frontend and **no build step** ([`README.md`](https://github.com/CHBamberg/PAQ/blob/main/README.md),
[`INSTALL.md`](https://github.com/CHBamberg/PAQ/blob/main/INSTALL.md)). Python is used only for maintainer scripts
([`scripts/`](https://github.com/CHBamberg/PAQ/blob/main/scripts)) and the pytest suite ([`tests/`](https://github.com/CHBamberg/PAQ/blob/main/tests)); there is
no Python web application, no `app.py`, and no `routes/` or `db/` package in this
repository.

## Contents

1. [Purpose and standards basis](#purpose-and-standards-basis)
2. [Repository layout](#repository-layout)
3. [Participant flow](#participant-flow)
4. [Modules](#modules)
5. [Backend map: files, responsibilities, functions](#backend-map-files-responsibilities-functions)
6. [API routes](#api-routes)
7. [Storage and migrations](#storage-and-migrations)
8. [Configuration](#configuration)
9. [Administration](#administration)
10. [Reports and exports](#reports-and-exports)
11. [Security](#security)
12. [Deployment](#deployment)
13. [Testing](#testing)
14. [Implemented, legacy, disabled, unfinished](#implemented-legacy-disabled-unfinished)
15. [Known documentation inconsistencies](#known-documentation-inconsistencies)
16. [Further reading](#further-reading)

## Purpose and standards basis

- **PAQ ratings** follow ISO/TS 12913-2 Method A: eight 5-point agreement items
  (`pleasant`, `vibrant`, `eventful`, `chaotic`, `annoying`, `monotonous`,
  `uneventful`, `calm`) or, alternatively, direct placement of one point on the
  pleasantness × eventfulness plane ([`README.md`](https://github.com/CHBamberg/PAQ/blob/main/README.md),
  [`private/modules/paq/module.json`](https://github.com/CHBamberg/PAQ/blob/main/private/modules/paq/module.json)).
- **ISO coordinates**: `ISOPleasant`/`ISOEventful` are kept in `[-1, +1]` per
  ISO/TS 12913-3, either computed from the items or stored directly in circumplex
  mode (`paq_iso()` in [`private/lib/core.php`](https://github.com/CHBamberg/PAQ/blob/main/private/lib/core.php),
  `PAQ_DEFAULT_ANGLES` in [`private/lib/config.php`](https://github.com/CHBamberg/PAQ/blob/main/private/lib/config.php)).
- **Reporting metadata** required by the standard is stored per session, not asked
  from the browser: source of the judgement (`real` / `recorded` / `virtual`),
  indoor/outdoor, field/laboratory (`paq_iso_metadata()` in
  [`private/lib/config.php`](https://github.com/CHBamberg/PAQ/blob/main/private/lib/config.php)), plus the Annex A.2
  participant classification (resident/visitor, lay/expert).
- **Per-clip context**: each PAQ recording or soundwalk place also collects
  `noticed_sounds` (required multi-select), `comfort` (required 1–5) and optional
  `notes`, stored on `ratings` and exported in `paq_ratings.csv`
  ([`README.md`](https://github.com/CHBamberg/PAQ/blob/main/README.md)).

## Repository layout

```
public/     web root: index.html, api.php, admin.php, report.php,
            static/{app.js,survey.js,rgt.js,texts.json,style.css}, audio/ (not in git)
private/    config.ini, modules/<id>/{module.json,texts/<lang>.json}, lib/,
            schema.mysql.sql, schema.sqlite.sql, setup.php, backup.php,
            import_paq.php, report.php (CLI), report_template.html
scripts/    Python maintainer tools (clip CSVs, placeholder audio, exports, assets)
tests/      pytest suite (API + Playwright browser tests, SQLite + PHP built-in server)
```

`private/` is deliberately outside the web root; only `public/` is served
([`INSTALL.md`](https://github.com/CHBamberg/PAQ/blob/main/INSTALL.md), [`ARCHITECTURE.md`](https://github.com/CHBamberg/PAQ/blob/main/ARCHITECTURE.md)).

## Participant flow

The order is fixed; each step is gated by a setting (defaults in
[`private/config.ini`](https://github.com/CHBamberg/PAQ/blob/main/private/config.ini), overridable per group).

| # | Step | Gate | Notes |
|---|---|---|---|
| 1 | Consent | always | optional participant identifier `interface.participant_id` = `off` / `ask` / `url` |
| 2 | Demographics + ISO Annex A.2 | `interface.demographics` | includes `site_relation` and `participant_type`, required by default via `interface.annex_a2_required`; required fields carry `*` |
| 3 | Listening situation | `interface.listening_situation` | playback device, surroundings, optional headphone model, hearing problems, and `visit_purpose` (walk/commute/rest/other) |
| 4 | Volume check + instructions | clip mode only | 15 s looped excerpt; **skipped** in soundwalk mode |
| 5 | Enabled modules | `modules.enabled` | block modules run sequentially; clip-step modules run inside each PAQ clip page |
| 6 | End page | always | optional credits from `public/credits.html` |

Behaviour that matters when reading the code:

- **Module order** comes from the saved order in Admin → Modules, or the group
  override; clip steps use `platform_clip_steps()`
  ([`private/lib/platform.php`](https://github.com/CHBamberg/PAQ/blob/main/private/lib/platform.php)).
- **Progress bar**: `initModuleProgress()` / `updateClipProgress()` / `setProgress()`
  in [`public/static/app.js`](https://github.com/CHBamberg/PAQ/blob/main/public/static/app.js) advance the full-width bar
  once per completed recording or module block.
- **Playback enforcement**: `access.min_play_fraction` and `stimuli.require_full_play`;
  test groups are exempt (`paq_code_is_test()`, and `api.php` relaxes the limits at
  session creation).
- **Attention checks**: `[attention]` can repeat a recording; repeats are flagged with
  `is_repeat`/`repeat_of` on `presentations`.
- **Resume**: the participant id is kept in `localStorage`, so a reload continues the
  session instead of starting a new one.
- **Nothing is saved per clip step until the last step**: PAQ answers, scale answers
  and comments are posted together.

## Modules

Modules are directories under [`private/modules/`](https://github.com/CHBamberg/PAQ/blob/main/private/modules) discovered by
`platform_modules()`; each has `module.json` (structure, settings schema, `kind`,
`default_enabled`, `status`) and `texts/<lang>.json`.

| Module | Kind | Enabled by default | Contributes | Status |
|---|---|---|---|---|
| `core` | platform shell (no `kind`, order 0) | — | study identity, languages, access, interface texts (107 keys/language) | ready |
| `paq` | block (default kind) | **yes** | ISO Method A rating (`items` or `circumplex`) + `noticed_sounds`, `comfort`, `notes` | ready |
| `rgt` | block | no | triadic construct elicitation, interviewer mode, repetition check, own report | ready |
| `interview` | clip_step | no | researcher-led interview prompt; `interview_s` exported | ready |
| `prss` | clip_step | no | PRSS-SF, 5 items × 7 points, subscales + total | ready |
| `ros` | clip_step | no | Restoration Outcome Scale, 6 items × 7 points | ready |
| `comment` | clip_step | no | free text per clip or once at the end; `max_length`, `optional`, `per_clip` | ready |
| `example_survey` | survey | no | copyable JSON questionnaire template (four question types) | **retired** for new sessions |

- Switching a module off makes the API answer `503 module_disabled` (PAQ) or
  `400 module not available` ([`public/api.php`](https://github.com/CHBamberg/PAQ/blob/main/public/api.php)).
- Only `status: ready` modules can be enabled; `survey` modules must additionally pass
  `platform_survey_inspect()` (valid `questions`, complete `texts/en.json`).
- **Module texts** precedence: `public/static/texts.json` → module `texts/<lang>.json`
  → `text_overrides` (DB) → `group_texts` (DB) (`platform_module_texts()`,
  `platform_merge_texts()` in [`private/lib/platform.php`](https://github.com/CHBamberg/PAQ/blob/main/private/lib/platform.php)).

## Backend map: files, responsibilities, functions

Line numbers refer to the current `main`. Each file is a set of plain functions included
by the entry points; there is no framework or autoloader.

### Entry points

**[`public/index.html`](https://github.com/CHBamberg/PAQ/blob/main/public/index.html)** — static shell; loads
`static/app.js` as an ES module.

**[`public/api.php`](https://github.com/CHBamberg/PAQ/blob/main/public/api.php)** (541 lines) — the only JSON entry point. It
loads config, applies group and DB overrides, resolves the requested module, and then
dispatches either to the PAQ switch or to `rgt_serve()` / `survey_serve()`.
Functions: response helpers `out()` `fail()` `body()` `str_or_null()`; PAQ queries
`participant()` `presentation()` `finish()` `count_remaining()` `next_item()`;
normalisers `demographics()` `annex_a2()` `visit_purpose_val()`; cross-module linking
`follow_up_person()` `external_id()`.

**[`public/admin.php`](https://github.com/CHBamberg/PAQ/blob/main/public/admin.php)** (103 lines) — admin controller: login
gate (`admin_session()`), a **fixed allow-list of 13 POST actions**, CSRF check,
303-redirect-after-POST, then renders one of eight tabs. It requires
`private/lib/report.php` but uses none of its functions (the Report tab is an iframe).

**[`public/report.php`](https://github.com/CHBamberg/PAQ/blob/main/public/report.php)** (99 lines) — report/CSV controller:
same login gate, `embed=1` template surgery for the admin iframe, and a download
allow-list (`ratings`, `participants`, `rgt_constructs`, `rgt_participants`,
`survey_long`, plus `survey&module=<id>`).

### Configuration and shared platform

**[`private/lib/config.php`](https://github.com/CHBamberg/PAQ/blob/main/private/lib/config.php)** (385 lines) — loads and
validates `config.ini` (+ optional `config.local.ini`), exposes terms, angles, clip
lists, languages and the browser config.
Entry points: `paq_load_config()`:108, `paq_validate_config()`:212, `paq_apply_group()`:370,
`paq_public_config()`:313. Accessors/constants: `PAQ_KEYS`, `PAQ_DEFAULT_ANGLES`,
`PAQ_OPPOSITES`, `PAQ_RESPONSE_FORMATS`:96, `PAQ_GROUP_KEYS`:358, `paq_soundwalk_mode()`,
`paq_iso_metadata()`, `paq_indoor_db()/paq_indoor_label()`, `paq_response_format()`,
`paq_path()`, `paq_read_csv()`, `paq_clips()`, `paq_terms()`, `paq_angles()`,
`paq_offered_languages()`, `paq_validate_gps()`.

**[`private/lib/core.php`](https://github.com/CHBamberg/PAQ/blob/main/private/lib/core.php)** (477 lines) — database layer and
study mechanics.
Database: `paq_db()`:26, `paq_is_sqlite()`, `paq_begin/commit/rollback()`,
`paq_init_db()`:81 (schema + idempotent legacy migrations). Mechanics:
`paq_plan_presentations()`:165 (clip assignment, randomisation, attention repeats),
`paq_iso()`:213 (ISO coordinate projection), `paq_now()/paq_ts()`. Access codes and
limits: `paq_normalise_code()`, `paq_access_codes()`, `paq_code_is_test()`,
`paq_modify_access_codes()`, `paq_add_access_code()`, `paq_update_access_code()`,
`paq_delete_access_code()`, `paq_code_status()`:391, `paq_code_uses()`:405 (dedup by
`person_id` across PAQ/RGT/survey), `paq_ip_hash()/paq_ip_allowed()`:439/`paq_ip_record()`,
`paq_fully_played()`.

**[`private/lib/platform.php`](https://github.com/CHBamberg/PAQ/blob/main/private/lib/platform.php)** (583 lines) — everything
module-shaped.
Manifests: `platform_modules()`:13, `platform_survey_inspect()`:38,
`platform_enabled_modules()`:151, `platform_run_modules_raw()/platform_run_modules()`,
`platform_clip_steps()`, `platform_clip_scales()`, `platform_done_modules()`,
`platform_module_enabled()`. Settings store: `platform_settings_defs()`,
`platform_overrides()`, `platform_apply_overrides()`, `platform_apply_db()`,
`platform_group_defs()`, `platform_apply_group_db()`, `platform_store_overrides()`,
`platform_validate()`, `platform_parse_value()`. Texts/terms: `platform_db_terms()`,
`platform_text_overrides()`, `platform_merge_texts()`, `platform_module_texts()`:456,
`platform_default_texts()`, `platform_placeholders()`. Clips/audio:
`platform_clip_ids()`, `platform_clip_ids_raw()`, `platform_audio_info()`:517,
`platform_store_audio()`:558.

**[`private/lib/security.php`](https://github.com/CHBamberg/PAQ/blob/main/private/lib/security.php)** (437 lines) — HTTP
security headers (`paq_security_headers()`:29). **The remaining 15 helpers
(`paq_escape_*`, `paq_sanitize_*`, `paq_get_*/paq_post_*`, `paq_get_json_input`) are
never called** — the API validates inline instead
([`SECURITY_REVIEW.md`](https://github.com/CHBamberg/PAQ/blob/main/SECURITY_REVIEW.md)).

### PAQ module (inside `api.php`)

The PAQ session lifecycle is implemented directly in
[`public/api.php`](https://github.com/CHBamberg/PAQ/blob/main/public/api.php): `POST session` creates the participant row and
the presentation plan, `GET next` returns the next unrated recording, `POST play` logs
playback events, `POST response` validates and stores one recording, `POST comment` and
`POST interview` store the clip-step extras. Validation lives in the switch arms rather
than in a library (item values 1–5, finite circumplex coordinates in `[-1, 1]`, scale
range against the manifest, `noticed_sounds` whitelist, notes length, GPS sanitising,
409 on double submit or finished session).

### RGT module

**[`private/lib/rgt.php`](https://github.com/CHBamberg/PAQ/blob/main/private/lib/rgt.php)** (225 lines) — domain logic: triad
design `rgt_triad_design()`, `rgt_greedy_cover()`, `rgt_plan_triads()`; stopping rule
`rgt_trailing_not_new()`/`rgt_stop_reason()`; repetition check `rgt_text_sim()`,
`rgt_cosine()`, `rgt_check_repetition()`; helpers `rgt_clips_fully_played()`,
`rgt_public_config()`.

**[`private/lib/rgt_api.php`](https://github.com/CHBamberg/PAQ/blob/main/private/lib/rgt_api.php)** (303 lines) — route
handlers behind `rgt_serve()`:103 plus session helpers (`rgt_participant()`,
`rgt_next_triad()`, `rgt_earlier_constructs()`, `rgt_vector()`, interviewer check
`rgt_interviewer_ok()`).

**[`private/lib/rgt_report.php`](https://github.com/CHBamberg/PAQ/blob/main/private/lib/rgt_report.php)** (304 lines) — RGT
analysis and page: `rgt_report_load()`, `rgt_report_analysis()`, `rgt_session_info()`,
`rgt_session_flags()`, `rgt_report_html()`, and the two exports `rgt_export_constructs()`,
`rgt_export_participants()`.

### Generic questionnaire modules

**[`private/lib/survey_api.php`](https://github.com/CHBamberg/PAQ/blob/main/private/lib/survey_api.php)** (435 lines) —
`survey_serve()`:216 plus helpers `survey_public_config()`, `survey_session()`,
`survey_presentation()`, `survey_fully_played()`, `survey_count_remaining()`,
`survey_next_item()` (also serves clip-less "standalone" questionnaires),
`survey_validate_answers()`:156.

### Admin and authentication

**[`private/lib/adminauth.php`](https://github.com/CHBamberg/PAQ/blob/main/private/lib/adminauth.php)** (63 lines) — one shared
password for `admin.php` and `report.php`: `admin_session()`, `admin_logged_in()`,
`admin_csrf()`, `admin_csrf_ok()`, `admin_logout()`, `admin_try_login()`,
`admin_login_page()`; session lifetime `ADMIN_LOGIN_S = 7200`:7.

**[`private/lib/admin.php`](https://github.com/CHBamberg/PAQ/blob/main/private/lib/admin.php)** (536 lines) — admin actions and
tab rendering: `adm_save_settings()`, `adm_save_modules()`, `adm_clip_action()`,
`adm_save_terms()`, `adm_save_texts()`, validation helpers
(`adm_shown_defs()`, `adm_clip_step_error()`, `adm_clips()`, `adm_clip_modules()`,
`adm_audio_files()`), rendering (`adm_layout()`, `adm_form()`, `adm_module_cards()`,
`adm_page_overview()`, `adm_page_settings()`, `adm_page_modules()`, `adm_page_clips()`,
`adm_page_terms()`, `adm_page_texts()`), escaping `adm_h()`.

**[`private/lib/admin_groups.php`](https://github.com/CHBamberg/PAQ/blob/main/private/lib/admin_groups.php)** (229 lines) —
the Groups tab and per-group overrides: `adm_group_action()` (modules/settings/texts/
clips), `adm_group_admin_action()` (add/edit/delete codes),
`adm_page_groups()`/`adm_page_group()`, `adm_register_clip()`, `adm_study_texts()`.

### Report layer

**[`private/lib/report.php`](https://github.com/CHBamberg/PAQ/blob/main/private/lib/report.php)** (699 lines) — read-only
analysis used by the report page and all PAQ/survey CSV exports.
Statistics: `paq_mean()`, `paq_sd()`, `paq_median()`, `paq_r()`, `paq_group_names()`.
Loading/flags: `paq_load_all()`, `paq_flags()`:90 (plausibility flags, never
auto-exclusion), `paq_repeat_diff()`. Report: `paq_report_data()`:144,
`paq_report_html()`, `paq_survey_report_data()`:450. CSV: `paq_csv_safe()`:329
(prefixes cells starting with `= + - @` with an apostrophe), `paq_csv_row()`,
`paq_scale_columns()`/`paq_scale_answers()`/`paq_scale_cells()`,
`paq_interview_seconds()`, `paq_comments()`, `paq_export_ratings()`:400,
`paq_export_participants()`, `survey_export_csv()`, `survey_export_long_csv()`.

**[`private/setup.php`](https://github.com/CHBamberg/PAQ/blob/main/private/setup.php)** (460 lines) — CLI-only installer,
checker and migrator (details in [Storage and migrations](#storage-and-migrations)).

### Frontend

**[`public/static/app.js`](https://github.com/CHBamberg/PAQ/blob/main/public/static/app.js)** (1157 lines) — consent,
demographics, listening situation, volume, instructions, PAQ items and the circumplex
SVG, clip steps, progress bar, session resume, language switching.
**[`public/static/survey.js`](https://github.com/CHBamberg/PAQ/blob/main/public/static/survey.js)** (205 lines) — generic
renderer for `kind: "survey"` questions.
**[`public/static/rgt.js`](https://github.com/CHBamberg/PAQ/blob/main/public/static/rgt.js)** (268 lines) — RGT triadic flow.

## API routes

All API traffic is `public/api.php?r=<route>` with JSON responses. `r` is read at
`api.php`:176; module resolution happens before the main switch: the participant's
module, `?module=` (only with `r=config`) or `module` in a `session` body, then
`rgt` → `rgt_serve()` and `kind: "survey"` → `survey_serve()`.

| Method + `r` | Purpose | Implemented in |
|---|---|---|
| GET `texts` | interface texts for the offered languages | `platform_module_texts()` |
| GET/POST `interviewer_check` | is the interviewer password valid | `rgt_interviewer_ok()` |
| GET `start_check` | advisory pre-flight (429 if the IP is over the hourly limit) | `paq_ip_allowed()` |
| GET `config` | public browser config | `paq_public_config()` |
| GET `health` | `{ok, config_version}` — monitoring only, unused by the UI | inline |
| GET `access` | group-code status + `require_code` | `paq_code_status()` |
| POST `session` | create participant + recording plan | inline + `paq_plan_presentations()` |
| GET `state` | resume state (also resolves legacy `session_modules`) | inline |
| GET `next` | next unrated recording, or `done` | `next_item()` |
| POST `interview` | log interview step `shown`/`done` | inline |
| POST `play` | log play/pause/ended (no-op in soundwalk) | inline |
| POST `response` | store one recording (items or circumplex, scales, context) | inline |
| POST `comment` | store the free-text comment | inline |
| anything else | `404 unknown route` | inline |

Module-specific dispatchers add their own route sets:

- **RGT** ([`private/lib/rgt_api.php`](https://github.com/CHBamberg/PAQ/blob/main/private/lib/rgt_api.php)): `config`,
  `health`, `access`, `session`, `state`, `next`, `play`, `response`, and
  `judgement` (interviewer only).
- **Questionnaires** ([`private/lib/survey_api.php`](https://github.com/CHBamberg/PAQ/blob/main/private/lib/survey_api.php)):
  `config`, `access`, `state`, `next`, `play`, `session`, `response` — **no**
  `interview`, `comment` or `judgement`.

## Storage and migrations

Two schema files describe the same 26 tables: [`private/schema.mysql.sql`](https://github.com/CHBamberg/PAQ/blob/main/private/schema.mysql.sql)
(production, explicit foreign keys, `utf8mb4`) and
[`private/schema.sqlite.sql`](https://github.com/CHBamberg/PAQ/blob/main/private/schema.sqlite.sql) (tests; foreign keys only
enforced with `PRAGMA foreign_keys = ON`).

| Area | Tables | Purpose |
|---|---|---|
| Media | `clips`, `clip_use` | recordings and which module offers each one (`label` is never sent to the browser) |
| PAQ sessions | `participants`, `presentations`, `play_events`, `interview_steps`, `session_starts` | one row per participant, one per recording shown (incl. attention repeats), playback/interview logs, IP hashes for the rate limit |
| Answers | `ratings`, `scale_answers` | eight PAQ items **or** `iso_pleasant`/`iso_eventful`, plus `noticed_sounds`, `comfort`, `notes`, GPS, response time; one row per scale item |
| Free text | `comments` | comment per participant |
| RGT | `rgt_participants`, `rgt_triads`, `rgt_constructs`, `rgt_responses`, `rgt_judgements`, `rgt_play_events` | triadic elicitation, poles, embeddings, interviewer review |
| Questionnaires | `survey_sessions`, `survey_presentations`, `survey_play_events`, `survey_answers` | one row per module run, per recording, per playback event, per answer |
| Content/config | `settings`, `text_overrides`, `paq_terms`, `group_settings`, `group_texts`, `group_clips` | DB override layer on top of `config.ini`, module text files and `paq_terms.csv` |

**Migration policy.** `paq_init_db()` ([`private/lib/core.php`](https://github.com/CHBamberg/PAQ/blob/main/private/lib/core.php))
creates missing tables and adds missing columns idempotently; it is called from
`setup.php` and on every admin request. `private/setup.php` additionally performs the
larger upgrades: adding `person_id`/`external_id`, `comments`, ISO A.2/A.3 metadata,
circumplex columns (`ratings.response_format`, `iso_pleasant`, `iso_eventful`, item
columns made nullable — table rebuild on SQLite, `ALTER TABLE` on MySQL), GPS columns,
the survey demographics columns, `visit_purpose` on all three session tables, the
per-clip context columns (`noticed_sounds`, `comfort`, `notes`), and
`survey_answers.presentation_id` (with the index swap on MySQL). One-time backfills are
guarded by settings flags (e.g. Italian terms).

**Destructive commands** (see [Administration](#administration)): `--reset-data` deletes
all sessions and answers, `--reload-terms` discards edited PAQ terms, `--set-token` /
`--set-password` replace the admin password hash, `--add-code` / `--set-code` rewrite the
code file.

**Known gap:** `backup.php` claims to dump all tables but its table list omits
`survey_*`, `comments`, `settings`, `text_overrides`, `paq_terms` and `group_*`; and the
`--reset-data` truncation list does not include `comments`, although that table has a
foreign key to `participants`.

## Configuration

Baseline defaults live in [`private/config.ini`](https://github.com/CHBamberg/PAQ/blob/main/private/config.ini); local
development overrides go in an untracked `private/config.local.ini`. Settings declared
by module manifests are edited in the admin area and stored in the database.

**Precedence (highest first):**

```
[group.NAME] in config.ini  >  group_settings (DB)  >  settings (DB)  >  config.ini
```

Keys marked `per_group: false` are study-wide only. Credentials, file paths and the
admin password hash are never editable online.

Groups of settings worth knowing:

| Section | Controls |
|---|---|
| `[study]` | languages and default language, ISO metadata (`environment_source`, `environment_indoor`, `study_type`), study identity |
| `[stimuli]` | `require_full_play`, `clips_per_participant`, `randomise_order` |
| `[access]` | `require_code`, `min_play_fraction`, `max_sessions_per_ip_hour`, `site_url` |
| `[interface]` | demographics, listening situation, participant id mode, credits, `annex_a2_required` |
| `[paq]` | `response_format` (`items` \| `circumplex`), term file, item order |
| `[attention]` | attention-check repeats and thresholds (prototype values are marked `TEST`) |
| `[rgt]` | thresholds, minimum triads, time limit, embedding model |
| `[iso_angles]` | per-language circumplex angles |
| `[soundwalk]` | `mode` (`clip` \| `soundwalk`), GPS switch and accuracy |

**Group codes** are file-backed in an untracked CSV with the columns
`code, max_uses, valid_until, note, test` (an example file exists in the repository).
The `test` flag exempts a group from playback enforcement and excludes it from reports
unless explicitly included; it does not change which data is stored.

## Administration

`public/admin.php` (one shared password, set on the command line) offers eight tabs:
**Overview** (language, started/finished counts per module, clip and term checks),
**Settings**, **Modules** (enable/disable, drag-to-order, validation and language
status for questionnaires), **Clips** (upload recordings, tick which module uses each),
**PAQ terms** (per language, with a `verified` flag), **Texts** (per language, stored as
overrides), **Groups** (create/edit/delete invitation codes, `max_uses`, `valid_until`,
`test`, and per-group overrides for modules, settings, recordings and texts) and
**Report** (embedded `report.php`).

Command-line administration ([`private/setup.php`](https://github.com/CHBamberg/PAQ/blob/main/private/setup.php),
[`private/backup.php`](https://github.com/CHBamberg/PAQ/blob/main/private/backup.php),
[`private/import_paq.php`](https://github.com/CHBamberg/PAQ/blob/main/private/import_paq.php)):

| Command | Effect |
|---|---|
| `php private/setup.php` | check requirements and config, create/migrate tables, verify audio files |
| `--set-token` / `--set-password` | set or replace the admin password (hash only) |
| `--add-code "GROUP" MAX [DATE] [--test]` / `--set-code` / `--list-codes` | manage invitation codes |
| `--exclude P-xxxx "reason"` / `--include P-xxxx` | mark a session as excluded from the report (data is kept) |
| `--reload-terms` | replace PAQ terms from the bundled CSV (loses admin edits) |
| `--reset-data` | delete all sessions and answers, keep clips/terms/texts/settings (asks for confirmation) |
| `php private/backup.php` | CSV dump per table into `private/dumps/…` (see the gap under Storage) |
| `php private/import_paq.php` | import PAQ sessions from another installation's two report CSVs; dry run unless `--apply` |

## Reports and exports

- **`report.php`** (login = the admin password) renders sections for participation and
  groups, PAQ overview, questionnaire overview, demographics, plausibility checks, and
  results including a circumplex plot that shows both item-projected diamonds and direct
  circumplex points. `report.php?module=rgt` renders the RGT report. Templates:
  [`private/report_template.html`](https://github.com/CHBamberg/PAQ/blob/main/private/report_template.html) and
  [`private/rgt_report_template.html`](https://github.com/CHBamberg/PAQ/blob/main/private/rgt_report_template.html).
- **Filters** (`include test groups`, group checkboxes) apply consistently to every KPI,
  results block, and download link; test groups are excluded by default.
- **Downloads**: `paq_ratings.csv`, `paq_participants.csv`, `survey_<id>.csv`,
  `survey_long.csv`, `rgt_constructs.csv`, `rgt_participants.csv`. Cells beginning with
  `=`, `+`, `-` or `@` are neutralised by `paq_csv_safe()`.
- **CLI**: `php private/report.php ratings|participants|summary` reuses the same export
  functions; [`scripts/export.py`](https://github.com/CHBamberg/PAQ/blob/main/scripts/export.py) turns a backup dump into
  `ratings_long.csv` (+ `participants.csv`) for external analysis such as Soundscapy.
- **Plausibility flags** are computed for review and never auto-exclude a session;
  exclusion is an explicit CLI action.

## Security

- **Headers** on every PHP entry point (`paq_security_headers()`): `nosniff`,
  frame denial for the API and admin area (same-origin for the embedded report),
  `no-referrer`, a restrictive CSP (`default-src 'none'` for the API), `no-store` on
  admin pages, `noindex, nofollow` on admin/report. `X-XSS-Protection` is intentionally
  not sent.
- **Admin authentication**: one password verified against a `password_hash()` value in
  `private/admin_token.hash`; session cookie `HttpOnly`, `SameSite=Strict`, `secure`
  under HTTPS; 2-hour login window; session id regenerated on login; CSRF token checked
  with `hash_equals` on every state-changing POST; a 2 s delay after a failed login (no
  lockout counter). The login form itself posts only the password.
- **Participant authentication**: the random `participant_id` (`P-…`) acts as the bearer
  credential; there are no participant accounts. External identifiers are validated
  against a strict character set.
- **Input validation in the API**: language must be offered, `?c=` must match the posted
  access code, module allow-list, item values 1–5, finite circumplex coordinates within
  `[-1, 1]`, scale ranges from the manifest, `noticed_sounds` whitelist, notes length
  cap, sanitised GPS, `409` on duplicate or finished submissions.
- **Abuse limits**: salted IP HMAC in `session_starts`, hourly session cap
  (`access.max_sessions_per_ip_hour`), `max_uses` and `valid_until` per group code.
  Both the advisory `start_check` and the enforcing check at session creation are
  skipped for test groups.
- **Test suite evidence**: [`tests/test_sql_injection.py`](https://github.com/CHBamberg/PAQ/blob/main/tests/test_sql_injection.py),
  [`tests/test_security_headers.py`](https://github.com/CHBamberg/PAQ/blob/main/tests/test_security_headers.py),
  [`tests/test_input_validation.py`](https://github.com/CHBamberg/PAQ/blob/main/tests/test_input_validation.py), plus
  [`scripts/sqlscan.py`](https://github.com/CHBamberg/PAQ/blob/main/scripts/sqlscan.py) as an ad-hoc audit.

## Deployment

Production target: Apache with `.htaccess`, PHP 8.1+ with `pdo_mysql` and `mbstring`,
MySQL 8.4. The documented path ([`INSTALL.md`](https://github.com/CHBamberg/PAQ/blob/main/INSTALL.md),
[`deploy.sh`](https://github.com/CHBamberg/PAQ/blob/main/deploy.sh)) is:

1. Create the database and a dedicated user.
2. Clone the repository **outside** the web root and point the deploy configuration at
   the web folder.
3. Create the untracked database credentials file from the shipped example (never in git).
4. Run `bash deploy.sh` — it copies `public/`, writes the private-path include and runs
   `setup.php`.
5. Set the admin password and create the first group code.
6. Build the clip CSV ([`scripts/make_clips_csv.py`](https://github.com/CHBamberg/PAQ/blob/main/scripts/make_clips_csv.py)) and
   upload audio, then confirm `setup.php` reports no `FAIL` and the health route answers `ok`.

Operational notes: the clip set cannot change once sessions exist (reset the data
first); updating is `git pull` → post-merge hook → `deploy.sh`, and `git clean -x` must
**not** be used on the server because it deletes ignored server files; re-run `setup.php`
after a pull that adds tables. `public/audio/` must be writable for uploads. The RGT
repetition check needs an optional local embedding model (~160 MB) that is not in git
([`scripts/fetch_assets.py`](https://github.com/CHBamberg/PAQ/blob/main/scripts/fetch_assets.py)); without it the check falls
back to text similarity.

## Testing

```bash
pip install -r scripts/requirements.txt
playwright install chromium
python -m pytest tests/ -q
```

[`tests/conftest.py`](https://github.com/CHBamberg/PAQ/blob/main/tests/conftest.py) builds a throwaway installation per test
module: it copies `public/` and `private/` to a temp directory, writes a SQLite
`config.local.ini`, creates dummy clips and access codes, runs `setup.php` and serves the
copy with `php -S`. Every test that uses the `env` fixture therefore needs PHP 8.1+
(skipped otherwise); browser tests additionally need Playwright + Chromium, which are not
in `scripts/requirements.txt`.

| Area | Modules |
|---|---|
| PAQ end-to-end (API) | `test_api`, `test_import_paq`, `test_iso_metadata`, `test_annex_a2` |
| Browser walkthroughs (desktop and two phone profiles, de/en) | `test_browser`, `test_annex_a2_browser`, `test_required_marker_browser`, `test_prod_feedback_bugs` |
| Answer formats | `test_circumplex` (+ `_browser`), `test_comment`, `test_interview` (+ `_browser`) |
| Modules & text files | `test_questionnaires` (+ `_browser`), `test_module_texts` (+ `_browser`), `test_context_before_sounds`, `test_context_redesign`, `test_soundwalk_mode` (+ `_browser`) |
| RGT | `test_rgt`, `test_rgt_browser`, `test_rgt_report_browser`, `test_sequence` (+ `_browser`) |
| Admin, config, identity | `test_admin`, `test_terms_migration`, `test_it_language`, `test_participant_id` (+ `_browser`), `test_rate_limit_start` |
| Reporting | `test_report_audit` (ground-truth audit of report values, filters and CSVs) |
| Security | `test_sql_injection`, `test_security_headers`, `test_input_validation` |
| Opt-in live | `test_live_survey` — skipped without `--live-url`; creates **real** sessions, so only a test group may be used |

Caveats stated in the repository: the suite runs against SQLite while production is
MySQL, so a MySQL-specific regression would not be caught; and the security review counts
"4 expected failures that document known bugs" (unused helpers pinned as strict xfails).

## Implemented, legacy, disabled, unfinished

| Category | Item | Evidence |
|---|---|---|
| Implemented | PAQ in both response formats, per-clip context fields, progress bar, comment/interview/PRSS/ROS clip steps, generic JSON questionnaires, RGT (triads), reports and CSV exports, admin area with group overrides | [`README.md`](https://github.com/CHBamberg/PAQ/blob/main/README.md), [`ARCHITECTURE.md`](https://github.com/CHBamberg/PAQ/blob/main/ARCHITECTURE.md) |
| Implemented but off by default | every clip-step module, RGT, the `[attention]` repeats, GPS stamping, credits | module manifests; [`private/config.ini`](https://github.com/CHBamberg/PAQ/blob/main/private/config.ini) |
| **Retired** | `example_survey` standalone "Short Context Questionnaire": excluded from new sessions (`status: "retired"`), but historical sessions still resume and export; its questions moved into listening-situation intake (`visit_purpose`) and per-clip PAQ (`noticed_sounds`, `comfort`, `notes`) | [`private/modules/example_survey/module.json`](https://github.com/CHBamberg/PAQ/blob/main/private/modules/example_survey/module.json), [`ARCHITECTURE.md`](https://github.com/CHBamberg/PAQ/blob/main/ARCHITECTURE.md) |
| Legacy compatibility code | in-progress sessions created before the questionnaire redesign keep their old module order (`session_modules` only for snapshots without the new marker); survey rows without `presentation_id` still export | [`private/lib/survey_api.php`](https://github.com/CHBamberg/PAQ/blob/main/private/lib/survey_api.php), [`private/lib/report.php`](https://github.com/CHBamberg/PAQ/blob/main/private/lib/report.php) |
| Unfinished / not implemented | RGT rating stage (constructs on recordings), conditional branching in questionnaires, questionnaire questions as clip steps, one installation serving several studies | [`ARCHITECTURE.md`](https://github.com/CHBamberg/PAQ/blob/main/ARCHITECTURE.md) "Not done yet" |
| Dead code | 15 unused helpers in [`private/lib/security.php`](https://github.com/CHBamberg/PAQ/blob/main/private/lib/security.php), `platform_active_module()`, `adm_survey_clip_error()`, `rgt_h()`; an unused `report.php` include in `admin.php`; a defensive `is_practice` lookup for a column no schema has | code search, [`SECURITY_REVIEW.md`](https://github.com/CHBamberg/PAQ/blob/main/SECURITY_REVIEW.md) |
| Prototype values | `config_version`, clip duration, attention thresholds, RGT thresholds, credit/consent wording are marked `TEST` or placeholder | [`README.md`](https://github.com/CHBamberg/PAQ/blob/main/README.md) "Open points", [`private/config.ini`](https://github.com/CHBamberg/PAQ/blob/main/private/config.ini) |
| Documented as plan but shipped | visual progress bar, free-text comment module, direct circumplex rating, soundwalk mode — described as upcoming in [`FEATURES.md`](https://github.com/CHBamberg/PAQ/blob/main/FEATURES.md) (dated roadmap) yet present in the code | [`FEATURES.md`](https://github.com/CHBamberg/PAQ/blob/main/FEATURES.md) vs [`public/static/app.js`](https://github.com/CHBamberg/PAQ/blob/main/public/static/app.js), [`private/lib/config.php`](https://github.com/CHBamberg/PAQ/blob/main/private/lib/config.php) |

## Known documentation inconsistencies

These are worth fixing when the docs are next touched (they are historical, not code
defects):

- **PHP version**: [`INSTALL.md`](https://github.com/CHBamberg/PAQ/blob/main/INSTALL.md) requires 8.1+, while
  [`ARCHITECTURE.md`](https://github.com/CHBamberg/PAQ/blob/main/ARCHITECTURE.md) states the production server runs 8.0.30 and
  asks to avoid 8.1+ syntax.
- **Roadmap vs reality**: [`FEATURES.md`](https://github.com/CHBamberg/PAQ/blob/main/FEATURES.md) (status 2026-11-30) still
  lists the progress bar, the comment module, the circumplex format and the survey
  builder as planned or partial; all four are implemented.
- **Language list**: `ARCHITECTURE.md` says the admin only exposes `de`/`en`, while
  [`private/modules/core/module.json`](https://github.com/CHBamberg/PAQ/blob/main/private/modules/core/module.json) already
  lists `de`, `en`, `it`.
- **Soundwalk**: described as a future module kind in `FEATURES.md`, but implemented as
  a mode (`[soundwalk] mode = clip|soundwalk`); no `soundwalk` module directory exists.
- **`backup.php`** claims a complete dump while omitting the survey, comment, settings
  and group tables (see [Storage and migrations](#storage-and-migrations)).

## Further reading

- [`README.md`](https://github.com/CHBamberg/PAQ/blob/main/README.md) — feature overview, participant steps, open points
  before real data collection.
- [`ARCHITECTURE.md`](https://github.com/CHBamberg/PAQ/blob/main/ARCHITECTURE.md) — layers, settings precedence, schema
  inventory, report architecture, "not done yet".
- [`FEATURE_NOTES.md`](https://github.com/CHBamberg/PAQ/blob/main/FEATURE_NOTES.md) — per-feature implementation notes and
  acceptance criteria (historical).
- [`FEATURES.md`](https://github.com/CHBamberg/PAQ/blob/main/FEATURES.md) — dated roadmap with effort estimates.
- [`INSTALL.md`](https://github.com/CHBamberg/PAQ/blob/main/INSTALL.md) — installation and update procedure.
- [`SECURITY_REVIEW.md`](https://github.com/CHBamberg/PAQ/blob/main/SECURITY_REVIEW.md) — security review, including the
  statement that most of `security.php` is unused library code.
