# ITERATION-306 — TUI open-external keybind

🟢 `complete` · [[iteration|Iterations]] · 2026-07-17 · agent · edited 2026-07-17

> **Implements** [[STORY-219|STORY-219-open-documents-in-external-viewers]] Open documents in external viewers 🟢

## Objective

TUI keybind opens selected doc externally (browser or viewer cmd).

## Satisfies

[[STORY-219|STORY-219-open-documents-in-external-viewers]] AC1, AC3 (TUI half), AC4, AC5.

## Context

- Depends: open-target resolution iteration (engine::ops `resolve_open_target`)
- Spawn pattern: `run_editor` (`src/tui/infra/event_loop.rs:49-65` — suspend/resume terminal)
- Keybinds: `src/tui/views/keys.rs` (doc-view keys ~533-537)

## Tasks

1. Keybind (`o`) on selected doc → `resolve_open_target`.
2. Url → detached browser spawn (no terminal suspend). File → viewer cmd w/ suspend/resume à la `run_editor`; viewer arg whitespace-split.
3. Neither resolves → status-line message, no panic.
4. README keybind table + help overlay.
5. Tests: key routes to request, target dispatch. `cargo test`.

## Out of scope

Embedded rendering. Web view (already links out).

## Verification

`cargo test`. Manual TUI: `o` on fs doc → glow; on github-issues doc → browser.

---

## Relations

**Blocked by**

- 🟢 [[ITERATION-305|ITERATION-305-open-target-resolution-and-show-open]] Open-target resolution and show --open

**Implements**

- 🟢 [[STORY-219|STORY-219-open-documents-in-external-viewers]] Open documents in external viewers

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_305["ITERATION-305 Open-target resolution and show --open"]
  ITERATION_306["ITERATION-306 TUI open-external keybind"]
  STORY_219["STORY-219 Open documents in external viewers"]
  ITERATION_306 -->|implements| STORY_219
  ITERATION_305 -->|blocks| ITERATION_306
  style ITERATION_306 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-306-tui-open-external-keybind.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/iterations/ITERATION-306-tui-open-external-keybind.md) · mirror, do not edit here</sub>
