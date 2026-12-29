## ADDED Requirements

### Requirement: Viewer I/O outcomes remain distinct

Viewer reads and search SHALL distinguish Match, NoMatch where applicable, legal EOF/short read, Failed, and Cancelled/Stale. An operating-system read/open error SHALL NOT be converted into an empty window or no-match result.

#### Scenario: Read fails after successful open

- **WHEN** a viewer has rendered content and a later positioned read returns permission denied or a network error
- **THEN** the viewer reports `Cannot read <file>: <OS reason>`, retains its last complete state, and permits retry or close

#### Scenario: Search open fails

- **WHEN** the search worker cannot open its read handle
- **THEN** the current search reports a failure naming the file and OS reason rather than reporting no match

#### Scenario: Cancelled search fails internally

- **WHEN** a cancelled or superseded search encounters an error before its worker exits
- **THEN** no stale error or result changes the current viewer

### Requirement: Viewer request failures are logged once

With diagnostics enabled, each failed viewer open/read/search request SHALL emit one escaped record containing operation, path, request ID, error kind, and raw OS error. Re-rendering the same error SHALL NOT add duplicate records.

#### Scenario: Error frame repeats

- **WHEN** one failed request produces ten frames while the viewer remains open
- **THEN** exactly one diagnostic record is emitted for that request
