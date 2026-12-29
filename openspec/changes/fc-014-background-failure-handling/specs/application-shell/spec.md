## ADDED Requirements

### Requirement: Worker creation failure produces a terminal outcome

Failure to create any background worker SHALL be handled as a typed operating-system error. The application SHALL NOT panic, and every affected operation SHALL leave its pending state through its defined success/failure/cancellation protocol.

#### Scenario: Listing worker cannot start

- **WHEN** the operating system refuses a directory-listing thread
- **THEN** the panel leaves `Reading…`, shows an actionable internal/OS error, and can be retried

#### Scenario: Job worker cannot start

- **WHEN** a file-operation thread cannot be created after the progress phase begins
- **THEN** the job ends as cancelled with an internal-error summary, affected panels refresh, and another job can be started

#### Scenario: Gauge and git slot remain balanced

- **WHEN** a worker creation fails before token/thread ownership transfers
- **THEN** the live-worker count and git slot return to idle and later requests can run

### Requirement: Persistence writer disconnection is visible once

A failed config/history writer submission SHALL mark that channel degraded and produce one concise status and diagnostic event. Later submissions SHALL NOT silently pretend persistence is healthy or emit an error storm.

#### Scenario: History writer disconnects

- **WHEN** the history writer thread is gone and a navigation submits a snapshot
- **THEN** the session continues in memory, the user/log is informed once that history persistence is degraded, and no pending indicator remains
