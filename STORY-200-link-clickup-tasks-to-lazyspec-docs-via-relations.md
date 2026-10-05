# STORY-200 — Link ClickUp tasks to lazyspec docs via relations

🟢 `complete` · [[story|Stories]] · 2026-07-05 · unknown · edited 2026-07-10

> **Implements** [[RFC-056|RFC-056-clickup-store]] ClickUp store 🟢

As a developer, I want to link a ClickUp-backed doc to other lazyspec docs (RFC/story/spec) so ClickUp-tracked work joins lazyspec's relation graph.

Implements [[RFC-056|RFC-056-clickup-store]] (ClickUp store). Journey step: manage. Depends on the read-skeleton story (needs doc-id resolution from the read path).

## Acceptance criteria

- Given a ClickUp-backed doc, when I run `lazyspec link <task> implements RFC-056`, then the relation persists by serializing lazyspec relation data (the `issue_body.rs` YAML relations-block format) into a configured ClickUp *text* custom field as a full-replace write — not a relationship-type field, not ClickUp's native dependency/linked-task API — so targets in any store (e.g. a filesystem RFC) are representable.
- Given a fetched task carrying relation data in its custom field, when I run `context --json`, then its relations resolve the same as filesystem docs.
- Given the custom-field map config (`clickup_custom_field_map`), then relation types and any non-native attribute resolve by name/id.

## Non-functional

- One custom-field mechanism handles every relation type lazyspec persists; this does not generalize the existing `github_native` mechanism into a parallel `clickup_native` path.

---

## Relations

**Implemented by** — 2/2 complete

- 🟢 [[ITERATION-275|ITERATION-275-decode-clickup-custom-field-relations-on-read]] Decode ClickUp custom-field relations on read
- 🟢 [[ITERATION-278|ITERATION-278-persist-clickup-relations-via-link-custom-field-write]] Persist ClickUp relations via link custom-field write

**Implements**

- 🟢 [[RFC-056|RFC-056-clickup-store]] ClickUp store

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_275["ITERATION-275 Decode ClickUp custom-field relations on read"]
  ITERATION_278["ITERATION-278 Persist ClickUp relations via link custom-field write"]
  RFC_056["RFC-056 ClickUp store"]
  STORY_200["STORY-200 Link ClickUp tasks to lazyspec docs via relations"]
  STORY_200 -->|implements| RFC_056
  ITERATION_275 -->|implements| STORY_200
  ITERATION_278 -->|implements| STORY_200
  style STORY_200 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-200-link-clickup-tasks-to-lazyspec-docs-via-relations.md](https://github.com/jkaloger/lazyspec/blob/3131a15d43616fcdda062f3d8f3af8bd6fac63b5/docs/stories/STORY-200-link-clickup-tasks-to-lazyspec-docs-via-relations.md) · mirror, do not edit here</sub>
