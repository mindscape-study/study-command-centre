# Mindscape — Update 5

**Your Studies. One Organised Space.**

This release builds on Update 4 and keeps the existing IndexedDB database name (`study-command-centre`) and existing records. It does not intentionally clear user data.

## Important progress model

- A chapter can contain multiple lecture logs. Logging a lecture records that lecture; it does not mark the chapter complete.
- The chapter's syllabus-complete toggle is a separate decision made by you.
- **Seven (or your configured number of) revision rounds are created per individual lecture log**, not when a chapter is marked complete. Each lecture has its own independent cycle.
- Completing a chapter creates no revision cycle. Older chapter-level cycles created by earlier releases are retained as historical records; this update stops creating new ones.
- Chapter Progress Centre reads live records from Study Log, Question Practice, Tests & mocks, and lecture-wise Revision records. The chapter completion flag remains manual.
- A multi-chapter test remains one test in the Tests section while contributing to every chapter it is linked to.

## Update 5 improvements

1. Removed automatic chapter-completion revision generation. Lecture logs remain the trigger for independent lecture revision cycles.
2. Rebuilt Chapter Progress Centre so lecture, practice, completed test and lecture-revision figures are fetched from their actual modules rather than manually ticked.
3. Chapter completion is a separate explicit user decision and is never inferred from one lecture.
4. Reorganised Analytics into clear summary cards, activity coverage, subject breakdowns and responsive chapter-name rows. Long and short chapter names wrap without forcing horizontal overflow.
5. Added the syllabus pace insight: remaining incomplete chapters divided by days until the Syllabus completion target, multiplied by seven, rounded up to a weekly chapter goal. This is a planning estimate, not a compulsory schedule.
6. Analytics test averages use completed scored tests. Overall test totals remain unique; subject breakdowns may reflect one multi-chapter test in each relevant subject.
7. Updated service-worker cache name to prompt fresh app assets.

## Publish

1. Keep your latest JSON backup safe.
2. Extract this ZIP.
3. Open `study-command-centre-main`.
4. Upload all files inside that folder to the root of your GitHub repository, replacing files with the same names. Do not upload the outer folder itself.
5. Commit changes and wait for GitHub Pages deployment.
6. Close old Mindscape tabs/apps, then open the site in Chrome while online to fetch the new app shell.

## Verification and limitations

- JavaScript syntax, manifest JSON and ZIP integrity are checked for this package.
- No physical Android end-to-end test has been performed.
- This update preserves historical records. Older chapter-level revision cycles from previous releases are not automatically deleted or reassigned to lectures because their original lecture source cannot be reliably inferred. They remain visible as historical chapter cycles.
- Data remains local to this browser profile in IndexedDB; GitHub Pages does not provide cloud sync or separate user accounts. Keep a JSON backup for device loss or browser data clearing.
