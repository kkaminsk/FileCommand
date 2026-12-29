## Decisions

**D1 — Two failures, two records.** The original copy/rename error remains the recovery dialog reason and skipped-item reason. Cleanup failure adds an `ItemKind::Warning` for the exact temporary path rather than replacing or concatenating away the first error.

**D2 — Cleanup attempts are ordered and checked.** Clearing read-only is attempted only when needed; removal follows. If read-only clearing fails, removal may still be attempted, and the first cleanup error plus any final removal error is retained without risking another object.

**D3 — Cancellation remains cancellation.** A cancelled job returns `JobOutcome::Cancelled` with its cleanup warning. It does not convert cancellation into an operation failure or prompt after the user cancelled.

**D4 — Directory cleanup distinguishes expected retention.** NotFound after another actor removed the directory is harmless. DirectoryNotEmpty is silent only when the job already recorded retained descendants that explain it; permission, sharing, I/O, and unexplained non-empty errors produce a source-directory warning.

**D5 — Summary/log parity.** Existing `ChannelSink::done` logs warnings under `copy`; new cleanup warnings flow through the same path and are visible even if the user dismisses the summary.
