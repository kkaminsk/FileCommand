## ADDED Requirements

### Requirement: Operational path transformations preserve native identity

Every transformation that adds, removes, or shortens around an extended-length Windows path prefix SHALL preserve the native filename code units. Display-oriented lossy conversion SHALL NOT be used as input to metadata, copy, rename, delete, editor, viewer, durable-write, process-working-directory, or clipboard-file operations.

#### Scenario: Unpaired surrogate survives a prefix round trip

- **WHEN** a Windows path containing an unpaired UTF-16 surrogate is extended and then returned to its non-verbatim form
- **THEN** every original non-prefix UTF-16 code unit is preserved exactly

#### Scenario: Non-Unicode deletion cannot affect a replacement-character sibling

- **WHEN** a directory contains `collision<D800>.txt` and `collision<FFFD>.txt`, and deletion is confirmed for the former
- **THEN** only `collision<D800>.txt` is removed and the latter remains byte-for-byte unchanged

#### Scenario: Partial copy uses the native target name

- **WHEN** a file with an unpaired surrogate in its name is copied through a partial destination
- **THEN** the temporary and final paths retain the selected native name and no U+FFFD sibling is created, replaced, or removed

### Requirement: Existing long-path guarantees remain intact

Lossless path conversion SHALL preserve the existing drive, UNC, verbatim-idempotence, and lexical `.`/`..` normalization behavior required by the long-path abstraction.

#### Scenario: Long non-Unicode path succeeds

- **WHEN** a path longer than MAX_PATH also contains an unpaired surrogate
- **THEN** the operation succeeds through the extended-length form without changing the native name
