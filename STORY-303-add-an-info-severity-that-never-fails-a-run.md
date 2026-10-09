# STORY-303 — Add an info severity that never fails a run

🟡 `draft` · [[story|Stories]] · 2026-10-05 · Jack Kaloger · edited 2026-10-05

> **Implements** [[RFC-067|RFC-067-consolidated-edge-table-for-the-document-dag]] Consolidated edge table for the document DAG 🟢
>
> **Related to** [[RFC-075|RFC-075-user-defined-hooks-external-commands-on-lazyspec-events]] User-defined hooks: external commands on lazyspec events 🔵

## Value

As a pack author, I want an `info` finding severity, so hooks and edges can surface advice that never fails a run.

## Acceptance Criteria

- AC1: `Severity` gains `Info` (`src/engine/config.rs:14`). `[[edges]] required` and hook findings accept `"info"`.
- AC2: An `info` finding never changes the exit code of `validate` or blocks a transition (`has_error` in `src/engine/pre_transition.rs`).
- AC3: Text output hides `info` unless `--warnings` is passed. `--json` always includes them, with `severity: "info"`.
- AC4: The TUI shows `info` findings in a distinct style; the settings editor offers it for edges.
- AC5: `config` edge commands (`src/cli/config.rs:1125`) accept `info`.

## Scope

### In Scope

- `Severity` and every exhaustive match on it: config, validation, hooks, `status`, `validate`, TUI settings (`src/tui/state/app.rs:166`).
- README hook protocol docs list the new value.

### Out of Scope

- A separate flag to show info only.
- Web view: removed by [[ADR-037|ADR-037-remove-web-view-tauri-app-and-agent-subsystem]].

## Notes

`--warnings` as the reveal flag keeps one verbosity axis. A dedicated `--info` is rejected until a second need appears.

---

## Relations

**Implements**

- 🟢 [[RFC-067|RFC-067-consolidated-edge-table-for-the-document-dag]] Consolidated edge table for the document DAG

**Related to**

- 🔵 [[RFC-075|RFC-075-user-defined-hooks-external-commands-on-lazyspec-events]] User-defined hooks: external commands on lazyspec events

<details><summary>Graph</summary>

```mermaid
graph LR
  RFC_067["RFC-067 Consolidated edge table for the document DAG"]
  RFC_075["RFC-075 User-defined hooks: external commands on lazyspec events"]
  STORY_303["STORY-303 Add an info severity that never fails a run"]
  STORY_303 -->|implements| RFC_067
  STORY_303 -->|related-to| RFC_075
  style STORY_303 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-303-add-an-info-severity-that-never-fails-a-run.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/stories/STORY-303-add-an-info-severity-that-never-fails-a-run.md) · mirror, do not edit here</sub>
