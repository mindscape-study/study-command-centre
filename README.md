# Mindscape — Update 3
**Your Studies. One Organised Space.**

A mobile-first, installable, local-first study workspace. This is a fresh static-site package for GitHub Pages. It preserves the existing IndexedDB database name (`study-command-centre`) and upgrades its schema in place to add the practice store. Existing subject and entry records are not intentionally cleared.

## Publish to GitHub Pages (Android-friendly)
1. Download `Mindscape-Update-3-Consolidated.zip` and extract it on your device/computer.
2. Open your repository: `msd13ca/study-command-centre`.
3. Open the repository's file list. If you want a clean file replacement, delete the old **site files** (not the repository itself), then commit that deletion. Do not delete your local browser data or your downloaded JSON backup.
4. Choose **Add file → Upload files**.
5. Open the extracted `study-command-centre-main` folder and select **all files inside it**: `index.html`, `app.js`, `styles.css`, `manifest.json`, `sw.js`, and `icon.svg` (plus this README). Upload the files into the repository root. Do not upload only the outer folder as a nested directory.
6. Commit the upload.
7. In GitHub, open **Settings → Pages**. Confirm deployment is from the `main` branch and `/ (root)` (or retain your repository's existing Pages source setting).
8. Wait for Pages to finish deploying. Open `https://msd13ca.github.io/study-command-centre/` and refresh. If the old screen remains, close the installed PWA, open the site in Chrome, refresh once, then reopen the PWA.
9. Keep your JSON backup somewhere safe. The app's records are stored in the browser on that device; clearing browser site data or changing browser profiles can make them unavailable.

## Included in Update 3
- Existing subject and study-entry records retained through IndexedDB version upgrade; added local practice store.
- Subject/chapter management, collapsible subject groups, chapter completion and per-chapter progress summary.
- Study logs with backdating, activity, lecture number, duration, notes, date grouping, search, edit and delete.
- Automatic independent lecture revision cycles and chapter-completion revision cycles; configurable round count, per-round day gaps and recall threshold; complete/reopen, reschedule, edit and delete cycles; manual revisions remain separate.
- Revision cycle rounds are stored as individual records, with later rounds waiting behind the current pending round. Completing a round schedules the next from the actual completion date.
- Question-practice records by source, subject and optional chapter, plus configurable source targets at chapter or subject level.
- Tests with chapter/unit, full-subject, full-syllabus mock and custom scopes; chapter/unit tests can link multiple selected chapters and are stored once. Full-subject tests are blocked until all chapters in that subject are marked complete.
- Calendar month view, selected-date agenda, plan creation, and revision/test/milestone visibility.
- Three milestone types, weekly Monday–Sunday dashboard strip, basic activity/syllabus/test/revision analytics, optional extra activities.
- Light/dark/system theme setting, local JSON backup and restore, installable PWA shell and offline cache.

## Important scope notes
This is a functional Update 3 consolidation, not a claim that every item from the long product blueprint is complete. The chapter progress centre is currently a compact coverage summary prompt rather than a fully interactive drill-down screen. Analytics are foundational summaries, not yet the full trend/forecast engine. The calendar currently supports planning and selected-date review, but not every advanced recurring-plan workflow. The UI does not yet implement a full configurable chapter checklist, a detailed lecture-by-lecture visual matrix, or a complete completed-revision archive grouped by completion date. The PWA has not been physically end-to-end tested on every Android/browser combination.

## Data and privacy
- Records live in IndexedDB in the current browser profile on the current device.
- There is no account system, cloud sync, or server-side storage.
- GitHub Pages hosts only the static application files; it does not receive personal study records.
- Export a JSON backup before changing devices, clearing site data, or changing browser profiles.
- Restoring a backup replaces the current local records after confirmation.

## Technical checks
`app.js` is checked with Node's JavaScript syntax parser and the ZIP archive is checked for integrity before delivery. These checks do not replace real-device functional testing.

## Startup reliability hotfix
- Opens the existing IndexedDB at its current version first, then adds only missing stores using a safe next-version upgrade. This avoids a fixed-version downgrade/version mismatch.
- Handles blocked/failed database opens and always dismisses the splash screen; startup errors are shown with a retry button.
- This hotfix does not intentionally delete or clear existing records. Keep your JSON backup safe.


## Emergency recovery build (2026-12-08)
This package includes an emergency launch-screen failsafe in `index.html`, a cache-busted `app.js` reference, and a network-first service worker for the app shell. These changes are intended to prevent an old cached shell or a JavaScript startup failure from leaving the splash screen covering the page. If the diagnostic banner appears, copy its exact message when asking for help.

Upload the *contents* of this folder to the repository root, replacing existing files. Do not delete browser site data. Keep your JSON backup. This package does not claim to implement every advanced feature in the full Mindscape blueprint and has not been physically tested on an Android device.
