## ADDED Requirements

### Requirement: Partial cleanup failures are reported with the original error

On every non-success copy outcome, failure to clear attributes or remove the job-owned partial SHALL produce a cleanup warning naming that partial and the cleanup error. The original operation error SHALL remain available and unchanged.

#### Scenario: Copy and cleanup both fail

- **WHEN** a copy fails with disk full and removal of its partial then fails with permission denied
- **THEN** the summary contains the source's disk-full failure and a separate cleanup warning for the partial's permission error

#### Scenario: Cancel cleanup fails

- **WHEN** a cancelled copy cannot remove its partial
- **THEN** the outcome remains cancelled and includes the cleanup warning without opening another modal prompt

### Requirement: Unexpected source-directory retention is reported

After a copy-then-delete move, source-directory removal errors SHALL be reported except for NotFound or a DirectoryNotEmpty result fully explained by already-recorded retained descendants.

#### Scenario: Empty moved directory cannot be removed

- **WHEN** all content was copied and removed but permission denied prevents removal of the source directory
- **THEN** the summary lists that directory as copied but not removed with the raw OS reason
