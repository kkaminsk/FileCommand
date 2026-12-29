## Decisions

**D1 — Packaging consumes the reviewed graph.** `--locked` is part of every packaging Cargo build. Cargo may download already-declared crates when needed, but it may not change `Cargo.lock` or select a different resolution to make the manifest consistent.

**D2 — Fail before artifacts.** A manifest/lock mismatch stops the release build and therefore the script before WiX compilation/signing. The error should preserve Cargo's standard explanation that the lockfile needs an explicit update.

**D3 — Dependency updates are separate reviewed work.** Maintainers update `Cargo.lock` in a normal dependency PR, run required CI, and only then package that reviewed commit. The installer script never resolves that tension implicitly.

**D4 — Tests use a temporary workspace.** Regression fixtures copy only the needed manifests/source/build inputs to a temporary location, inject an inconsistency, and assert failure plus unchanged lock/artifacts. The audited/release checkout is never mutated by the test.
