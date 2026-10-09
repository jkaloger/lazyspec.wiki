# RFC-009 — Codebase Quality Baseline

🟢 `accepted` · [[rfc|RFCs]] · 2026-03-05 · agent · edited 2026-03-06
[[#refactor|Tag-refactor]] [[#quality|Tag-quality]] [[#testing|Tag-testing]]

## Summary

A full code review surfaced structural debt across the engine, CLI, and TUI layers. The codebase works correctly but has accumulated duplication, dead code, and missing test coverage as features were added rapidly.

This RFC defines a quality baseline: a set of refactoring and testing work that reduces maintenance risk without changing user-facing behavior. All changes are internal.

## Intent

The codebase grew from ~0 to ~3.2k lines of source (plus ~2.1k lines of tests) over a short period. Feature velocity was prioritised over consolidation. The result is functional but has predictable debt:

- Shared logic duplicated across modules (frontmatter parsing appears 4 times)
- Dead code left behind after superseding implementations (`validate()` / `ValidationError`)
- String-based dispatching where type-safe parsing should exist (`DocType`, `Status`, `RelationType` parsed from strings in 5+ manual match blocks)
- A 500-line `store.rs` that handles loading, querying, search, and validation
- 17 test files with no shared fixtures
- 19 of 36 public TUI `App` methods untested

None of these are bugs. They're friction points that compound as the codebase grows.

## Scope

Five work streams, ordered by dependency:

### 1. Engine Cleanup
Consolidate frontmatter parsing, remove dead validation code, add `FromStr` trait impls, drop unused dependencies. Lowest risk, highest immediate payoff.

### 2. CLI and TUI Cleanup
Eliminate boilerplate in `main.rs`, extract TUI key handlers into testable `App` methods, fix YAML round-trip formatting destruction in `update.rs`.

### 3. Test Infrastructure
Create shared test fixtures (`tests/common/mod.rs`) to replace the duplicated setup patterns across 17 test files.

### 4. Validation Module Extraction
Move validation logic out of `store.rs` into `src/engine/validation.rs`. Keeps store focused on data loading and querying.

### 5. TUI Test Coverage
Cover the 19 untested `App` methods, particularly search, scrolling, relations navigation, and the new `handle_key` dispatch (added by stream 2).

## Out of Scope

- No new user-facing features
- No API changes (all public interfaces preserved)
- No changes to document format or frontmatter schema
- Fuzzy search (using the unused `nucleo` dep) is a feature, not a refactor

## Risks

Low. Every change is behavior-preserving. The existing test suite is the verification for streams 1-4. Stream 5 adds new tests.

The main risk is streams 1 and 2 touching many files. Keeping them as separate, ordered iterations mitigates this.

## Stories

This RFC decomposes into two Stories:
- **Engine and CLI Quality** (streams 1, 2, 3, 4): consolidation and infrastructure
- **TUI Test Coverage** (stream 5): coverage for untested App methods

---

## Relations

**Implemented by** — 0/2 complete

- 🟢 [[STORY-028|STORY-028-engine-and-cli-quality]] Engine and CLI Quality
- 🟢 [[STORY-029|STORY-029-tui-test-coverage]] TUI Test Coverage

**Related to**

- 🟢 [[AUDIT-001|AUDIT-001-architecture-documentation-review]] Architecture Documentation Review
- 🟢 [[RFC-012|RFC-012-architecture-review-yagni-dry-cleanup]] Architecture Review: YAGNI/DRY Cleanup
- 🟢 [[RFC-024|RFC-024-github-actions-ci-cd]] GitHub Actions CI/CD
- 🟢 [[RFC-032|RFC-032-code-quality-remediation-audit-007-findings]] Code Quality Remediation: AUDIT-007 Findings

<details><summary>Graph</summary>

```mermaid
graph LR
  AUDIT_001["AUDIT-001 Architecture Documentation Review"]
  RFC_009["RFC-009 Codebase Quality Baseline"]
  RFC_012["RFC-012 Architecture Review: YAGNI/DRY Cleanup"]
  RFC_024["RFC-024 GitHub Actions CI/CD"]
  RFC_032["RFC-032 Code Quality Remediation: AUDIT-007 Findings"]
  STORY_028["STORY-028 Engine and CLI Quality"]
  STORY_029["STORY-029 TUI Test Coverage"]
  AUDIT_001 -->|related-to| RFC_009
  RFC_012 -->|related-to| RFC_009
  RFC_024 -->|related-to| RFC_009
  RFC_032 -->|related-to| RFC_009
  STORY_028 -->|implements| RFC_009
  STORY_029 -->|implements| RFC_009
  style RFC_009 stroke-width:3px
```

</details>

<sub>Source: [docs/rfcs/RFC-009-codebase-quality-baseline.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/rfcs/RFC-009-codebase-quality-baseline.md) · mirror, do not edit here</sub>
