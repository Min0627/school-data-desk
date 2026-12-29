# School data desk

**Live demo: https://min0627.github.io/school-data-desk/**

A demo of a school data system for a fictional school group with a National and an International school. It covers the daily work of a school data officer: keeping records correct, collecting marks, preparing exam entries, watching attendance and reporting to school leaders.

All students, staff and results are invented. The page is not connected to iSAMS, a parent portal or any other live system.

## Open it

Use the live demo above, or download `index.html` and open it in a browser. There is nothing to install or build.

## What it does

| Page | What it covers |
|---|---|
| Classes | Class lists, daily register and weekly timetable |
| Students | Search, profile, subject report and attendance |
| Attendance | Absence by week, follow-up list and register differences |
| Behaviour | House points, merits and incidents |
| Marks | Class mark sheets, missing marks and a reminder to teachers |
| Examinations | SPM and IGCSE entries, last year's results and a forecast |
| Reports | Attendance, marks, progress and behaviour by level or class |
| Data checks | Twelve validation rules, corrections, a change log and an import check |
| Year end | Closing checklist and next year's class moves |

The National school uses Standard 1 to 6 and Form 1 to 5. The International school uses Year 1 to 11. Primary and secondary are shown separately.

## How it works

- One HTML file with plain CSS and JavaScript. The only outside resource is Google Fonts.
- Sample data comes from a seeded generator, so it is the same on every visit.
- Changes are saved in the browser with `localStorage`. "Restore sample data" clears them.
- "Signed in as" shows what each audience should see. It is a demonstration, not a security control.

## Exam forecast

Each student's term 2 mark is adjusted by the average change from mock to final result in that subject last year. If the term 2 mark is missing or invalid, the latest valid mark is used.

Limits:

- The accuracy shown on the page is a best case, because it is tested on the same year that set the adjustment.
- Grade boundaries are samples, not official ones.
- Check the exam subject codes against the official SPM and Cambridge lists before relying on them.

Built with AI assistance.
