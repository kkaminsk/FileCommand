## Decisions

**D1 — Explicit frames replace recursion.** A traversal frame owns its path, removal policy, link context, postorder action, and bounded enumerator state. The frame stack is O(depth); per-directory batches are fixed-size. Directory handles/enumerators are not retained across user prompts.

**D2 — Single-pass mutation with discovered totals.** There is no separate counting pass. `files_total`/`bytes_total` increase as entries are discovered, while `files_done`/`bytes_done` retain their existing meanings. The final progress flush has equal and exact totals. The dialog labels totals as discovered while traversal is active, avoiding a misleading fixed percentage.

**D3 — Cross-volume move remains postorder-safe.** Files are removed only after their verified copy. Real directories are removed postorder and only if empty. A link frame remains open until every descendant is processed; any non-Done descendant marks it incomplete so only the link remains at source. Traversed target-side objects remain `Keep`.

**D4 — Cycle protection follows the active ancestry plus completed identities.** Preserve existing global cycle/duplicate suppression semantics where required, but store only the identities needed for correctness. A filesystem without identity uses conservative link skipping rather than unbounded recursion.

**D5 — Cancellation precedes new I/O and mutation.** The walker checks before opening a directory, before each entry batch/entry, and before postorder removal. Existing mid-copy cancellation remains unchanged. Cancelled jobs emit final discovered counts and refresh affected panels.

**D6 — Backpressure is internal.** The worker processes one bounded batch at a time and emits through the existing throttled sink; it does not enqueue the tree to the UI. Required skipped/warning rows are still collected for the summary.
