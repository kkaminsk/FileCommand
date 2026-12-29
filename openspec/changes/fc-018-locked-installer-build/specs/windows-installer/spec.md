## ADDED Requirements

### Requirement: Installer builds enforce the committed lockfile

Every Cargo build invoked by installer/package tooling SHALL use `--locked`. A manifest/lockfile inconsistency SHALL fail packaging rather than updating dependency resolution or the tracked lockfile.

#### Scenario: Lockfile is inconsistent

- **WHEN** a temporary release workspace has a manifest requiring a lockfile change
- **THEN** packaging fails with Cargo's lockfile error, no MSI/bundle is produced, and the lockfile remains unchanged

#### Scenario: Reviewed locked graph builds

- **WHEN** the manifest and committed lockfile are consistent
- **THEN** packaging compiles that graph and produces the normal unsigned or explicitly signed artifacts

#### Scenario: Dependency update is required

- **WHEN** maintainers intentionally change dependency requirements
- **THEN** they review and commit the updated lockfile through normal CI before running installer packaging
