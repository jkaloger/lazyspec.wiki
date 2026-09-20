# ITERATION-335 — Init wizard talking face greeting

🟢 `complete` · [[iteration|Iterations]] · 2026-07-20 · Jack Kaloger · edited 2026-07-20
[[#cli|Tag-cli]]

> **Implements** [[STORY-231|STORY-231-cli-loading-face-operation-spinners-and-init-greeting]] CLI loading face: operation spinners and init greeting 🟢

# Iteration: Init wizard talking face greeting

## Objective

Talking full-box face greets interactive `init` (eyes/mouth cycle per word, rest happy); suppressed under `--json`/non-TTY.

## Satisfies

[[STORY-231|STORY-231-cli-loading-face-operation-spinners-and-init-greeting]] AC5 (talking greeting + guard), colour AC (`FrameColour`→ANSI).

## Context

- Story + AC: [[STORY-231|STORY-231-cli-loading-face-operation-spinners-and-init-greeting]]. Design: [[RFC-063|RFC-063-animated-spinner-and-mascot-system-for-cli-and-tui-loading-states]] §Design (CLI greeting); Houston `say` pattern. Point, don't restate.
- Foundation (consume): `src/spinners.rs` ([[ITERATION-332|ITERATION-332-spinner-framework-and-face-in-src-spinners-rs]]) — `full` frames + face glyph sets.
- Init flow (TOUCH): `src/cli/init.rs` `run_init_interactive` ~100; `write_project` ~91.
- Guard: `console::colors_enabled()` / `is_terminal()` (existing `src/cli/style.rs`).
- ANSI colour map: reuse [[ITERATION-334|ITERATION-334-cli-operation-spinner-via-indicatif-for-create-fetch-prune]] `FrameColour`→ANSI.

## Tasks

1. Hand-rolled `fn say(msg: &str)` in CLI (new; NOT indicatif): render full-box face, cycle eyes/mouth per word (`sleep` 75-200ms), redraw in place (crossterm cursor / reprint). Settle on the success/happy face.
2. Call at start of `run_init_interactive`; guard `stdout.is_terminal() && !json && colors_enabled()`.
3. `FrameColour`→ANSI reuse.

## Test Plan

- `init --json` and piped: assert no greeting emitted, no ESC.
- Manual TTY: greeting talks then rests.

## Notes / conventions

- Dictum 2: json/non-TTY → no output. Dictum 3: CLI-only.
- Greeting is bespoke animation (per-word), distinct from op steady-tick (334) — hand-rolled per RFC ADR.

## Out of scope

- Op spinners (334). TUI (333/336). Multi-message queue (single greeting only).

---

## Relations

**Implements**

- 🟢 [[STORY-231|STORY-231-cli-loading-face-operation-spinners-and-init-greeting]] CLI loading face: operation spinners and init greeting

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_335["ITERATION-335 Init wizard talking face greeting"]
  STORY_231["STORY-231 CLI loading face: operation spinners and init greeting"]
  ITERATION_335 -->|implements| STORY_231
  style ITERATION_335 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-335-init-wizard-talking-face-greeting.md](https://github.com/jkaloger/lazyspec/blob/2c56ed0b69d66e46b6caa0309f9434b4294d8ad0/docs/iterations/ITERATION-335-init-wizard-talking-face-greeting.md) · mirror, do not edit here</sub>
