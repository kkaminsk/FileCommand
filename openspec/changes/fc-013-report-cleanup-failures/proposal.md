## Why

FC-013 confirmed that a copy failure followed by partial-file removal failure produces only the original copy error while leaving `.~fc-partial` behind. Ordinary source-directory removal failures during a move are also discarded, despite the UI implying cleanup completed.

## What Changes

- Return cleanup results from partial-file removal instead of ignoring read-only and remove errors.
- Preserve the original operation error and add a separate cleanup warning naming the partial path and raw cleanup error.
- Report unexpected post-move source-directory removal failures as copied-but-not-removed warnings; retain only narrowly defined expected NotFound/non-empty cases.
- Keep cancellation outcomes cancelled while including their cleanup warnings, and retain all existing successful-cleanup behavior.
- Avoid additional modal prompts for secondary cleanup errors; the end-of-job summary is the required visible surface.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `file-operations`: every non-success copy outcome and move source cleanup SHALL report failed cleanup without hiding the original error.
- `operation-dialogs`: the end-of-job summary SHALL distinguish operation skips/failures from cleanup warnings and name both paths.

## Impact

- `crates/filecommand-core/src/fs_ops/worker.rs`: `remove_partial`, copy outcome handling, and postorder directory cleanup.
- `crates/filecommand-core/src/fs_ops/error.rs`: cleanup warning construction/classification as needed.
- `crates/filecommand-tui/src/worker.rs` and skipped-summary rendering: preserve warning logging/display.
- Fake/real filesystem tests injecting compound copy+cleanup and move+directory-removal failures.
- No dependency or persisted-format changes.
