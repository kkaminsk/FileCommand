## 1. Filesystem seam

- [ ] 1.1 Add same-volume file rename-with-replace and transactional directory-swap operations to `FileSystem` and `RealFs`.
- [ ] 1.2 Extend `FakeFs` to inject source rename, target preparation, backup rename, rollback, and final cleanup failures.

## 2. Worker changes

- [ ] 2.1 Remove delete-before-rename from `run_move_same_volume` and `run_rename`; invoke the authorized replacement operations from FC-002.
- [ ] 2.2 Propagate preparation errors and preserve original/rollback context in recovery and summaries.
- [ ] 2.3 Keep case-only same-identity renames on the direct rename path without a conflict.

## 3. Regression coverage

- [ ] 3.1 Force source rename failure after Overwrite and assert source and old destination remain byte-for-byte intact.
- [ ] 3.2 Force target-preparation failure and assert source rename is never attempted.
- [ ] 3.3 Cover successful file replacement, empty-directory swap, non-empty-directory refusal, rollback failure diagnostics, read-only targets, links, and cancellation.
- [ ] 3.4 Run real Windows temporary-directory tests with sharing violations and permission failures.

## 4. Verification

- [ ] 4.1 Run formatting, Clippy with warnings denied, locked workspace tests, and rustdoc with warnings denied.
