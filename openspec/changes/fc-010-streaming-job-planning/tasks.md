## 1. Batched filesystem traversal

- [ ] 1.1 Add batched `FileSystem` enumeration and implement it for `RealFs`/`FakeFs` with deterministic error/cancellation seams.
- [ ] 1.2 Replace recursive delete/copy walks with explicit frames, bounded entry batches, ancestry/link state, and postorder actions.

## 2. Job behavior and progress

- [ ] 2.1 Process entries during traversal with cancellation before reads, entries, mutations, and postorder removals.
- [ ] 2.2 Implement discovered progress totals and update the progress dialog to distinguish growing totals from final totals.
- [ ] 2.3 Preserve verified source deletion, cycle/link safety, conflict/error policies, cleanup, summaries, and panel refresh.

## 3. Regression and stress coverage

- [ ] 3.1 Build wide 100k-file and deep-tree fake fixtures; assert bounded pending frames/batches and no process call-stack recursion.
- [ ] 3.2 Block each directory-read/entry phase, request cancellation, and assert no further I/O/mutation after the next boundary.
- [ ] 3.3 Verify dynamic totals never regress, final totals are exact, and every existing junction/ADS/read-only/conflict/cancel test remains valid.
- [ ] 3.4 Benchmark peak memory, first-progress latency, and cancellation latency before/after on recorded hardware.

## 4. Standard verification

- [ ] 4.1 Run formatting, Clippy with warnings denied, locked workspace tests, and rustdoc with warnings denied.
