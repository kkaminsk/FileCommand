## ADDED Requirements

### Requirement: Cleanup warnings are separate summary rows

The end-of-job summary SHALL retain the original skipped/failed item and display cleanup failures as separate warnings grouped with other warnings. Each row SHALL name its own full path and reason.

#### Scenario: Compound failure summary

- **WHEN** a source copy fails and its destination partial cannot be removed
- **THEN** the summary has one source operation row and one destination-partial cleanup warning, with counts reflecting one skipped item and one warning
