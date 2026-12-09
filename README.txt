# Mindscape — Final usability update (Update 8)

This package builds on the Update 5 app and keeps the existing IndexedDB database (`study-command-centre`) and stores. It is designed as a replacement for the files currently in the GitHub Pages repository.

## Included in this update
- The central + button opens one Add to Mindscape dialog for lecture/study logs, question practice, manual revision, tests/mocks, calendar plans, and extra activities.
- Question-practice records retain Edit and Delete actions; subject-wide targets continue to apply to every chapter, including chapters added later.
- Full-syllabus mock entry no longer asks for a subject or chapter selection. Chapter/unit tests remain linked to selected chapters; full-subject tests remain subject-level.
- Analytics subject breakdown is now a compact expandable subject list. Chapter details appear only after expanding a subject.
- Dark-mode analytics cards, labels, and chapter rows receive stronger contrast.
- Existing database name and schema version are retained to avoid destructive migration.
- Question-practice records are grouped into subject and source folders; individual records keep Edit and Delete controls.
- Lecture revision cycles are grouped by subject, then chapter, with individual lecture cycles nested inside.
- Settings includes a two-confirmation full-data reset. This affects only this browser and cannot be undone; export a backup first.
- Theme choice is cached locally so the launch screen uses the last selected theme immediately, avoiding light/dark flicker on refresh.
- Dark-mode progress bars and analytics labels have stronger contrast.
- Calendar overdue, due-today, and upcoming sections expand into subject folders and individual task details. Revision details identify the subject, chapter, lecture number, and due date.
- Calendar displays only the currently actionable round of each structured lecture revision cycle; later rounds are not shown before the preceding round is completed.
- Revision intervals are sequential from actual completion: the next round is scheduled using the next configured gap from the date the current round is completed. Completing an overdue round resets the following interval from the actual completion date.
- Lecture number is copied from the original study-log entry into its linked revision cycle.
- Full-subject tests automatically include all chapters in the selected subject; full-syllabus mocks automatically cover all subjects and no longer ask for chapter selection. Chapter/unit tests still allow selecting specific chapters.

## Install on GitHub Pages (Android-friendly)
1. Download and extract this ZIP.
2. Open the repository `msd13ca/study-command-centre` on GitHub.
3. Choose **Add file → Upload files**.
4. Open the extracted `study-command-centre-main` folder and upload its contents (not the folder itself), replacing files with the same names.
5. Commit the changes to the repository's publishing branch.
6. Wait for GitHub Pages to finish publishing. In Chrome, open the site, refresh once, then close and reopen the installed Mindscape app. If an old screen remains, close all Mindscape tabs and reopen after a minute; the service worker cache version has been bumped.

## Data safety
Your study data is stored locally in this browser's IndexedDB. This update deliberately preserves the database name and database version. Keep your existing JSON backup in a safe place. The app does not provide cloud sync or account-based separation.

## Validation
JavaScript syntax and ZIP archive integrity were checked before packaging. The app has not been physically end-to-end tested on your Android device. This package has not been physically end-to-end tested on your Android device; please retain your backup before replacing deployed files.
