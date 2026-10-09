# STORY-146 — Config introspection and mutation CLI

🟢 `accepted` · [[story|Stories]] · 2026-06-21 · jkaloger · edited 2026-06-23

> **Implements** [[RFC-048|RFC-048-config-driven-agent-skills-and-workflow]] Config-driven agent skills and workflow 🟢

## Context

[[RFC-048|RFC-048-config-driven-agent-skills-and-workflow]] makes the workflow config-driven on the spine that the binary owns data and the skill owns prose. The skills need to read the whole DAG (types, relations, rules, gates) at runtime, and the `/configure-type` meta-skill needs to mutate `.lazyspec.toml` without hand-editing TOML. [[STORY-145|STORY-145-config-axes-status-dag-and-transition-enforcement]] adds the config axes (`intent`, `authorship`, `lifecycle`, and the `require_parent_status` gate); this slice exposes them. It serves the full config as JSON and adds mutation subcommands that edit the file in place through the existing `config_write.rs`, preserving comments and formatting exactly as TUI settings and `fix --config` already do.

## Acceptance Criteria

- **Given** a `.lazyspec.toml` with types carrying `intent`, `authorship`, and `lifecycle`
  **When** `lazyspec config --json` runs
  **Then** the output lists every configured type with its `intent`, `authorship`, and `lifecycle` (states and edges) populated

- **Given** a config with relationships, validation rules, and a parent-child gate
  **When** `lazyspec config --json` runs
  **Then** the relations, rules, and gates appear in the JSON alongside the types

- **Given** an existing config
  **When** `lazyspec config add-type` adds a new type and `config --json` is read back
  **Then** the new type is present in the config with the supplied fields, and the round-trip preserves it

- **Given** a type whose lifecycle is the default DAG
  **When** `lazyspec config set-lifecycle` updates that type's states and edges
  **Then** `config --json` reports the type's lifecycle with the new states and edges

- **Given** a parent-child rule with no gate
  **When** `lazyspec config add-gate` sets a `require_parent_status` on it
  **Then** `config --json` reports that rule carrying the new `require_parent_status` value

- **Given** a `.lazyspec.toml` with comments and custom table ordering
  **When** any `config` mutation subcommand edits it
  **Then** the existing comments, formatting, and table order are preserved in the written file

## Scope

### In Scope

- `lazyspec config --json`: emit the full config as JSON — all types (including the `intent`/`authorship`/`lifecycle` axes), relationships, validation rules, and parent-status gates
- `lazyspec config add-type`: append a new type to `.lazyspec.toml`
- `lazyspec config set-lifecycle`: update a type's lifecycle states and edges
- `lazyspec config add-gate`: add a `require_parent_status` gate to a parent-child rule
- Mutation subcommands edit in place via the existing `config_write.rs`, preserving comments, formatting, and table order
- Help text for the new subcommands and README updates for the new CLI surface

### Out of Scope

- The config axes and schema themselves — `intent`, `authorship`, `lifecycle`, `require_parent_status` ([[STORY-145|STORY-145-config-axes-status-dag-and-transition-enforcement]])
- The generic verb skills that consume `config --json` ([[STORY-147|STORY-147-generic-verb-skills-and-skills-install]])
- Enriched templates and `init` materialization ([[STORY-148|STORY-148-enriched-templates-and-init-materialization]])
- The `/configure-type` meta-skill that drives the mutation CLI ([[STORY-149|STORY-149-configure-type-meta-skill]])
- A routing/eligibility `next`/`guide` command — deliberately none in v1 ([[RFC-048|RFC-048-config-driven-agent-skills-and-workflow]] non-goal)

---

## Relations

**Implemented by** — 1/1 complete

- 🟢 [[ITERATION-198|ITERATION-198-config-introspection-and-mutation-cli]] Config introspection and mutation CLI

**Implements**

- 🟢 [[RFC-048|RFC-048-config-driven-agent-skills-and-workflow]] Config-driven agent skills and workflow

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_198["ITERATION-198 Config introspection and mutation CLI"]
  RFC_048["RFC-048 Config-driven agent skills and workflow"]
  STORY_146["STORY-146 Config introspection and mutation CLI"]
  STORY_146 -->|implements| RFC_048
  ITERATION_198 -->|implements| STORY_146
  style STORY_146 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-146-config-introspection-and-mutation-cli.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/stories/STORY-146-config-introspection-and-mutation-cli.md) · mirror, do not edit here</sub>
