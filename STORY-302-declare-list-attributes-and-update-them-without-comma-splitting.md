# STORY-302 — Declare list attributes and update them without comma splitting

🟡 `draft` · [[story|Stories]] · 2026-10-05 · Jack Kaloger · edited 2026-10-05

> **Implements** [[RFC-049|RFC-049-extensible-frontmatter-attributes-tui-sort-heuristics-and-decomposition-grouping]] Extensible frontmatter attributes, TUI sort heuristics, and decomposition grouping 🟢

## Value

As a pack author, I want a `list` attribute kind, so a document can carry several values (reviewers, components) with first-class validation instead of an undeclared comma string.

## Acceptance Criteria

- AC1: `[[types]].attributes` accepts `kind = "list"`. Frontmatter holds a YAML sequence of strings.
- AC2: A declared `list` attribute does not raise `undeclared attribute` (`src/engine/validation.rs:1721`). A non-sequence value is a type-mismatch error like other kinds.
- AC3: `update` accepts repeatable `--attr name+=value` (append, no duplicate), `--attr name-=value` (remove), and `--attr name=` (clear to empty list). `name=value` on a list sets a single-item list. Values are never split on commas.
- AC4: `config` attribute specs accept `NAME:list[:required]` (`parse_attr_spec`, `src/cli/config.rs:1155`) and round-trip through `config_write` (`src/engine/config_write.rs:205`).
- AC5: `show --json`, `list` columns and the TUI render a list attribute as its items.
- AC6: `+=`/`-=` on a non-list attribute errors.

## Scope

### In Scope

- `AttrKind::List` (`src/engine/config.rs:717`), validation, `parse_attr_pairs` (`src/cli/update.rs:146`), config CLI, JSON schema.

### Out of Scope

- Lists of non-strings.
- `enum` constrained list items (candidate follow-up).

---

## Relations

**Implements**

- 🟢 [[RFC-049|RFC-049-extensible-frontmatter-attributes-tui-sort-heuristics-and-decomposition-grouping]] Extensible frontmatter attributes, TUI sort heuristics, and decomposition grouping

<details><summary>Graph</summary>

```mermaid
graph LR
  RFC_049["RFC-049 Extensible frontmatter attributes, TUI sort heuristics, and decomposition grouping"]
  STORY_302["STORY-302 Declare list attributes and update them without comma splitting"]
  STORY_302 -->|implements| RFC_049
  style STORY_302 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-302-declare-list-attributes-and-update-them-without-comma-splitting.md](https://github.com/jkaloger/lazyspec/blob/3131a15d43616fcdda062f3d8f3af8bd6fac63b5/docs/stories/STORY-302-declare-list-attributes-and-update-them-without-comma-splitting.md) · mirror, do not edit here</sub>
