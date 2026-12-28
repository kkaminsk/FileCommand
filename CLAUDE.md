# CLAUDE.md

## Project

FileCommand is a keyboard-driven, dual-panel file manager for the terminal, written in Rust (ratatui + crossterm). It recreates the Norton Commander 5.5 look and workflow with a small set of modern extras. Windows-first; cross-platform builds are best-effort.

The full application specification lives at `docs/superpowers/specs/2026-08-06-filecommand-design.md`. Milestones M1–M5 are implemented in `crates/filecommand-core` (state/reducer, no UI deps) and `crates/filecommand-tui` (rendering); the OpenSpec specs under `openspec/specs/` are the source of truth for current behavior. `installer/` holds the WiX (v4/v5) MSI + Burn bootstrapper packaging (`installer/README.md` has build steps and scope semantics); see the [`windows-installer` capability spec](openspec/changes/wix-installer/specs/windows-installer/spec.md) for its behavior.

## Git workflow (strict)

- **Nothing goes to `main` without explicit user confirmation.** No exceptions. Changes reach `main` via pull request, and a PR is created or merged only after the user gives the go-ahead.
- **Never edit on `main`.** All work — every edit, of any kind — happens on a branch.
- **`Spec` branch** — application specification and research (spec documents, research notes/images). OpenSpec proposals may be drafted here.
- **OpenSpec proposals** — authored with the OpenSpec CLI (`openspec/` directory, once initialized). Proposals can be created on the `Spec` branch, but they must be merged to `main` before any implementation branch for them is created.
- **Implementation branches** — named `build/<batch-name>`, always branched off `main`, and implement one or more approved OpenSpec proposals.
- **Ultracode** — the user may invoke "ultracode" to build a batch of proposals. That is expected; the batch is built on its `build/` branch off `main` like any other implementation work.

In short: research and proposals flow through `Spec` → `main` (PR, user-confirmed); implementation flows through `build/<batch-name>` off `main` → `main` (PR, user-confirmed).

<!-- gitnexus:start -->
# GitNexus — Code Intelligence

This project is indexed by GitNexus as **FileCommand** (11165 symbols, 26300 relationships, 463 execution flows).

> Index stale? Run `node .gitnexus/run.cjs analyze --index-only` from the project root — it auto-selects an available runner. No `.gitnexus/run.cjs` yet? Bootstrap with `npx`, `bunx`, or `pnpm dlx` — e.g. `bunx gitnexus@latest analyze` (npm 11 npx crash; #1939).

## Always Do

- **MUST run impact before editing.** Use `impact({target: "symbolName", direction: "upstream"})` or `node .gitnexus/run.cjs impact "symbolName" --direction upstream --repo .`; report callers, processes, and risk. Never substitute grep for graph analysis.
- **MUST analyze graph changes before committing.** Use `detect_changes({scope: "all"})` (MCP) or `node .gitnexus/run.cjs detect-changes --scope all --repo .` (CLI fallback). `partial: true` or `truncated: true` is not a clean check — a zero means unseen, not unaffected; re-run it. For regression review: `detect_changes({scope: "compare", base_ref: "main"})` or `node .gitnexus/run.cjs detect-changes --scope compare --base-ref "main" --repo .`.
- MUST warn on HIGH/CRITICAL `risk` pre-edit; never use `riskSharedAxes` to waive a HIGH/CRITICAL `risk` warning. Compare File/symbol: MCP File omits axes; Graph-RAG expands File.
- **MUST treat `risk: UNKNOWN` as unresolved, not as low.** An empty caller set is not evidence the symbol is unused — it can also mean the callers are not resolvable by the index (plain-object property access, dynamic dispatch, cross-language calls). `impact` pairs `UNKNOWN` with a `riskNote` saying so. Confirm with a text search before treating the symbol as safe to change or delete; do not proceed on the strength of a zero.
- **MUST use `query({search_query: "concept"})` for concepts/flows, `context({name: "symbolName"})` for a named symbol, or `impact` for blast radius, on read-only callers, dependencies, imports, or execution flow.** Graph first; text search only for empty/`UNKNOWN`/literals.
- For security review, `explain({target: "fileOrSymbol"})` lists taint findings (source→sink flows; needs `analyze --pdg`).

## Never Do

- NEVER edit a function, class, or method before MCP/CLI impact analysis.
- NEVER ignore HIGH or CRITICAL risk warnings from impact analysis, and never read `UNKNOWN` as an all-clear — it means the walk could not answer, which is the one verdict that requires confirming by other means.
- NEVER rename symbols with find-and-replace — use `rename` which understands the call graph.
- NEVER commit before MCP/CLI graph change analysis.

## Resources

| Resource | Use for |
| --- | --- |
| `gitnexus://repo/FileCommand/context` | Codebase overview, check index freshness |
| `gitnexus://repo/FileCommand/clusters` | All functional areas |
| `gitnexus://repo/FileCommand/processes` | All execution flows |
| `gitnexus://repo/FileCommand/process/{name}` | Step-by-step execution trace |

## CLI

| Task | Read this skill file |
| --- | --- |
| Understand architecture / "How does X work?" | `.claude/skills/gitnexus-exploring/SKILL.md` |
| Blast radius / "What breaks if I change X?" | `.claude/skills/gitnexus-impact-analysis/SKILL.md` |
| Trace bugs / "Why is X failing?" | `.claude/skills/gitnexus-debugging/SKILL.md` |
| Rename / extract / split / refactor | `.claude/skills/gitnexus-refactoring/SKILL.md` |
| Tools, resources, schema reference | `.claude/skills/gitnexus-guide/SKILL.md` |
| Index, status, clean, wiki CLI commands | `.claude/skills/gitnexus-cli/SKILL.md` |

<!-- gitnexus:end -->
