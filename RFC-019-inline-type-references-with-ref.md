# RFC-019 — Inline type references with @ref

🟢 `accepted` · [[rfc|RFCs]] · 2026-03-10 · jkaloger · edited 2026-03-15
[[#refs|Tag-refs]] [[#types|Tag-types]] [[#rendering|Tag-rendering]]

## Summary

Documents should be able to reference types from source files using `@ref` directives. When rendered (via `lazyspec show` or TUI), these directives expand into fenced code blocks showing the extracted type definition. An optional git SHA pins the reference to a specific commit, creating permalink-style references.

## Problem

Spec documents frequently refer to types defined in code. Today, authors copy-paste type definitions into documents, which drift out of sync as code evolves. There's no way to create a living reference that stays current, or a pinned reference that captures a type at a specific point in time.

## Syntax

```
@ref src/tui/agent.rs#AgentRecord@HEAD
```

```
@ref <path>#<symbol>
@ref <path>#<symbol>@<sha>
```

- `path` -- relative file path from the repo root (e.g. `src/types/user.ts`)
- `symbol` -- the named type, interface, struct, or enum to extract
- `sha` (optional) -- git commit SHA to resolve against. When omitted, resolves against HEAD.

### Examples

```markdown
See the user profile shape:

@ref src/types/user.ts#UserProfile

And the version we shipped in v1:

@ref src/types/user.ts#UserProfile@a1b2c3d
```

Expands to:

````markdown
See the user profile shape:

```ts
type UserProfile = {
  id: string;
  email: string;
}
```

And the version we shipped in v1:

```ts
type UserProfile = {
  id: string;
}
```
````

## Design

### Ref expansion as a body transform

The current rendering pipeline is:

```
Store::get_body() -> raw markdown -> render (CLI print / tui_markdown)
```

This becomes:

```
Store::get_body() -> expand_refs() -> rendered markdown -> render
```

`expand_refs()` scans the body for `@ref` directives, resolves each one, and replaces it with a fenced code block. The language tag on the fence is derived from the file extension (`.ts` -> `ts`, `.rs` -> `rust`, etc.).

### File resolution

| Ref form | Resolution |
|----------|-----------|
| `> [unresolved: path#symbol`] | `git show HEAD:<path>`, extract symbol |
| `> [unresolved: path#symbol]@sha` | `git show <sha>:<path>`, extract symbol |

Using `git show` rather than reading the working tree means refs are reproducible -- they resolve against committed state. This also makes SHA-scoped refs work uniformly: same mechanism, different revision.

If git is unavailable or the path doesn't exist at the given revision, the ref is unresolvable.

### Symbol extraction with tree-sitter

Tree-sitter parses the file into an AST. A query then extracts the named symbol's full definition. This gives accurate extraction regardless of formatting, comments, or nesting.

Initial language support: TypeScript and Rust. Each language needs:
- A tree-sitter grammar (crate dependency)
- A symbol query pattern (e.g. "find `type_alias_declaration` where name matches")

The extraction interface should be a trait so new languages can be added by implementing the trait and registering a grammar + query.

```
@draft SymbolExtractor {
  fn extract(source: &str, symbol: &str) -> Option<String>
}

@draft RefExpander {
  fn expand_refs(body: &str, repo_root: &Path) -> String
}
```

### Unresolved refs

When a ref can't be resolved (file not found, symbol not found, bad SHA), it renders as a warning block:

```markdown
> ⚠️ [unresolved: src/types/user.ts#UserProfile]
> Could not find symbol UserProfile in src/types/user.ts
```

This is non-blocking -- the rest of the document renders normally.

### Crate dependencies

| Crate | Purpose |
|-------|---------|
| `tree-sitter` | Core parsing runtime |
| `tree-sitter-typescript` | TypeScript grammar |
| `tree-sitter-rust` | Rust grammar |

These are compile-time dependencies. The grammars include C source that gets compiled during build, which will increase build time.

## Stories

1. **Ref parsing and expansion pipeline** -- Parse `@ref` directives from markdown bodies, wire up `expand_refs()` as a transform step in `get_body()`, resolve file content via `git show`.

2. **Tree-sitter symbol extraction** -- Integrate tree-sitter with TypeScript and Rust grammars. Implement the extractor trait. Extract named types, interfaces, structs, and enums from source.

3. **Rendering integration** -- Expand refs in CLI `show` output and TUI preview. Handle unresolved refs with warning placeholders. Detect language from file extension for code fence tags.

---

## Relations

**Implemented by** — 0/5 complete

- 🟢 [[STORY-055|STORY-055-ref-parsing-and-expansion-pipeline]] Ref parsing and expansion pipeline
- 🟢 [[STORY-056|STORY-056-tree-sitter-symbol-extraction]] Tree-sitter symbol extraction
- 🟢 [[STORY-057|STORY-057-rendering-integration]] Rendering integration
- 🟢 [[STORY-058|STORY-058-ref-expansion-hardening-and-performance]] Ref expansion hardening and performance
- 🟡 [[STORY-298|STORY-298-resolve-jest-vitest-test-blocks-as-typescript-ref-symbols]] Resolve Jest/Vitest test blocks as TypeScript @ref symbols

**Related to**

- 🟢 [[AUDIT-001|AUDIT-001-architecture-documentation-review]] Architecture Documentation Review
- ⚪ [[BUG-038|BUG-038-rust-symbol-extraction-omits-leading-attributes-and-doc-comments]] Rust symbol extraction omits leading attributes and doc comments
- 🟢 [[ITERATION-056|ITERATION-056-replace-hardcoded-code-blocks-with-sha-pinned-ref-directives]] Replace hardcoded code blocks with SHA-pinned @ref directives
- 🟡 [[RFC-026|RFC-026-evergreen-architecture-documentation-skills]] Evergreen Architecture Documentation Skills
- 🟡 [[RFC-034|RFC-034-spec-certification-and-drift-detection]] Spec Certification and Drift Detection

<details><summary>Graph</summary>

```mermaid
graph LR
  AUDIT_001["AUDIT-001 Architecture Documentation Review"]
  BUG_038["BUG-038 Rust symbol extraction omits leading attributes and doc comments"]
  ITERATION_056["ITERATION-056 Replace hardcoded code blocks with SHA-pinned @ref directives"]
  RFC_019["RFC-019 Inline type references with @ref"]
  RFC_026["RFC-026 Evergreen Architecture Documentation Skills"]
  RFC_034["RFC-034 Spec Certification and Drift Detection"]
  STORY_055["STORY-055 Ref parsing and expansion pipeline"]
  STORY_056["STORY-056 Tree-sitter symbol extraction"]
  STORY_057["STORY-057 Rendering integration"]
  STORY_058["STORY-058 Ref expansion hardening and performance"]
  STORY_298["STORY-298 Resolve Jest/Vitest test blocks as TypeScript @ref symbols"]
  AUDIT_001 -->|related-to| RFC_019
  BUG_038 -->|related-to| RFC_019
  ITERATION_056 -->|related-to| RFC_019
  RFC_026 -->|related-to| RFC_019
  RFC_034 -->|related-to| RFC_019
  STORY_055 -->|implements| RFC_019
  STORY_056 -->|implements| RFC_019
  STORY_057 -->|implements| RFC_019
  STORY_058 -->|implements| RFC_019
  STORY_298 -->|implements| RFC_019
  style RFC_019 stroke-width:3px
```

</details>

<sub>Source: [docs/rfcs/RFC-019-inline-type-references-with-ref.md](https://github.com/jkaloger/lazyspec/blob/3131a15d43616fcdda062f3d8f3af8bd6fac63b5/docs/rfcs/RFC-019-inline-type-references-with-ref.md) · mirror, do not edit here</sub>
