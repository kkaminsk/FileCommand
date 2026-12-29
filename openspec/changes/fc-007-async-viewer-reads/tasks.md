## 1. Core protocol

- [ ] 1.1 Add immutable viewer-window data and request/reply commands/effects for visible windows and bounded navigation scans.
- [ ] 1.2 Add per-session generations, pending state, cancellation effects, and stale-reply guards; preserve viewer state on undersized resize.
- [ ] 1.3 Update Quick View to use the same cached-data renderer without introducing synchronous reads.

## 2. Worker and runtime

- [ ] 2.1 Move opened file identity into safe positioned-read sharing and execute window/navigation reads on workers.
- [ ] 2.2 Cancel superseded/closed requests, drop stale replies, and ensure worker ownership ends as blocked OS calls return.
- [ ] 2.3 Remove `ByteSource` from drawing and input mapping; render the last complete cached window with a bounded pending indicator.

## 3. Regression coverage

- [ ] 3.1 Inject 500 ms and 2 s read delays; assert key handling, F10 close, and unrelated redraw remain below 50 ms.
- [ ] 3.2 Complete multiple reads out of order and assert only the newest request changes the view/cache.
- [ ] 3.3 Cover close/new search/mode toggle/resize while pending, text/hex/wrap windows, truncation, and file identity after rename.
- [ ] 3.4 Update snapshots to prove rendering performs no I/O and retains the last complete frame.

## 4. Verification

- [ ] 4.1 Run formatting, Clippy with warnings denied, locked workspace tests, and rustdoc with warnings denied.
- [ ] 4.2 Add a release responsiveness benchmark with delayed reads and record median/spread across at least three runs.
