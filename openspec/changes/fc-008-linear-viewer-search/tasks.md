## 1. Streaming matcher

- [ ] 1.1 Implement KMP prefix-table construction and incremental byte feeding in `viewer/search.rs`.
- [ ] 1.2 Replace pattern-dependent read lengths/overlap with fixed chunks and absolute offset tracking; preserve empty/start/truncation behavior.
- [ ] 1.3 Retain cancellation before each chunk and avoid delivering cancelled results.

## 2. Correctness coverage

- [ ] 2.1 Property-test streaming results against a simple literal-search oracle for arbitrary small inputs, chunk sizes, patterns, and start offsets.
- [ ] 2.2 Cover matches spanning multiple chunks, patterns longer than the file, repeated-prefix patterns, empty pattern, truncation, and pre-set cancellation.
- [ ] 2.3 Instrument read offsets/lengths and assert every byte range progresses without pattern-dependent rereads.

## 3. Performance verification

- [ ] 3.1 Add release no-match benchmarks at pattern sizes 1 KiB, 32 KiB, 64 KiB−1, 64 KiB, and 64 KiB+1 on a large file.
- [ ] 3.2 Assert total bytes read is within a small constant of bytes actually consumed and runtime scales linearly; record median/spread over at least three runs.

## 4. Standard verification

- [ ] 4.1 Run formatting, Clippy with warnings denied, locked workspace tests, and rustdoc with warnings denied.
