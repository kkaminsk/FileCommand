## ADDED Requirements

### Requirement: Literal search consumes each source window with linear progress

Viewer search SHALL use fixed-size source reads independent of pattern length and SHALL carry matcher state across chunks without rereading a pattern-length overlap. For a fixed snapshot, no-match search SHALL require O(N + P) byte-processing work, where N is bytes scanned and P is pattern length.

#### Scenario: Pattern near the chunk-size boundary

- **WHEN** a non-matching pattern has length 65,535, 65,536, or 65,537 bytes and the chunk size is 65,536
- **THEN** each full read advances by the bytes consumed and total source reads remain linear rather than advancing one or two bytes per chunk

#### Scenario: Match spans several chunks

- **WHEN** a literal match starts in one chunk and ends in a later chunk
- **THEN** its absolute `[start, end)` range is returned exactly and the viewer highlights that range

#### Scenario: Pattern exceeds the file

- **WHEN** the pattern is longer than the remaining snapshot
- **THEN** search terminates at EOF with no match using bounded fixed-chunk reads and O(P) pattern bookkeeping
