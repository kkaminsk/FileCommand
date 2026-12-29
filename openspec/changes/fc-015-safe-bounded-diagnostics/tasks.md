## 1. Safe record encoding

- [ ] 1.1 Add control-character escaping and 16 KiB payload truncation while preserving timestamp/category and useful raw OS context.
- [ ] 1.2 Test CR, LF, ESC, Unicode controls, backslashes, long paths, and exact one-physical-line output.

## 2. Bounded concurrent rotation

- [ ] 2.1 Implement the 1 MiB/three-file rotation policy and persistent sidecar interprocess lock using existing platform primitives.
- [ ] 2.2 Keep file handles scoped to locked appends; preserve non-fatal logger failure behavior and avoid recursive logger errors.
- [ ] 2.3 Add multi-process tests for whole-line appends, non-duplicated rotation, crash lock release, and retention bounds.

## 3. Documentation and verification

- [ ] 3.1 Document retention, lock/archive filenames, path/privacy guidance, and troubleshooting for logger degradation.
- [ ] 3.2 Run formatting, Clippy with warnings denied, locked workspace tests, and rustdoc with warnings denied.
- [ ] 3.3 Verify rotation with a real `--log` session and concurrent temporary test processes.
