## Why

FC-007 found that only viewer opening is asynchronous. Scrolling performs positioned reads in input handling, and every text/hex frame reads storage during drawing. A share that stalls after open can therefore freeze all input and rendering.

## What Changes

- Replace direct `ByteSource` access in key mapping and rendering with request/response viewer window loading on workers.
- Add generation/request IDs for visible-window and line-navigation reads; newer navigation supersedes older work and stale replies are dropped.
- Render only cached immutable byte windows. While a requested window is pending, retain the last complete frame and show a bounded loading indication without blocking.
- Keep F10 close, mode changes, search prompts, and unrelated panel input responsive while a read is outstanding.
- Share the opened file identity safely with positioned-read workers rather than reopening a renamed/replaced path as a different file.
- Coordinate error-carrying replies with FC-012 while keeping EOF, cancellation, and stale work distinct.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `viewer`: visible-window and bounded navigation reads SHALL be asynchronous, cached, cancellable, and stale-result safe.
- `application-shell`: slow-storage responsiveness SHALL include viewer navigation and drawing after the initial open.

## Impact

- `crates/filecommand-core/src/update/viewer.rs` and command/effect types: window/navigation requests, pending generations, cached replies.
- `crates/filecommand-core/src/viewer/{state,forward,backward}.rs`: request inputs and pure offset/cached-window transitions.
- `crates/filecommand-tui/src/app.rs`, `worker.rs`, `views/viewer.rs`, and Quick View call sites: no filesystem reads during render.
- Positioned-read sharing/cancellation and immutable cached-window types.
- Delayed-read tests, stale-response tests, close-during-read tests, snapshots, and release responsiveness benchmarks.
