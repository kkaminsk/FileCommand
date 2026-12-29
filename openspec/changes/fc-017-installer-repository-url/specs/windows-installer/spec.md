## ADDED Requirements

### Requirement: Apps-list information URL comes from workspace metadata

Both MSI scopes SHALL set `ARPURLINFOABOUT` to the exact `[workspace.package].repository` value from the root `Cargo.toml`. Placeholder or unrelated URLs SHALL NOT be embedded.

#### Scenario: Per-user MSI metadata

- **WHEN** the per-user MSI is built from the workspace
- **THEN** its `ARPURLINFOABOUT` property equals the workspace repository URL

#### Scenario: Per-machine MSI metadata

- **WHEN** the per-machine MSI is built from the same workspace
- **THEN** its information URL equals the per-user URL and the workspace repository URL

#### Scenario: Invalid repository metadata

- **WHEN** the workspace repository field is missing or is not a valid HTTPS URL
- **THEN** the installer build stops with a clear metadata error rather than producing an MSI with a placeholder link
