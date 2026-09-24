# STORY-219 — Open documents in external viewers

🟢 `complete` · [[story|Stories]] · 2026-07-17 · agent · edited 2026-07-18

## Value

As a lazyspec user, I can open the selected document in an external viewer — a terminal viewer like `glow` for local docs, the browser for remote-store docs (github-issues → the issue page, milestones → the milestone page, filesystem → the blob on the default branch).

## Context

- No open-in-external mechanism exists anywhere: no opener dep, no keybind, no CLI subcommand. Only external spawns are $EDITOR (`run_editor`, `src/tui/infra/event_loop.rs:49-65`) and agent commands.
- URL derivation already exists: `src/engine/github_url.rs` (`github_url` + `resolve_repo_coords`) resolves deep links for github-issues/milestones/filesystem; web view already consumes it (`src/web/routes.rs:364-379`). GitRef/ClickUp currently return `None`.

## Acceptance Criteria

- AC1: TUI keybind opens the selected doc externally: browser URL when `github_url` resolves one, else a configured viewer command (e.g. `[tui] viewer = \"glow\"`) on the doc's file, terminal suspend/resume mirroring `run_editor`.
- AC2: CLI parity: `lazyspec show <id> --open` (or equivalent) does the same resolution, with `--json` printing the resolved target instead of spawning.
- AC3: browser launch works cross-platform (macOS `open`, Linux `xdg-open`).
- AC4: stores with no web URL (git-ref, clickup for now) fall back to the viewer command; no panic, clear message when neither resolves.
- AC5: README documents keybind, config, and flag; keybind table updated.

## Out of scope

ClickUp/git-ref web URL derivation; embedded rendering inside the TUI.

---

## Relations

**Implemented by** — 4/4 complete

- 🟢 [[ITERATION-305|ITERATION-305-open-target-resolution-and-show-open]] Open-target resolution and show --open
- 🟢 [[ITERATION-306|ITERATION-306-tui-open-external-keybind]] TUI open-external keybind
- 🟢 [[ITERATION-314|ITERATION-314-show-open-json-emits-json-ambiguous-id-error]] show --open --json emits JSON ambiguous_id error
- 🟢 [[ITERATION-315|ITERATION-315-cli-show-open-whitespace-splits-viewer-command]] CLI show --open whitespace-splits viewer command

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_305["ITERATION-305 Open-target resolution and show --open"]
  ITERATION_306["ITERATION-306 TUI open-external keybind"]
  ITERATION_314["ITERATION-314 show --open --json emits JSON ambiguous_id error"]
  ITERATION_315["ITERATION-315 CLI show --open whitespace-splits viewer command"]
  STORY_219["STORY-219 Open documents in external viewers"]
  ITERATION_305 -->|implements| STORY_219
  ITERATION_306 -->|implements| STORY_219
  ITERATION_314 -->|implements| STORY_219
  ITERATION_315 -->|implements| STORY_219
  style STORY_219 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-219-open-documents-in-external-viewers.md](https://github.com/jkaloger/lazyspec/blob/a3fd60553ae44b2ee57387e0cb922c9a43246b86/docs/stories/STORY-219-open-documents-in-external-viewers.md) · mirror, do not edit here</sub>
