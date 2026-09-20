# SPEC-006 — Symbol Extraction

🟡 `draft` · [[spec|Specs]] · 2026-03-25 · jkaloger · edited 2026-09-07
[[#engine|Tag-engine]] [[#tree-sitter|Tag-tree-sitter]] [[#symbols|Tag-symbols]]

> **Implements** [[STORY-056|STORY-056-tree-sitter-symbol-extraction]] Tree-sitter symbol extraction 🟢

## Summary

Symbol extraction resolves `@ref` directives to concrete source code. Given a file path and symbol name, the system parses the file with tree-sitter, walks the concrete syntax tree, and returns the full text span of the matching definition. Two languages are supported: Rust and TypeScript.

## The SymbolExtractor Trait

**src/engine/symbols.rs** @ `2c56ed0` (SymbolExtractor)
```rust
pub trait SymbolExtractor {
    fn extract(&self, source: &str, symbol: &str) -> Option<String>;
}
```

The `SymbolExtractor` trait defines a single method, `extract(&self, source: &str, symbol: &str) -> Option<String>`. Callers pass the raw source text and a symbol name; the extractor returns the full source text of the matched node, or `None` if no match is found. The trait is public and object-safe, so new language extractors can be added without modifying existing code.

## CST Walk

**src/engine/symbols.rs** @ `2c56ed0` (find_symbol_node)
```rust
fn find_symbol_node(
    cursor: &mut TreeCursor,
    source: &str,
    symbol: &str,
    match_node_types: &[&str],
) -> Option<String> {
    let node = cursor.node();
    let node_type = node.kind();

    if match_node_types.contains(&node_type) {
        let name_node = node
            .child_by_field_name("name")
            .or_else(|| node.child_by_field_name("type"));
        if let Some(name_node) = name_node {
            let name = source.get(name_node.start_byte()..name_node.end_byte());
            if name == Some(symbol) {
                let start = node.start_byte();
                let end = node.end_byte();
                return Some(source[start..end].to_string());
            }
        }
    }

    if cursor.goto_first_child() {
        loop {
            if let Some(result) = find_symbol_node(cursor, source, symbol, match_node_types) {
                return Some(result);
            }
            if !cursor.goto_next_sibling() {
                break;
            }
        }
        cursor.goto_parent();
    }

    None
}
```

Both extractors delegate to `find_symbol_node`, a recursive function that walks the tree-sitter CST using a `TreeCursor`. It accepts a list of node type strings to match against. For each node whose `kind()` matches one of those types, it checks the `name` field first, then falls back to the `type` field (which is how `impl_item` nodes are matched, since impl blocks expose their target type via the `type` field rather than `name`). When a match is found, the function returns the full byte span of the node as a `String`. The walk is depth-first: it descends into the first child, then iterates siblings, and backtracks to the parent.

## TypeScript Extractor

**src/engine/symbols.rs** @ `2c56ed0` (TypeScriptSymbolExtractor)
```rust
pub struct TypeScriptSymbolExtractor;
```

`TypeScriptSymbolExtractor` uses the `tree-sitter-typescript` grammar. It matches the following node types:

- `type_alias` and `type_alias_declaration` -- covers `type Foo = ...` declarations
- `interface_declaration` -- covers `interface Foo { ... }`
- `class_declaration` -- covers `class Foo { ... }` including inheritance via `extends`
- `function_declaration` -- covers `function foo(...)` including `async function`
- `enum_declaration` -- covers `enum Foo { ... }` including string-valued enums

## Rust Extractor

**src/engine/symbols.rs** @ `2c56ed0` (RustSymbolExtractor)
```rust
pub struct RustSymbolExtractor;
```

`RustSymbolExtractor` uses the `tree-sitter-rust` grammar. It matches the following node types:

- `struct_item` -- named structs, tuple structs, and unit structs
- `enum_item` -- enums with unit, tuple, or struct variants
- `function_item` -- free functions (`fn` / `pub fn`)
- `trait_item` -- trait definitions
- `impl_item` -- inherent impl blocks and trait impl blocks (matched via the `type` field, not `name`)
- `type_item` -- type aliases (`type Foo = ...`)
- `const_item` -- constants (`const FOO: T = ...`)
- `static_item` -- statics (`static FOO: T = ...`)
- `macro_definition` -- `macro_rules!` definitions

## Name Resolution

The extractor returns the first matching node encountered during the depth-first walk. When a source file contains both a `struct_item` and an `impl_item` for the same name, the struct is returned because it appears earlier in the tree. There is no mechanism to request a specific occurrence or to return multiple matches.

## Parser Lifecycle

Each call to `extract` constructs a new `Parser`, sets the language, and parses the source from scratch. There is no parser reuse or incremental parsing across calls.

## Extension

New languages are added by implementing `SymbolExtractor` and registering the implementation in `RefExpander::extract_symbol()` for the relevant file extension. The trait's single-method design keeps the contract minimal.

---

## Relations

**Implements**

- 🟢 [[STORY-056|STORY-056-tree-sitter-symbol-extraction]] Tree-sitter symbol extraction

<details><summary>Graph</summary>

```mermaid
graph LR
  SPEC_006["SPEC-006 Symbol Extraction"]
  STORY_056["STORY-056 Tree-sitter symbol extraction"]
  SPEC_006 -->|implements| STORY_056
  style SPEC_006 stroke-width:3px
```

</details>

<sub>Source: [docs/specs/SPEC-006-symbol-extraction.md](https://github.com/jkaloger/lazyspec/blob/2c56ed0b69d66e46b6caa0309f9434b4294d8ad0/docs/specs/SPEC-006-symbol-extraction.md) · mirror, do not edit here</sub>
