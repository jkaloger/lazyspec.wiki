# ITERATION-449 — TypeScript test block symbol lookup

🟡 `draft` · [[iteration|Iterations]] · 2026-10-05 · Jack Kaloger · edited 2026-10-05

> **Implements** [[STORY-298|STORY-298-resolve-jest-vitest-test-blocks-as-typescript-ref-symbols]] Resolve Jest/Vitest test blocks as TypeScript @ref symbols 🟡

## Changes

All in `src/engine/symbols.rs`. Test-first.

- T1: failing tests, TS fixtures. Cover each [[STORY-298|STORY-298-resolve-jest-vitest-test-blocks-as-typescript-ref-symbols]] AC: `it`, `test`, `describe`, nested, `.skip`/`.only`, template literal, dup title, existing decl unchanged.
- T2: TS matcher. Add `call_expression` to TS `match_node_types`. Existing `name`/`type` field path untouched.
- T3: `call_title(node, source)` helper. Callee = `identifier` in {`it`,`test`,`describe`} or `member_expression` with object in set, property in {`skip`,`only`}. First arg = `string` (strip quotes) or `template_string` with no `template_substitution` child. Else `None`.
- T4: `find_symbol_node`. If node is `call_expression`, compare `call_title` to symbol. Else existing logic.
- T5: return range. Whole call. Prefer enclosing `expression_statement` (include trailing `;`).
- T6: traversal. Pre-order document order, so first match wins on dup. Recurse into call args so nested `it` in `describe` callback found.
- T7: Rust/other langs unaffected. Run full symbols suite.
- T8: quoted form. Regex group 2: `("(?:[^"\\]|\\.)*"|[^@\s]+)`. Groups 1-4 indices unchanged. `Ref.quoted: bool`; strip quotes, unescape `\"`. Test-first.
- T9: `Ref::symbol_text` re-quotes + escapes. `pin` target + new ref use it (round-trip keeps quotes).
- T10: audit consumers. validation (`REF_RE` group 1 only), cascade (group 0 only): no change, add tests. TUI: `contains("> [unresolved: ")`] gate only, no change.
- T11: e2e test. Body `> [unresolved: x.test.ts#"does] a thing"` -> parse -> `resolve_ref` -> `it` block.
- T12: docs. README, [[SPEC-005|SPEC-005-ref-directives]], skills grep.

## Test Plan

- AC1: `it("a")` and `test("a")` return full statement text.
- AC2: `describe("s")` returns whole block.
- AC3: nested `it` inside `describe` found.
- AC4: `it.skip`, `it.only`, `test.skip`, `test.only`, `describe.skip`, `describe.only` each resolve.
- AC5: `` it(`a`) `` matches; `` it(`a${x}`) `` does not.
- AC6: existing function/class/const lookups pass unchanged.
- AC7: two `it("dup")` -> first returned.
- AC9: `#"a b"` -> symbol `a b`. `\"` unescaped. `#"a b"@{blob:ab}`, `#"a b"@ab12` parse suffix. Unquoted unchanged.
- AC9: unterminated `#"a b` -> bare symbol `"a`, no panic.
- AC9: pin quoted ref -> `#"a b"@{blob:..}`; re-pin stable.
- AC9: e2e parse -> resolve -> `it` block.
- `cargo clippy -- -D warnings`.

## Notes

- `describe > it` path syntax out of scope.
- `.each` forms out of scope.
- Non-matching callee (`foo("title")`) must not match.

---

## Relations

**Implements**

- 🟡 [[STORY-298|STORY-298-resolve-jest-vitest-test-blocks-as-typescript-ref-symbols]] Resolve Jest/Vitest test blocks as TypeScript @ref symbols

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_449["ITERATION-449 TypeScript test block symbol lookup"]
  STORY_298["STORY-298 Resolve Jest/Vitest test blocks as TypeScript @ref symbols"]
  ITERATION_449 -->|implements| STORY_298
  style ITERATION_449 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-449-typescript-test-block-symbol-lookup.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/iterations/ITERATION-449-typescript-test-block-symbol-lookup.md) · mirror, do not edit here</sub>
