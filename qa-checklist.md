# Mindscape Upgrade – QA & Acceptance Checklist

## Syllabus and responsive layout
- [ ] Very long subject names wrap without overlapping buttons.
- [ ] Actions remain accessible on narrow screens.
- [ ] Progress bars and cards do not overflow horizontally.
- [ ] Edit and delete actions work.

## Revision preferences
- [ ] Automatic generation can be enabled and disabled.
- [ ] User can set the number of revision cycles.
- [ ] User can add, remove, and reorder cycles.
- [ ] Intervals can be edited and saved.
- [ ] New eligible study logs use current preferences.
- [ ] Existing schedules do not silently change after preference edits.

## Revision generation
- [ ] Eligible lecture/study activity generates the configured tasks.
- [ ] Ineligible activities do not generate tasks.
- [ ] Repeated requests/retries do not create duplicates.
- [ ] Tasks link to the correct source log, subject, and chapter.
- [ ] Editing a source log does not create duplicate tasks.
- [ ] Source-log deletion follows the user's confirmed choice.

## Revision Centre
- [ ] Pending list is correct.
- [ ] Due Today list is correct for the user's timezone.
- [ ] Overdue tasks remain visible and clearly identified.
- [ ] Upcoming list is correct.
- [ ] Completed history is retained.
- [ ] Complete, edit, reschedule, delete, and source-log actions work.
- [ ] Summary counts match the underlying records.

## Calendar synchronization
- [ ] Generated revisions appear on the correct dates.
- [ ] Rescheduling in Revision Centre updates Calendar.
- [ ] Editing in Calendar updates Revision Centre.
- [ ] Completing in either view updates both.
- [ ] Deleting in either view removes the same record from both.

## Study Log
- [ ] Search works across supported fields.
- [ ] Subject, activity, and date filters work.
- [ ] Sorting works.
- [ ] Date groups expand and collapse.
- [ ] Pagination/incremental loading works.
- [ ] Editing and deleting entries work.
- [ ] Hundreds or thousands of entries do not cause unusable performance.

## Data integrity and regression
- [ ] Existing user data survives migrations.
- [ ] No orphaned revision records are created.
- [ ] Date and timezone behavior is consistent.
- [ ] All changes persist after refresh/re-login.
- [ ] Existing app features continue to work.
- [ ] Mobile and desktop layouts are tested.
- [ ] Error, empty, and loading states are handled.
