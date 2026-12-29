## Why

FC-006 found that `EditorState::open` checks metadata and then calls unbounded `std::fs::read`. A file growing between those steps can bypass the 10 MiB cap and cause excessive allocation or process termination.

## What Changes

- Open the file once and use that handle for metadata and content rather than separate path-based operations.
- Read through a hard `EDITOR_MAX_BYTES` bound with no capacity reservation based on untrusted current length.
- Treat content reaching the cap as `TooLarge` and redirect to the viewer, regardless of whether the initial metadata was smaller.
- Define a consistent policy for files that grow or shrink during opening; concurrent changes never produce an unbounded read.
- Preserve BOM, UTF-8, NUL, and line-ending classification for content below the cap.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `builtin-editor`: the 10 MiB editor limit SHALL constrain actual bytes read and allocated, including changing files.

## Impact

- `crates/filecommand-core/src/editor.rs`: `EditorState::open` and a bounded reader seam.
- `crates/filecommand-core/src/viewer/byte_source.rs` only for shared native path/open behavior from FC-001.
- Fault-injection tests for metadata/read size disagreement and growth during a chunked read.
- No dependency, persisted-format, or editor UI changes.
