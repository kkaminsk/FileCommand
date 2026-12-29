## Why

FC-015 found that diagnostic messages are written verbatim, allowing CR/LF/control-character forged entries, and that the append-only file has no size bound. Recurring failures can mislead troubleshooting or consume disk indefinitely.

## What Changes

- Escape backslashes, CR/LF, terminal escapes, and other control characters so each event occupies exactly one physical line.
- Cap individual messages at 16 KiB with an explicit truncation marker while retaining timestamp, category, operation, and raw OS error fields.
- Rotate at 1 MiB with at most three retained files (`log`, `log.1`, `log.2`), bounding retained diagnostic data to approximately 3 MiB plus one event.
- Coordinate rotation and append across processes with a persistent sidecar OS lock; keep each append open only for the locked operation so Windows rotation does not conflict with long-lived handles.
- Preserve opt-in behavior, UTC timestamps, append within the current file, existing categories, and the rule that logging failure never interrupts the session.
- Document path privacy and retention behavior.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `application-shell`: optional diagnostic logging SHALL produce neutralized, bounded, concurrent-safe records and bounded retention.

## Impact

- `crates/filecommand-tui/src/diag.rs`: escaping, truncation, locked append, and rotation.
- Existing platform-lock support may be shared with FC-005; no new crate is assumed.
- `crates/filecommand-tui/src/app.rs`: startup warning behavior only where rotation/lock initialization fails.
- Logger unit/integration tests for multiline input, terminal escapes, length caps, rotation, concurrent writers, and failure handling.
- `README.md` diagnostics/privacy documentation during implementation.
