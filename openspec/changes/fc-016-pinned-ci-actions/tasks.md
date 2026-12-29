## 1. Immutable action references

- [ ] 1.1 Resolve the reviewed commits corresponding to the current checkout, Rust toolchain, and cache action versions; pin every use to a full SHA with a version comment.
- [ ] 1.2 Add automated action-update PR configuration while retaining review and required checks.

## 2. Policy regression test

- [ ] 2.1 Add a CI check rejecting `@master`, `@main`, version tags, short SHAs, and other mutable/ambiguous action references in every workflow.
- [ ] 2.2 Test the policy with fixtures for valid full SHAs and invalid branch/tag/short-SHA references.

## 3. Verification

- [ ] 3.1 Confirm the workflow YAML parses and all Windows, MSRV, and best-effort Linux steps retain their existing commands and settings.
- [ ] 3.2 Run the action policy locally and in a pull request; verify required checks pass with the pinned SHAs.
- [ ] 3.3 Run `git diff --check` and review the final workflow diff for unintended permission/token changes.
