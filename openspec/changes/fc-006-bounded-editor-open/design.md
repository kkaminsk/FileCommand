## Decisions

**D1 — One handle, one bounded stream.** Open the file, inspect that handle's metadata for the fast TooLarge path, then read through `Read::take(EDITOR_MAX_BYTES)` into a bounded buffer. The read result, not the earlier metadata, is authoritative for the cap.

**D2 — Cap means redirect.** A valid stream longer than or equal to 10 MiB is redirected to the viewer. Implementation may use a bounded `cap + 1` detection buffer only if it can prove peak allocation remains tightly bounded; the public contract is a 10 MiB editable buffer.

**D3 — Concurrent change is not corruption.** Shrinking yields a shorter valid snapshot and normal classification. Growing stops at the cap and redirects. I/O errors retain their path and raw OS context.

**D4 — Testing uses a reader seam.** A fake reports small metadata and yields oversized/chunked content, making the old metadata-to-read race deterministic without a timing-sensitive real-file loop.
