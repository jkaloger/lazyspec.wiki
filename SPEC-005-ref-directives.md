# SPEC-005 — Ref Directives

🟡 `draft` · [[spec|Specs]] · 2026-03-25 · jkaloger · edited 2026-10-05
[[#refs|Tag-refs]] [[#engine|Tag-engine]] [[#expansion|Tag-expansion]]

> **Related to** [[STORY-055|STORY-055-ref-parsing-and-expansion-pipeline]] Ref parsing and expansion pipeline 🟢
>
> **Related to** [[STORY-057|STORY-057-rendering-integration]] Rendering integration 🟢
>
> **Related to** [[STORY-058|STORY-058-ref-expansion-hardening-and-performance]] Ref expansion hardening and performance 🟢

## Summary

Spec documents and other markdown bodies can reference source code inline using `@ref` directives. Rather than pasting code into documents (where it rots), authors write a short directive and the engine expands it at display time against a git revision. The raw directive is stored; the expansion is ephemeral.

## Syntax

Ref directives are parsed by a single regex defined as a module-level constant:

**src/engine/refs.rs** @ `7b2e5ae` (REF_PATTERN)
```rust
pub const REF_PATTERN: &str = r##"@ref\s+([^#@\s]+)(?:#("(?:[^"\\\n]|\\[^\n])*"|[^@\s]+))?(?:@\{blob:([a-fA-F0-9]+)\}|@([a-fA-F0-9]+))?"##;
```

The pattern decomposes each directive into a file path (required), a symbol or line number after `#` (optional, bare or quoted), a blob hash after `@{blob:` (optional), and a hex SHA after `@` (optional). This yields these practical forms:

- `> [unresolved: src/foo.rs`] resolves the entire file.
- `> [unresolved: src/foo.rs#MyStruct`] resolves a named symbol within the file.
- `> [unresolved: src/foo.rs#42`] resolves line 42 of the file.
- `> [unresolved: src/foo.rs#MyStruct]` resolves a symbol at a pinned git commit.
- `> [unresolved: src/foo.test.ts#"does] a thing"` resolves a symbol whose name contains spaces, such as a Jest or Vitest test title. The text between the quotes is passed to the extractor as-is; `\"` stands for a literal quote and `\\` for a literal backslash; any other backslash is kept as written. A blob or SHA suffix follows the closing quote, and `pin` re-emits the quotes. A quoted symbol cannot span lines: an opening quote with no closing quote on the same line falls back to a bare symbol.

Path segments may not contain `#`, `@`, or whitespace. SHA fragments must be hexadecimal.

## The RefExpander

**src/engine/refs.rs** @ `7b2e5ae` (RefExpander)
```rust
pub struct RefExpander {
    pub(crate) root: PathBuf,
    pub(crate) max_lines: usize,
}
```

`RefExpander` holds a repository root path and a `max_lines` ceiling (default 25). Two constructors exist: `new` sets the default, `with_max_lines` allows callers to override. The TUI path uses the default; the CLI `get_body_expanded` on `Store` passes a caller-chosen limit.

### Expansion Pipeline

The `expand` method drives a straightforward pipeline. It compiles the regex, identifies all matches in the input, skips any that fall inside existing fenced code blocks, resolves each match through git, and applies replacements in reverse offset order so that earlier substitutions do not invalidate later byte positions.

**src/engine/refs/resolve.rs** @ `7b2e5ae` (resolve_ref)
```rust
pub(super) fn resolve_ref(
        &self,
        path: &str,
        symbol: Option<&str>,
        sha: Option<&str>,
        head_sha: Option<&str>,
    ) -> Result<String> {
        let rev = sha.unwrap_or("HEAD");
        let output = Command::new("git")
            .args(["show", &format!("{}:{}", rev, path)])
            .current_dir(&self.root)
            .output()?;

        if !output.status.success() {
            let label = match symbol {
                Some(sym) => format!("{}#{}", path, sym),
                None => path.to_string(),
            };
            return Ok(format!("> [unresolved: {}]", label));
        }

        let file_content = String::from_utf8_lossy(&output.stdout);

        let content = if let Some(sym) = symbol {
            if sym.bytes().all(|b| b.is_ascii_digit()) {
                let line_num: usize = sym.parse().unwrap_or(0);
                let lines: Vec<&str> = file_content.lines().collect();
                if line_num == 0 || line_num > lines.len() {
                    return Ok(format!("> [unresolved: {}#{}]", path, sym));
                }
                lines[line_num - 1].to_string()
            } else {
                match self.extract_symbol(path, sym, &file_content) {
                    Some(content) => content,
                    None => return Ok(format!("> [unresolved: {}#{}]", path, sym)),
                }
            }
        } else {
            file_content.to_string()
        };

        let display_sha = sha.unwrap_or_else(|| head_sha.unwrap_or("HEAD"));

        let suffix = match symbol {
            Some(sym) if sym.bytes().all(|b| b.is_ascii_digit()) => format!(" (L{})", sym),
            Some(sym) => format!(" ({})", sym),
            None => String::new(),
        };

        let caption = format!("**{}** @ `{}`{}", path, display_sha, suffix);
        let lang = language_from_extension(path);

        let lines: Vec<&str> = content.lines().collect();
        let truncated = if lines.len() > self.max_lines {
            let remaining = lines.len() - self.max_lines;
            let comment = truncation_comment(lang, remaining);
            format!("{}\n{}", lines[..self.max_lines].join("\n"), comment)
        } else {
            content
        };

        Ok(format!("{}\n```{}\n{}\n```", caption, lang, truncated))
    }
```

