# STORY-184 — Web view: information architecture, categorical tag color, responsive app chrome

⚫ `superseded` · [[story|Stories]] · 2026-07-01 · jkaloger · edited 2026-09-20

> **Implements** [[RFC-053|RFC-053-web-view-design-system-neo-swiss-industrial-information-design]] ~~Web view design system: Neo Swiss industrial information design~~ ⚫

## Story

As reader of lazyspec web view, want native-app nav + scannable list + responsive chrome, so I navigate docs by view+filter without double sidebars, see tags/status color in list, use on narrow screens.

Builds on [[STORY-182|STORY-182-apply-the-neo-swiss-design-system-to-the-web-view]] (Neo-Swiss applied). Extends [[RFC-053|RFC-053-web-view-design-system-neo-swiss-industrial-information-design]] design system (see Design-system deltas) — amendment proposed, not yet applied.

## Acceptance Criteria

- List rows show status color (swatch + `data-status`, today bare text) AND tags.
- Tags color-coded: deterministic desaturated hue per tag, label-first (text/underline color, no decorative dot). Distinct from accent + status hues.
- One sidebar only. View section (List / Graph) above shared type+tag list. List view → entries filter; Graph view → entries pivot. `.graph-pivot` second rail removed.
- Header sticky; sidebar full-height, collapsible to icon rail (toggle persisted). Arbitrary user types → first-letter mono badge when collapsed.
- Responsive: doc page (rail | 220px metadata | body) reflows at medium width (rail auto-collapses to icons, metadata stays); < 768px rail = drawer. `prefers-reduced-motion` honored.
- Web-view only. Engine/TUI/CLI untouched.

## Design-system deltas (extend [[RFC-053|RFC-053-web-view-design-system-neo-swiss-industrial-information-design]])

[[RFC-053|RFC-053-web-view-design-system-neo-swiss-industrial-information-design]] (accepted) rules extended:
1. "Status is the single colored data dimension; type mono-only; accent reserved." → ADD tag categorical color axis. Justification: tags are user-defined data dimension like status; desaturated hues coexist with mono base, distinct from vermilion accent + status legend; label-first → legible monochrome/color-blind. Type stays mono-only.
2. No nav-chrome icon spec. → ADD icon-rail tokens (collapsed/expanded rail width, icon size/stroke). Icons = vendored MIT SVG (Tabler/Phosphor), never hand-rolled. Vanilla JS only (parity with existing search-modal JS), no build step ([[ADR-001|ADR-001-single-binary-architecture]] preserved).

Action: amend [[RFC-053|RFC-053-web-view-design-system-neo-swiss-industrial-information-design]] once approved.

## Iterations

- [[ITERATION-249|ITERATION-249-list-rows-tags-and-status-color-with-deterministic-tag-hue]]: list rows carry tags+status color; deterministic tag hue.
- [[ITERATION-250|ITERATION-250-single-sidebar-ia-view-plus-shared-filter-pivot-sticky-header-remove-graph-rail]]: single-sidebar IA (View + shared filter/pivot); sticky header; remove graph-pivot rail.
- [[ITERATION-251|ITERATION-251-full-height-collapsing-icon-rail-and-responsive-double-sidebar-reflow]]: full-height collapsing icon rail; responsive double-sidebar + doc-metadata reflow.

Order: 249 independent; 250 before 251.

---

## Relations

**Implemented by** — 3/3 complete

- ⚫ [[ITERATION-249|ITERATION-249-list-rows-tags-and-status-color-with-deterministic-tag-hue]] ~~List rows: tags and status color with deterministic tag hue~~
- ⚫ [[ITERATION-250|ITERATION-250-single-sidebar-ia-view-plus-shared-filter-pivot-sticky-header-remove-graph-rail]] ~~Single-sidebar IA: view plus shared filter/pivot, sticky header, remove graph rail~~
- ⚫ [[ITERATION-251|ITERATION-251-full-height-collapsing-icon-rail-and-responsive-double-sidebar-reflow]] ~~Full-height collapsing icon rail and responsive double-sidebar reflow~~

**Implements**

- ⚫ [[RFC-053|RFC-053-web-view-design-system-neo-swiss-industrial-information-design]] ~~Web view design system: Neo Swiss industrial information design~~

**Superseded by**

- 🟢 [[ADR-037|ADR-037-remove-web-view-tauri-app-and-agent-subsystem]] Remove web view, Tauri app, and agent subsystem

<details><summary>Graph</summary>

```mermaid
graph LR
  ADR_037["ADR-037 Remove web view, Tauri app, and agent subsystem"]
  ITERATION_249["ITERATION-249 List rows: tags and status color with deterministic tag hue"]
  ITERATION_250["ITERATION-250 Single-sidebar IA: view plus shared filter/pivot, sticky header, remove graph rail"]
  ITERATION_251["ITERATION-251 Full-height collapsing icon rail and responsive double-sidebar reflow"]
  RFC_053["RFC-053 Web view design system: Neo Swiss industrial information design"]
  STORY_184["STORY-184 Web view: information architecture, categorical tag color, responsive app chrome"]
  STORY_184 -->|implements| RFC_053
  ADR_037 -->|supersedes| STORY_184
  ITERATION_249 -->|implements| STORY_184
  ITERATION_250 -->|implements| STORY_184
  ITERATION_251 -->|implements| STORY_184
  style STORY_184 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-184-web-view-information-architecture-categorical-tag-color-responsive-app-chrome.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/stories/STORY-184-web-view-information-architecture-categorical-tag-color-responsive-app-chrome.md) · mirror, do not edit here</sub>
