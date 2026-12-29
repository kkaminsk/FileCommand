## Decisions

**D1 — Spawn failure is an ordinary error.** `Builder::spawn` returns the OS error. The generic helper logs it and invokes the subsystem's failure callback with the same internal-error shape used for a contained panic; it never unwinds the UI thread.

**D2 — Ownership is balanced on every path.** The caller-created `WorkerToken` is either moved into the started thread or dropped on failure. Git `running`/pending state is cleared or failed under its lock, and a queued request cannot leave the slot permanently busy.

**D3 — Every operation gets its terminal reply.** Listing spawn failure becomes `ListingFailed`; viewer/editor opens and saves become their failure replies; path probes return a typed error rather than false Missing where the API permits; jobs become `JobDone(Cancelled)` with an internal-error skipped item. No indicator remains pending.

**D4 — Writer disconnection is sticky and reported once.** `submit` returns a typed disconnected result. Runtime marks that persistence channel degraded, emits one log/status event, and avoids repeated error spam. In-memory theme/split/history behavior continues.

**D5 — Test at the spawn seam.** A fake spawner returns errors before thread ownership transfers, making resource-failure behavior deterministic without exhausting the host.
