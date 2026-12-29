## 1. Platform lock

- [ ] 1.1 Add a per-target sidecar lock abstraction for Windows and Unix using existing workspace platform dependencies; document lifecycle and diagnostics.
- [ ] 1.2 Test mutual exclusion, release on normal drop, release after simulated process termination, and lock-open/acquisition failures.

## 2. Writer integration

- [ ] 2.1 Wrap history load/migrate/merge/durable-save in one lock acquisition.
- [ ] 2.2 Wrap each config read/modify/durable-save in its target lock while preserving per-setting coalescing and FIFO behavior.
- [ ] 2.3 Keep all waiting off the UI thread and preserve bounded shutdown; log lock errors with target and raw OS context.

## 3. Regression coverage

- [ ] 3.1 Pause two writers after the same base read would previously occur, release in both orders, and assert the union of history commands/directories survives.
- [ ] 3.2 Run two processes updating different config keys concurrently and assert both changes plus unrelated lines survive.
- [ ] 3.3 Verify interrupted writes still produce complete old/new files and crashed owners do not leave a permanently locked profile.

## 4. Verification

- [ ] 4.1 Run formatting, Clippy with warnings denied, locked workspace tests, and rustdoc with warnings denied.
- [ ] 4.2 Document the sidecar lock files and troubleshooting behavior in `README.md` during implementation.
