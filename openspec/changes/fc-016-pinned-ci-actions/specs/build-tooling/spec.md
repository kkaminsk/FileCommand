## ADDED Requirements

### Requirement: GitHub Actions dependencies are immutable

Every external `uses:` reference in a repository workflow SHALL name a reviewed full commit SHA. Branch names, release tags, major-version tags, and abbreviated SHAs SHALL NOT be executable action references.

#### Scenario: Toolchain action update

- **WHEN** the Rust toolchain action is updated
- **THEN** the pull request changes its full SHA and version comment deliberately and required CI runs against that exact commit

#### Scenario: Mutable reference is introduced

- **WHEN** a proposed workflow adds `actions/checkout@v4` or `dtolnay/rust-toolchain@master`
- **THEN** the workflow policy check fails before the mutable reference can become a required-check dependency

### Requirement: Action pinning preserves CI behavior

Pinning actions SHALL NOT change required Windows/MSRV checks, Linux's best-effort status, Rust toolchain versions, cache behavior, or locked Cargo commands.

#### Scenario: Pinned workflow runs

- **WHEN** a pull request triggers the pinned workflow
- **THEN** all existing checks execute with their previous semantics and required checks report success for an otherwise unchanged tree
