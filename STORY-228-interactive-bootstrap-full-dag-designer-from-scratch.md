# STORY-228 — Interactive bootstrap: full DAG designer from scratch

🟢 `complete` · [[story|Stories]] · 2026-07-19 · jkaloger · edited 2026-07-20

> **Implements** [[RFC-062|RFC-062-interactive-config-wizard-project-bootstrap-and-type-authoring]] Interactive config wizard: project bootstrap and type authoring 🟢

> As a person setting up a bespoke lazyspec project, I want the `init` wizard to let me design the entire type DAG from scratch — every type, lifecycle, gate, and relation — review it, and confirm before writing, so that I can bootstrap a config that owes nothing to the starter defaults.

The full DAG designer ([[RFC-062|RFC-062-interactive-config-wizard-project-bootstrap-and-type-authoring]]). Layers a blank-slate path onto the [[STORY-227|STORY-227-interactive-project-bootstrap-from-the-starter-config]] bootstrap wizard, resolving the ordering dependencies between DAG design steps (types must exist before lifecycles reference them, before relations/gates reference both).

## Scope

- `init` wizard offers "blank slate" alongside [[STORY-227|STORY-227-interactive-project-bootstrap-from-the-starter-config]]'s "start from starter". Blank slate walks: **types → per-type lifecycle → parent types / parent-child rules / gates → relation vocabulary → review → write**.
- Each step only offers targets that earlier steps have defined (a gate's parent, a relation's endpoints).
- A rendered **DAG summary** (types, edges, gates, relations) is shown for confirmation before anything is written.

## Acceptance criteria

- **Given** the blank-slate path, **when** I add types then design lifecycles, **then** a lifecycle edge or gate can only reference a type/status already defined; invalid references are re-prompted.
- **Given** I define a parent-child rule, **when** I pick the child and parent, **then** only already-defined types are offered, and I set severity (warning/error).
- **Given** I finish designing, **when** the wizard renders the DAG summary, **then** it lists every type, its lifecycle, gates, and relations, and asks me to confirm before writing.
- **Given** I confirm, **then** the written `.lazyspec.toml` passes `lazyspec validate` and the scaffolded dirs/templates match the designed DAG.
- **Given** I decline at the summary, **then** nothing is written and no directories are created.
- **Given** non-TTY / `--non-interactive`, **then** the blank-slate path is unreachable ([[STORY-227|STORY-227-interactive-project-bootstrap-from-the-starter-config]]'s non-interactive rule holds — writes `starter_config()`).

## Non-functional / constraints

- Ordering is enforced by the prompt sequence, not by post-hoc validation; the wizard resolves DAG dependencies as it goes.
- Reuses the [[STORY-225|STORY-225-add-a-document-type-interactively]]/226/227 `Prompter` seam and type-authoring flow; still one config writer.
- README: document the blank-slate DAG designer.

---

## Relations

**Blocked by**

- 🟢 [[STORY-227|STORY-227-interactive-project-bootstrap-from-the-starter-config]] Interactive project bootstrap from the starter config

**Implemented by** — 1/1 complete

- 🟢 [[ITERATION-328|ITERATION-328-interactive-init-blank-slate-full-dag-designer-from-scratch]] Interactive init blank-slate full DAG designer from scratch

**Implements**

- 🟢 [[RFC-062|RFC-062-interactive-config-wizard-project-bootstrap-and-type-authoring]] Interactive config wizard: project bootstrap and type authoring

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_328["ITERATION-328 Interactive init blank-slate full DAG designer from scratch"]
  RFC_062["RFC-062 Interactive config wizard: project bootstrap and type authoring"]
  STORY_227["STORY-227 Interactive project bootstrap from the starter config"]
  STORY_228["STORY-228 Interactive bootstrap: full DAG designer from scratch"]
  STORY_228 -->|implements| RFC_062
  ITERATION_328 -->|implements| STORY_228
  STORY_227 -->|blocks| STORY_228
  style STORY_228 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-228-interactive-bootstrap-full-dag-designer-from-scratch.md](https://github.com/jkaloger/lazyspec/blob/a3fd60553ae44b2ee57387e0cb922c9a43246b86/docs/stories/STORY-228-interactive-bootstrap-full-dag-designer-from-scratch.md) · mirror, do not edit here</sub>
