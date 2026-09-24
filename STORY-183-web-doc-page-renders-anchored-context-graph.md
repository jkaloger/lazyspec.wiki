# STORY-183 — Web doc page renders anchored context graph

⚫ `superseded` · [[story|Stories]] · 2026-07-01 · unknown · edited 2026-09-20

> **Implements** [[RFC-052|RFC-052-read-only-web-view-for-lazyspec-docs]] ~~Read-only web view for lazyspec docs~~ ⚫

## Value

As a non-technical reviewer reading a doc in the web view, I want to see every
document in that doc's context -- what it implements/targets, what implements or
targets it, and its related peers -- so I can navigate the structure both
directions without a terminal.

## Context

[[RFC-052|RFC-052-read-only-web-view-for-lazyspec-docs]] specifies the per-document web page ([[STORY-177|STORY-177-document-page-frontmatter-header-markdown-to-html-ref-expansion]]: frontmatter + body +
`@ref`) and a global `/graph` tree ([[STORY-179|STORY-179-lift-flatten-forest-compare-siblings-into-engine-get-graph-tree-render]]). Neither renders the context
_around a single doc_ on its own page. This story adds that: `GET /doc/{id}`
shows every document in the doc's anchored context -- chain ancestors, chain
descendants, and related-to peers -- by reusing
`engine::context::resolve_chain(store, id, depth)`, the same per-doc resolver
that backs `lazyspec context` and the TUI relations tab. Its `ResolvedContext`
already returns the three directions: `nodes` (chain ancestors, topo-ordered),
`forward` (docs that implement/target this doc), and `related` (related-to
peers). No new domain logic; the web layer renders what the engine produces.
Config-driven traversal ([[STORY-169|STORY-169-config-driven-context-traversal]]) governs which relations count as chain vs
related. Depends on [[STORY-177|STORY-177-document-page-frontmatter-header-markdown-to-html-ref-expansion]] (the doc page).

## Acceptance Criteria

- **Given** a doc with chain ancestors, chain descendants, and related docs
  **When** `GET /doc/{id}` renders
  **Then** a Context section lists every document from `resolve_chain` --
  `nodes`, `forward`, and `related` -- in the same order `lazyspec context`
  presents them.

- **Given** chain relations (`implements`/`targets` and their inverses)
  **When** the page renders
  **Then** both directions appear: ancestors (what this doc implements/targets, from
  `nodes`) and descendants (what implements/targets this doc, from `forward`).

- **Given** `related-to` edges
  **When** the page renders
  **Then** related docs appear in the Context section (from `related`).

- **Given** any context entry
  **When** the user clicks it
  **Then** they navigate to that document's `/doc/{id}` page.

- **Given** a doc with no relations
  **When** `GET /doc/{id}` renders
  **Then** the page renders without error and the Context section is empty or absent.

## Scope

### In Scope

- Per-doc context resolution on the doc page via `resolve_chain`.
- Context section template + entry links grouped by direction (ancestors,
  descendants, related).

### Out of Scope

- The global `/graph` page ([[STORY-179|STORY-179-lift-flatten-forest-compare-siblings-into-engine-get-graph-tree-render]]).
- Any write/edit affordance (out of [[RFC-052|RFC-052-read-only-web-view-for-lazyspec-docs]] entirely).
- New engine traversal logic -- `resolve_chain` already resolves all three
  directions.

---

## Relations

**Implemented by** — 1/1 complete

- ⚫ [[ITERATION-248|ITERATION-248-web-doc-view-renders-anchored-context-graph-both-ways]] ~~Web doc view renders anchored context graph both ways~~

**Implements**

- ⚫ [[RFC-052|RFC-052-read-only-web-view-for-lazyspec-docs]] ~~Read-only web view for lazyspec docs~~

**Superseded by**

- 🟢 [[ADR-037|ADR-037-remove-web-view-tauri-app-and-agent-subsystem]] Remove web view, Tauri app, and agent subsystem

<details><summary>Graph</summary>

```mermaid
graph LR
  ADR_037["ADR-037 Remove web view, Tauri app, and agent subsystem"]
  ITERATION_248["ITERATION-248 Web doc view renders anchored context graph both ways"]
  RFC_052["RFC-052 Read-only web view for lazyspec docs"]
  STORY_183["STORY-183 Web doc page renders anchored context graph"]
  STORY_183 -->|implements| RFC_052
  ADR_037 -->|supersedes| STORY_183
  ITERATION_248 -->|implements| STORY_183
  style STORY_183 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-183-web-doc-page-renders-anchored-context-graph.md](https://github.com/jkaloger/lazyspec/blob/a3fd60553ae44b2ee57387e0cb922c9a43246b86/docs/stories/STORY-183-web-doc-page-renders-anchored-context-graph.md) · mirror, do not edit here</sub>
