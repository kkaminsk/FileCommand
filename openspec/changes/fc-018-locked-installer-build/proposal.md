## Why

FC-018 found that the installer build invokes Cargo without `--locked`, despite every required CI check enforcing the committed lockfile. Packaging can therefore update dependency resolution or the release checkout instead of failing when the manifest and lockfile disagree.

## What Changes

- Change the installer release build to `cargo build --release --workspace --locked`.
- Make any required lockfile update a hard packaging failure before MSI/bundle artifacts are produced.
- Audit other packaging entry points for unlocked Cargo invocations and apply the same policy.
- Document that dependency updates require a reviewed lockfile change before installer packaging.
- Add a temporary-workspace regression test proving inconsistent manifests/lockfiles cannot produce packages or modify the lockfile.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `windows-installer`: reproducible installer builds SHALL compile exactly the committed locked dependency graph.

## Impact

- `installer/build.ps1`: one release-build argument and any related prerequisite/error text.
- `installer/README.md`: locked-build behavior and dependency-update workflow.
- Packaging regression tests using a temporary workspace; no signed artifacts or installation required.
- No dependency version changes and no application behavior changes.
