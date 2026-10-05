# STORY-053 — Custom agent prompts

⚫ `superseded` · [[story|Stories]] · 2026-03-08 · jkaloger · edited 2026-06-18

> **Implements** [[RFC-016|RFC-016-init-agents-from-tui]] ~~Init agents from tui~~ ⚫

## Context

[[RFC-016|RFC-016-init-agents-from-tui]] introduces agent invocation from the TUI. Users need a way to define custom prompts that agents can use when operating on documents. These prompts live in `.lazyspec/agents/` and are discovered at runtime, allowing project-specific agent behaviours without modifying lazyspec itself.

## Acceptance Criteria

### AC1: Directory convention

**Given** a lazyspec project
**When** the `.lazyspec/agents/` directory exists
**Then** it is recognised as the location for custom agent prompt files

### AC2: Prompt file format

**Given** a file in `.lazyspec/agents/`
**When** the file is read
**Then** it contains YAML frontmatter with `name` and `description` fields, followed by the prompt body as markdown

### AC3: Prompt discovery

**Given** one or more prompt files exist in `.lazyspec/agents/`
**When** the agent invoke dialog is opened
**Then** all valid prompt files are discovered and available for selection

### AC4: Prompt listing

**Given** prompt files exist in `.lazyspec/agents/`
**When** the user views the prompt selection list
**Then** each prompt displays its `name` and `description` from frontmatter

### AC5: Invalid prompt handling

**Given** a file in `.lazyspec/agents/` with missing or malformed frontmatter
**When** prompt discovery runs
**Then** the file is skipped with a warning and does not appear in the selection list

### AC6: Template variable interpolation

**Given** a prompt body containing template variables (e.g. `{{document.title}}`, `{{document.type}}`, `{{document.body}}`)
**When** the prompt is selected for a specific document
**Then** the variables are replaced with values from the target document before being passed to the agent

### AC7: No prompts available

**Given** the `.lazyspec/agents/` directory is empty or does not exist
**When** the agent invoke dialog shows the custom prompt option
**Then** the option is disabled or hidden, with a message indicating no custom prompts are configured

## Scope

### In Scope

- `.lazyspec/agents/` directory convention
- Prompt file format: YAML frontmatter (`name`, `description`) + markdown body
- Discovery and listing of prompt files
- Prompt selection within the agent invoke dialog
- Template variable interpolation using document context
- Graceful handling of missing/invalid prompt files

### Out of Scope

- Agent execution and runtime
- Agent status tracking or history
- The `a` keybinding and invoke dialog itself (covered by [[STORY-051|STORY-051-agent-invocation-from-tui]])
- Built-in actions (expand, create children)
- Agent management screen (covered by [[STORY-052|STORY-052-agent-management-screen]])
- Support for non-Claude agents

---

## Relations

**Implemented by** — 1/1 complete

- ⚫ [[SPEC-019|SPEC-019-agent-integration]] ~~Agent Integration~~

**Implements**

- ⚫ [[RFC-016|RFC-016-init-agents-from-tui]] ~~Init agents from tui~~

**Superseded by**

- ⚫ [[STORY-133|STORY-133-prompt-templates-from-lazyspec-agents-with-minijinja-rendering]] ~~Prompt templates from .lazyspec/agents with minijinja rendering~~

<details><summary>Graph</summary>

```mermaid
graph LR
  RFC_016["RFC-016 Init agents from tui"]
  SPEC_019["SPEC-019 Agent Integration"]
  STORY_053["STORY-053 Custom agent prompts"]
  STORY_133["STORY-133 Prompt templates from .lazyspec/agents with minijinja rendering"]
  STORY_053 -->|implements| RFC_016
  SPEC_019 -->|implements| STORY_053
  STORY_133 -->|supersedes| STORY_053
  style STORY_053 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-053-custom-agent-prompts.md](https://github.com/jkaloger/lazyspec/blob/3131a15d43616fcdda062f3d8f3af8bd6fac63b5/docs/stories/STORY-053-custom-agent-prompts.md) · mirror, do not edit here</sub>
