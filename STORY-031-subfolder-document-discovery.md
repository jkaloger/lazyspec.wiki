# STORY-031 — Subfolder Document Discovery

🟢 `accepted` · [[story|Stories]] · 2026-03-06 · jkaloger · edited 2026-03-27

> **Implements** [[RFC-010|RFC-010-subfolder-document-support]] Subfolder Document Support 🟢

## Context

Authors want to co-locate supporting assets (images, diagrams, notes) alongside their documents. Currently lazyspec only discovers flat `.md` files in each doc directory, so there's no natural place to put these assets. This story adds support for folder-based documents where a subfolder contains an `index.md` entrypoint.

## Acceptance Criteria

- **Given** a doc directory contains a subfolder with an `index.md` file
  **When** lazyspec loads the project
  **Then** the `index.md` is discovered and parsed as a document, with its path set to the full relative path (e.g. `docs/rfcs/RFC-010-something/index.md`)

- **Given** a doc directory contains both flat `.md` files and subfolders with `index.md`
  **When** lazyspec loads the project
  **Then** both flat files and folder-based documents are discovered

- **Given** a subfolder exists in a doc directory but does not contain `index.md`
  **When** lazyspec loads the project
  **Then** the subfolder is silently ignored

- **Given** a folder-based document exists
  **When** a user references it by shorthand (e.g. `RFC-010`)
  **Then** shorthand resolution matches against the folder name and resolves to the `index.md` document

- **Given** a folder-based document exists
  **When** another document links to it via the full path in a relationship
  **Then** the relationship resolves correctly in validation, status, and show commands

- **Given** a folder-based document exists
  **When** a user runs `lazyspec search` with a matching term
  **Then** the folder-based document appears in search results

## Scope

### In Scope

- Extending document discovery to find `index.md` inside subfolders
- Shorthand resolution against folder names
- Relationship resolution using the full `folder/index.md` path
- All existing commands (show, status, validate, search, list) working with folder-based documents

### Out of Scope

- Awareness of non-`index.md` files inside the folder
- The `lazyspec create` command producing folder-based documents (separate story)
- Recursive discovery beyond one level of nesting
- Relationships between `index.md` and sibling files

---

## Relations

**Implemented by** — 0/2 complete

- 🟢 [[ITERATION-020|ITERATION-020-subfolder-document-discovery]] Subfolder Document Discovery
- 🟢 [[ITERATION-021|ITERATION-021-fix-subfolder-document-display-name-in-tui]] Fix subfolder document display name in TUI

**Implements**

- 🟢 [[RFC-010|RFC-010-subfolder-document-support]] Subfolder Document Support

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_020["ITERATION-020 Subfolder Document Discovery"]
  ITERATION_021["ITERATION-021 Fix subfolder document display name in TUI"]
  RFC_010["RFC-010 Subfolder Document Support"]
  STORY_031["STORY-031 Subfolder Document Discovery"]
  STORY_031 -->|implements| RFC_010
  ITERATION_020 -->|implements| STORY_031
  ITERATION_021 -->|implements| STORY_031
  style STORY_031 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-031-subfolder-document-discovery.md](https://github.com/jkaloger/lazyspec/blob/3131a15d43616fcdda062f3d8f3af8bd6fac63b5/docs/stories/STORY-031-subfolder-document-discovery.md) · mirror, do not edit here</sub>
