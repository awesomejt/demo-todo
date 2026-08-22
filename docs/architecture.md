# Architecture Foundation

## Guiding shape

Separate core task behavior from delivery and infrastructure concerns:

- **Presentation:** capture, task detail, list, search, and settings flows.
- **Application:** commands, queries, authorization, and orchestration.
- **Domain:** tasks, lists, tags, schedules, and state transitions.
- **Infrastructure:** persistence, search, notifications, sync, and AI parsing.

A modular monolith is the preferred starting shape. Add distributed components
only when a demonstrated requirement warrants their operational cost.

## Core concepts

- **Task:** a user-owned commitment with content, organization, schedule, and
  lifecycle state.
- **List:** a primary container for tasks.
- **Tag:** a many-to-many label used for retrieval.
- **Schedule:** an optional date-only deadline or time-specific deadline with
  explicit time-zone semantics.
- **Completion:** an event with a recorded timestamp, reversible by reopening.
- **Draft:** parsed input that requires user confirmation before persistence.

## Invariants

- Every task belongs to an authorized principal.
- Completed, archived, and deleted are different lifecycle states.
- A date-only deadline does not acquire an arbitrary time zone.
- Reopening a task preserves appropriate historical information.
- Filters and ordering are deterministic for equal values.
- AI-parsed fields remain drafts until confirmed.

## Decisions to make before implementation

Document the client and server stack, identity model, persistence layer, offline
and synchronization policy, date and time-zone representation, search approach,
notification boundary, AI provider boundary, and deployment target. Record
consequential choices under `docs/decisions/`.
