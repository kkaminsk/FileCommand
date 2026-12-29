## Why

FC-011 found that listing can display a file through an extended-length path while `ByteSource::open` passes the original path directly to `OpenOptions`. On Windows systems without effective long-path policy support, F3 and F7 search then fail beyond MAX_PATH.

## What Changes

- Apply the shared extended-length path abstraction in `ByteSource::open` before opening the shared read handle.
- Cover both viewer open and the independent search open through the same function.
- Build on FC-001's lossless native-path conversion so long non-Unicode paths also remain exact.
- Preserve read/write/delete sharing, snapshot length, positioned reads, and open-error context.
- Add real Windows >MAX_PATH viewer and search integration tests.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `viewer`: arbitrarily large-file access SHALL also work at paths beyond the legacy Windows path-length limit.

## Impact

- `crates/filecommand-core/src/viewer/byte_source.rs`: path conversion in the single open entry point.
- `crates/filecommand-tui/src/worker.rs`: no direct change expected because open and search already call `ByteSource::open`.
- Windows viewer integration fixtures mirroring `realfs.rs` long-path creation through verbatim paths.
- No dependency, UI, persisted-format, or public behavior changes beyond removing the failure.
