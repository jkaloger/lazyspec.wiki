# STORY-261 — Edit edges from the config CLI and init

🟢 `complete` · [[story|Stories]] · 2026-08-29 · Jack Kaloger · edited 2026-09-03

> **Implements** [[RFC-067|RFC-067-consolidated-edge-table-for-the-document-dag]] Consolidated edge table for the document DAG 🟢

As an agent, I want to declare and modify edges through the config CLI, so that I can shape a project's DAG without writing TOML by hand.

Parity with [[STORY-260|STORY-260-edit-edges-in-the-tui-settings-panel]]: per CLAUDE.md, a capability in the TUI exists in the CLI and the web view, and the reverse.

## Acceptance criteria

- Given a project, when the agent adds an edge via the config CLI, then it is written and `config --json` reflects it.
- Given an existing edge, when the agent modifies any field including the target set, then the change is written without disturbing unrelated config.
- Given an edge, when the agent removes it, then it is gone and nothing else changes.
- Given any of these commands, when `--json` is passed, then the result is machine-readable, per dictum 2.
- Given an invalid mutation, when attempted, then it is refused with the loader's own error message and the config is left untouched.
- Given `lazyspec init`, when a project is scaffolded, then it writes a starter `[[edges]]` set that loads cleanly and reproduces today's default behaviour.
- Given the README, when this story lands, then the new commands and the `[[edges]]` schema are documented.

## Notes

Touches `src/cli/config.rs`, `src/cli/init.rs`, and `src/engine/config_write.rs`.

The starter set is where wildcards earn themselves: `init` should emit a handful of readable rows, not one row per type pair.

---

## Relations

**Blocked by**

- 🟢 [[STORY-254|STORY-254-declare-an-edge-whose-target-may-be-any-of-several-types]] Declare an edge whose target may be any of several types

**Implemented by** — 6/6 complete

- 🟢 [[ITERATION-392|ITERATION-392-add-an-edge-from-the-config-cli]] Add an edge from the config CLI
- 🟢 [[ITERATION-393|ITERATION-393-edit-an-edge-s-fields-from-the-config-cli]] Edit an edge's fields from the config CLI
- 🟢 [[ITERATION-394|ITERATION-394-remove-an-edge-from-the-config-cli]] Remove an edge from the config CLI
- 🟢 [[ITERATION-395|ITERATION-395-refuse-an-invalid-edge-mutation-before-it-reaches-disk]] Refuse an invalid edge mutation before it reaches disk
- 🟢 [[ITERATION-396|ITERATION-396-scaffold-a-starter-edge-table-that-reproduces-today-s-traversal]] Scaffold a starter edge table that reproduces today's traversal
- 🟢 [[ITERATION-397|ITERATION-397-author-edges-in-the-from-scratch-wizard-and-document-the-surface]] Author edges in the from-scratch wizard, and document the surface

**Implements**

- 🟢 [[RFC-067|RFC-067-consolidated-edge-table-for-the-document-dag]] Consolidated edge table for the document DAG

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_392["ITERATION-392 Add an edge from the config CLI"]
  ITERATION_393["ITERATION-393 Edit an edge's fields from the config CLI"]
  ITERATION_394["ITERATION-394 Remove an edge from the config CLI"]
  ITERATION_395["ITERATION-395 Refuse an invalid edge mutation before it reaches disk"]
  ITERATION_396["ITERATION-396 Scaffold a starter edge table that reproduces today's traversal"]
  ITERATION_397["ITERATION-397 Author edges in the from-scratch wizard, and document the surface"]
  RFC_067["RFC-067 Consolidated edge table for the document DAG"]
  STORY_254["STORY-254 Declare an edge whose target may be any of several types"]
  STORY_261["STORY-261 Edit edges from the config CLI and init"]
  STORY_261 -->|implements| RFC_067
  ITERATION_392 -->|implements| STORY_261
  ITERATION_393 -->|implements| STORY_261
  ITERATION_394 -->|implements| STORY_261
  ITERATION_395 -->|implements| STORY_261
  ITERATION_396 -->|implements| STORY_261
  ITERATION_397 -->|implements| STORY_261
  STORY_254 -->|blocks| STORY_261
  style STORY_261 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-261-edit-edges-from-the-config-cli-and-init.md](https://github.com/jkaloger/lazyspec/blob/2c56ed0b69d66e46b6caa0309f9434b4294d8ad0/docs/stories/STORY-261-edit-edges-from-the-config-cli-and-init.md) · mirror, do not edit here</sub>
