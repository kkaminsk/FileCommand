## 1. Acquisition ownership

- [ ] 1.1 Add an acquisition rollback guard that records completed raw-mode, screen/cursor, paste, and mouse transitions and restores them in reverse order.
- [ ] 1.2 Construct it before the first mutation in `TerminalGuard::new`; transfer ownership only after `Terminal::new` succeeds.
- [ ] 1.3 Preserve original errors and add targeted diagnostic logging for secondary rollback failures.

## 2. Regression coverage

- [ ] 2.1 Inject failure at every acquisition step, including `Terminal::new`, and assert restoration exactly matches the successful prefix.
- [ ] 2.2 Assert successful construction performs no rollback and existing Drop restores once.
- [ ] 2.3 Retain suspend/resume ordering, worker-panic silence, and UI-panic restore-before-report tests.

## 3. Verification

- [ ] 3.1 Run formatting, Clippy with warnings denied, locked workspace tests, and rustdoc with warnings denied.
- [ ] 3.2 Run the terminal-restoration integration tests on Windows.
