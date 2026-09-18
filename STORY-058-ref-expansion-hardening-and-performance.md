# STORY-058 — Ref expansion hardening and performance

🟢 `accepted` · [[story|Stories]] · 2026-03-12 · jkaloger · edited 2026-03-27

> **Implements** [[RFC-019|RFC-019-inline-type-references-with-ref]] Inline type references with @ref 🟢

## Context

[[RFC-019|RFC-019-inline-type-references-with-ref]]'s initial implementation (commit 9d2a03b) shipped all three stories in one commit. The code works but has bugs, naming issues, missing CLI flags, and synchronous TUI rendering that will freeze on large documents. This story covers the cleanup, CLI gating, and async TUI expansion.

## Acceptance Criteria

- **Given** a TypeScript or Rust source file with multiple type definitions
  **When** the symbol extractor is called
  **Then** it finds the correct symbol without skipping any (no double-advance bug)

- **Given** `lazyspec show RFC-001`
  **When** the document contains `@ref` directives
  **Then** refs are shown raw (unexpanded) by default

- **Given** `lazyspec show -e RFC-001`
  **When** the document contains `@ref` directives
  **Then** refs are expanded into fenced code blocks

- **Given** `lazyspec search "query"`
  **When** documents contain `@ref` directives
  **Then** search uses raw bodies (no git calls during search)

- **Given** an unresolvable `@ref` directive
  **When** expansion runs
  **Then** the output is `> [unresolved: path#symbol]` (blockquote format, not HTML comment)

- **Given** a document with `@ref` directives viewed in the TUI
  **When** the document is first selected
  **Then** the raw body is shown immediately with a loading indicator, and the expanded body replaces it once ready

- **Given** the user switches documents in the TUI
  **When** the previous document was still expanding
  **Then** the stale expansion is discarded and the new document begins loading

- **Given** ref expansion logic
  **When** inspecting module structure
  **Then** expansion lives in `src/engine/ref_expander.rs`, not as methods on `Store`

- **Given** the `./skills/build/SKILL.md` and `./skills/write-rfc/SKILL.md` files
  **When** an agent reads them
  **Then** they contain guidance on `@ref` syntax and the `-e` flag

## Scope

### In Scope

- Fix duplicate `visit_node` logic in symbol extractors
- Fix double-advance sibling bug in tree cursor walk
- Align test regex with production regex
- Remove debug eprintln from tests
- Extract ref expansion from Store into `ref_expander.rs` module
- Fix warning format to match spec (blockquote, not HTML comment)
- Add `-e`/`--expand-references` flag to CLI `show`
- Split `get_body` into raw and expanded variants
- Fix search to use raw body
- Update README with `-e` flag and `@ref` syntax docs
- Async TUI body expansion with background thread + cache
- Loading indicator in TUI preview while expanding
- Cache invalidation on document switch and file watch events
- Update skills (build, write-rfc, resolve-context) with `@ref` and `-e` guidance

### Out of Scope

- Additional language grammars (Python, Go, etc.)
- > [unresolved: validation] rules (checking refs resolve at validate time)
- TUI-specific expand toggle

---

## Relations

**Implemented by** — 1/6 complete

- 🟢 [[ITERATION-053|ITERATION-053-ref-expansion-code-fixes-and-module-extraction]] Ref expansion code fixes and module extraction
- 🟢 [[ITERATION-054|ITERATION-054-cli-expand-references-flag-and-search-fix]] CLI expand-references flag and search fix
- 🟢 [[ITERATION-055|ITERATION-055-tui-async-ref-expansion-and-skill-updates]] TUI async ref expansion and skill updates
- 🟢 [[ITERATION-057|ITERATION-057-pubsub-expansion-architecture-with-disk-cache]] Pubsub expansion architecture with disk cache
- ⚫ [[ITERATION-058|ITERATION-058-ref-line-numbers-captions-and-max-length-truncation]] ~~Ref line numbers, captions, and max-length truncation~~
- 🟢 [[ITERATION-065|ITERATION-065-fix-ref-symbol-extraction-falling-back-to-whole-file]] Fix @ref symbol extraction falling back to whole file

**Implements**

- 🟢 [[RFC-019|RFC-019-inline-type-references-with-ref]] Inline type references with @ref

**Related to**

- 🟡 [[SPEC-005|SPEC-005-ref-directives]] Ref Directives

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_053["ITERATION-053 Ref expansion code fixes and module extraction"]
  ITERATION_054["ITERATION-054 CLI expand-references flag and search fix"]
  ITERATION_055["ITERATION-055 TUI async ref expansion and skill updates"]
  ITERATION_057["ITERATION-057 Pubsub expansion architecture with disk cache"]
  ITERATION_058["ITERATION-058 Ref line numbers, captions, and max-length truncation"]
  ITERATION_065["ITERATION-065 Fix @ref symbol extraction falling back to whole file"]
  RFC_019["RFC-019 Inline type references with @ref"]
  SPEC_005["SPEC-005 Ref Directives"]
  STORY_058["STORY-058 Ref expansion hardening and performance"]
  STORY_058 -->|implements| RFC_019
  ITERATION_053 -->|implements| STORY_058
  ITERATION_054 -->|implements| STORY_058
  ITERATION_055 -->|implements| STORY_058
  ITERATION_057 -->|implements| STORY_058
  ITERATION_058 -->|implements| STORY_058
  ITERATION_065 -->|implements| STORY_058
  SPEC_005 -->|related-to| STORY_058
  style STORY_058 stroke-width:3px
```

</details>

<sub>Source: [docs/stories/STORY-058-ref-expansion-hardening-and-performance.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/stories/STORY-058-ref-expansion-hardening-and-performance.md) · mirror, do not edit here</sub>
