## Context

The worker currently computes `target`, optionally changes `final_target` after `ConflictChoice::Rename`, and ultimately calls `fs.rename`. `RealFs::rename` uses replacing semantics, so the filesystem cannot tell whether replacement was authorized. A long copy makes the initial metadata check stale.

## Decisions

**D1 — Replacement authority is part of the operation.** The landing step receives either `NoReplace` or `Replace` authority established by the conflict state machine. `NoReplace` fails with `AlreadyExists` if any target appeared; it never relies on a prior metadata check for safety.

**D2 — Rename restarts conflict planning.** `ConflictChoice::Rename(name)` resolves the name in the destination directory, rejects invalid roots, checks self-identity, and returns to the same target-exists decision point. Existing targets require their own Overwrite/Skip/Rename answer.

**D3 — Changed targets re-prompt.** For overwrite, record the observed target identity when available. Immediately before replacement, use an API/seam that can fail when the destination changed; otherwise report a conflict rather than replacing unknown content.

**D4 — Preserve partial-file guarantees.** Temporary files remain exclusive and same-directory. A no-replace landing failure removes only the temporary owned by this job and leaves the concurrently created target untouched.

## Risks / Trade-offs

- Portable atomic no-replace/replace operations differ by platform; the narrow filesystem seam isolates that complexity.
- Identity cannot be read on every filesystem. Unknown identity requires conservative re-prompting, never unconditional replacement.
- Repeated conflicts add states, but reuses the existing dialog and latching policies without changing their user-facing layout.
