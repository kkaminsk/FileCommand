## Why

FC-001 in `codeaudit/2026-12-28-CodeAudit.md` confirmed that Windows operational paths are reconstructed through `to_string_lossy()`. A real-filesystem reproduction deleted a U+FFFD-named sibling while leaving the selected unpaired-surrogate file untouched. Path display may be lossy, but filesystem identity must remain exact.

## What Changes

- Replace string-based extended-length prefixing and prefix removal with native `OsStr`/`OsString` transformations that preserve every Windows UTF-16 code unit.
- Route fs operations, directory listing, durable replacement, editor/viewer access, shell working directories, and clipboard normalization through the corrected path helpers.
- Build copy partial names without lossy conversion; shorten native components while preserving valid surrogate pairs and Windows filename rules.
- Keep lossy text only at display, search, and diagnostic presentation boundaries, never as input to a filesystem operation.
- Add collision regression tests proving an operation on a non-Unicode name cannot affect a visually similar U+FFFD sibling.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `filesystem-error-handling`: extended-length path handling SHALL preserve native path identity for every filesystem operation.
- `clipboard-export`: normalized clipboard paths SHALL preserve native filenames when adding or removing extended-length prefixes.

## Impact

- `crates/filecommand-core/src/fs_ops/path.rs`, `listing.rs`, `durable.rs`, `editor.rs`, `shell.rs`, and `external_editor.rs`.
- `crates/filecommand-core/src/fs_ops/fs.rs` and `worker.rs`, including partial-name construction and path-equality fallback.
- `crates/filecommand-core/src/viewer/byte_source.rs` where shared path handling is adopted.
- `crates/filecommand-tui/src/clipboard.rs` and path-normalization call sites.
- Windows-only integration tests using `OsStringExt::from_wide`; existing long-path, junction, ADS, editor, and clipboard suites.
- No dependency or persisted-format changes.
