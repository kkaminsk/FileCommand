## ADDED Requirements

### Requirement: Partial terminal acquisition is rolled back

Terminal startup SHALL track every successful mutation from the first raw-mode transition through backend construction. If any later startup step fails, the system SHALL restore every acquired state in reverse order before returning the error.

#### Scenario: Backend construction fails after all terminal commands

- **WHEN** raw mode, alternate screen, cursor hiding, bracketed paste where applicable, and mouse capture have succeeded but ratatui backend construction fails
- **THEN** mouse capture and paste are released, the alternate screen is left, the cursor is shown, and raw mode is disabled

#### Scenario: An intermediate acquisition command fails

- **WHEN** alternate-screen entry and cursor hiding succeeded but mouse capture fails
- **THEN** only the previously acquired states are restored and no later state is treated as acquired

#### Scenario: Successful startup transfers ownership

- **WHEN** every acquisition step succeeds
- **THEN** acquisition rollback is disarmed and the existing `TerminalGuard` owns normal, suspend/resume, error, and panic restoration
