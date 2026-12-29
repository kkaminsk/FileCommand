## Why

FC-003 confirmed that same-volume Move and in-place Rename delete the existing destination before attempting the source rename, while ignoring target-removal errors. When the rename was forced to fail, the source survived but the old destination was gone.

## What Changes

- Replace delete-then-rename overwrite with an OS rename-with-replace primitive for file targets, preserving both source and old destination on failure.
- Give directory overwrite explicit transactional behavior: never recursively remove a conflicting directory, use a same-directory backup swap where supported, and roll back on failure.
- Propagate target-removal/read-only errors instead of discarding them and attempting another mutation.
- Coordinate the operation contract with FC-002 so only an explicitly authorized target can be replaced.
- Preserve case-only rename, reparse-point, metadata, cancellation, and conflict-policy behavior.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `file-operations`: same-volume Move and Rename overwrite SHALL be failure-atomic with respect to source and previous destination.

## Impact

- `crates/filecommand-core/src/fs_ops/fs.rs`: explicit file replace and directory-swap operations in the `FileSystem` seam.
- `crates/filecommand-core/src/fs_ops/worker.rs`: `run_move_same_volume` and `run_rename` no longer remove targets before rename.
- Fake/real filesystem tests for sharing/permission/rename failure, backup rollback, read-only targets, files, empty directories, and non-empty-directory conflicts.
- No dependency or persisted-format changes.
