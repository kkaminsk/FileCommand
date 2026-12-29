## 1. Cached metadata and local edits

- [ ] 1.1 Add cached byte length/modified fields and update them from editor mutations and save replies; remove `to_bytes()` from `byte_len()` and whole-document comparisons from rendering.
- [ ] 1.2 Replace ordinary `Vec<char>` line edits with char-column-to-byte-index conversion and direct `String` mutation, including Unicode tests.

## 2. Explicit undo batching

- [ ] 2.1 Add batch lifecycle to editor state; consecutive text-entry commands share one snapshot and every specified boundary closes it.
- [ ] 2.2 Reconcile exact modified state at batch boundaries and after save; ensure provisional/boundary behavior is deterministic in reducer tests.
- [ ] 2.3 Preserve single-level undo consumption, caret clamps, saved-content restoration, and save-on-exit prompts.

## 3. Regression coverage

- [ ] 3.1 Test cached byte length against actual save bytes after every operation with LF/CRLF, BOM, ASCII, multibyte Unicode, insertion, deletion, selection, replace, undo, and save.
- [ ] 3.2 Test batch boundaries and exact modified reconciliation when a user manually returns to saved content.
- [ ] 3.3 Update snapshots only where the documented undo batching changes expected behavior.

## 4. Performance and standard verification

- [ ] 4.1 Add release 1 MiB/10 MiB typing, header render, undo, and save benchmarks for many lines and one long line; run at least three times and report median/spread.
- [ ] 4.2 Verify the <16 ms edit/header target on the recorded reference host and bounded memory.
- [ ] 4.3 Run formatting, Clippy with warnings denied, locked workspace tests, and rustdoc with warnings denied.
