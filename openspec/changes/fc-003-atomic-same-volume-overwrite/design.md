## Decisions

**D1 — File replacement is one OS operation.** On Windows, use the same-volume rename/replace primitive whose contract replaces an existing file without a separate application-level delete. Portable implementations expose the equivalent through `FileSystem`. The worker does not pre-clear or pre-remove the target unless the OS contract specifically requires it, and any such requirement must preserve rollback.

**D2 — Directory replacement is transactional.** Existing non-empty directories are not recursively deleted as part of Move/Rename overwrite. For supported empty-directory replacement, rename the old target to an exclusive sibling backup, attempt the source rename, restore the backup on failure, and remove the backup only after success. Unsupported directory cases return a typed error with both objects intact.

**D3 — Fail closed on preparation errors.** Read-only or metadata operations return errors through recovery. Their failures are never ignored, and the source rename is not attempted after failed preparation.

**D4 — Recovery keeps both error contexts.** If rollback also fails, the summary identifies the original failure and the backup path so recovery remains possible.
