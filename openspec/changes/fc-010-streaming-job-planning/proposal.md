## Why

FC-010 found that copy/delete recursively walk the complete tree and retain every planned item before progress, cancellation checks, or mutation. Large trees create O(tree size) memory, deep trees consume call stack, and Cancel has no effect during a slow planning pass.

## What Changes

- Replace recursive whole-tree planning with an iterative depth-first walker whose pending work is bounded by directory depth and a fixed entry batch.
- Extend the fs seam with streamed/batched enumeration so one wide directory does not require a full `Vec` before processing.
- Check cancellation before directory reads, between entries, and at every existing copy-chunk/mutation boundary.
- Begin useful progress/mutation during traversal; discovered file/byte totals may grow while walking and become exact at completion.
- Preserve postorder directory removal, verified-copy-before-source-delete, reparse-cycle detection, link-incomplete tracking, conflict/error recovery, and partial cleanup.
- Keep the required skipped/warning summary, while bounding traversal work queues rather than allowing the whole source tree to be duplicated into plans.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `file-operations`: job traversal SHALL be iterative, batched, cancellable, and memory-bounded; progress totals are discovered incrementally until completion.

## Impact

- `crates/filecommand-core/src/fs_ops/worker.rs`: replace `walk_delete`, `plan_copy`, and `walk_copy` with explicit traversal frames.
- `crates/filecommand-core/src/fs_ops/fs.rs`: batched enumeration contract for real/fake filesystems.
- `crates/filecommand-core/src/fs_ops/job.rs` and progress views: discovered-total semantics while streaming.
- Fake-fs wide/deep tree, cancellation, cycle/link, skipped-item, and peak-work benchmarks; real temporary-directory coverage.
- No dependency or persisted-format changes.
