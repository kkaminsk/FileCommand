## Decisions

**D1 — Rollback begins before raw mode.** A small acquisition guard exists before `enable_raw_mode`. Each successful step updates its acquired-state record; Drop restores those states in reverse order if construction has not completed.

**D2 — No double restoration after success.** Once the ratatui terminal is constructed, ownership transfers to `TerminalGuard` and the acquisition guard is disarmed. Existing suspend/resume, Drop, and UI-thread panic-hook ordering remain the production restoration paths.

**D3 — Restoration is best-effort and complete.** A failing rollback step does not prevent later restoration steps. The original acquisition error is preserved; restoration errors may be logged through the existing opt-in diagnostic path without replacing it.

**D4 — Every prefix is testable.** Injected closures model raw mode, alternate screen/cursor, bracketed paste, mouse capture, and backend construction. Tests fail at each step and assert the exact reverse sequence for all earlier successful steps.
