# STORY-124 — TUI relations tab consumes unified context resolution

🟢 `accepted` · [[story|Stories]] · 2026-06-18 · jkaloger · edited 2026-06-18
[[#tui|Tag-tui]] [[#relations|Tag-relations]] [[#context|Tag-context]]

> **Implements** [[RFC-005|RFC-005-tui-flat-navigation-model]] TUI Flat Navigation Model 🟢
>
> **Related to** [[STORY-010|STORY-010-read-only-relations-tab]] Read-Only Relations Tab 🟢
>
> **Related to** [[SPEC-012|SPEC-012-document-context-chain]] Document Context Chain 🟡
>
> **Related to** [[STORY-122|STORY-122-multi-parent-context-graph-and-depth-n-hydration]] Multi-parent context graph and depth-N hydration 🟢

## Context

The TUI relations tab (`render_relationship_sections` in `src/tui/views/panels.rs`)
renders a selected document's relationships. To draw the lineage it walks its own
`implements` chain, selecting a single parent per hop via `find_map`, so a document that
`implements` more than one parent shows only the first. This is a third copy of
relationship-graph traversal, separate from both the `lazyspec context` command and the
graph view, and it diverges from them in the same way: multi-parent lineage collapses.

The shared resolution logic is being lifted into an engine module (a separate,
behaviour-preserving refactor iteration) that exposes a single-target neighbourhood walk:
the upward ancestor DAG, forward implementors, and the `related-to` set. The relations
tab should build its sections from that walk on the selected document, so the tab, the
graph view, and the CLI all present the same relationships for a given document.

This story covers only the relations tab's adoption of the engine module. The engine
extraction itself, the CLI, and the graph view are out of scope (see Scope).

## Acceptance Criteria

- **Given** the selected document `implements` two parent documents
  **When** the relations tab renders
  **Then** both parents appear in the lineage, rather than only the first.

- **Given** the selected document has `related-to` neighbours, including those reachable
  through an inverse relationship alias
  **When** the relations tab renders
  **Then** the related set shown matches the related set the `context` command reports for
  that document.

- **Given** the engine context module is available
  **When** the relations tab builds its sections
  **Then** it obtains the lineage, forward implementors, and related set from the engine's
  single-target resolution of the selected document, and the tab-local `implements` chain
  walk is removed.

- **Given** the selected document has no relationships
  **When** the relations tab renders
  **Then** the "No relations." empty state is shown, unchanged from current behaviour.

- **Given** a document with only single-parent `implements` lineage and direct
  `related-to` links
  **When** the relations tab renders
  **Then** the displayed sections are unchanged from the previous behaviour (backward
  compatible for the common case).

## Scope

### In Scope

- The relations tab consuming the engine context module's single-target resolution for the
  selected document.
- Showing all parents of a multi-parent document in the lineage.
- A related set consistent with the `context` command.
- Removing the tab-local `implements` chain walk in `render_relationship_sections`.
- Preserving the empty state and single-parent presentation.

### Out of Scope

- Extracting the resolution logic into the engine (separate behaviour-preserving refactor
  iteration; this story depends on it).
- Any change to `lazyspec context` CLI output.
- The TUI graph view ([[STORY-123|STORY-123-tui-graph-view-consumes-unified-context-resolution]]).
- The link editor and link/unlink interactions.
- A depth-N control for `related-to` in the TUI; the relations tab uses the default depth.

---

## Relations

**Implemented by** — 0/1 complete

- 🟢 [[ITERATION-176|ITERATION-176-tui-relations-tab-consumes-engine-context-resolution]] TUI relations tab consumes engine context resolution

**Implements**

- 🟢 [[RFC-005|RFC-005-tui-flat-navigation-model]] TUI Flat Navigation Model

**Related to**

- 🟢 [[ITERATION-174|ITERATION-174-extract-context-resolution-into-engine]] Extract context resolution into engine
- 🟡 [[SPEC-012|SPEC-012-document-context-chain]] Document Context Chain
- 🟢 [[STORY-010|STORY-010-read-only-relations-tab]] Read-Only Relations Tab
- 🟢 [[STORY-122|STORY-122-multi-parent-context-graph-and-depth-n-hydration]] Multi-parent context graph and depth-N hydration
- 🟢 [[STORY-123|STORY-123-tui-graph-view-consumes-unified-context-resolution]] TUI graph view consumes unified context resolution

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_174["ITERATION-174 Extract context resolution into engine"]
  ITERATION_176["ITERATION-176 TUI relations tab consumes engine context resolution"]
  RFC_005["RFC-005 TUI Flat Navigation Model"]
  SPEC_012["SPEC-012 Document Context Chain"]
  STORY_010["STORY-010 Read-Only Relations Tab"]
  STORY_122["STORY-122 Multi-parent context graph and depth-N hydration"]
  STORY_123["STORY-123 TUI graph view consumes unified context resolution"]
  STORY_124["STORY-124 TUI relations tab consumes unified context resolution"]
  STORY_124 -->|implements| RFC_005
  STORY_124 -->|related-to| STORY_010
  STORY_124 -->|related-to| SPEC_012
  STORY_124 -->|related-to| STORY_122
  ITERATION_174 -->|related-to| STORY_124
  ITERATION_176 -->|implements| STORY_124
  STORY_123 -->|related-to| STORY_124
  style STORY_124 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-124-tui-relations-tab-consumes-unified-context-resolution.md](https://github.com/jkaloger/lazyspec/blob/3131a15d43616fcdda062f3d8f3af8bd6fac63b5/docs/stories/STORY-124-tui-relations-tab-consumes-unified-context-resolution.md) · mirror, do not edit here</sub>
