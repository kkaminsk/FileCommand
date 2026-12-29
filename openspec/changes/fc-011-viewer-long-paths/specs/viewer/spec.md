## ADDED Requirements

### Requirement: Viewer and search support extended-length Windows paths

The viewer's shared file-open path SHALL apply the centralized `\\?\`/`\\?\UNC\` abstraction. F3 open and F7 search SHALL NOT depend on the machine-wide Windows long-path policy.

#### Scenario: Listed long-path file opens

- **WHEN** the panel lists a file at a plain absolute path longer than MAX_PATH and the user presses F3
- **THEN** the viewer opens that file and renders the requested positioned byte window

#### Scenario: Search reopens the same long path

- **WHEN** F7 search opens its independent positioned-read handle at the same long path
- **THEN** a planted literal match is found and reported at the correct absolute offset

#### Scenario: Native non-Unicode long path remains exact

- **WHEN** a long path also contains an unpaired UTF-16 surrogate
- **THEN** open/search address that native file and no replacement-character sibling
