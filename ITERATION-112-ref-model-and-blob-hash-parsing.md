# ITERATION-112 — Ref model and blob hash parsing

🟢 `accepted` · [[iteration|Iterations]] · 2026-03-26 · agent · edited 2026-03-27

> **Implements** [[STORY-085|STORY-085-blob-pinning-with-semantic-hashing]] Blob Pinning with Semantic Hashing 🟢

## Changes

### Task 1: Introduce `Ref` struct to model parsed ref directives

**ACs addressed:** parse-symbol-blob-ref, parse-file-blob-ref, unpinned-ref-unchanged

**Files:**
- Modify: `src/engine/refs.rs`

**What to implement:**
Define a `Ref` struct with the following fields:
- `path: String` — the file path from the ref directive
- `symbol: Option<String>` — the optional `#symbol` fragment
- `blob_hash: Option<String>` — the optional `@{blob:<hex>}` pinning hash
- `commit_sha: Option<String>` — the legacy optional `@<hex>` commit SHA (preserved for backward compatibility)
- `span: (usize, usize)` — byte offsets of the full match in the source text

Add a `parse_refs(content: &str) -> Vec<Ref>` function that uses the updated regex to extract all ref directives from a document (skipping those inside fenced code blocks). Each parsed match populates the `Ref` struct fields: `path` is always set; `symbol` is `Some` only when `#fragment` is present; `blob_hash` is `Some` only when `@{blob:<hex>}` is present; `commit_sha` is `Some` only when the legacy `@<hex>` form is present. When neither pinning suffix appears, both `blob_hash` and `commit_sha` are `None`.

**How to verify:**
Run `cargo test` — all new unit tests from Task 2 must pass. Run existing tests `cargo test --lib refs` to confirm no regressions.

---

### Task 2: Update `REF_PATTERN` regex to capture `@{blob:hash}` syntax

**ACs addressed:** parse-symbol-blob-ref, parse-file-blob-ref, unpinned-ref-unchanged

**Files:**
- Modify: `src/engine/refs.rs`

**What to implement:**
Replace the current regex:
```
r"@ref\s+([^#@\s]+)(?:#([^@\s]+))?(?:@([a-fA-F0-9]+))?"
```
with a new regex that adds a capture group for the `@{blob:<hex>}` suffix while preserving the existing legacy `@<hex>` capture group. The new pattern should be:
```
r"@ref\s+([^#@\s]+)(?:#([^@\s]+))?(?:@\{blob:([a-fA-F0-9]+)\}|@([a-fA-F0-9]+))?"
```
Capture groups:
1. path (required)
2. symbol (optional)
3. blob hash from `@{blob:...}` (optional, new)
4. legacy commit SHA from `@...` (optional, existing — now group 4 instead of 3)

Update all call sites that reference capture group 3 (the old commit SHA) to reference group 4 instead. Specifically update `expand()` and `expand_cancellable()` in `src/engine/refs.rs` where `cap.get(3)` extracts the SHA — change to `cap.get(4)`. Add `cap.get(3)` for blob hash where needed.

**How to verify:**
Run `cargo test` — existing regex tests in `src/engine/refs.rs::tests` must still pass (the `test_ref_regex_parsing_with_sha` test will need its group index updated from 3 to 4). All expansion tests must remain green.

---

### Task 3: Wire `Ref` struct into `RefExpander` methods

**ACs addressed:** parse-symbol-blob-ref, parse-file-blob-ref, unpinned-ref-unchanged

**Files:**
- Modify: `src/engine/refs.rs`
- Modify: `src/engine/refs/resolve.rs`

**What to implement:**
Refactor `expand()` and `expand_cancellable()` to internally use `parse_refs()` (or the updated regex with the new group layout) instead of duplicating regex logic. The `resolve_ref()` signature in `resolve.rs` does not need to change yet — it still accepts the legacy `sha: Option<&str>` for resolution. The blob hash field is parsed and stored in the `Ref` struct but is not consumed during expansion in this iteration (it will be used by the drift detection pipeline in Iteration 2).

Ensure that when `blob_hash` is `Some`, the legacy `commit_sha` is `None` (the two suffixes are mutually exclusive by regex alternation). When neither suffix is present, both are `None`, and the ref is treated as unpinned.

**How to verify:**
Run `cargo test` — all existing expand tests must pass unchanged. Run `cargo test --test expand_refs_test` for integration tests.

## Test Plan

### Tests for AC: parse-symbol-blob-ref

1. **test_parse_symbol_blob_ref_basic** — Parse `**src/engine/refs.rs** @ `021d597` (RefExpander)
```rust
pub struct RefExpander {
    pub(crate) root: PathBuf,
    pub(crate) max_lines: usize,
}
````. Assert `path == "src/engine/refs.rs"`, `symbol == Some("RefExpander")`, `blob_hash == Some("a1b2c3d4")`, `commit_sha == None`.

