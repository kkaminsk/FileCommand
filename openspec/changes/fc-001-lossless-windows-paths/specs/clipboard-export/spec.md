## ADDED Requirements

### Requirement: Clipboard path normalization preserves native filenames

Adding or removing `\\?\` and `\\?\UNC\` prefixes for clipboard export SHALL be lossless. File-object and path-text payloads SHALL be derived from the selected native path rather than a replacement-character conversion.

#### Scenario: Verbatim non-Unicode file object targets the selected file

- **WHEN** a selected Windows path contains an unpaired surrogate and an extended-length prefix
- **THEN** clipboard normalization removes only the prefix and the exported native path identifies the same file

#### Scenario: Replacement-character sibling is not exported by accident

- **WHEN** two native names differ only by an unpaired surrogate versus U+FFFD
- **THEN** exporting either selection never resolves to the other sibling
