## Context

`Runtime::viewer_source` currently gives input mapping and `views::render` direct access to `ByteSource`. Text frames read 64 KiB windows; hex frames read visible rows; Up/Down/End perform bounded scans. These reads are bounded in size but unbounded in latency.

## Decisions

**D1 — Rendering consumes data, never handles.** `views::render` receives an immutable `ViewerWindow` containing bytes, base offset, snapshot length, and request generation. It performs only decode/layout. No `ByteSource` or filesystem trait is available in rendering.

**D2 — Opened identity is shared by positioned readers.** The successful open handle moves into reference-counted positioned-read ownership. Workers use `seek_read`/`read_at`, which do not share a mutable cursor. Closing the viewer drops UI ownership, cancels outstanding generations, and releases each worker handle as its current OS call returns.

**D3 — Latest navigation wins.** Each viewer session has monotonically increasing read/navigation request IDs. A newer request sets the cancel flag for the old one and only the newest reply can change offsets or cache. Stale bytes are dropped.

**D4 — Last complete frame remains usable.** A pending window does not clear existing state or block keys. The cached frame plus a small `Reading…` indicator is drawn until the current reply arrives. F10 always closes immediately from the UI's perspective.

**D5 — Navigation scans use the same protocol.** Previous/next/last-page calculations run on workers with the same request IDs. Their replies feed `ViewerSetTop` only when current; visible-window loading then follows the normal cache path.
