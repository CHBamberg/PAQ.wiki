# Quick start: run a survey with PAQ

This page is for people who **use** an existing PAQ installation: create a survey, send it
out and check the answers. You do not need to install anything.

> **Status: test version.** Use it for trying things out, not yet for real data
> collection. See [open points](https://github.com/CHBamberg/PAQ/blob/main/README.md#open-points-before-real-data-collection).

## What you need

- The address of the installation. The admin area is that address followed by `admin.php`.
- The admin password (ask whoever runs the installation).

## The idea in one paragraph

A **group** is one survey: it has its own **invitation link**. Participants open the link
and answer in the browser, without an account. A group can use the study-wide setup or
have its own modules, settings, recordings and texts.

> **The installation is shared.** The tabs *Settings*, *Modules*, *Clips*, *PAQ terms* and
> *Texts* change the study-wide setup, which affects every group that has not set its own
> values. To change only your survey, use **Groups → Configure**.

## 1. Log in

Open `admin.php` and enter the password. The login lasts at most 2 hours.
The **Overview** tab shows how many sessions were started and finished, and warns about
problems such as missing audio files.

## 2. Create a survey

Open the **Groups** tab and fill in the form at the top:

| Field | Meaning |
|---|---|
| **New group** | a name you will recognise, e.g. `Seminar WS26` |
| **Max. sessions** | how many sessions the link accepts (`0` = unlimited) |
| **Valid until** | last day the link works (empty = no end); check it, the field may be pre-filled |
| **test group** | tick this while you are trying things out |

Click **Create link**. The message shows the invitation link, which ends in `?c=` followed
by a code. The link is also listed in the table below.

Test groups let you skip through the recordings without listening to the end, and their
answers are left out of the report unless you ask for them.

## 3. Adjust your survey (optional)

In the group's row, click **Configure**. Each part has its own save button.

| Part | What you can change |
|---|---|
| **Modules** | choose *own modules*, tick them and set their order |
| **Settings** | for example which questions are asked before the recordings |
| **Recordings** | choose *own selection* and tick the sound files for this group |
| **Texts** | change the wording participants see, per language |

The main modules:

| Module | What participants do |
|---|---|
| **PAQ** | rate each recording on perceived affective quality (ISO/TS 12913-2) |
| **Repertory grid** | compare three recordings and describe the difference in their own words (needs at least 3 recordings) |
| **PRSS-SF**, **ROS** | answer short restoration scales for each recording (need PAQ) |
| **Interview** | a researcher-led interview step for each recording (needs PAQ) |
| **Comment** | write a free-text comment |

To use **new sound files**, upload them in the **Clips** tab (`.flac` or `.wav`).
Uploaded files are added to the modules that are switched on study-wide, so check the
ticks there afterwards.

## 4. Test it

1. Create a group with **test group** ticked.
2. Open its link in a private browser window and complete the survey.
3. Check that your answers appear in the report (next step, with **include test groups** ticked).

Add `&lang=de` or `&lang=en` to the link to open it in German or English.

## 5. Send it out

Create a group **without** the test tick and send participants its link. Do one run with
a test group first.

## 6. Check the results

Open the **Report** tab.

- Choose **PAQ** or **Repertory grid** at the top.
- Use the **Groups** checkboxes to show only your survey.
- Tick **include test groups** to see test answers.
- The report shows participation, plausibility checks and results.
- Download the data as CSV in the **Data** section. The downloads follow the same filters.

## Closing a survey

Set **Valid until** to a past date and click **Save**. The link stops working and the data
stays. **Avoid Delete** for a group that has answers: confirming it removes them permanently.

## More information

- [Administration](Home#administration): all admin tabs and command-line tools
- [Modules](Home#modules): what each module does
- [Participant flow](Home#participant-flow): the pages participants see, in order
- [Configuration](Home#configuration): settings and which one takes precedence
- [Reports and exports](Home#reports-and-exports): report sections, filters and CSV files
