## ADDED Requirements

### Requirement: Viewer storage reads do not block input or drawing

After the initial open, visible-window reads and bounded backward/forward navigation scans SHALL execute on workers. Rendering SHALL consume immutable cached data and SHALL NOT call a filesystem read.

#### Scenario: Storage stalls while scrolling

- **WHEN** the viewer is open and a positioned read for scrolling stops responding
- **THEN** the last complete frame remains visible with pending feedback and F10, mode/search controls, and unrelated application input remain responsive

#### Scenario: Navigation replies arrive out of order

- **WHEN** a newer navigation/window request is issued before an older reply arrives
- **THEN** the older reply cannot change the offset, cached bytes, match highlight, or viewer mode

#### Scenario: Viewer closes during a blocked read

- **WHEN** the user closes the viewer while its read is outstanding
- **THEN** the panels return immediately, the request is cancelled/staled, and no late reply reopens or modifies the viewer
