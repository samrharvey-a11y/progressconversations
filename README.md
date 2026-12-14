# Year 11 Progress Conversations

A single-file browser tool for running supportive progress conversations between senior staff and Year 11 students before their mocks, from finding who needs one to measuring whether it worked.

**Live demo:** https://samrharvey-a11y.github.io/progressconversations/

## What it does

- **Settings** – upload the school's own exports: the Year 11 heatmap (grades and effort per subject), student and parent emails, the whole-school timetable, the staff list, staff emails and class lists. The tool links them on student ID, staff code and name, and flags anything that doesn't match.
- **Plan**
  - **Timetable** – set the meeting dates and the periods each member of staff is free.
  - **Allocate** – students whose effort is below expected are put into three priority groups. Allocate shares them out between staff and books each meeting into a free period. It avoids clashes, protected lessons and too many students missing the same class.
  - **Send** – produces one mail-merge file with every email in it, for students, parents, tutors and the teachers whose lesson is missed. It also prints appointment slips for tutors.
- **Do**
  - **Meetings** – a guided plan for each conversation:
    - strengths
    - importance and confidence rulers
    - barriers
    - focus subjects
    - actions
    - support and referrals
    - a review date
  - **Recognition** – postcards for students going above and beyond.
  - **Communicate** – sends the agreed plans and recognition letters home.
- **Monitoring** – meetings booked, to go, complete and missed for each member of staff, and who the programme is reaching (FSM, PP, SEND, boys and girls, each priority group).
- **Review** – upload the heatmap again after the mocks to see whether students who were met improved, and which groups it worked best and least well for.

Each member of staff's work can save to a shared folder (Chrome or Edge), so the whole team works from one setup.

## Demo data

The first time the page opens, it loads a fictional cohort:

- 270 Year 11 students in 10 forms, with 70 staff and a timetable for Years 7–13
- 130 students flagged for a meeting, shared between 8 senior staff
- meetings booked from Monday 30 November to Friday 18 December 2026, with the first two weeks held (88 complete with plans, 8 missed) and the last week still to come
- 14 above-and-beyond postcards issued
- mock results already loaded, so **Review → Post intervention** shows the impact straight away (78 of the 88 students met improved)

You start as Mrs H Thornley, one of the senior staff; pick anyone else under **Who are you?**

The inputs were run through the tool's own import, so they also work as sample files. All of them are in [`sample-data/`](sample-data/):

| File | Upload it as |
|---|---|
| Year 11 heatmap.xlsx | Year 11 heatmap |
| Student and parent emails.csv | Student and parent emails |
| Timetable all years.xlsx | Timetable |
| Staff list.csv | Staff list |
| Staff emails.txt | Staff emails |
| Student class lists.xlsx | Student class lists |
| Year 11 heatmap after mocks.xlsx | Year 11 heatmap again, after the mocks (already loaded in the demo) |

In the after-mocks file, students who were met improve a little more than those who weren't. All names, emails and results are made up. To clear the demo, use **Start a new year** in Settings.

## Tech

Plain HTML, CSS and JavaScript in one file, with SheetJS bundled inside the page. Everything is stored in the browser.
