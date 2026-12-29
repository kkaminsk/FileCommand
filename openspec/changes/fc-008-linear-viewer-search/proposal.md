## Why

FC-008 found that viewer search advances only two bytes per 64 KiB read for a 65,535-byte pattern and one byte when the pattern exceeds the chunk size. Naive `windows(pattern).position` matching adds further worst-case multiplication. A local 70 KB microbenchmark showed a 47.6× slowdown for the larger pattern.

## What Changes

- Replace overlap/naive-window search with a streaming Knuth–Morris–Pratt matcher whose partial-match state crosses fixed chunks.
- Read each source byte range once in fixed-size chunks, independent of pattern length; no pattern-sized read buffer is allocated.
- Preserve literal byte matching, absolute match ranges, start offsets, snapshot length, truncation behavior, and cancellation before each chunk.
- Keep empty-pattern behavior and boundary matches correct, including patterns longer than the file.
- Add instrumented read-count and release scaling benchmarks around the 64 KiB boundary.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `viewer`: streaming search SHALL make linear forward progress and run in O(file bytes + pattern bytes) time with bounded fixed-chunk I/O.

## Impact

- `crates/filecommand-core/src/viewer/search.rs`: prefix table, incremental matcher, and chunk loop.
- `crates/filecommand-tui/src/worker.rs`: unchanged public search reply/cancellation flow except instrumentation hooks.
- Search unit/property tests with an instrumented byte source and planted patterns at chunk boundaries.
- No dependency, persisted-format, UI, or result-type changes.
