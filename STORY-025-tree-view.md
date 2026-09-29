# STORY-025 — Tree View

🟡 `draft` · [[story|Stories]] · 2026-03-05 · jkaloger · edited 2026-03-27
[[#cli|Tag-cli]] [[#status|Tag-status]] [[#health|Tag-health]]

> **Implements** [[RFC-008|RFC-008-project-health-awareness]] Project Health Awareness 🟢

## Context

`status` groups documents flat by type (RFC, Story, Iteration, ADR). When auditing project health, you need to see which stories belong to which RFC and whether statuses are coherent across each branch. The flat view forces manual cross-referencing. `context` shows a single chain for one document but can't show the full project hierarchy.

## Acceptance Criteria

### AC1: Tree flag

**Given** a project with documents linked via `implements`
**When** `lazyspec status --tree` is run
**Then** documents are displayed in a hierarchy: RFCs at the root, stories indented under their RFC, iterations indented under their story

### AC2: Orphaned documents

**Given** documents with no `implements` link pointing to them and no `implements` link from them (e.g. standalone iterations, unlinked ADRs)
**When** `lazyspec status --tree` is run
**Then** orphaned documents appear in a separate "(orphaned)" section at the bottom

### AC3: Root identification

**Given** documents of any type
**When** building the tree
**Then** root nodes are documents that no other document `implements` (typically RFCs, but also any unparented story or iteration)

### AC4: JSON nested output

**Given** a project with documents
**When** `lazyspec status --tree --json` is run
**Then** output is a JSON object with `roots` (array of nested document trees) and `orphaned` (flat array)

### AC5: Status displayed per node

**Given** the tree output (human-readable)
**When** viewing any node
**Then** the document title and status are visible on the same line

### AC6: Mutually exclusive with summary

**Given** the `--tree` and `--summary` flags
**When** both are provided
**Then** the CLI reports an error and does not produce output

## Scope

### In Scope

- `--tree` flag on `status` command
- Human-readable indented tree output
- JSON nested tree output
- Orphaned document section
- Mutual exclusion with `--summary`

### Out of Scope

- ADR placement in tree (they use `related-to`, not `implements`)
- Colored/styled tree connectors (can follow in a styling iteration)
- Interactive tree navigation

---

## Relations

**Implements**

- 🟢 [[RFC-008|RFC-008-project-health-awareness]] Project Health Awareness

<details><summary>Graph</summary>

```mermaid
graph LR
  RFC_008["RFC-008 Project Health Awareness"]
  STORY_025["STORY-025 Tree View"]
  STORY_025 -->|implements| RFC_008
  style STORY_025 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-025-tree-view.md](https://github.com/jkaloger/lazyspec/blob/a6983d9cb6cbf9c5c2a647cfca0703ff0b38da8b/docs/stories/STORY-025-tree-view.md) · mirror, do not edit here</sub>
