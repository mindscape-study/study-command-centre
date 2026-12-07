# Implementation Plan

## Before coding
1. Inspect the repository, framework, database, authentication model, and existing routes/components.
2. Map current Study Log, Calendar, Revision, Syllabus, and Settings behavior.
3. Identify existing data structures and migration strategy.
4. Add or update tests before changing core behavior.
5. Back up production data and test migrations on a copy.

## Phase 1 – Responsive UI
- Fix subject card text wrapping and action layout.
- Audit other cards/forms for long-text overflow.
- Test narrow mobile widths and larger screens.

## Phase 2 – Revision preferences and data model
- Add global preferences using the existing user-settings pattern.
- Define revision task relationships and statuses.
- Add safe database migrations.
- Decide date and timezone semantics explicitly.

## Phase 3 – Revision generation service
- Implement one shared generation service.
- Trigger it only for eligible activity types.
- Make generation idempotent using a uniqueness rule or equivalent guard.
- Store the interval/schedule snapshot used at creation so later settings changes do not rewrite old schedules.
- Handle edits, retries, and deletion paths.

## Phase 4 – Revision Centre
- Implement summary counts and the four views.
- Add complete, edit, reschedule, delete, and source-log navigation actions.
- Ensure all actions persist through shared services.

## Phase 5 – Calendar integration
- Read revision tasks from the same source as Revision Centre.
- Support event detail and permitted actions.
- Verify cross-view updates.

## Phase 6 – Study Log usability
- Add search, filters, sorting, date grouping, and pagination.
- Use database-side pagination where practical.
- Preserve existing records and edit flows.

## Phase 7 – Analytics and polish
- Add useful derived metrics.
- Add empty/loading/error states.
- Run regression, migration, and mobile tests.

## Engineering guardrails
- Do not hard-code dashboard counts.
- Do not create separate calendar copies of revision tasks.
- Do not regenerate revisions on every render or page load.
- Do not silently change existing revision dates when preferences change.
- Do not delete completed history without explicit confirmation.
- Keep business logic out of UI components where the current architecture supports service layers.
- Document any assumptions or behavior that differs from this specification.
