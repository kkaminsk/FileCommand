## ADDED Requirements

### Requirement: Viewer read errors name the file and OS reason

A failure while reading an already-open viewer file SHALL use the actionable form `Cannot read <file>: <OS message>` and preserve the raw OS error in diagnostics.

#### Scenario: Share disconnects during viewing

- **WHEN** a viewed file's network share disconnects and a later read fails
- **THEN** the visible message names the file and network error, and the user can distinguish it from a truncated or empty file
