## ADDED Requirements

### Requirement: Diagnostic messages cannot forge records

Every diagnostic event SHALL occupy exactly one physical line. CR, LF, terminal escape, and other control characters in a message SHALL be visibly escaped, and payloads SHALL be capped at 16 KiB with an explicit truncation marker.

#### Scenario: Theme value contains a forged record

- **WHEN** logging is enabled and an unknown `--theme` value contains a newline followed by a fabricated timestamp/category
- **THEN** the log contains one startup record with escaped newline text and no forged second record

#### Scenario: Oversized message

- **WHEN** a message exceeds 16 KiB
- **THEN** it is truncated with a visible marker and the timestamp/category envelope remains intact

### Requirement: Diagnostic retention is bounded and concurrent-safe

The logger SHALL retain at most the current 1 MiB file and two 1 MiB archives, allowing only one final event beyond a file threshold. Appends and rotation across processes SHALL be serialized by an OS-owned sidecar lock.

#### Scenario: Repeated failures rotate the log

- **WHEN** enough events are appended to exceed the current-file threshold
- **THEN** older records rotate through `.1` and `.2`, older archives are removed, and total retained size remains bounded

#### Scenario: Two sessions append and rotate concurrently

- **WHEN** two FileCommand processes share one log path and both cross the rotation threshold
- **THEN** physical lines are not interleaved, only one rotation wins, and a process crash does not leave a permanent lock

### Requirement: Logger failure remains non-fatal

A lock, rotation, or append failure SHALL NOT interrupt the session or replace the original application error.

#### Scenario: Log directory becomes unavailable

- **WHEN** logging fails after startup
- **THEN** FileCommand continues with in-memory behavior and emits at most one logger-degraded warning without recursive logging
