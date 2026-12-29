## Why

FC-002 confirmed that choosing Rename in an overwrite conflict and entering another existing filename replaces that third file without a second conflict. The same final rename can replace a target created by another process after the initial existence check. The conflict decision must authorize the exact final target and replacement mode.

## What Changes

- Treat conflict Rename as a new planning step that normalizes the new name, reruns same-file checks, and raises a fresh conflict when the alternate target exists.
- Extend the filesystem seam with explicit no-replace and authorized-replace rename operations instead of using replacing rename semantics for every outcome.
- Use no-replace landing for targets expected to be absent; on `AlreadyExists`, discard the landed assumption and return to conflict resolution without overwriting.
- Bind an authorized overwrite to the observed target identity where available, and re-prompt if the target changed before replacement.
- Apply one state machine to Copy, cross-volume Move, same-volume Move, and in-place Rename.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `file-operations`: partial-file landing and move/rename SHALL distinguish no-replace from explicitly authorized replacement.
- `operation-dialogs`: conflict Rename SHALL produce a new conflict when its requested name also exists.

## Impact

- `crates/filecommand-core/src/fs_ops/worker.rs`, `fs.rs`, `conflict.rs`, and `job.rs`.
- `crates/filecommand-core/src/update/file_op.rs` only where reply/state types need to carry repeated conflicts.
- Windows `MoveFileW`/replace APIs and portable equivalents behind the `FileSystem` seam.
- Fake/real filesystem fault injection for alternate-name collisions and target creation between check and landing.
- No persisted-format or dependency changes.
