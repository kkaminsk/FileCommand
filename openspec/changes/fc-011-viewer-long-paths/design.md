## Decisions

**D1 — Centralize at `ByteSource::open`.** This is the common entry point for the viewer handoff and F7 search worker. Convert once before `open_shared`; subsequent positioned reads use the already-open handle and need no path operations.

**D2 — Use FC-001's native helper.** Extended-length conversion must not reintroduce replacement-character path corruption. The path stored in `ViewerState` remains the user's original spelling for display and request matching.

**D3 — No policy dependency.** The extended-length form is used regardless of `LongPathsEnabled`, matching the fs-operations contract. Existing short-path behavior and UNC conversion are unchanged.
