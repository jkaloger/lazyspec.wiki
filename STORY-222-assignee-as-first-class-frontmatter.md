# STORY-222 — Assignee as first-class frontmatter

🟢 `complete` · [[story|Stories]] · 2026-07-18 · unknown · edited 2026-07-18

> **Related to** [[RFC-049|RFC-049-extensible-frontmatter-attributes-tui-sort-heuristics-and-decomposition-grouping]] Extensible frontmatter attributes, TUI sort heuristics, and decomposition grouping 🟢

## Value

As a lazyspec user on a team, I see who owns any document — assignee is a first-class frontmatter field on every doc, inherited from the remote on GitHub-issues/ClickUp-backed types and set directly on filesystem/git-ref types — so ownership is visible without opening the remote tool.

## Acceptance Criteria

- AC1: `assignee` is a first-class frontmatter field (like status/tags), parsed and serialized on all stores; surfaced in `show --json` and `status --json`.
- AC2: filesystem/git-ref: settable via CLI (`update <id> --assignee <name>`), never by hand-editing.
- AC3: github-issues-backed docs inherit the issue's assignee on sync; clickup-backed docs inherit the task's assignee. Remote is source of truth for those stores.
- AC4: setting assignee via lazyspec on a remote-backed doc writes through to the remote (same write-through model as body/status).
- AC5: TUI, web view, and CLI all display assignee (list column and detail view) — feature parity across the three surfaces.
- AC6: docs without an assignee stay valid — field optional, absent from frontmatter when unset.

## Out of scope

- Assignee-based filtering/queries (later slice).
- Multi-assignee (single assignee first; ClickUp multi-assign maps to first or is deferred).
- User identity mapping between github/clickup/git identities.

---

## Relations

**Implemented by** — 3/3 complete

- 🟢 [[ITERATION-320|ITERATION-320-assignee-core-field-engine-stores-update-flag-json]] Assignee core field: engine, stores, update flag, JSON
- 🟢 [[ITERATION-321|ITERATION-321-assignee-remote-inheritance-and-write-through-github-clickup]] Assignee remote inheritance and write-through (github, clickup)
- 🟢 [[ITERATION-322|ITERATION-322-assignee-display-surfaces-tui-web-cli]] Assignee display surfaces: TUI, web, CLI

**Related to**

- 🟢 [[RFC-049|RFC-049-extensible-frontmatter-attributes-tui-sort-heuristics-and-decomposition-grouping]] Extensible frontmatter attributes, TUI sort heuristics, and decomposition grouping

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_320["ITERATION-320 Assignee core field: engine, stores, update flag, JSON"]
  ITERATION_321["ITERATION-321 Assignee remote inheritance and write-through (github, clickup)"]
  ITERATION_322["ITERATION-322 Assignee display surfaces: TUI, web, CLI"]
  RFC_049["RFC-049 Extensible frontmatter attributes, TUI sort heuristics, and decomposition grouping"]
  STORY_222["STORY-222 Assignee as first-class frontmatter"]
  STORY_222 -->|related-to| RFC_049
  ITERATION_320 -->|implements| STORY_222
  ITERATION_321 -->|implements| STORY_222
  ITERATION_322 -->|implements| STORY_222
  style STORY_222 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-222-assignee-as-first-class-frontmatter.md](https://github.com/jkaloger/lazyspec/blob/2c56ed0b69d66e46b6caa0309f9434b4294d8ad0/docs/stories/STORY-222-assignee-as-first-class-frontmatter.md) · mirror, do not edit here</sub>
