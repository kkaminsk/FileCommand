## Why

FC-004 found that `TerminalGuard::new` can fail after enabling raw mode, entering the alternate screen, hiding the cursor, enabling bracketed paste, or enabling mouse capture without fully restoring those states. In particular, `Terminal::new(backend)?` runs before a guard exists.

## What Changes

- Introduce an acquisition-lifetime rollback guard before the first terminal mutation.
- Track each successfully acquired state and release exactly those states in reverse order on every failure, including backend construction.
- Disarm rollback only after `TerminalGuard` is fully constructed; normal Drop and panic-hook behavior remain unchanged.
- Add deterministic failure-injection tests for every acquisition prefix and terminal-size/backend initialization.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `application-shell`: terminal ownership and restoration SHALL cover partial startup acquisition as well as normal, error, suspend, and panic exits.

## Impact

- `crates/filecommand-tui/src/terminal.rs`: acquisition guard, `TerminalGuard::new`, and test seams.
- `crates/filecommand-tui/tests/panic_restoration.rs`: real-process coverage where practical.
- No application state, persisted format, dependency, or user-interface changes.
