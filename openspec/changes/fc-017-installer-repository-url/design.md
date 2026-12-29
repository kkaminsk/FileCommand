## Decisions

**D1 — Cargo metadata is authoritative.** The repository URL is parsed from `[workspace.package]`, matching how the Chocolatey build already resolves package fields. The build fails clearly if the field is absent or not HTTPS.

**D2 — Both scopes use the same variable.** `PackagePerUser.wxs` and `PackagePerMachine.wxs` contain no hard-coded project URL. The build passes the same `RepositoryUrl` to both, eliminating scope drift.

**D3 — Verification reads artifacts, not source claims.** A test opens each built MSI database and queries the `Property` table for `ARPURLINFOABOUT`. It does not run the installer or modify ARP/PATH state.
