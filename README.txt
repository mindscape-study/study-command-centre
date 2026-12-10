# Mindscape — Final focused refinement

This release is based on **Mindscape Final Update 8**. It makes only the three requested refinements and preserves the existing app structure and local study data.

## What changed in this release

### 1. Test entry — automatic full coverage
- **Chapter / unit test:** choose the subject and select only the chapters covered by that test.
- **Full-subject test:** choose the subject; every chapter in that subject is included automatically. The chapter checklist is hidden.
- **Full-syllabus mock:** no subject or chapter selection is shown; every chapter across every subject is included automatically.
- Tests remain one test record overall. Their linked chapter coverage is stored on that same record, so it is not duplicated into separate tests.
- The Tests & mocks list uses concise coverage labels rather than printing a very long chapter list.

### 2. Question practice — subject → source/book → chapter
- Restores a clean nested structure: subject folder, then source/book folder, then chapter-level target progress and practice logs.
- Subject-wide targets continue to apply to every chapter, without creating a long flat stack of cards.
- Existing practice records retain their Edit and Delete actions.
- The existing logging form and other practice behaviour are otherwise unchanged.

### 3. Chapter Progress Centre — dark-mode readability
- KPI cards, section headings, explanatory text, lecture lists, and completion controls now use explicit theme-aware contrast.
- The same progress-centre layout remains in place; this is a visual correction, not a redesign of the rest of Mindscape.

## Upload to GitHub Pages (Android-friendly)
1. Download and extract this ZIP.
2. Open the repository `msd13ca/study-command-centre` on GitHub.
3. Choose **Add file → Upload files**.
4. Open the extracted `study-command-centre-main` folder and upload its contents (not the folder itself), replacing files with the same names.
5. Commit the changes to the repository's publishing branch.
6. Wait for GitHub Pages to publish. Close the installed Mindscape app completely, then reopen it. The service-worker cache version has been increased so the new files can load.

## Data safety
- The existing IndexedDB database name (`study-command-centre`) and schema version are unchanged.
- Existing local records are not intentionally cleared or replaced by this update.
- Keep your JSON backup in a safe place. Data remains local to this browser/device; there is no cloud sync.

## Validation performed
- JavaScript syntax check passed (`node --check`).
- ZIP archive integrity check passed.
- The updated form logic and coverage rendering were inspected in the source.
- This package has **not** been physically end-to-end tested on your Android device. Keep your backup until you have confirmed the updated app opens and behaves correctly.
