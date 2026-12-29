## ADDED Requirements

### Requirement: Slow storage never blocks the event loop after viewer open

The slow-storage responsiveness guarantee SHALL include viewer visible-window loading, line-navigation scans, hex rendering, text rendering, and End/Home positioning. Bounded read size SHALL NOT be treated as bounded latency.

#### Scenario: Delayed read latency is isolated from the UI

- **WHEN** a test read provider delays a viewer window or navigation reply by two seconds
- **THEN** input and unrelated redraws continue within 50 ms and the delayed result is applied only if still current
