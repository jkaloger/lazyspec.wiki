# STORY-298 — Resolve Jest/Vitest test blocks as TypeScript @ref symbols

🟡 `draft` · [[story|Stories]] · 2026-10-05 · Jack Kaloger · edited 2026-10-05

> **Implements** [[RFC-019|RFC-019-inline-type-references-with-ref]] Inline type references with @ref 🟢

## Context

`> [unresolved: foo.test.ts#<title>`] fails for Jest/Vitest tests. The matcher only accepts declarations with a `name` field. `it("title", ...)` and `test("title", ...)` are `call_expression` nodes with a string first argument, so they never match.

## Acceptance Criteria

- **Given** a `.ts` file with `it("does x", ...)` or `test("does x", ...)`
  **When** `> [unresolved: file#does] x` is resolved
  **Then** the whole call expression (statement) is returned.

- **Given** a `describe("suite", ...)` block
  **When** `> [unresolved: file#suite`] is resolved
  **Then** the whole `describe` call is returned.

- **Given** an `it` nested inside a `describe`
  **When** `> [unresolved: file#<its] title>` is resolved
  **Then** the nested test is found.

- **Given** a callee `it.skip`, `it.only`, `test.skip`, `test.only`, `describe.skip`, or `describe.only`
  **When** its title is referenced
  **Then** it resolves like the plain form.

- **Given** a title written as a template literal with no substitutions
  **When** it is referenced
  **Then** it matches like a string literal.

- **Given** an existing function, class, or other named declaration
  **When** it is referenced
  **Then** lookup is unchanged.

- **Given** two tests with the same title
  **When** the title is referenced
  **Then** the first match in document order is returned.

- **Given** a declaration and a test block with the same name, in either order
  **When** the name is referenced
  **Then** the declaration is returned. The declaration search runs over the whole tree first; test blocks are only a fallback.

- **Given** a title containing spaces
  **When** written as `> [unresolved: file#"title"`] (optionally with `\"` inside, and a trailing `@{blob:..}` or `@sha`)
  **Then** the text between the quotes is the symbol. Unquoted refs parse as before. `pin` keeps the quotes. An unterminated quote parses as an unquoted symbol.

## Scope

### In Scope

- Title matching for `it`, `test`, `describe` and their `.skip`/`.only` forms in TypeScript.
- Deterministic first-match on duplicate titles.
- Quoted `#"symbol"` form in `@ref`.

### Out of Scope

- `describe > it` path syntax. Revisit when a real duplicate title appears.
- Other test frameworks and `.each` table forms.

---

## Relations

**Implemented by** — 0/1 complete

- 🟡 [[ITERATION-449|ITERATION-449-typescript-test-block-symbol-lookup]] TypeScript test block symbol lookup

**Implements**

- 🟢 [[RFC-019|RFC-019-inline-type-references-with-ref]] Inline type references with @ref

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_449["ITERATION-449 TypeScript test block symbol lookup"]
  RFC_019["RFC-019 Inline type references with @ref"]
  STORY_298["STORY-298 Resolve Jest/Vitest test blocks as TypeScript @ref symbols"]
  STORY_298 -->|implements| RFC_019
  ITERATION_449 -->|implements| STORY_298
  style STORY_298 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-298-resolve-jest-vitest-test-blocks-as-typescript-ref-symbols.md](https://github.com/jkaloger/lazyspec/blob/3131a15d43616fcdda062f3d8f3af8bd6fac63b5/docs/stories/STORY-298-resolve-jest-vitest-test-blocks-as-typescript-ref-symbols.md) · mirror, do not edit here</sub>
