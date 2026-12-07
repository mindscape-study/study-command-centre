# Prompt for the coding assistant

You are working on the existing Mindscape application. Implement the requirements in `docs/upgrade-spec.md` using the staged approach in `docs/implementation-plan.md`.

First inspect the repository and report:
1. Framework and application structure.
2. Existing database schema and relevant models.
3. Current Study Log, Revision, Calendar, Syllabus, and Settings implementations.
4. Existing tests and migration approach.
5. Risks to existing user data.

Then implement in small, reviewable phases. Do not replace the application or rewrite working modules without a demonstrated need. Preserve existing data and design language.

Use the current stack and conventions. Add migrations, validation, tests, and error handling as appropriate. Keep revision generation idempotent. Ensure Revision Centre and Calendar use the same revision records. Do not silently alter existing schedules when preferences change.

After each phase:
- Summarize changed files.
- Explain schema or migration changes.
- Run relevant tests and report results.
- Identify remaining work and assumptions.

Do not claim a feature is complete unless it has been implemented and tested. If repository details conflict with the specification, explain the conflict and propose the safest adaptation before making destructive changes.
