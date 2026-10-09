# STORY-052 — Agent management screen

⚫ `superseded` · [[story|Stories]] · 2026-03-08 · jkaloger · edited 2026-09-20

> **Implements** [[RFC-016|RFC-016-init-agents-from-tui]] ~~Init agents from tui~~ ⚫

## Context

[[RFC-016|RFC-016-init-agents-from-tui]] introduces agent support in the TUI. Users need a dedicated screen to
track agents they've invoked, see their status, and review output. This is the
visibility layer; invocation and prompt management are handled separately.

## Acceptance Criteria

- **Given** the TUI is running
  **When** the user navigates to the agents screen
  **Then** a list of all current and past agents is displayed

- **Given** agents exist in the agent list
  **When** the user views the list
  **Then** each agent shows its status (running, complete, or failed)

- **Given** an agent is selected in the list
  **When** the user presses the open/view keybinding
  **Then** the agent's output is opened in $EDITOR (matching the existing editor pattern)

- **Given** no agents have been invoked
  **When** the user navigates to the agents screen
  **Then** an empty state message is shown

- **Given** an agent transitions from running to complete or failed
  **When** the user is viewing the agents screen
  **Then** the status updates without requiring manual refresh

## Scope

### In Scope

- New TUI screen/tab dedicated to agent management
- List view of all current and past agents
- Agent status display (running, complete, failed)
- Ability to open/view agent output using the $EDITOR pattern
- Navigation to the agent screen from the main TUI

### Out of Scope

- Invoking or spawning agents (covered by slice 1: agent invocation from TUI)
- Custom prompt file management (covered by slice 3: custom agent prompts)
- Action selection dialog
- Support for non-Claude agents

---

## Relations

**Implemented by** — 2/2 complete

- ⚫ [[ITERATION-047|ITERATION-047-agent-management-screen]] ~~Agent management screen~~
- ⚫ [[SPEC-019|SPEC-019-agent-integration]] ~~Agent Integration~~

**Implements**

- ⚫ [[RFC-016|RFC-016-init-agents-from-tui]] ~~Init agents from tui~~

**Superseded by**

- 🟢 [[ADR-037|ADR-037-remove-web-view-tauri-app-and-agent-subsystem]] Remove web view, Tauri app, and agent subsystem

<details><summary>Graph</summary>

```mermaid
graph LR
  ADR_037["ADR-037 Remove web view, Tauri app, and agent subsystem"]
  ITERATION_047["ITERATION-047 Agent management screen"]
  RFC_016["RFC-016 Init agents from tui"]
  SPEC_019["SPEC-019 Agent Integration"]
  STORY_052["STORY-052 Agent management screen"]
  STORY_052 -->|implements| RFC_016
  ADR_037 -->|supersedes| STORY_052
  ITERATION_047 -->|implements| STORY_052
  SPEC_019 -->|implements| STORY_052
  style STORY_052 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-052-agent-management-screen.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/stories/STORY-052-agent-management-screen.md) · mirror, do not edit here</sub>
