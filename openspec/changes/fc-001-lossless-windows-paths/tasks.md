## 1. Lossless path primitives

- [ ] 1.1 Reimplement extended-length prefix addition/removal in `fs_ops/path.rs` using native Windows path code units, preserving UNC, drive, verbatim, and lexical-normalization behavior.
- [ ] 1.2 Replace `listing::to_long_path` and clipboard prefix normalization with the shared lossless helpers.
- [ ] 1.3 Add unit/property tests comparing raw Windows UTF-16 code units before and after prefix round trips, including unpaired surrogates and U+FFFD.

## 2. Operational call sites

- [ ] 2.1 Route durable replacement, editor/viewer access, and spawn working-directory conversion through the corrected helpers.
- [ ] 2.2 Rebuild copy partial-name construction and component shortening without `to_string_lossy`; preserve exclusive creation and numbered variants.
- [ ] 2.3 Audit operational path equality fallbacks and clipboard file-list conversion so display strings never become filesystem paths.

## 3. Regression coverage

- [ ] 3.1 Add a Windows real-filesystem fixture containing `collision<D800>.txt` and `collision<FFFD>.txt`; verify metadata, copy, rename, and delete affect only the selected native name.
- [ ] 3.2 Extend the collision fixture to durable editor save and clipboard export, asserting raw native path fidelity and unchanged sibling content.
- [ ] 3.3 Retain and run existing >MAX_PATH, UNC, junction, ADS, case-only rename, and cancellation tests.

## 4. Verification

- [ ] 4.1 Run `cargo fmt --all -- --check`, `cargo clippy --workspace --all-targets --locked -- -D warnings`, `cargo test --workspace --locked`, and rustdoc with warnings denied.
- [ ] 4.2 Review the final diff for any remaining operational `to_string_lossy()` conversion and document any display-only uses that remain.
