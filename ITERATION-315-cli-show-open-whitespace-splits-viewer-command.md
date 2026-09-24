# ITERATION-315 — CLI show --open whitespace-splits viewer command

🟢 `complete` · [[iteration|Iterations]] · 2026-07-18 · unknown · edited 2026-07-18

> **Implements** [[STORY-219|STORY-219-open-documents-in-external-viewers]] Open documents in external viewers 🟢
>
> **Related to** [[BUG-005|BUG-005-cli-show-open-does-not-whitespace-split-viewer-command]] CLI show --open does not whitespace-split viewer command ⚪

## Objective

`show <id> --open` whitespace-splits viewer string (first token = binary, rest = args), matching TUI. Fixes [[BUG-005|BUG-005-cli-show-open-does-not-whitespace-split-viewer-command]].

## Satisfies

[[BUG-005|BUG-005-cli-show-open-does-not-whitespace-split-viewer-command]] (defect under [[STORY-219|STORY-219-open-documents-in-external-viewers]], AC1/AC4 viewer-command path).

## Context

- Layer: CLI only (src/cli).
- Bug: `spawn_open` (src/cli/show.rs:291) does `Command::new(&command).arg(&path)` on unsplit string → `viewer = "code -w"` fails "failed to launch viewer code -w".
- Reference impl: TUI splits on whitespace at src/tui/state/app.rs:312. Same treatment $EDITOR got in [[BUG-001|BUG-001-opening-editor-from-the-tui-stalls-30s-on-linux]] fix.
- Testability: prefer doing the split in `plan_open` (returns binary + args, unit-testable) rather than inside `spawn_open`.

## Tasks

1. Test-first: unit test on `plan_open` — `viewer = "code -w"` → binary `code`, args `["-w", <path>]`; single-token `viewer = "glow"` → binary `glow`, args `[<path>]`; empty/whitespace viewer → clear error, no panic.
2. Move whitespace split into `plan_open`: first token binary, remaining tokens args, doc path appended last.
3. `spawn_open` (show.rs:291) consumes plan: `Command::new(binary).args(args)`; drop unsplit `Command::new(&command)`.

## Out of scope

- Browser-URL open path ([[BUG-004|BUG-004-show-open-json-prints-human-text-on-ambiguous-id-instead-of-json-error]] sibling handles JSON; URL resolution owned by [[STORY-219|STORY-219-open-documents-in-external-viewers]] base).
- Shell-quoting/escaping beyond whitespace split (parity w/ TUI split only).

## Principles/conventions

- CLAUDE.md: CLI/TUI parity — mirror TUI app.rs:312 split semantics exactly.

## Verification

`viewer = "code -w"` + `show <id> --open` launches `code -w <path>`. `cargo test`.

---

## Relations

**Implements**

- 🟢 [[STORY-219|STORY-219-open-documents-in-external-viewers]] Open documents in external viewers

**Related to**

- ⚪ [[BUG-005|BUG-005-cli-show-open-does-not-whitespace-split-viewer-command]] CLI show --open does not whitespace-split viewer command

<details><summary>Graph</summary>

```mermaid
graph LR
  BUG_005["BUG-005 CLI show --open does not whitespace-split viewer command"]
  ITERATION_315["ITERATION-315 CLI show --open whitespace-splits viewer command"]
  STORY_219["STORY-219 Open documents in external viewers"]
  ITERATION_315 -->|implements| STORY_219
  ITERATION_315 -->|related-to| BUG_005
  style ITERATION_315 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-315-cli-show-open-whitespace-splits-viewer-command.md](https://github.com/jkaloger/lazyspec/blob/f7cf3546d1360fbc512ae89a9b636d09f4ad2493/docs/iterations/ITERATION-315-cli-show-open-whitespace-splits-viewer-command.md) · mirror, do not edit here</sub>
