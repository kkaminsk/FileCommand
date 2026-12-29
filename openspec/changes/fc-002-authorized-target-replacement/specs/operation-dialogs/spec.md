## ADDED Requirements

### Requirement: Conflict Rename validates the requested alternate name

Choosing Rename in an overwrite-conflict dialog SHALL NOT directly authorize replacement of the requested alternate name. If that name exists and is not the source identity, the system SHALL present a conflict for it before mutation.

#### Scenario: Alternate name already exists

- **WHEN** copying `a.txt` over existing `a.txt` raises a conflict and the user chooses Rename to existing `other.txt`
- **THEN** `other.txt` remains unchanged and a new overwrite conflict names `other.txt`

#### Scenario: Alternate name is free

- **WHEN** the requested alternate name does not exist and still does not exist at landing
- **THEN** the source lands under that name without an additional prompt
