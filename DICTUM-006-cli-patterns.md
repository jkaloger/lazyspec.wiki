# DICTUM-006 — CLI Patterns

🟢 `accepted` · [[dictum|Dicta]] · 2026-03-29 · jack · edited 2026-09-07
[[#cli|Tag-cli]] [[#patterns|Tag-patterns]]

## Command Structure

- Every command gets its own module under `cli/`. Examples: `cli/show.rs`, `cli/validate.rs`
- Each module exports a `run()` function. If the command supports `--json`, it also exports `run_json()` or handles the flag internally
- Use clap derive macros for argument definitions. Keep the `Commands` enum in `cli.rs` as the single dispatch point
- `main.rs` does wiring only: parse args, load store, match command, call `run()`. No logic lives there

## JSON Output

- Every command that produces output must support `--json` for agent consumption. Agents are first-class consumers
- JSON output schemas should be consistent across commands. Use the serialization patterns in `cli/json.rs`; don't invent per-command JSON shapes

## Output & Errors

- Output formatting goes through `cli/style.rs`. Don't inline ANSI codes in command modules
- Errors surface to the user as human-readable messages. Don't print raw `Debug` output. `anyhow` context messages should be written for the person reading them

## ID Resolution

- Document ID arguments should go through the existing resolution/fuzzy matching. Don't hand-roll ID parsing in individual commands

---

<sub>Source: [docs/convention/DICTUM-006-cli-patterns.md](https://github.com/jkaloger/lazyspec/blob/f7cf3546d1360fbc512ae89a9b636d09f4ad2493/docs/convention/DICTUM-006-cli-patterns.md) · mirror, do not edit here</sub>
