## ADDED Requirements

### Requirement: Editor header metadata is cached

Encoded byte length and modified status SHALL be maintained as cached editor metadata. Rendering SHALL NOT serialize the document or compare the full buffer to compute either value.

#### Scenario: Near-cap document redraw

- **WHEN** a 10 MiB document is redrawn without an edit
- **THEN** header rendering performs O(1) metadata reads and no whole-file allocation or comparison

#### Scenario: Cached length matches save

- **WHEN** any edit, undo, BOM/line-ending state, or save is applied
- **THEN** the cached byte length equals the byte length of the content that F2 writes

### Requirement: Single-level undo uses a defined text-entry batch

A continuous run of text-entry commands SHALL form one undo batch. Caret movement, selection/mark, search/replace, save, and other non-text commands SHALL close the batch. Exactly one prior snapshot SHALL be retained and consumed by undo.

#### Scenario: Typing run is undone once

- **WHEN** the user types several characters consecutively and invokes undo
- **THEN** the buffer returns to the state before that typing run and a second consecutive undo does nothing

#### Scenario: Caret movement starts a new batch

- **WHEN** the user types, moves the caret, types again, and invokes undo
- **THEN** only the second typing run is reverted

### Requirement: Modified state reconciles at edit boundaries

The modified indicator SHALL provisionally show unsaved work during an edit batch and SHALL be exact at every batch boundary and successful save.

#### Scenario: User restores original content manually

- **WHEN** edits return the buffer to its saved content and the current batch closes
- **THEN** the cached modified state is false without requiring a save
