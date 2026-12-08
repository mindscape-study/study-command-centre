# Mindscape 2.0 — Consolidated Release Package

**Your Studies. One Organised Space.**

This is a consolidated static PWA package based on the latest supplied Mindscape 1.1 source. It preserves the existing IndexedDB database name (`study-command-centre`) and its records. The service-worker cache version is bumped so browsers can fetch the updated application files.

## Included in this package

- Mobile-first installable PWA with light/dark/system appearance.
- Local IndexedDB storage for subjects, study entries, revisions, tests, calendar events, milestones and settings.
- Subject/chapter syllabus management and completion tracking.
- Backdated study logging, lecture-linked revision creation, manual revisions and configurable revision rounds.
- Calendar, milestones, tests, analytics, optional extra activities, JSON backup and restore.
- Deletion safeguard for a study entry that has an automatically linked lecture revision record.
- Updated service-worker cache key (`mindscape-v2.0`).

## Important scope note

This package is a consolidated improvement of the supplied 1.1 app, **not a claim that every item in the larger Mindscape 2.0 blueprint is complete**. In particular, advanced multi-chapter test attribution, fully configurable question-practice targets, complete chapter/subject progress centres, a dynamic per-lecture revision matrix, and the full dashboard/calendar workflow still need further implementation and device testing.

## Publish to GitHub Pages (Android-friendly steps)

1. Download and extract this ZIP on your phone or computer.
2. Open your GitHub repository: `msd13ca/study-command-centre`.
3. Choose **Add file → Upload files**.
4. Open the extracted `study-command-centre-main` folder and select **all files inside it** (`index.html`, `app.js`, `styles.css`, `sw.js`, `manifest.json`, `icon.svg`, and the README files). Do not upload the containing folder as an extra nested directory.
5. Drag/select those files in GitHub's upload page, choose **Commit changes**, and confirm.
6. In the repository, open **Settings → Pages** and confirm Pages is publishing from the intended branch and folder (usually `main` and `/ (root)`).
7. Open `https://msd13ca.github.io/study-command-centre/` in Chrome. If the old screen remains, close the installed app and browser tab, reopen the site, and allow the updated service worker to install.
8. Reopen the installed Mindscape app. Check your subjects and study logs before continuing.

## Your data and backups

- Your study records are stored locally in this browser profile using IndexedDB. They are not uploaded to GitHub.
- This ZIP does not contain your personal backup.
- Keep your exported JSON backup somewhere safe. Browser-data clearing, uninstalling or changing devices can make local records unavailable.
- A service-worker update does not intentionally clear the IndexedDB database.

## Verification performed for this package

- JavaScript syntax check (`node --check app.js`).
- ZIP integrity test (`unzip -t`).
- Source files and service-worker cache key inspected.

No physical Android end-to-end test was performed here.