Resolution shells out to `git show {rev}:{path}`, where `rev` defaults to `HEAD` when no SHA is pinned. If git fails (missing file, bad SHA, unreachable rev), the directive is replaced with a blockquote marker: `> [unresolved: path#symbol]`. This is a non-fatal fallback; the rest of the document expands normally.

When a symbol fragment is present, the resolver branches on whether it is all-ASCII-digit. Numeric fragments are treated as 1-indexed line numbers and produce a single-line expansion. Non-numeric fragments are routed through language-specific symbol extractors (Rust and TypeScript are supported via tree-sitter). If the extractor returns nothing, the unresolved marker is emitted.

### Output Format

Each resolved directive expands into a caption line followed by a fenced code block:

```
**path** @ `sha` (symbol)
```lang
<content>
```
```

The caption includes the file path, the short SHA (resolved once per expansion pass via `git rev-parse --short HEAD`), and a parenthetical showing the symbol name or line number. When no SHA is pinned, the current HEAD short hash is displayed.

### Language Detection

**src/engine/refs/resolve.rs** @ `7b2e5ae` (language_from_extension)
```rust
pub fn language_from_extension(path: &str) -> &'static str {
    let ext = Path::new(path)
        .extension()
        .and_then(|e| e.to_str())
        .unwrap_or("");
    match ext {
        "ts" | "tsx" => "ts",
        "js" | "jsx" => "javascript",
        "rs" => "rust",
        "py" => "python",
        "go" => "go",
        "java" => "java",
        "c" | "h" => "c",
        "cpp" | "hpp" => "cpp",
        "md" => "markdown",
        "json" => "json",
        "yaml" | "yml" => "yaml",
        "toml" => "toml",
        _ => "",
    }
}
```

The `language_from_extension` function maps file extensions to code fence language tags. It covers TypeScript (`.ts`/`.tsx` to `ts`), JavaScript, Rust, Python, Go, Java, C, C++, Markdown, JSON, YAML, and TOML. Unrecognized extensions produce an empty string.

### Truncation

When the resolved content exceeds `max_lines`, only the first `max_lines` lines are kept and a language-appropriate truncation comment is appended. Python, YAML, and TOML use `#` comments; Markdown uses HTML comments; everything else uses `//`.

**src/engine/refs/resolve.rs** @ `7b2e5ae` (truncation_comment)
```rust
fn truncation_comment(lang: &str, remaining: usize) -> String {
    match lang {
        "python" | "yaml" | "toml" => format!("# ... ({} more lines)", remaining),
        "markdown" => format!("<!-- ... ({} more lines) -->", remaining),
        _ => format!("// ... ({} more lines)", remaining),
    }
}
```

## Code Fence Detection

