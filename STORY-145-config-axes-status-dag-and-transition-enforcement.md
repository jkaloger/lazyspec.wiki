# STORY-145 — Config axes, status DAG, and transition enforcement

🟢 `accepted` · [[story|Stories]] · 2026-06-21 · jkaloger · edited 2026-06-23

> **Implements** [[RFC-048|RFC-048-config-driven-agent-skills-and-workflow]] Config-driven agent skills and workflow 🟢

## Context

Today every document type shares one closed, hard-coded set of statuses, and any status may follow any other. [[RFC-048|RFC-048-config-driven-agent-skills-and-workflow]] makes the workflow config-driven, but that depends on the config and engine layer describing each type's purpose, its authorship ceiling, and its own status lifecycle. This Story is the foundation: it adds those per-type axes, turns status into a value validated against a per-type lifecycle, and enforces both legal transitions and status-conditioned creation gates. Stories 146-149 build CLI, skills, templates, and meta-skills on top of what this slice establishes.

## Acceptance Criteria

- **Given** a config whose type declares `intent`, `authorship`, and a `lifecycle` (states plus edges),
  **When** the config is loaded,
  **Then** all three axes parse successfully and are readable for that type.

- **Given** a config type that declares no `authorship`,
  **When** the config is loaded,
  **Then** that type's authorship defaults to Assisted.

- **Given** a type whose lifecycle lists a fixed set of states,
  **When** a document of that type is loaded or its status is set,
  **Then** a status naming one of those states is accepted and a status outside that set is rejected.

- **Given** a document at status A and a type lifecycle without an edge from A to B,
  **When** `update --status B` is run on that document,
  **Then** the transition is rejected and the status is unchanged; a transition along a declared edge succeeds.

- **Given** a parent-child rule that requires the parent to reach a named status before a child exists, and a parent that has not yet reached it,
  **When** `create <child>` is run against that parent,
  **Then** creation is refused; once the parent reaches the required status, the same `create` succeeds.

- **Given** a pre-existing config that has no lifecycle on its types,
  **When** `fix --config` is run,
  **Then** a default lifecycle (the prior seven statuses plus sensible edges) is injected so every type has a valid lifecycle.

## Scope

### In Scope

- Per-type config axes on each type: `intent` (one line on why the type exists), `authorship` (autonomy ceiling: Human, Assisted, or Generated; default Assisted), and `lifecycle` (an inline status DAG of states and edges, with `*` permitted as an edge source).
- Status as a value validated against the owning type's lifecycle states, replacing the closed seven-variant status set (mirrors the existing validated-relation-type pattern).
- `update --status` enforcing legal transitions: a status move is allowed only when a matching edge exists in the type's lifecycle.
- A status-conditioned creation gate via `require_parent_status` on the parent-child rule: `create <child>` is refused until the parent reaches the named status.
- A `fix --config` migration that injects a default lifecycle (the current seven statuses plus sensible edges) into any pre-existing config whose types lack one.
- The starter config shipping a default lifecycle for the default types.

### Out of Scope

- `config --json` read and the config-mutation CLI ([[STORY-146|STORY-146-config-introspection-and-mutation-cli]]).
- Generic verb skills, their install, and AGENTS.md wiring ([[STORY-147|STORY-147-generic-verb-skills-and-skills-install]]).
- Enriched templates and init materialization ([[STORY-148|STORY-148-enriched-templates-and-init-materialization]]).
- The `/configure-type` meta-skill ([[STORY-149|STORY-149-configure-type-meta-skill]]).

---

## Relations

**Implemented by** — 2/2 complete

- 🟢 [[ITERATION-196|ITERATION-196-config-axes-and-status-newtype-data-model]] Config axes and status newtype data model
- 🟢 [[ITERATION-197|ITERATION-197-transition-enforcement-parent-status-gates-and-config-migration]] Transition enforcement, parent-status gates, and config migration

**Implements**

- 🟢 [[RFC-048|RFC-048-config-driven-agent-skills-and-workflow]] Config-driven agent skills and workflow

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_196["ITERATION-196 Config axes and status newtype data model"]
  ITERATION_197["ITERATION-197 Transition enforcement, parent-status gates, and config migration"]
  RFC_048["RFC-048 Config-driven agent skills and workflow"]
  STORY_145["STORY-145 Config axes, status DAG, and transition enforcement"]
  STORY_145 -->|implements| RFC_048
  ITERATION_196 -->|implements| STORY_145
  ITERATION_197 -->|implements| STORY_145
  style STORY_145 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-145-config-axes-status-dag-and-transition-enforcement.md](https://github.com/jkaloger/lazyspec/blob/a3fd60553ae44b2ee57387e0cb922c9a43246b86/docs/stories/STORY-145-config-axes-status-dag-and-transition-enforcement.md) · mirror, do not edit here</sub>
