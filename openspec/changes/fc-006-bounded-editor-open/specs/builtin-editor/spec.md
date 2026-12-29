## ADDED Requirements

### Requirement: Editor open enforces a hard content-read bound

The built-in editor SHALL limit actual content reads and editable-buffer allocation to `EDITOR_MAX_BYTES`, plus only fixed-size bookkeeping needed to detect the boundary. A metadata result below the cap SHALL NOT authorize an unbounded whole-file read.

#### Scenario: File grows after metadata

- **WHEN** metadata reports a file below 10 MiB and the content grows beyond the cap before or during reading
- **THEN** reading stops at the defined bound and the file opens in the viewer with the existing size-limit notice

#### Scenario: File shrinks after metadata

- **WHEN** metadata reports an editable size and the file shrinks before reading
- **THEN** only the bounded bytes actually read are classified and no allocation is made from the stale larger length

#### Scenario: Existing encoding checks are preserved

- **WHEN** bounded content is below the cap
- **THEN** UTF-16 BOM, NUL, invalid UTF-8, UTF-8 BOM, and dominant-line-ending behavior is identical to the existing editor contract