**src/engine/refs/code_fence.rs** @ `7b2e5ae` (find_fenced_code_ranges)
```rust
pub fn find_fenced_code_ranges(content: &str) -> Vec<(usize, usize)> {
    let mut ranges = Vec::new();
    let mut pos = 0;
    let bytes = content.as_bytes();
    while pos < bytes.len() {
        if bytes[pos] == b'`'
            && pos + 2 < bytes.len()
            && bytes[pos + 1] == b'`'
            && bytes[pos + 2] == b'`'
        {
            let fence_start = pos;
            pos += 3;
            while pos < bytes.len() && bytes[pos] != b'\n' {
                pos += 1;
            }
            let mut found_close = false;
            while pos < bytes.len() {
                if bytes[pos] == b'\n'
                    && pos + 3 < bytes.len()
                    && bytes[pos + 1] == b'`'
                    && bytes[pos + 2] == b'`'
                    && bytes[pos + 3] == b'`'
                {
                    pos += 4;
                    while pos < bytes.len() && bytes[pos] != b'\n' {
                        pos += 1;
                    }
                    ranges.push((fence_start, pos));
                    found_close = true;
                    break;
                }
                pos += 1;
            }
            if !found_close {
                ranges.push((fence_start, bytes.len()));
            }
        } else {
            pos += 1;
        }
    }
    ranges
}
```

Refs that appear inside existing fenced code blocks must not be expanded (this prevents recursive expansion of previously-expanded output). The `find_fenced_code_ranges` function scans content byte-by-byte for triple-backtick fence pairs and returns their byte ranges. An unclosed fence extends to EOF.

**src/engine/refs/code_fence.rs** @ `7b2e5ae` (is_inside_fence)
```rust
pub fn is_inside_fence(ranges: &[(usize, usize)], offset: usize) -> bool {
    ranges
        .iter()
        .any(|&(start, end)| offset >= start && offset < end)
}
```

`is_inside_fence` checks whether a given byte offset falls within any fenced range. The `expand` method calls this for every regex match and skips those inside fences.

## Cancellable Expansion

The TUI needs to expand refs in a background thread and discard results when the user navigates away. `expand_cancellable` mirrors `expand` but accepts an `AtomicBool` flag. Before resolving each match, it checks the flag and returns `Ok(None)` if cancellation has been signalled. This avoids wasted git calls when the user switches documents quickly.

**src/engine/refs.rs** @ `7b2e5ae` (expand_cancellable)
```rust
pub fn expand_cancellable(&self, content: &str, cancel: &AtomicBool) -> Result<Option<String>> {
        let parsed = parse_refs(content);
        let head_sha = self.resolve_head_short_sha();
        let mut result = content.to_string();
        let mut offsets: Vec<(usize, usize, String)> = Vec::new();

        for r in &parsed {
            if cancel.load(Ordering::Relaxed) {
                return Ok(None);
            }
            // blob_hash is parsed and stored but not yet used for resolution;
            // pass only the legacy commit_sha to resolve_ref.
            let sha = r.commit_sha.as_deref();

            let expanded =
                self.resolve_ref(&r.path, r.symbol.as_deref(), sha, head_sha.as_deref())?;
            offsets.push((r.span.0, r.span.1, expanded));
        }

        for (start, end, expanded) in offsets.into_iter().rev() {
            result.replace_range(start..end, &expanded);
        }

        Ok(Some(result))
    }
```

The TUI integration in `App::request_expansion` spawns a thread, passes a cancellation token, and stores the token so that a subsequent navigation can set it. When the expansion thread returns `None`, the result is silently dropped.

## DiskCache

**src/engine/cache.rs** @ `7b2e5ae` (DiskCache)
```rust
pub struct DiskCache {
    /// `None` when there is no user state dir: nothing is cached.
    dir: Option<PathBuf>,
}
```

Expanded bodies are cached on disk at `~/.lazyspec/cache/` to avoid repeated git and tree-sitter work. Cache keys combine three components: a version constant (`CACHE_VERSION`, currently 3), a hash of the document path, and a hash of the raw body content. The key format is `v{VERSION}_{PATH_HASH}_{BODY_HASH}`.

This scheme provides automatic invalidation: when the document body changes, the body hash changes, so the old cache entry is never read. The version constant allows the format to evolve without stale entries causing problems.

Four operations are exposed: `read` returns a cached expansion or `None`, `write` stores an expansion, `invalidate` removes all entries for a given path (by scanning filenames for the path hash substring), and `clear` removes every entry in the cache directory.

The TUI checks the cache before spawning an expansion thread. If a cache hit occurs, the expanded body is sent directly to the UI without any git calls.

## Symbol Extraction

The `extract_symbol` method on `RefExpander` dispatches to language-specific extractors based on file extension. Only `.ts`/`.tsx` (TypeScript) and `.rs` (Rust) are currently supported. Other extensions cause the symbol lookup to return `None`, which produces the unresolved marker. The extractors use tree-sitter grammars to locate named definitions in the source text.

---

## Relations

**Related to**

- 🟢 [[STORY-055|STORY-055-ref-parsing-and-expansion-pipeline]] Ref parsing and expansion pipeline
- 🟢 [[STORY-057|STORY-057-rendering-integration]] Rendering integration
- 🟢 [[STORY-058|STORY-058-ref-expansion-hardening-and-performance]] Ref expansion hardening and performance

<details><summary>Graph</summary>

```mermaid
graph LR
  SPEC_005["SPEC-005 Ref Directives"]
  STORY_055["STORY-055 Ref parsing and expansion pipeline"]
  STORY_057["STORY-057 Rendering integration"]
  STORY_058["STORY-058 Ref expansion hardening and performance"]
  SPEC_005 -->|related-to| STORY_055
  SPEC_005 -->|related-to| STORY_057
  SPEC_005 -->|related-to| STORY_058
  style SPEC_005 stroke-width:3px
```

</details>

<sub>Source: [docs/specs/SPEC-005-ref-directives.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/specs/SPEC-005-ref-directives.md) · mirror, do not edit here</sub>
