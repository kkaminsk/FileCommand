## Decisions

**D1 — Rendering reads cached metadata.** `EditorState` stores `byte_len` and a cached modified value. Mutations update byte length by the inserted/removed UTF-8 and line-ending counts. `byte_len()` becomes O(1); `save` still serializes once and asserts the cached value in tests.

**D2 — Undo is one editing batch.** Consecutive text-entry operations at one caret run share the snapshot taken before the first character. Moving the caret, marking/selecting, searching/replacing, saving, closing/reopening, or issuing a non-text edit ends that batch. Undo still consumes exactly one snapshot and a second undo remains a no-op.

**D3 — Modified state is reconciled outside render.** A batch with an edit is provisionally modified. At each batch boundary, compare against the saved state once and cache the exact result; save sets it false. Returning to the original text during a run therefore reconciles no later than the boundary, while an unmodified document never pays a comparison on every frame.

**D4 — Local line edits use byte offsets.** The public caret remains a char column. Convert that column to a UTF-8 byte index once with `char_indices`, then insert/remove directly in the affected `String`; no whole-line `Vec<char>` round trip for ordinary ASCII or Unicode insertion.

**D5 — Benchmarks define success.** On the audit reference host or a recorded equivalent, a 10 MiB edit plus header render should complete in <16 ms in release mode, with memory bounded by the document, saved state, and at most one batch snapshot.