2. **test_parse_symbol_blob_ref_full_sha** — Parse `> [unresolved: src/foo.rs#MyStruct]` (40-char hash). Assert all fields parse correctly with the full-length hash.

3. **test_parse_symbol_blob_ref_in_sentence** — Parse `"See > [unresolved: src/foo.rs#Bar] for details"`. Assert the ref is found with correct path, symbol, and blob hash, and surrounding text is not consumed.

### Tests for AC: parse-file-blob-ref

4. **test_parse_file_blob_ref** — Parse `> [unresolved: config/schema.json]`. Assert `path == "config/schema.json"`, `symbol == None`, `blob_hash == Some("cafebabe")`.

5. **test_parse_file_blob_ref_no_symbol** — Parse `**Cargo.toml** @ `021d597`
```toml
[package]
name = "lazyspec"
version = "0.12.2"
edition = "2021"
description = "A little TUI & CLI for project documentation."
license = "MIT"
repository = "https://github.com/jkaloger/lazyspec"
homepage = "https://github.com/jkaloger/lazyspec"
readme = "README.md"
default-run = "lazyspec"

[[bin]]
name = "lazyspec-app"
path = "src/bin/lazyspec-app.rs"
required-features = ["app"]

[dependencies]
ratatui = "0.30"
crossterm = "0.28"
clap = { version = "4", features = ["derive"] }
clap_complete = { version = "4", features = ["unstable-dynamic"] }
serde = { version = "1", features = ["derive"] }
schemars = "1"
serde_yaml = "0.9"
minijinja = "2"
tui-markdown = "0.3"
notify = "7"
chrono = { version = "0.4", features = ["serde"] }
toml = "0.8"
toml_edit = "0.22"
anyhow = "1"
regex = "1"
serde_json = "1"
uuid = { version = "1", features = ["v4"] }
console = "0.15"
tree-sitter = "0.24"
tree-sitter-typescript = "0.23"
tree-sitter-rust = "0.23"
crossbeam-channel = "0.5"
ratatui-image = { version = "10", default-features = false, features = ["crossterm"] }
image = { version = "0.25", default-features = false, features = ["png", "jpeg", "gif", "webp"] }
unicode-width = "0.2"
sqids = "0.4"
pulldown-cmark = "0.13"
indicatif = "0.17"
textwrap = "0.16"
tempfile = "3"
tokio = { version = "1", features = ["rt-multi-thread", "macros", "net", "time"], optional = true }
axum = { version = "0.8", optional = true }
askama = { version = "0.14", optional = true }
tauri = { version = "2.11.4", optional = true }
tauri-plugin-dialog = { version = "2", optional = true }
tower = { version = "0.5", features = ["util"], optional = true }
http = { version = "1", optional = true }
dirs = { version = "6", optional = true }
reqwest = { version = "0.13.4", default-features = false, features = ["blocking", "json", "rustls"] }
keyring = { version = "4.1.4", features = ["apple-native-keyring-store"] }
dialoguer = "0.11"
nucleo = "0.5.0"
globset = "0.4"

[build-dependencies]
tauri-build = { version = "2", optional = true }

[features]
default = []
agent = []
metrics = []
web = ["dep:tokio", "dep:axum", "dep:askama"]
app = ["web", "dep:tauri", "dep:tauri-plugin-dialog", "dep:tower", "dep:http", "dep:tauri-build", "dep:dirs"]
test-support = []

[profile.dev]
debug = "line-tables-only"

[profile.dev.package.nucleo]
opt-level = 3

[profile.dev.package.nucleo-matcher]
opt-level = 3

[profile.test]
debug = "line-tables-only"

[dev-dependencies]
lazyspec = { path = ".", features = ["test-support"] }
tower = { version = "0.5", features = ["util"] }
http = { version = "1" }
jsonschema = { version = "0.47", default-features = false }
strum = { version = "0.28", features = ["derive"] }

````. Assert `symbol` is `None` and `blob_hash` is `Some("1234abcd")`.

### Tests for AC: unpinned-ref-unchanged

6. **test_parse_unpinned_ref_with_symbol** — Parse `> [unresolved: src/foo.rs#MyStruct`.] Assert `path == "src/foo.rs"`, `symbol == Some("MyStruct")`, `blob_hash == None`, `commit_sha == None`.

7. **test_parse_unpinned_ref_path_only** — Parse `> [unresolved: src/foo.rs`.] Assert `path == "src/foo.rs"`, `symbol == None`, `blob_hash == None`, `commit_sha == None`.

8. **test_parse_legacy_commit_sha_ref** — Parse `> [unresolved: src/foo.rs#Bar]`. Assert `commit_sha == Some("abc1234")` and `blob_hash == None`. This confirms backward compatibility with the old pinning syntax.

### Regression tests

9. **test_regex_does_not_match_blob_syntax_as_legacy** — Parse `> [unresolved: src/foo.rs]`. Assert `commit_sha` is `None` (the `{blob:...}` form must not be confused with the legacy `@hex` form).

