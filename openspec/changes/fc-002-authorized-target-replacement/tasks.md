## 1. Filesystem contract

- [ ] 1.1 Add explicit no-replace and authorized-replace operations to `FileSystem`, with Windows and portable implementations and typed `AlreadyExists`/changed-target errors.
- [ ] 1.2 Extend `FakeFs` with fault seams for target creation after planning, target identity changes, and replacement failures.

## 2. Worker state machine

- [ ] 2.1 Refactor copy/move/rename conflict handling into a loop that revalidates every Rename choice and reruns self-copy protection.
- [ ] 2.2 Pass exact replacement authority to partial-file landing; on a new collision, clean up the owned partial and ask again without modifying the target.
- [ ] 2.3 Apply the same authority rules to same-volume Move and in-place Rename while coordinating with FC-003's atomic-overwrite change.

## 3. Regression tests

- [ ] 3.1 For all four job paths, answer Rename with an existing third filename and assert a second conflict plus unchanged third-file bytes.
- [ ] 3.2 Create a target between initial metadata and final landing; assert no replacement and a fresh conflict.
- [ ] 3.3 Change an authorized target's identity before replacement; assert re-prompt and content preservation.
- [ ] 3.4 Retain successful Overwrite, Overwrite All, Skip, Skip All, case-only rename, cancellation, and partial-cleanup tests.

## 4. Verification

- [ ] 4.1 Run formatting, Clippy with warnings denied, the locked workspace tests, and rustdoc with warnings denied.
- [ ] 4.2 Exercise the real Windows no-replace and replace operations in temporary directories.
