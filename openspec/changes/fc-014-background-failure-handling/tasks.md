## 1. Fallible worker creation

- [ ] 1.1 Replace general, git, timeout, and job `thread::spawn` calls with `Builder::spawn` and subsystem-specific failure handling.
- [ ] 1.2 Balance gauge tokens and git slot locks/state; deliver the defined terminal reply for every failure.
- [ ] 1.3 Make job spawn failure close the running dialog as cancelled, refresh affected panels, and name the internal error.

## 2. Writer health

- [ ] 2.1 Return submission errors from config/history writers and mark disconnected channels degraded without repeated log/status spam.
- [ ] 2.2 Surface a concise persistence-degraded status while preserving in-memory settings and bounded shutdown.

## 3. Regression coverage

- [ ] 3.1 Inject spawn failure for listing, job, viewer open/search, editor open/save, path probe, drive/info, association, find, and git workers.
- [ ] 3.2 Assert no panic, balanced gauge/slot state, and the exact terminal reply for each subsystem.
- [ ] 3.3 Drop writer receivers and assert the next submit logs/reports once and later submits remain quiet.
- [ ] 3.4 Retain worker-panic containment and successful-worker tests.

## 4. Verification

- [ ] 4.1 Run formatting, Clippy with warnings denied, locked workspace tests, and rustdoc with warnings denied.
