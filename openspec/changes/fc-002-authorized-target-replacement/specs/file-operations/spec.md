## ADDED Requirements

### Requirement: Final replacement is authorized by the conflict state

A filesystem mutation SHALL use no-replace semantics unless the user explicitly authorized overwrite of that final target. A target that appears or changes after the conflict check SHALL produce a new conflict rather than unconditional replacement.

#### Scenario: Target appears during a copy

- **WHEN** another process creates the planned destination after the initial absence check but before partial-file landing
- **THEN** the job does not replace that file, removes its owned partial, and requests conflict resolution for the newly observed target

#### Scenario: Authorized target changes

- **WHEN** the user chooses Overwrite and the target is replaced by a different file before the mutation lands
- **THEN** the changed file remains untouched and the job requests a fresh decision

### Requirement: Self-copy checks apply to renamed conflict targets

The source-identity safeguards SHALL run again after every conflict Rename choice.

#### Scenario: Rename resolves back to the source

- **WHEN** a conflict Rename name resolves to the source identity directly or through a link
- **THEN** the item is skipped as the same file and no source deletion occurs
