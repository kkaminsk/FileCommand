## Decisions

**D1 — Lock the transaction, not just the write.** The lock is acquired before `load_history_document`/config read and released only after durable replacement returns. Locking `ReplaceFileW` alone cannot prevent a stale merge.

**D2 — Persistent sidecar plus OS lock.** Each target has a sibling such as `history.json.fc-lock`. The file remains between runs; Windows byte-range/file locking and Unix `flock` provide mutual exclusion owned by the process/kernel. A crash releases the lock without stale-owner detection or deleting another process's lock file.

**D3 — One lock per persisted target.** Config and history use independent locks so their writer threads need not block each other. Instances must acquire only the target's one lock, avoiding cross-file lock ordering requirements.

**D4 — Failure is explicit.** If a lock cannot be acquired or the platform lock is unsupported, the writer does not claim a coordinated merge. It logs the target and raw OS error and follows a single documented conservative policy: retry on the writer thread, then retain the pending snapshot for a later flush where possible.

**D5 — No UI waits.** Writer threads can wait for another instance; the event loop only submits values. Existing two-second Drop limits still bound waiting at shutdown.
