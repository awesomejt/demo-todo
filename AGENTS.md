# Repository Agent Instructions

## Purpose and status

Build a simple, dependable personal task manager. The repository is in its
foundation stage; do not infer a framework, persistence layer, or deployment
model that has not been selected and documented.

## Before changing code

- Read `README.md` and relevant documents under `docs/`.
- Inspect the current tree, Git status, and available project commands.
- Preserve unrelated user work and follow patterns already present.
- Document decisions that materially change scope, accessibility, data
  ownership, synchronization, or operating complexity.

## Product rules

- Optimize the capture and completion paths for speed and clarity.
- Keep task status transitions explicit and reversible where practical.
- Treat natural-language or AI parsing as a draft; do not silently create,
  reschedule, or delete work.
- Define date-only deadlines separately from time-specific deadlines.
- Ensure core task flows are usable by keyboard and assistive technology.

## Engineering rules

- Keep task-domain behavior separate from UI, storage, and AI providers.
- Make sorting, filtering, recurrence, and time-zone rules deterministic.
- Validate data at boundaries and enforce authorization outside the client.
- Prefer reversible migrations and explicit conflict behavior.
- Add focused tests for changed state transitions and boundary cases.
- Update commands and architecture docs whenever they change.

## Validation and completion

Use the repository's formatter, linter, type or static checks, tests, and focused
manual flows once those commands exist. Report exact checks and residual risk. A
feature is not done until its empty, loading, success, error, and accessible
interaction states are intentionally handled.
