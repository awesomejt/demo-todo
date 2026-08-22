# Development Guide

## Current stage

The runtime stack has not been selected. Evaluate choices against fast task
interaction, accessibility, deterministic date behavior, testability, and an
eventual offline or synchronization path.

## Expected workflow

1. Start with a user-facing requirement and observable acceptance cases.
2. Specify lifecycle, date, time-zone, and authorization behavior.
3. Implement the smallest complete vertical slice.
4. Test domain transitions separately from delivery mechanisms.
5. Run static checks, automated tests, and focused accessibility checks.
6. Update relevant docs and decision records.

## Baseline quality gates

Once code exists, document single-command setup, format, lint, type or static
check, unit test, integration test, and local run entry points. CI should run the
non-destructive gates on each proposed change.

## Test coverage priorities

Cover create/edit/complete/reopen/archive/delete transitions, empty titles,
ordering ties, date-only versus timed deadlines, daylight-saving boundaries,
filters, authorization, and AI parsing failures. External services should be
faked for deterministic tests.

## Definition of done

Core states and errors are intentionally designed, task transitions are tested,
keyboard interaction remains complete, relevant checks pass, migrations are
safe, and public documentation matches the behavior.
