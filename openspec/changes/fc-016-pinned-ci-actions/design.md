## Decisions

**D1 — Full commit SHA is the executable reference.** Every action uses `owner/repository@<40 hex>`. Comments record the released version/commit subject used for review; tags and branches never remain the operative reference.

**D2 — Updates remain routine.** Automated update PRs can update SHA/comment pairs, but each runs the required checks and is reviewed like other dependency changes. This avoids permanent stale pins.

**D3 — Policy is checked in CI.** A lightweight repository check parses workflow `uses:` values and fails unless every non-local action is full-SHA pinned. Local composite actions, if introduced, require an explicit reviewed exception rather than silent bypass.

**D4 — No behavior change to the jobs themselves.** Checkout depth, toolchain components, caching, Cargo flags, and job required/continue-on-error settings remain as before.
