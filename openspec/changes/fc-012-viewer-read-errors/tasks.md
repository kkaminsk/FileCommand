## 1. Typed read propagation

- [ ] 1.1 Change `ByteSource::read_range` and navigation/search callers to preserve `io::Result`; keep legal EOF/truncation short reads successful.
- [ ] 1.2 Add an injectable positioned-reader seam and tests for raw error kinds/codes.

## 2. UI and worker outcomes

- [ ] 2.1 Add current-request viewer read/search failure replies and reducer state; drop stale failures and send nothing for cancellation.
- [ ] 2.2 Show actionable path-bearing error feedback while retaining last complete content and close/retry controls.
- [ ] 2.3 Emit one opt-in diagnostic per failed request with operation, path, request ID, error kind, and raw OS error.

## 3. Regression coverage

- [ ] 3.1 Inject permission denied, network disconnection, and invalid handle after a successful read; assert no empty/no-match misclassification.
- [ ] 3.2 Verify true truncation, EOF, empty file, absent match, cancellation, and stale replies retain their distinct behavior.
- [ ] 3.3 Integrate delayed/error replies with FC-007 and verify repeated frames do not repeat log entries.

## 4. Verification

- [ ] 4.1 Run formatting, Clippy with warnings denied, locked workspace tests, and rustdoc with warnings denied.
- [ ] 4.2 Update the troubleshooting documentation with viewer error categories and retry guidance.
