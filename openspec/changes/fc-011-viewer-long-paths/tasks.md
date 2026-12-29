## 1. Implementation

- [ ] 1.1 Apply the corrected shared extended-length helper in `ByteSource::open` before `open_shared`.
- [ ] 1.2 Confirm viewer and search retain the original path for display/staleness while the OS open uses the converted native path.

## 2. Regression coverage

- [ ] 2.1 Add a Windows integration fixture with source and destination-style path components exceeding 260 characters, created through a verbatim path but opened through its plain absolute spelling.
- [ ] 2.2 Assert visible positioned bytes and a planted F7 match beyond MAX_PATH; include UNC conversion unit coverage and a non-Unicode case after FC-001.
- [ ] 2.3 Retain sharing, truncation, rename/delete, empty-file, and search cancellation tests.

## 3. Verification

- [ ] 3.1 Run formatting, Clippy with warnings denied, locked workspace tests, and rustdoc with warnings denied.
- [ ] 3.2 Run the viewer long-path integration test with Windows long-path policy disabled where the test environment permits.
