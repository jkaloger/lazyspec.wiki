# ITERATION-336 — TUI header sync and push face

🟢 `complete` · [[iteration|Iterations]] · 2026-07-20 · Jack Kaloger · edited 2026-07-20
[[#tui|Tag-tui]]

> **Implements** [[STORY-230|STORY-230-tui-loading-face-create-overlay-and-sync-header]] TUI loading face: create overlay and sync header 🟢

# Iteration: TUI header sync and push face

## Objective

Compact face top-right reflecting GitHub poll/push: loading while in flight, brief success, then idle.

## Satisfies

[[STORY-230|STORY-230-tui-loading-face-create-overlay-and-sync-header]] AC4 (poll/push loading face), AC5 (idle/success static, no churn), colour AC.

## Context

- Story + AC: [[STORY-230|STORY-230-tui-loading-face-create-overlay-and-sync-header]]. Design: [[RFC-063|RFC-063-animated-spinner-and-mascot-system-for-cli-and-tui-loading-states]] §Design (TUI). Point, don't restate.
- Foundation (consume): `src/spinners.rs` ([[ITERATION-332|ITERATION-332-spinner-framework-and-face-in-src-spinners-rs]]) — `spinner("face").compact(state, idx)`.
- Header render (TOUCH): `src/tui/views.rs:150-180` (`right_spans`); existing `sync_indicator_text:45-63`.
- Flags (READ/surface): `gh_push_in_flight` (used views.rs:165); `refresh_in_flight` `AtomicBool` `event_loop.rs:813`; `last_sync` set `event_loop.rs:564`.
- Clock: `loop_count` (`event_loop.rs:751`).
- Colour helper: reuse `FrameColour`→`Style` from [[ITERATION-333|ITERATION-333-tui-create-overlay-loading-face]].

## Tasks

1. Surface `refresh_in_flight` onto `App` (mirror `AtomicBool`→`bool` each loop iteration, or hold the `Arc` and read in view).
2. `views.rs` `right_spans`: derive `SpinnerState` — `Loading` if `refresh_in_flight || gh_push_in_flight`; `Success` if within N ms of `last_sync`; else `Idle`. Render `spinner("face").compact(state, idx)`.
3. Idx used only for `Loading`; `Idle`/`Success` are static frames — cheap match, no per-tick recompute.
4. Keep/relocate `sync_indicator_text` wording beside the face (face = activity, text = "synced Ns ago").

## Test Plan

- Unit: state-selection given (`refresh_in_flight`, `gh_push_in_flight`, `last_sync`) → `SpinnerState`.
- Manual TUI: trigger poll/push → loading face; on complete → brief success → idle.

## Notes / conventions

- Dictum 3: TUI-only. Dictum 6: reuse 332/333 helpers.
- Depends on [[ITERATION-333|ITERATION-333-tui-create-overlay-loading-face]] for the `Style` mapper (land 333 first).

## Out of scope

- Create overlay (333). CLI (334/335). Reworking sync polling itself.

---

## Relations

**Implements**

- 🟢 [[STORY-230|STORY-230-tui-loading-face-create-overlay-and-sync-header]] TUI loading face: create overlay and sync header

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_336["ITERATION-336 TUI header sync and push face"]
  STORY_230["STORY-230 TUI loading face: create overlay and sync header"]
  ITERATION_336 -->|implements| STORY_230
  style ITERATION_336 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-336-tui-header-sync-and-push-face.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/iterations/ITERATION-336-tui-header-sync-and-push-face.md) · mirror, do not edit here</sub>
