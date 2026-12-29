## Decisions

**D1 — Empty is successful only at a real boundary.** Offset at/after snapshot length and a short read caused by truncation return `Ok(Vec/short Vec)`. Any positioned-read error returns `Err` with its original `io::ErrorKind` and raw OS code.

**D2 — Search has four outcomes.** A current search can produce Match, NoMatch, or Failed; Cancelled/Stale produces no UI result. Match/NoMatch remain the existing result shape where practical, while Failed carries request ID and already-formatted path/OS context.

**D3 — Viewer errors do not destroy usable state.** Keep the current file, mode, offset, and last complete window. Show a concise error row/status and permit retry or close. A stale failure is dropped exactly like a stale success.

**D4 — Diagnostics are request-scoped.** The worker emits one `viewer` log entry per failed open/read/search request, including path, operation, request ID, kind, and raw OS error. Rendering the same error does not log again.

**D5 — A narrow reader seam supports deterministic tests.** Positioned reads are injectable so permission/disconnection errors can be raised after earlier successful reads without real network infrastructure.
