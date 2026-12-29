## Why

FC-009 confirmed whole-buffer cloning for every edit and whole-buffer serialization for every rendered header. In a local debug microbenchmark, one `type_char` plus `byte_len` averaged 103.602 ms on an 8.1 MB document. Typing latency should not scale with unrelated content.

## What Changes

- Cache encoded byte length and modified status as editor state updated by mutations, never by serializing/comparing the document in rendering.
- Define one single-level undo batch for a continuous text-entry run; caret movement, selection, search, save, and non-text commands close the batch.
- Snapshot once per undo batch rather than once per character, preserving one undo level while making its granularity explicit.
- Avoid `Vec<char>` reconstruction for routine insertion/deletion by mapping the char column to one byte index and editing the affected line in place.
- Keep save bytes, BOM/line endings, caret columns, selection, and exact modified-at-batch-boundary semantics correct.
- Add release benchmarks for many-line and single-long-line documents up to 10 MiB.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `builtin-editor`: single-level undo operates on a defined editing batch, and cached byte/modified indicators SHALL remain exact without render-time whole-file work.

## Impact

- `crates/filecommand-core/src/editor.rs`: edit batching, undo snapshots, cached byte length/modified status, line edit indexing.
- `crates/filecommand-core/src/update/editor.rs`: batch-boundary handling for caret, selection, search, save, and quit commands.
- `crates/filecommand-tui/src/views/editor.rs`: read cached header values only.
- Existing editor/save/undo/search tests plus new near-cap release benchmarks.
- No dependency, persisted-format, or key-binding changes.
