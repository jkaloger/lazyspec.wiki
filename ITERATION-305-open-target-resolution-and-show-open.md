# ITERATION-305 — Open-target resolution and show --open

🟢 `complete` · [[iteration|Iterations]] · 2026-07-17 · agent · edited 2026-07-17

> **Implements** [[STORY-219|STORY-219-open-documents-in-external-viewers]] Open documents in external viewers 🟢
>
> **Blocks** [[ITERATION-306|ITERATION-306-tui-open-external-keybind]] TUI open-external keybind 🟢

## Objective

Engine open-target resolution + `show --open`. URL for web-backed docs, file path otherwise.

## Satisfies

[[STORY-219|STORY-219-open-documents-in-external-viewers]] AC2, AC3 (CLI half), AC4.

## Context

- URL infra exists: `src/engine/github_url.rs:121-166` (`github_url`), `:70-93` (`resolve_repo_coords`); web view consumer `src/web/routes.rs:364-379`
- GitRef/ClickUp → `None` (`github_url.rs:164`)
- No opener dep yet

## Tasks

1. `engine::ops`: `resolve_open_target(doc) -> OpenTarget { Url(String) | File(PathBuf) }` — `github_url` first, else doc path.
2. `show --open`: spawn browser on Url (macOS `open`, Linux `xdg-open`), viewer cmd from `[tui] viewer` config on File; no viewer configured + no URL → clear error.
3. `show --open --json`: print resolved target, no spawn.
4. Config: `viewer` field in `UiConfig`, round-trip, `config --json`.
5. README: flag + config. Tests: resolution per backend, json output. `cargo test`.

## Out of scope

TUI keybind (next iteration). ClickUp/git-ref URLs.

## Verification

`cargo test`. Manual: `show STORY-X --open` (fs doc → blob URL or viewer), `--json` prints target.

---

## Relations

**Blocks**

- 🟢 [[ITERATION-306|ITERATION-306-tui-open-external-keybind]] TUI open-external keybind

**Implements**

- 🟢 [[STORY-219|STORY-219-open-documents-in-external-viewers]] Open documents in external viewers

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_305["ITERATION-305 Open-target resolution and show --open"]
  ITERATION_306["ITERATION-306 TUI open-external keybind"]
  STORY_219["STORY-219 Open documents in external viewers"]
  ITERATION_305 -->|implements| STORY_219
  ITERATION_305 -->|blocks| ITERATION_306
  style ITERATION_305 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-305-open-target-resolution-and-show-open.md](https://github.com/jkaloger/lazyspec/blob/a6983d9cb6cbf9c5c2a647cfca0703ff0b38da8b/docs/iterations/ITERATION-305-open-target-resolution-and-show-open.md) · mirror, do not edit here</sub>
