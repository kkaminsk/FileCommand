## ADDED Requirements

### Requirement: File-operation traversal is bounded and cancellable

Copy, cross-volume Move, and Delete SHALL traverse with explicit iterative frames and bounded entry batches. They SHALL observe cancellation before directory reads, between entries, and before postorder source/directory removal. Retaining a plan for the entire source tree SHALL NOT be required before useful work begins.

#### Scenario: Cancel during initial traversal

- **WHEN** a job is discovering a large tree and the user cancels before discovery completes
- **THEN** no new directory/entry/mutation work begins after the next boundary and the job ends as cancelled with final progress and panel refresh

#### Scenario: Deep tree does not consume process call stack

- **WHEN** a valid extended-length tree contains thousands of nested directories
- **THEN** traversal uses heap-resident explicit frames rather than recursive Rust calls and terminates without a stack overflow

### Requirement: Progress totals are discovered until traversal completes

While a batched job traverses, `files_total` and `bytes_total` MAY increase to reflect discovered work. The UI SHALL identify them as discovered totals, and the final progress event SHALL contain exact completed totals.

#### Scenario: New entries increase the total

- **WHEN** a later directory batch reveals additional files
- **THEN** totals increase without decreasing done counts and the final event reports every processed/skipped item according to existing accounting rules

### Requirement: Batched traversal preserves move/link safety

The iterative walker SHALL retain verified-copy-before-source-delete, postorder directory removal, cycle protection, and link-incomplete behavior.

#### Scenario: A descendant through a junction is skipped

- **WHEN** any file reached through a traversed junction is skipped or fails
- **THEN** the source junction and its target contents remain intact while unrelated completed work is reported normally
