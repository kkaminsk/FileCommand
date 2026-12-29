## Why

FC-017 found that both MSI packages publish `https://github.com/example/filecommand` as `ARPURLINFOABOUT`, while the workspace declares `https://github.com/kkaminsk/FileCommand`. Apps & Features therefore sends users to a placeholder rather than project information.

## What Changes

- Read `[workspace.package].repository` in `installer/build.ps1` alongside the workspace version.
- Pass that value as a `RepositoryUrl` WiX variable to both per-user and per-machine builds.
- Set `ARPURLINFOABOUT` to `$(var.RepositoryUrl)` in both package definitions.
- Validate that the repository URL is present and HTTPS before packaging.
- Inspect the built MSI Property tables without installing or elevating to verify exact metadata.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `windows-installer`: both scopes SHALL publish the real workspace repository as their Apps-list information URL.

## Impact

- `installer/build.ps1`: repository-field extraction, validation, and two additional WiX definitions.
- `installer/PackagePerUser.wxs` and `PackagePerMachine.wxs`: one property each.
- Installer build tests using Windows Installer database read APIs; no installation, PATH, or signing changes.
- No application code, dependency, or persisted user-data changes.
