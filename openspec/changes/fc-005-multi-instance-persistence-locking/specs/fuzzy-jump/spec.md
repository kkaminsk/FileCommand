## ADDED Requirements

### Requirement: Overlapping history flushes do not lose entries

History load, migration, merge, and durable replacement SHALL execute under one interprocess lock per history file. Every successful flush SHALL merge with the most recent committed document rather than a snapshot read before another writer committed.

#### Scenario: Both instances read the same initial version

- **WHEN** two instances have different pending history and their flushes overlap
- **THEN** the final document contains the union required by `merge_history_files`, regardless of lock acquisition order

#### Scenario: Lock failure is diagnosable

- **WHEN** the history lock cannot be acquired because of an operating-system error
- **THEN** the pending update is not reported as successfully persisted and the opt-in log names the lock target, operation, and raw OS error
