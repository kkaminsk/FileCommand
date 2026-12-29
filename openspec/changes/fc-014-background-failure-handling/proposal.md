## Why

FC-014 found panic-on-failure `std::thread::spawn` in general workers, git queries/timeouts, and file jobs. It also found config/history writer sends that silently ignore disconnection. Resource exhaustion can terminate the app, and a dead writer can make persistence silently disappear.

## What Changes

- Replace every production `thread::spawn` with `thread::Builder::spawn` and explicit `io::Result` handling.
- Balance worker-gauge tokens and slot state on spawn failure, and deliver each subsystem's existing defined failure reply so Reading, Saving, progress, and prompts always terminate.
- Make file-job spawn failure produce a cancelled job outcome with an internal-error summary and panel refresh.
- Return writer submission results; on disconnection, log once and surface a concise persistence-degraded status instead of dropping every later update silently.
- Keep panic containment for panics that occur after a worker successfully starts.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `application-shell`: worker creation and background-writer failures SHALL produce typed terminal outcomes without UI panic or stuck pending state.

## Impact

- `crates/filecommand-tui/src/worker.rs`: generic spawn helper, git slot/runner/timeout, and `spawn_job` result handling.
- `crates/filecommand-tui/src/app.rs`: effect-level fallback replies and persistence health reporting.
- `crates/filecommand-tui/src/config_writer.rs` and `history_writer.rs`: submission result/health behavior.
- Core command/state types only for a shared persistence-degraded status if needed.
- Injected spawner/channel tests; no dependency or persisted-format changes.
