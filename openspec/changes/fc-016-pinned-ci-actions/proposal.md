## Why

FC-016 found that required CI jobs execute `dtolnay/rust-toolchain@master` and moving major tags for checkout/cache. Upstream movement can change code running with repository source and token access without a FileCommand commit.

## What Changes

- Resolve and pin every `uses:` reference in `.github/workflows/ci.yml` to a reviewed full 40-character commit SHA.
- Retain the human-readable action version in a comment beside each SHA.
- Add automated GitHub Actions update proposals through Dependabot or the repository's established equivalent, keeping SHA updates deliberate and reviewable.
- Add a workflow/policy check that rejects branch, tag, short-SHA, or otherwise mutable action references.
- Preserve the pinned Rust toolchain, required Windows/MSRV gates, best-effort Linux behavior, and all Cargo commands.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `build-tooling`: CI dependencies SHALL be immutable and reviewed while preserving required-check behavior.

## Impact

- `.github/workflows/ci.yml`: checkout, Rust toolchain, and cache references in all three jobs.
- `.github/dependabot.yml` or equivalent update automation and a workflow-reference policy check.
- Pull-request CI verification proving required checks still pass.
- No application code, Cargo dependency, release-signing, or persisted-format changes.
