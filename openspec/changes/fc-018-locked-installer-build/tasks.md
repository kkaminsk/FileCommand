## 1. Locked packaging

- [ ] 1.1 Add `--locked` to the installer release build and any other packaging Cargo invocation found by the audit.
- [ ] 1.2 Ensure a Cargo lock failure stops before WiX output/signing and retains the actionable Cargo error.
- [ ] 1.3 Document the reviewed dependency-update workflow in `installer/README.md`.

## 2. Regression coverage

- [ ] 2.1 In a temporary workspace, make the manifest and lockfile inconsistent and assert packaging fails without changing the lockfile or producing MSI/bundle artifacts.
- [ ] 2.2 Verify the normal clean locked build succeeds and packages the same workspace version/repository metadata.
- [ ] 2.3 Add a static/script check preventing future packaging Cargo commands from omitting `--locked`.

## 3. Verification

- [ ] 3.1 Run the normal unsigned installer build and `cargo test --workspace --locked`.
- [ ] 3.2 Run `git diff --check` and confirm the build leaves the tracked lockfile unchanged.
