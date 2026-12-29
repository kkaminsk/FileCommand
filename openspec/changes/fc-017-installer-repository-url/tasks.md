## 1. Metadata plumbing

- [ ] 1.1 Extract and validate `[workspace.package].repository` in `installer/build.ps1`.
- [ ] 1.2 Pass `RepositoryUrl` to both WiX builds and replace both hard-coded `ARPURLINFOABOUT` values with the variable.

## 2. Regression coverage

- [ ] 2.1 Build both MSIs and query their `Property` tables with the Windows Installer database API; assert exact equality with Cargo metadata.
- [ ] 2.2 Test missing/invalid repository metadata fails before MSI output is produced.
- [ ] 2.3 Verify ProductVersion, upgrade codes, scope, paths, signing order, and bundle inputs remain unchanged.

## 3. Verification

- [ ] 3.1 Run the normal installer build without `-Sign`; do not install the artifacts.
- [ ] 3.2 Run `git diff --check` and the repository's standard Rust checks for packaging-related regression coverage.
