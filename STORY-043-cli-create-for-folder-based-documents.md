# STORY-043 — CLI create for folder-based documents

🟡 `draft` · [[story|Stories]] · 2026-03-07 · jkaloger · edited 2026-03-27

> **Implements** [[RFC-014|RFC-014-nested-child-document-support]] Nested child document support 🟢

## Context

With folder-based documents and child discovery in place, authors need a way to create these structures through the CLI rather than manually creating folders and files. This story is intentionally left with open design questions for future iteration.

## Acceptance Criteria

### AC1: Create a folder-based document

- **Given** the user wants a new folder-based document
  **When** the user runs `lazyspec create` with a folder flag
  **Then** a directory is created with the standard naming convention and an `index.md` containing the frontmatter template

### AC2: Add a child to an existing folder-based document

- **Given** a folder-based document already exists
  **When** the user runs a create command targeting that folder
  **Then** a new `.md` file is created inside the folder with frontmatter template

## Open Issues

> [!WARNING]
> These questions need answers before this story moves to iteration.

- How should the CLI handle converting a flat `.md` file into a folder-based document? Should it move the flat file to `folder/index.md` automatically, or refuse and ask the user to restructure manually?
- What naming convention should child files follow? Free-form, or a prefix/numbering scheme?
- Should `create` infer the child's type from the parent folder prefix, or require it explicitly?

## Scope

### In Scope

- `lazyspec create` producing folder-based documents
- `lazyspec create` adding child documents to existing folders
- Frontmatter template generation for children

### Out of Scope

- Engine discovery ([[STORY-040|STORY-040-child-document-discovery]])
- CLI output formatting ([[STORY-041|STORY-041-cli-child-document-support]])
- TUI rendering ([[STORY-042|STORY-042-tui-expandable-tree-nodes]])
- Automatic flat-to-folder migration (open issue, may become its own story)

---

## Relations

**Implements**

- 🟢 [[RFC-014|RFC-014-nested-child-document-support]] Nested child document support

**Related to**

- 🟡 [[SPEC-009|SPEC-009-document-creation]] Document Creation

<details><summary>Graph</summary>

```mermaid
graph LR
  RFC_014["RFC-014 Nested child document support"]
  SPEC_009["SPEC-009 Document Creation"]
  STORY_043["STORY-043 CLI create for folder-based documents"]
  STORY_043 -->|implements| RFC_014
  SPEC_009 -->|related-to| STORY_043
  style STORY_043 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-043-cli-create-for-folder-based-documents.md](https://github.com/jkaloger/lazyspec/blob/a6983d9cb6cbf9c5c2a647cfca0703ff0b38da8b/docs/stories/STORY-043-cli-create-for-folder-based-documents.md) · mirror, do not edit here</sub>