10. **test_multiple_refs_mixed_pinning** — Parse a string containing three refs: one unpinned, one with legacy SHA, one with blob hash. Assert each is parsed independently with correct field values.

11. **test_blob_ref_inside_code_fence_is_skipped** — Wrap `> [unresolved: src/foo.rs]` inside a fenced code block. Assert `parse_refs()` returns an empty list (or the ref is excluded).

12. **test_expand_with_blob_ref_falls_through_to_head** — Call `expand()` on content containing `**Cargo.toml** @ `021d597`
```toml
[package]
name = "lazyspec"
version = "0.12.2"
edition = "2021"
description = "A little TUI & CLI for project documentation."
license = "MIT"
repository = "https://github.com/jkaloger/lazyspec"
homepage = "https://github.com/jkaloger/lazyspec"
readme = "README.md"
default-run = "lazyspec"

[[bin]]
name = "lazyspec-app"
path = "src/bin/lazyspec-app.rs"
required-features = ["app"]

[dependencies]
ratatui = "0.30"
crossterm = "0.28"
clap = { version = "4", features = ["derive"] }
clap_complete = { version = "4", features = ["unstable-dynamic"] }
serde = { version = "1", features = ["derive"] }
schemars = "1"
serde_yaml = "0.9"
minijinja = "2"
tui-markdown = "0.3"
notify = "7"
chrono = { version = "0.4", features = ["serde"] }
toml = "0.8"
toml_edit = "0.22"
anyhow = "1"
regex = "1"
serde_json = "1"
uuid = { version = "1", features = ["v4"] }
console = "0.15"
tree-sitter = "0.24"
tree-sitter-typescript = "0.23"
tree-sitter-rust = "0.23"
crossbeam-channel = "0.5"
ratatui-image = { version = "10", default-features = false, features = ["crossterm"] }
image = { version = "0.25", default-features = false, features = ["png", "jpeg", "gif", "webp"] }
unicode-width = "0.2"
sqids = "0.4"
pulldown-cmark = "0.13"
indicatif = "0.17"
textwrap = "0.16"
tempfile = "3"
tokio = { version = "1", features = ["rt-multi-thread", "macros", "net", "time"], optional = true }
axum = { version = "0.8", optional = true }
askama = { version = "0.14", optional = true }
tauri = { version = "2.11.4", optional = true }
tauri-plugin-dialog = { version = "2", optional = true }
tower = { version = "0.5", features = ["util"], optional = true }
http = { version = "1", optional = true }
dirs = { version = "6", optional = true }
reqwest = { version = "0.13.4", default-features = false, features = ["blocking", "json", "rustls"] }
keyring = { version = "4.1.4", features = ["apple-native-keyring-store"] }
dialoguer = "0.11"
nucleo = "0.5.0"
globset = "0.4"

[build-dependencies]
tauri-build = { version = "2", optional = true }

[features]
default = []
agent = []
metrics = []
web = ["dep:tokio", "dep:axum", "dep:askama"]
app = ["web", "dep:tauri", "dep:tauri-plugin-dialog", "dep:tower", "dep:http", "dep:tauri-build", "dep:dirs"]
test-support = []

[profile.dev]
debug = "line-tables-only"

[profile.dev.package.nucleo]
opt-level = 3

[profile.dev.package.nucleo-matcher]
opt-level = 3

[profile.test]
debug = "line-tables-only"

[dev-dependencies]
lazyspec = { path = ".", features = ["test-support"] }
tower = { version = "0.5", features = ["util"] }
http = { version = "1" }
jsonschema = { version = "0.47", default-features = false }
strum = { version = "0.28", features = ["derive"] }

````. Since blob hash is not yet used for resolution, the expander should resolve against HEAD and produce a valid code fence output (no panic, no error).

## Notes

This iteration covers only parsing and modeling. The blob hash is captured but not yet used for drift detection or content verification. That logic belongs to Iteration 2 (semantic hashing pipeline) and Iteration 3 (pin command).

The `@{blob:hash}` and `@commitsha` suffixes are mutually exclusive by regex alternation. A ref directive cannot have both. If a user writes `> [unresolved: path#sym]@{blob:def}`, the regex will match `@abc` as legacy SHA and `@{blob:def}` will not be captured — this is acceptable and can be documented as unsupported.

---

## Relations

**Implements**

- 🟢 [[STORY-085|STORY-085-blob-pinning-with-semantic-hashing]] Blob Pinning with Semantic Hashing

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_112["ITERATION-112 Ref model and blob hash parsing"]
  STORY_085["STORY-085 Blob Pinning with Semantic Hashing"]
  ITERATION_112 -->|implements| STORY_085
  style ITERATION_112 stroke-width:3px
```

</details>

<sub>Source: [docs/iterations/ITERATION-112-ref-model-and-blob-hash-parsing.md](https://github.com/jkaloger/lazyspec/blob/021d5970ba85a507c51decb414a929610fe7b411/docs/iterations/ITERATION-112-ref-model-and-blob-hash-parsing.md) · mirror, do not edit here</sub>
