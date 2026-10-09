# BUG-005 — CLI show --open does not whitespace-split viewer command

⚪ `fixed` · [[bug|BUGs]] · 2026-07-18 · unknown · edited 2026-07-18

## Summary

`viewer = "code -w"` in config works in the TUI but fails via `lazyspec show <id> --open`: the CLI treats the whole viewer string as one binary name.

## Reproduction

1. Set `viewer = "code -w"` (any viewer with args) in config.
2. `lazyspec show <id> --open` on a file-backed doc.
3. Fails: "failed to launch viewer 'code -w'".

## Expected

Viewer string split on whitespace — first token binary, rest args — matching TUI behaviour (src/tui/state/app.rs:312 splits).

## Actual

`spawn_open` (src/cli/show.rs:291) does `Command::new(&command).arg(&path)` with the unsplit string.

## Fix direction

Split viewer on whitespace in `spawn_open` (or in `plan_open` so the split is testable), same treatment $EDITOR got in the [[BUG-001|BUG-001-opening-editor-from-the-tui-stalls-30s-on-linux]] fix.

---

## Relations

**Related to**

- 🟢 [[ITERATION-315|ITERATION-315-cli-show-open-whitespace-splits-viewer-command]] CLI show --open whitespace-splits viewer command

<details><summary>Graph</summary>

```mermaid
graph LR
  BUG_005["BUG-005 CLI show --open does not whitespace-split viewer command"]
  ITERATION_315["ITERATION-315 CLI show --open whitespace-splits viewer command"]
  ITERATION_315 -->|related-to| BUG_005
  style BUG_005 stroke-width:3px
```

</details>

<sub>Source: [docs/bugs/BUG-005-cli-show-open-does-not-whitespace-split-viewer-command.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/bugs/BUG-005-cli-show-open-does-not-whitespace-split-viewer-command.md) · mirror, do not edit here</sub>
