## ADDED Requirements

### Requirement: Configuration rewrite transactions are interprocess coordinated

A configuration read/modify/durable-replace transaction SHALL hold exclusive interprocess ownership of that target from before the read until the replacement result is known. Atomic replacement alone SHALL NOT be treated as protection against stale read-modify-write updates.

#### Scenario: Two instances change different settings

- **WHEN** instances A and B concurrently apply different settings to the same `config.toml`
- **THEN** the final file contains both settings and every unrelated line is preserved

#### Scenario: Lock owner exits

- **WHEN** a process exits or crashes while holding a configuration lock
- **THEN** the operating system releases the lock and a later writer can proceed without manually deleting a stale lock file
