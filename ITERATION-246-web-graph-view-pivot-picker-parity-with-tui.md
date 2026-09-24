# ITERATION-246 — Web graph view pivot picker (parity with TUI)

⚫ `superseded` · [[iteration|Iterations]] · 2026-07-01 · agent · edited 2026-09-20

> **Implements** [[STORY-182|STORY-182-apply-the-neo-swiss-design-system-to-the-web-view]] ~~Apply the Neo-Swiss design system to the web view~~ ⚫

## Objective

Web graph view pivot picker, mirroring TUI: left pivot column listing All / doc-types / tags, re-roots forest on selection. Reuses engine `resolve_forest(store, Some(anchor))` + `resolve_forest_by_tag`. Route param + sidebar markup + CSS. No new engine logic.

## Satisfies

Net-new chrome beyond [[STORY-182|STORY-182-apply-the-neo-swiss-design-system-to-the-web-view]] AC1-10 (parity with TUI graph pivot, [[ITERATION-208|ITERATION-208-implement-graph-view-pivot-sidebar]]). Follow-up to [[STORY-182|STORY-182-apply-the-neo-swiss-design-system-to-the-web-view]]. Independent of [[ITERATION-245|ITERATION-245-web-view-nav-chrome-sidebar-back-link-clickable-tag-filter]]; shares only page-shell CSS conventions.

## Context

- Parent story + design system: [[STORY-182|STORY-182-apply-the-neo-swiss-design-system-to-the-web-view]], [[RFC-053|RFC-053-web-view-design-system-neo-swiss-industrial-information-design]] ("Component specifications" Graph page, "Color tokens", "Type tokens").
- TUI reference (match grammar + flat order): `src/tui/views/panels.rs:785 draw_graph_pivot_panel`; `src/tui/state/app.rs` `GraphAnchor` enum (All / Type(idx) / Tag(idx)), flat order = All, types…, tags… (`anchor_to_flat`/`flat_to_anchor`), `graph_pivot_*` methods.
- Engine (reuse, do NOT reimplement): `src/engine/context.rs:197 resolve_forest(store, Option<&str>)`, `:219 resolve_forest_by_tag(store, tag)`. Current web `graph` route (`src/web/routes.rs:157`) calls `resolve_forest(&store, None)` → All.
- Tokens + tree styling already shipped: [[ITERATION-242|ITERATION-242-web-view-stylesheet-foundation-tokens-theming-embedded-fonts]] (tokens), [[ITERATION-244|ITERATION-244-web-view-list-search-filter-and-graph-tree-styling]] (`.graph-tree`, `data-depth` guide lines, `.graph-type`/`.graph-status`/`.graph-related`).
- Quality gates: taste-skill stack-agnostic — accent only on active pivot row + hover, square lock, theme lock, density restraint, em-dash ban.
- Touch:
  - `src/web/routes.rs` — `GraphQuery { pivot: Option<String> }` on `graph` route; parse `pivot` → anchor (`""`/absent=All, `type:{t}`→`resolve_forest`, `tag:{t}`→`resolve_forest_by_tag`); collect type+tag lists for picker; mark active anchor.
  - `GraphPage` struct — add `pivots` (rows: label, href, active) + keep `roots`.
  - `templates/graph_page.html` — left `.graph-pivot` nav (All + types + tags as links `/graph?pivot=...`), active row flagged; tree on right.
  - `static/lazyspec.css` — append `.graph-pivot` picker block.
  - `tests/integration/web_serve_test.rs` — pivot lists All+types+tags; `/graph?pivot=type:rfc` re-roots (rfc roots only); active row marked.

## Tasks

1. `routes.rs`: add `GraphQuery` with `pivot`; `graph` handler parses prefix (`type:` / `tag:` / none) → call matching engine fn. Keep `flatten_forest` + `GraphTreeNode::nest` unchanged.
2. Build pivot rows: All (`/graph`), each doc-type (`/graph?pivot=type:{t}`), each tag (`/graph?pivot=tag:{t}`) — same flat order as TUI (All, types, tags). Set `active` on the row matching current `pivot`.
3. `GraphPage` struct: add `pivots: Vec<PivotRow>` (label, href, active, kind). Populate in handler.
4. `graph_page.html`: render `.graph-pivot` left column — All / types / tags links, mono `--t-label`; active row = `--accent` (wash or underline). Existing `.graph-tree` becomes right column. Keep back-link.
5. CSS `.graph-pivot`: sticky left col, hairline `--rule` divider, mono items `--ink-muted`, active/hover `--accent`/`--accent-weak`, square flat no-card; mobile `@media (max-width:768px)` stacks picker above tree.
6. Tests: picker emits All+at-least-one-type+at-least-one-tag rows; `/graph?pivot=type:rfc` tree roots are rfc; `/graph?pivot=tag:{t}` re-roots by tag; active row carries marker.

## Out of scope

- Sidebar global nav + clickable tags + back-link styling → [[ITERATION-245|ITERATION-245-web-view-nav-chrome-sidebar-back-link-clickable-tag-filter]].
- Graph tree node styling (depth/guide/type/status/related) → already [[ITERATION-244|ITERATION-244-web-view-list-search-filter-and-graph-tree-styling]].
- Interactive sort control (RFC: static view, no sort) — out.
- Engine re-root logic (already exists).

## Verification

- `/graph` (no param) = full forest (unchanged).
- `/graph?pivot=type:rfc` = forest re-rooted on rfc; `/graph?pivot=tag:foo` = tag forest. Matches TUI pivot output ordering.
- Only active pivot row is accent-colored.

---

## Relations

**Implements**

- ⚫ [[STORY-182|STORY-182-apply-the-neo-swiss-design-system-to-the-web-view]] ~~Apply the Neo-Swiss design system to the web view~~

**Superseded by**

- 🟢 [[ADR-037|ADR-037-remove-web-view-tauri-app-and-agent-subsystem]] Remove web view, Tauri app, and agent subsystem

<details><summary>Graph</summary>

```mermaid
graph LR
  ADR_037["ADR-037 Remove web view, Tauri app, and agent subsystem"]
  ITERATION_246["ITERATION-246 Web graph view pivot picker (parity with TUI)"]
  STORY_182["STORY-182 Apply the Neo-Swiss design system to the web view"]
  ITERATION_246 -->|implements| STORY_182
  ADR_037 -->|supersedes| ITERATION_246
  style ITERATION_246 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-246-web-graph-view-pivot-picker-parity-with-tui.md](https://github.com/jkaloger/lazyspec/blob/f7cf3546d1360fbc512ae89a9b636d09f4ad2493/docs/iterations/ITERATION-246-web-graph-view-pivot-picker-parity-with-tui.md) · mirror, do not edit here</sub>
