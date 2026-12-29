## 1. Cleanup result plumbing

- [ ] 1.1 Make partial cleanup return structured results and append path-specific warnings without replacing the original copy/rename error.
- [ ] 1.2 Track expected retained descendants for postorder directory cleanup; warn on unexplained/non-benign removal errors.
- [ ] 1.3 Preserve `Completed` versus `Cancelled` semantics and existing warning log/summary flow.

## 2. Regression coverage

- [ ] 2.1 Inject storage-full copy failure plus permission-denied partial removal; assert both records, exact paths, and the partial remains visible to the user.
- [ ] 2.2 Repeat for cancelled copies, overwrite/rename failure, read-only clearing failure, and NotFound after CopyFileEx already cleaned up.
- [ ] 2.3 Inject source-directory permission/sharing/non-empty failures; assert only expected retained-descendant cases stay unexplained/silent and all others warn.
- [ ] 2.4 Retain successful no-partial and source-removal tests.

## 3. Verification

- [ ] 3.1 Run formatting, Clippy with warnings denied, locked workspace tests, and rustdoc with warnings denied.
- [ ] 3.2 Verify a real Windows temporary-directory compound failure where practical and inspect the rendered summary/log.
