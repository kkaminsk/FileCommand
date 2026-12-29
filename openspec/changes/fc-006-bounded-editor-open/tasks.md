## 1. Bounded open

- [ ] 1.1 Refactor `EditorState::open` to open one handle and read through a hard byte bound with controlled allocation.
- [ ] 1.2 Return `TooLarge` when actual content reaches the cap even if initial metadata was below it; preserve normal short-file classification.
- [ ] 1.3 Apply FC-001's lossless extended-path open behavior and preserve raw OS errors.

## 2. Regression coverage

- [ ] 2.1 Add a reader seam whose metadata reports below-cap size while content exceeds the cap; assert bounded reads/allocation and `TooLarge`.
- [ ] 2.2 Cover growth between chunks, shrink to empty, exactly-at-cap, just-below-cap, read errors, UTF-16, NUL, invalid UTF-8, and BOM cases.
- [ ] 2.3 Keep existing external-editor and viewer redirect tests unchanged.

## 3. Verification

- [ ] 3.1 Run formatting, Clippy with warnings denied, locked workspace tests, and rustdoc with warnings denied.
- [ ] 3.2 Add a release-mode memory/allocation check demonstrating that oversized input cannot exceed the documented bound by more than fixed detection overhead.
