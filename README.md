# Mindscape 1.0.1 — Your Studies. One Organised Space.

A mobile-first, local-first study management PWA for GitHub Pages.

## What changed in this corrective release

- **Single-view navigation:** selecting Syllabus, Revision, Calendar, or More hides the dashboard sections. Home alone shows the dashboard. Navigation returns the selected module to the top of the screen.
- **Revision Centre rebuilt around the agreed workflow:** lecture-wise cycles begin automatically when a new Lecture study-log entry is saved; chapter-wise cycles begin when a syllabus chapter is marked complete; manual revisions are separate one-off records and do not enter a structured cycle.
- Structured cycles use seven default rounds with intervals of 1, 3, 7, 14, 30, 60, and 90 days. The next round is calculated from the actual completion date. Only the first unfinished round in a cycle is actionable; later rounds are not generated until that round is completed. Missed rounds remain pending and do not reset the cycle.
- Completing a structured round asks for a 1–5 recall rating. A low rating on the seventh round creates an additional revisit round.
- Structured and manual revisions can be rescheduled; the original due date is retained when a revision is rescheduled.
- The file picker remains hidden until Restore Backup is deliberately selected in Settings.
- Service-worker cache name updated so the corrective release can replace the previous cached app.

## Data and compatibility

- The app continues to use the existing IndexedDB database name: `study-command-centre`.
- The original `subjects` and `entries` stores are retained. New stores are added only if absent; no existing store is cleared during an app update.
- Data remains local to the browser profile/device. There are no accounts or cloud sync in this release. Do not share a browser profile with another person if you need privacy between users.
- Export a backup from Settings → Backup your data before changing devices or clearing browser data. Restore replaces records on that browser, so use it only intentionally.

## Publish on GitHub Pages (Android-friendly)

1. Download and extract this ZIP.
2. Open the extracted `study-command-centre-main` folder.
3. In your GitHub repository, choose **Add file → Upload files**.
4. Upload the *contents* of this folder (including `index.html`, `app.js`, `styles.css`, `sw.js`, `manifest.json`, `icon.svg`, and the README files), replacing the old files when GitHub asks.
5. Commit the changes to the branch/folder already used by GitHub Pages.
6. Wait for GitHub Pages to publish. On Android, close the installed PWA completely and reopen it. If the old version remains, open the site in Chrome and reload once to let the new service worker activate.

## Verification notes

The JavaScript file passes `node --check`. A full Android-device/browser acceptance test was not available in this build environment. Please keep your existing backup until you have confirmed navigation and revision behaviour on your device.
