## ADDED Requirements

### Requirement: Same-volume overwrite preserves both objects on failure

When same-volume Move or in-place Rename is authorized to overwrite an existing target, the operation SHALL NOT delete that target in a separate step before attempting the source rename. If replacement cannot complete, the source and previous destination SHALL remain at their original paths with their original contents, or a failed rollback SHALL be reported with an exact recovery path.

#### Scenario: Source rename fails after Overwrite

- **WHEN** the user chooses Overwrite and the source rename fails because of a sharing or permission error
- **THEN** the source remains intact, the previous destination remains intact, and the error dialog reports the failed replacement

#### Scenario: Target preparation fails

- **WHEN** a required target metadata or preparation operation fails
- **THEN** the source rename is not attempted and neither object is removed

### Requirement: Directory overwrite does not recursively delete the conflict

Directory replacement SHALL be limited to an explicitly supported transactional swap. A non-empty conflicting directory SHALL NOT be recursively removed as a side effect of Move/Rename overwrite.

#### Scenario: Non-empty directory conflict

- **WHEN** a directory Move/Rename targets an existing non-empty directory
- **THEN** the conflicting directory and its contents remain intact unless a separately specified and confirmed behavior authorizes otherwise
