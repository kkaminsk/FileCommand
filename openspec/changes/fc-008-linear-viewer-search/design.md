## Decisions

**D1 — Streaming KMP replaces overlap windows.** Precompute the pattern prefix/failure table in O(P), then feed each fixed C-byte chunk into the matcher. The matcher retains the current prefix-match length and absolute byte offset across chunks, so no overlap rereading is needed.

**D2 — I/O is independent of P.** Every full request reads at most C bytes and advances by the number of new bytes consumed. Pattern memory is O(P) for the already-held pattern plus its prefix table; read memory remains O(C).

**D3 — Match offsets are absolute.** Maintain `consumed` as the number of source bytes processed from the snapshot start. A match ending at absolute `end` returns `[end - P, end)`, then stops as today. Start offsets are honored without reporting a match before the requested start.

**D4 — Cancellation and errors retain their meanings.** Check cancellation before every chunk and during preprocessing if P is large. FC-012's typed read errors propagate independently; cancellation never becomes a no-match error reply.

**D5 — Property tests are the correctness oracle.** Compare streaming KMP with a simple in-memory literal search for small arbitrary corpora, chunk sizes, start offsets, and planted boundary matches.
