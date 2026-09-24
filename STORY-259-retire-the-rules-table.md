# STORY-259 — Retire the rules table

🟢 `complete` · [[story|Stories]] · 2026-08-29 · Jack Kaloger · edited 2026-09-03

> **Implements** [[RFC-067|RFC-067-consolidated-edge-table-for-the-document-dag]] Consolidated edge table for the document DAG 🟢

As a DAG designer, I want exactly one place to read the document DAG, so that a config cannot declare it twice and disagree with itself.

[[STORY-254|STORY-254-declare-an-edge-whose-target-may-be-any-of-several-types]] deliberately left `[[rules]]` working so the edge table could land incrementally. This closes that window.

## Acceptance criteria

- Given a config containing `[[rules]]`, when it loads, then load fails naming `fix --config` as the remedy, matching the [[ADR-011|ADR-011-strict-config-load-with-no-engine-baked-defaults]] strict-load pattern.
- Given a config containing only `[[edges]]`, when it loads, then it loads cleanly.
- Given the codebase after this story, when searched, then `ValidationRule` and both its variants are gone rather than deprecated.
- Given `init`, when it scaffolds a new project, then it writes `[[edges]]` and no `[[rules]]`.
- Given the README and JSON schema, when this story lands, then neither documents `[[rules]]` as current.

## Notes

Depends on [[STORY-258|STORY-258-migrate-an-existing-config-to-the-edge-table]]: users need a working escape route before the old shape becomes a hard error.

Deletion, not deprecation. Per [[RFC-042|RFC-042-unopinionated-document-types-and-relationships]]'s precedent ([[ADR-011|ADR-011-strict-config-load-with-no-engine-baked-defaults]]), lazyspec does not carry silent fallbacks in the load path.

---

## Relations

**Blocked by**

- 🟢 [[STORY-258|STORY-258-migrate-an-existing-config-to-the-edge-table]] Migrate an existing config to the edge table

**Implemented by** — 6/6 complete

- 🟢 [[ITERATION-380|ITERATION-380-re-derive-the-surviving-hierarchy-findings-from-the-edge-table]] Re-derive the surviving hierarchy findings from the edge table
- 🟢 [[ITERATION-381|ITERATION-381-retire-the-create-gate-and-the-command-that-sets-it]] Retire the create gate and the command that sets it
- 🟢 [[ITERATION-382|ITERATION-382-remove-the-rules-editor-from-the-tui-settings-panel]] Remove the rules editor from the TUI settings panel
- 🟢 [[ITERATION-383|ITERATION-383-scaffold-a-new-project-with-an-edge-table]] Scaffold a new project with an edge table
- 🟢 [[ITERATION-384|ITERATION-384-refuse-a-config-that-declares-the-rules-table]] Refuse a config that declares the rules table
- 🟢 [[ITERATION-385|ITERATION-385-delete-validationrule]] Delete ValidationRule

**Implements**

- 🟢 [[RFC-067|RFC-067-consolidated-edge-table-for-the-document-dag]] Consolidated edge table for the document DAG

**Related to**

- 🟢 [[ADR-035|ADR-035-a-traversal-row-suppresses-the-relationship-s-global-marker-for-both-roles]] A traversal row suppresses the relationship's global marker for both roles

<details><summary>Graph</summary>

```mermaid
graph LR
  ADR_035["ADR-035 A traversal row suppresses the relationship's global marker for both roles"]
  ITERATION_380["ITERATION-380 Re-derive the surviving hierarchy findings from the edge table"]
  ITERATION_381["ITERATION-381 Retire the create gate and the command that sets it"]
  ITERATION_382["ITERATION-382 Remove the rules editor from the TUI settings panel"]
  ITERATION_383["ITERATION-383 Scaffold a new project with an edge table"]
  ITERATION_384["ITERATION-384 Refuse a config that declares the rules table"]
  ITERATION_385["ITERATION-385 Delete ValidationRule"]
  RFC_067["RFC-067 Consolidated edge table for the document DAG"]
  STORY_258["STORY-258 Migrate an existing config to the edge table"]
  STORY_259["STORY-259 Retire the rules table"]
  STORY_259 -->|implements| RFC_067
  ADR_035 -->|related-to| STORY_259
  ITERATION_380 -->|implements| STORY_259
  ITERATION_381 -->|implements| STORY_259
  ITERATION_382 -->|implements| STORY_259
  ITERATION_383 -->|implements| STORY_259
  ITERATION_384 -->|implements| STORY_259
  ITERATION_385 -->|implements| STORY_259
  STORY_258 -->|blocks| STORY_259
  style STORY_259 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-259-retire-the-rules-table.md](https://github.com/jkaloger/lazyspec/blob/f7cf3546d1360fbc512ae89a9b636d09f4ad2493/docs/stories/STORY-259-retire-the-rules-table.md) · mirror, do not edit here</sub>
