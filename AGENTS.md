# AGENTS.md — stack-renamer.lrplugin (Lightroom Classic Lua Plugin)
Standalone Lightroom plugin, plain Lua SDK 8.0; mirrors sibling `portal.reisinger.pictures/admin.lrplugin` conventions but never shares code/files. Read `README.md` for user workflow/dialog/token table (German UI), `AGENTS.todo.md` for open points + manual checklist, and `docs/agents/naming-pattern.md` when changing token parsing or dialog settings.

## Scope
Renames folder/selection **stack-consistently** (one base name per stack, only extension differs); any stack size; **unstacked = stack of size 1**.

## Key Files
| File | Role |
|------|------|
| `Info.lua` | Manifest (`LrSdkVersion`, version, `LrExportMenuItems` → File → Plug-in Extras) |
| `RenameStacks.lua` | Entry: **executed directly by Lightroom** (no returned function), starts async task at load |
| `RenameCore.lua` | read selection → group stacks → sort → preview → rename |
| `RenameDialog.lua` | `LrView` dialog: settings + preview/confirm |
| `Utils.lua` | token parser, date formatting, stack-grouping key, collision check |
| `AGENTS.todo.md` | Open tasks/points (owned by Build Agent) |

## Lua Conventions
* Lua 5.1/SDK 8.0: `import 'LrXxx'` SDK, `require "Xxx"` local. Entry modules (like sibling `SelectionManager.lua`) run **directly** at load: call `LrTasks.startAsyncTask(...)` themselves, do **NOT** `return function() ... end`. Catalog writes inside `catalog:withWriteAccessDo(..., function() ... end)`.
* **Language:** code/comments/commits English; UI strings German.

## Build-Agent Rule (STRICT — Orchestration only)
Flow centrally in skill `build-verify` (repo `agents-skills`, `.agents/rules/build-verify.md`): pull first, orchestration only, independent verifier, commit after *every* verify round regardless of verdict, amend on redo, push + CI watch. Applies unchanged; this file defines only *what* must be green (next section).

## Definition of Done / Verification
* Only automatable check: **Lua syntax** (`luac -p`); functional verification requires Lightroom Classic — rename/sidecar/grouping/undo MUST be checked manually there and listed in `AGENTS.todo.md`.
* **After any file change inside `.lrplugin`** (delete/restore/rename/new script in `Info.lua`): **quit and restart Lightroom Classic completely** (closing window insufficient); else File → Plug-in Manager → remove + re-add.
* One `withWriteAccessDo` block per run → single Undo step.

## Naming Pattern Spec
Default `{date}_{custom}_{seq}` (dialog-editable; `{date}`/`<fmt>` via `LrDate.timeToUserFormat`, `{custom}` shared by all stacks, `{seq}` per-stack zero-padded configurable width/start — detail `docs/agents/naming-pattern.md`). **Extension preserved automatically per file** (Lightroom appends it); NOT part of pattern.

## CodeGraph
If `.codegraph/` exists use it (MCP `codegraph_explore`/CLI `codegraph explore`) instead of grep+Read; without it use built-in tools and never run `codegraph init` yourself. `.githooks/pre-commit` (`codegraph sync -q`, fails open, never blocking); activate once per clone: `git config core.hooksPath .githooks`.

## Rules only, no decisions
Rules only for any work here; decisions/history to `README.md`/project docs (no `docs/`/`features/` contract tree here — only `docs/agents/` detail), open points to `AGENTS.todo.md`, finished work to git history.

## Gates
Regeln dieser Ebene. Was nur ein Verzeichnis betrifft, gehört in die `AGENTS.md` **dieses** Verzeichnisses — sie wird geladen, wenn eine Datei daraus gelesen wird.
Ein Plan in `docs/plans/` beginnt mit `**Status:** Plan | In Arbeit | Done | Empfehlung, nicht implementiert`.
Die kanonischen Agent-Regeln laufen über `ratchet` (Preset `agent-rules`, `.github/workflows/agent-gates.yml`): `ratchet check` vor jedem Commit und in der CI.
