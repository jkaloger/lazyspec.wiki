# STORY-056 — Tree-sitter symbol extraction

🟢 `accepted` · [[story|Stories]] · 2026-03-11 · agent · edited 2026-03-27

> **Implements** [[RFC-019|RFC-019-inline-type-references-with-ref]] Inline type references with @ref 🟢

## Context

This story implements the symbol extraction layer for `@ref` directive expansion. The extraction uses tree-sitter to parse source files and extract type definitions by symbol name. This enables accurate extraction regardless of formatting, comments, or nesting.

## Acceptance Criteria

- **Given** a TypeScript source file containing a named type alias
  **When** `TypeScriptSymbolExtractor::extract()` is called with the source and type name
  **Then** it returns the full type definition including the type name

- **Given** a TypeScript source file containing an interface declaration
  **When** `TypeScriptSymbolExtractor::extract()` is called with the source and interface name
  **Then** it returns the full interface definition including all properties and methods

- **Given** a Rust source file containing a struct declaration
  **When** `RustSymbolExtractor::extract()` is called with the source and struct name
  **Then** it returns the full struct definition including all fields

- **Given** a Rust source file containing an enum declaration
  **When** `RustSymbolExtractor::extract()` is called with the source and enum name
  **Then** it returns the full enum definition including all variants

- **Given** a source file with a symbol that does not exist
  **When** the extractor is called with the non-existent symbol name
  **Then** it returns `None`

- **Given** a SymbolExtractor trait implementation
  **When** new language grammars need to be added
  **Then** they can implement the trait without modifying existing code

## Scope

### In Scope

- Add `tree-sitter` crate dependency to Cargo.toml
- Add `tree-sitter-typescript` crate dependency
- Add `tree-sitter-rust` crate dependency
- Define `SymbolExtractor` trait with `extract(source: &str, symbol: &str) -> Option<String>`
- Implement `TypeScriptSymbolExtractor` using tree-sitter-typescript grammar
- Implement `RustSymbolExtractor` using tree-sitter-rust grammar
- Extract named types, interfaces (TypeScript), types/aliases (TypeScript), structs (Rust), enums (Rust)
- Use tree-sitter queries to find symbol definitions by name
- Return full definition as string including the type name
- Make trait extensible for future languages

### Out of Scope

- CLI flag gating (`-e`/`--expand-references`)
- TUI lazy loading / async expansion
- Additional language grammars beyond TypeScript and Rust

## Implementation Notes

Shipped in commit 9d2a03b. The `SymbolExtractor` trait and both extractors live in `src/engine/symbol_extractor.rs`. Tests are inline in the module. Known issues: duplicated `visit_node` logic between extractors, potential double-advance sibling bug in tree cursor walk.

---

## Relations

**Implemented by** — 0/2 complete

- 🟢 [[ITERATION-050|ITERATION-050-tree-sitter-symbol-extraction]] Tree-sitter symbol extraction
- 🟡 [[SPEC-006|SPEC-006-symbol-extraction]] Symbol Extraction

**Implements**

- 🟢 [[RFC-019|RFC-019-inline-type-references-with-ref]] Inline type references with @ref

**Related to**

- ⚪ [[BUG-038|BUG-038-rust-symbol-extraction-omits-leading-attributes-and-doc-comments]] Rust symbol extraction omits leading attributes and doc comments

<details><summary>Graph</summary>

```mermaid
graph LR
  BUG_038["BUG-038 Rust symbol extraction omits leading attributes and doc comments"]
  ITERATION_050["ITERATION-050 Tree-sitter symbol extraction"]
  RFC_019["RFC-019 Inline type references with @ref"]
  SPEC_006["SPEC-006 Symbol Extraction"]
  STORY_056["STORY-056 Tree-sitter symbol extraction"]
  STORY_056 -->|implements| RFC_019
  BUG_038 -->|related-to| STORY_056
  ITERATION_050 -->|implements| STORY_056
  SPEC_006 -->|implements| STORY_056
  style STORY_056 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-056-tree-sitter-symbol-extraction.md](https://github.com/jkaloger/lazyspec/blob/3131a15d43616fcdda062f3d8f3af8bd6fac63b5/docs/stories/STORY-056-tree-sitter-symbol-extraction.md) · mirror, do not edit here</sub>
