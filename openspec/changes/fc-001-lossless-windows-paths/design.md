## Context

`fs_ops::path::to_extended_path` currently converts an entire path to a lossy Unicode string before adding `\\?\` or `\\?\UNC\`. `listing::to_long_path` and clipboard normalization repeat variants of that approach, and copy partial names are based on a lossy final component. The panel retains native `OsString` names, so corruption occurs at the operational boundary rather than during enumeration.

## Decisions

**D1 — Native path transformation only.** Prefix operations use Windows-wide code units or native `OsString` composition and return a path whose non-prefix code units are exactly equal to the input. Lexical `.`/`..` processing remains component-based and does not resolve reparse points.

**D2 — One shared abstraction.** Filesystem jobs, listing, durable writes, editor/viewer opens, process working directories, and clipboard prefix removal reuse the same lossless primitives. A separate display conversion is permitted only after the operational path has been consumed.

**D3 — Native partial names.** Temporary names append their suffix to the native target name. If shortening is needed, it operates on UTF-16 code units, does not split a valid surrogate pair, and preserves unpaired surrogates. Exclusive creation remains the collision control.

**D4 — Display ambiguity is acknowledged.** Two names may render identically after lossy display conversion. That is not license to conflate them operationally; tests use raw native names and file identities for assertions.

## Risks / Trade-offs

- Windows-only fixtures need Win32/Rust construction of ill-formed UTF-16 names; non-Windows tests continue to exercise their native arbitrary-byte paths.
- Component shortening is slightly more complex than `String::pop`, but is required to avoid changing identity or producing invalid components.
- A shared helper touches several subsystems, so the complete workspace and real-filesystem suites are required verification.
