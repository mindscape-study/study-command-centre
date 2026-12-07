# Mindscape – UX & Functional Upgrade Specification

## 1. Goals

Upgrade Mindscape into a reliable, responsive study-management application. Preserve existing features and user data. Reuse the current architecture and design language wherever practical.

The central data flow must be:

**Study Log → Revision Generation → Revision Centre ↔ Calendar**

The Revision Centre and Calendar must operate on the same revision records, not independent copies.

## 2. Syllabus layout

- Long subject names must wrap without overlapping actions.
- Keep card spacing and alignment consistent.
- On narrow screens, move actions to a separate row or overflow menu.
- Keep progress information and progress bars responsive.
- Provide accessible edit and delete actions.
- Avoid truncating important text unless the full value remains available on detail view.

## 3. Revision generation

When a user creates a study log with an activity configured to generate revisions:

1. Read the user's saved revision preferences.
2. Create the configured number of revision tasks.
3. Calculate each due date from the study-log date and configured interval.
4. Associate every revision with its source study log, subject, and chapter/topic where available.
5. Show the same revision record in the Revision Centre and Calendar.

Requirements:
- Do not generate revisions for activities that are not configured to do so.
- Prevent duplicate generation, including on retries or edits.
- Give each revision a stable unique ID.
- Completing, editing, rescheduling, or deleting a revision must update all views.
- Editing an original study log must not silently create duplicate tasks.
- If a source log is deleted, ask how to handle its associated revisions.
- Preserve completed history unless the user explicitly confirms its deletion.

## 4. Global revision preferences

Add a Settings section with:
- Automatic revision generation: on/off.
- Number of revision cycles.
- Editable interval for each cycle.
- Add, remove, and reorder revision cycles.
- Save and restore sensible defaults.

Suggested initial intervals (editable examples only): 1, 3, 7, 15, and 30 days.

Preference changes should apply to newly created eligible logs by default. Existing schedules must not be silently rewritten. If the product later supports bulk rescheduling, make it an explicit user action with a preview and confirmation.

## 5. Revision Centre

Create a dedicated Revision section with summary counts:
- Pending
- Due today
- Overdue
- Upcoming
- Completed

Provide views or tabs for:
- Pending (including overdue)
- Due Today
- Upcoming
- Completed

Each revision item should show:
- Subject
- Chapter/topic
- Source lecture/study date
- Revision cycle number
- Scheduled date
- Status

Actions:
- Mark complete
- Edit
- Reschedule
- Delete
- Open source study log

Counts and lists must be derived from persisted revision records, not hard-coded values.

## 6. Calendar

Display relevant study events and revision tasks. Selecting an item should open details and allow supported actions:
- View
- Edit
- Reschedule
- Mark complete
- Delete

Calendar actions must update the same records used by the Revision Centre. Use a shared data/service layer rather than maintaining a second revision store.

## 7. Study Log

Replace the unstructured endless list with:
- Search across subject, chapter/topic, activity, and notes.
- Filters for subject, activity type, and date range.
- Sorting by newest, oldest, subject, or activity.
- Date-grouped entries with collapsible groups.
- Pagination or incremental loading.
- Clear entry details and edit/delete actions.

The page should remain usable with thousands of records. Prefer server/database pagination when supported by the existing stack.

## 8. Editing and deletion

All user-created records should support appropriate editing and deletion, including subjects, chapters, study logs, revision tasks, calendar events, and preferences.

For deleting a source study log, provide a confirmation choice:
- Delete the log only (if supported by the data model, revisions must retain a valid source snapshot or be handled explicitly).
- Delete the log and its pending revisions.
- Cancel.

Do not leave orphaned records. Define and test behavior for completed revisions and historical references.

## 9. Analytics

Optionally show:
- Study logs recorded
- Revisions generated
- Revisions completed
- Pending and overdue revisions
- Subject-wise and chapter-wise revision progress

Keep metrics understandable and derived from actual data.

## 10. UX and accessibility

- Preserve Mindscape's existing visual identity unless a change is needed for usability.
- Prevent horizontal overflow on mobile.
- Use consistent spacing, typography, and action placement.
- Include loading, empty, error, and confirmation states.
- Ensure buttons have clear labels and adequate touch targets.
- Support long names and notes gracefully.

## 11. Data and reliability

Adapt the current schema; do not replace it without necessity. Use stable IDs, proper relationships, validation, and transactions for multi-record operations. Handle timezone and date-only values consistently. Ensure revision generation is idempotent and safe to retry.

Potential conceptual entities:
- Subject
- Chapter
- StudyLog
- RevisionTask
- UserRevisionPreferences

These are concepts, not a mandate to create duplicate tables if equivalent structures already exist.
