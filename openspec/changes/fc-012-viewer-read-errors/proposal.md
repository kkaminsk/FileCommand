## Why

FC-012 found that `ByteSource::read_range` converts every positioned-read error to an empty buffer. Search open errors also become `None`. Users therefore see blank rows or “no match” for permission failures, disconnected shares, and invalid handles, with no diagnostic trail.

## What Changes

- Return `io::Result` from viewer byte-window reads and propagate real errors through navigation, rendering-cache, and search replies.
- Represent EOF/short reads after truncation as successful empty/short windows; reserve errors for actual operating-system failures.
- Add a request-identified `ViewerSearchFailed` path distinct from a genuine no-match result and from cancellation, which sends no result.
- Show actionable `Cannot read <file>: <OS error>` feedback in the viewer while retaining the last complete cached content where available.
- Log one categorized event per failed request with operation, path, request ID, and raw OS error; avoid repeating it every frame.
- Integrate the reply shape with FC-007's asynchronous window protocol without weakening stale-result guards.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `viewer`: viewer/search I/O failures SHALL be typed, visible, and distinct from EOF, no match, cancellation, and stale work.
- `filesystem-error-handling`: viewer read failures SHALL name the affected file and preserve the operating-system reason.

## Impact

- `crates/filecommand-core/src/viewer/byte_source.rs`, `forward.rs`, `backward.rs`, and `search.rs`: `Result` propagation and injected read seam.
- `crates/filecommand-core/src/update/viewer.rs` and command types: error state and search-failure replies.
- `crates/filecommand-tui/src/worker.rs`, `app.rs`, and `views/viewer.rs`: status/log rendering and once-per-request diagnostics.
- Tests for injected permission/disconnection/invalid-handle errors, EOF/truncation, cancellation, and stale failures.
