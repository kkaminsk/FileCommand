## Why

FC-005 found that history's disk merge is not protected from another instance performing the same read/merge/replace sequence. Two writers can both read version N and then write N+A and N+B, losing A. Configuration rewrites to different keys have the same stale-read shape.

## What Changes

- Add a per-target interprocess lock around the complete config/history read, modify/merge, durable replace, and success decision.
- Use persistent sidecar lock files with OS-owned locks so process exit releases the lock; lock-file existence alone never means locked.
- Keep lock acquisition and all persistence I/O on background writer threads, retaining coalescing and bounded shutdown behavior.
- Preserve the existing history union/max merge and config line-preservation logic, now executed under mutual exclusion.
- Report lock acquisition/release failures through targeted opt-in diagnostics without writing stale state as though coordinated.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `configuration-files`: persisted configuration rewrites SHALL coordinate across processes before reading and replacing the file.
- `fuzzy-jump`: two-instance history preservation SHALL hold under overlapping flush timing.

## Impact

- `crates/filecommand-tui/src/config_writer.rs` and `history_writer.rs`: lock scope around existing save/merge calls.
- A small TUI platform-lock module using existing Windows bindings and Unix `libc`; no new crate is assumed.
- `crates/filecommand-core/src/config.rs`: only factoring needed to keep the complete operation inside the lock.
- Multi-process integration tests with barrier-controlled writers, lock failure tests, and persisted lock-file documentation.
- Atomic temp/replace format remains unchanged; sidecar `.fc-lock` files contain no user data.
