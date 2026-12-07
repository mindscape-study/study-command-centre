# Mindscape 1.0
**Your Studies. One Organised Space.**

A mobile-first, installable, local-first study management PWA. It is designed for independent use: each browser profile on each device has its own IndexedDB records. This release does not include accounts, a server, or cross-device cloud sync.

## Deploy to GitHub Pages (Android-friendly)
1. Download this ZIP and extract it on your device (or use a file manager that can open ZIP files).
2. Open your GitHub repository: `https://github.com/msd13ca/study-command-centre`.
3. Open the repository's **Code** tab and choose **Add file → Upload files**.
4. Upload the contents of the extracted `study-command-centre-main` folder (the files themselves, not an extra nested folder): `index.html`, `app.js`, `styles.css`, `manifest.json`, `icon.svg`, `sw.js`, and `README.md`.
5. Choose **Commit changes**. Wait for GitHub Pages to publish the update.
6. On Android Chrome, open the live site, refresh it, and if the old version remains, close the installed app and reopen it. If necessary, open the website in Chrome and refresh again to update its service worker cache.

## Existing data compatibility
The app continues using the existing IndexedDB database name `study-command-centre`. Its database version is upgraded in place from version 1 to version 2. Existing `subjects` and `entries` object stores are retained; additional stores are created for revisions, tests, calendar events, milestones, and settings. No store is cleared during the upgrade. Legacy chapter strings are still displayed and can be migrated to chapter objects when the subject is edited.

## Privacy and data
- Data is stored locally in the current browser profile using IndexedDB.
- There is no sign-in, cloud database, analytics beacon, or shared user dataset.
- People using separate browser profiles/devices have separate local data.
- People sharing the same browser profile on the same device share that profile's local records. Do not use a shared profile for private records.
- Clearing browser site data can erase records. Use **More → Settings & data → Download backup** periodically.
- Restore replaces local records. Export a backup first.

## Included modules
Home dashboard, subjects and chapters, study log, manual and structured revision rounds, calendar, test records, milestones, analytics, optional extra activities, appearance settings, JSON backup/restore, installable PWA and offline shell caching.

## Notes
This is a local-first release. Account sign-in, cloud sync, shared schedules, and server-side multi-tenant storage are not included. Structured revision rounds use a user-set round count and interval; the next round is scheduled from the actual completion date. This release does not yet implement the full advanced feasibility planner or detailed recall-rating analytics from the product blueprint.
