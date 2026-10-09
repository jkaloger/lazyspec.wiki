# STORY-293 — Adopt a workflow pack with one command

🟢 `complete` · [[story|Stories]] · 2026-09-28 · Jack Kaloger · edited 2026-09-29

> **Implements** [[RFC-074|RFC-074-nested-document-bundles-and-workflow-packs]] Nested document bundles and workflow packs 🔵

## Value

As someone standing up a lazyspec project, I run `init --template <path-or-url>` and get a pack's config and templates, so an OpenSpec- or Autobots-shaped workflow is one command to adopt. Documents stay local; nothing is shared by reference.

## Acceptance Criteria

- AC1: `init --template <dir>` copies that directory's `.lazyspec.toml` and `.lazyspec/templates/` (flat and directory templates alike) into the current project. `--json` lists files written.
- AC2: `init --template <url>` clones into `.lazyspec/cache/config/` (the path `extends` already uses), then copies as AC1.
- AC3: Existing `.lazyspec.toml` → refuse with an error naming `--force`. `--force` overwrites.
- AC4: `--template starter` keeps working as a built-in name. `extends` is untouched; `--template` never sets `extends` or moves document storage. Passing `--template` skips the wizard, as `starter` does today.
- AC5: README documents pack layout (`.lazyspec.toml`, `.lazyspec/templates/`, `README.md`, optional plugin manifest for skills) and `init --template`.
- AC6: An `openspec` pack repo exists as first consumer: a `spec` type for capability specs and a `change` type with a `change/{index,proposal,design,tasks}.md` directory template. Delta specs are frontmatter-less parts added to a change's folder, as in OpenSpec, not a type of their own. `init --template <that url>` followed by `create change "x"` yields the four files.

## Out of scope

Skill distribution (plugin marketplace). Running the [[RFC-062|RFC-062-interactive-config-wizard-project-bootstrap-and-type-authoring]] wizard on top of a seeded template. Any change to `extends`.

---

## Relations

**Blocked by**

- 🟢 [[STORY-291|STORY-291-scaffold-read-and-write-a-bundled-document]] Scaffold, read and write a bundled document

**Implements**

- 🔵 [[RFC-074|RFC-074-nested-document-bundles-and-workflow-packs]] Nested document bundles and workflow packs

<details><summary>Graph</summary>

```mermaid
graph LR
  RFC_074["RFC-074 Nested document bundles and workflow packs"]
  STORY_291["STORY-291 Scaffold, read and write a bundled document"]
  STORY_293["STORY-293 Adopt a workflow pack with one command"]
  STORY_293 -->|implements| RFC_074
  STORY_291 -->|blocks| STORY_293
  style STORY_293 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-293-adopt-a-workflow-pack-with-one-command.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/stories/STORY-293-adopt-a-workflow-pack-with-one-command.md) · mirror, do not edit here</sub>
