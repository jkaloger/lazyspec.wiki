# SPEC-010 — Document Querying

🟡 `draft` · [[spec|Specs]] · 2026-03-25 · jkaloger · edited 2026-03-26
[[#cli|Tag-cli]] [[#querying|Tag-querying]] [[#search|Tag-search]]

## Summary

The `show`, `list`, and `search` commands form the read path of the CLI. Each delegates to the engine's `Store` for data retrieval and applies its own formatting layer for human or JSON output. All three commands share a common pattern: resolve inputs, query the store, render results.

## Show

The `show` command displays a single document resolved by shorthand ID or literal path. Resolution tries the path first, then falls back to shorthand matching via `resolve_shorthand_or_path`.

> [unresolved: src/cli/resolve.rs#resolve_shorthand_or_path]

When multiple documents match an unqualified shorthand (e.g. two documents whose canonical name starts with the same prefix), the resolver returns an `Ambiguous` error. The human output lists each matching path and asks the user to be more specific. The JSON output returns a structured `ambiguous_id` error object with the matching paths.

**src/engine/store.rs** @ `7b2e5ae` (ResolveError)
```rust
pub enum ResolveError {
    NotFound(String),
    Ambiguous { id: String, matches: Vec<PathBuf> },
}
```

The display layout renders a title box, then a metadata line (type, status, author), optional tags, and an optional parent reference. A horizontal separator divides the header from the body. If the document has children (folder-based child documents), a "Children" section is appended listing each child's title and qualified shorthand.

**src/cli/show.rs** @ `7b2e5ae` (run)
```rust
pub fn run(out: &mut dyn std::io::Write, store: &Store, id: &str, args: ShowArgs) -> Result<()> {
    let doc = match resolve_shorthand_or_path(store, id) {
        Ok(doc) => doc,
        Err(ResolveError::Ambiguous { id, matches }) => {
            eprintln!("Ambiguous ID '{}' matches multiple documents:", id);
            for m in &matches {
                eprintln!("  {}", m.display());
            }
            eprintln!("Specify the full path to show a specific document.");
            return Ok(());
        }
        Err(ResolveError::NotFound(id)) => {
            return Err(anyhow::anyhow!("document not found: {}", id));
        }
    };

    let colors = StatusColors::load(store.root()).unwrap_or_default();
    writeln!(out, "{}", title_box(&doc.title))?;
    writeln!(
        out,
        "{} {}  {} {}  {} {}",
        dim("Type:"),
        bold(&doc.doc_type.to_string()),
        dim("Status:"),
        styled_status(&colors, doc.doc_type.as_str(), &doc.status),
        dim("Author:"),
        bold(&doc.author),
    )?;
    if !doc.tags.is_empty() {
        writeln!(out, "{} {}", dim("Tags:"), doc.tags.join(", "))?;
    }
    if let Some(assignee) = &doc.assignee {
        writeln!(out, "{} {}", dim("Assignee:"), bold(assignee))?;
    }
    write!(out, "{}", pin_rows(doc))?;
    // RFC-069's one staleness line, unconditional: a document with neither a
    // review anchor nor globs still reports a band, off its own date. Unstyled,
    // because the wording is the contract `show --json` carries the same facts
    // under (DICTUM-006).
    writeln!(
        out,
        "staleness: {}",
        compute(
            store.governs_root(),
            StalenessTerms::of(args.config, doc),
            doc,
            args.git,
            &StalenessCache::load(store.root()),
        )
    )?;
    if let Some(parent_path) = store.parent_of(&doc.path) {
        if let Some(parent) = store.get(parent_path) {
            writeln!(
                out,
                "{} {} {}",
                dim("Parent:"),
                bold(&parent.title),
                dim(&parent.path.to_string_lossy()),
            )?;
        }
    }
    writeln!(out, "{}", separator())?;

    let body = if args.expand {
        store.get_body_expanded(&doc.path, args.max_ref_lines, args.fs)?
    } else {
        store.get_body_raw(&doc.path, args.fs)?
    };
    writeln!(out, "{}", strip_html_comments(&body))?;

    if args.parts {
        for part in &doc.parts {
            let part_body = if args.expand {
                store.get_part_body_expanded(&part.path, args.max_ref_lines, args.fs)?
            } else {
                store.get_part_body_raw(&part.path, args.fs)?
            };
            writeln!(out)?;
            writeln!(out, "## {}", part.name)?;
            writeln!(out)?;
            writeln!(out, "{}", strip_html_comments(&part_body))?;
        }
    }

    let child_paths = store.children_of(&doc.path);
    if !child_paths.is_empty() {
        writeln!(out)?;
        writeln!(out, "{}", dim("Children:"))?;
        for cp in child_paths {
            if let Some(child) = store.get(cp) {
                let parent_dir = cp.parent().and_then(|p| p.file_name()).unwrap_or_default();
                let file_stem = cp.file_stem().unwrap_or_default();
                let qualified_shorthand = format!(
                    "{}/{}",
                    parent_dir.to_string_lossy(),
                    file_stem.to_string_lossy()
                );
                writeln!(out, "  - {}  ({})", child.title, qualified_shorthand)?;
            }
        }
    }

    if !doc.parts.is_empty() || !doc.sidecars.is_empty() {
        writeln!(out)?;
        writeln!(out, "{}", dim("Parts:"))?;
        for part in &doc.parts {
            writeln!(out, "  - {}  ({})", part.name, part.path.display())?;
        }
        for sidecar in &doc.sidecars {
            writeln!(out, "  - {}", sidecar.display())?;
        }
    }

    Ok(())
}
```

Body content is either raw or expanded. When `-e` / `--expand-references` is passed, `@ref` directives in the body are resolved inline via `RefExpander`, with each expansion truncated to `--max-ref-lines` lines (default 25). Without the flag, `@ref` directives appear as-is.

**src/engine/refs.rs** @ `7b2e5ae` (RefExpander)
```rust
pub struct RefExpander {
    pub(crate) root: PathBuf,
    pub(crate) max_lines: usize,
}
```

JSON output uses `doc_to_json_with_family`, which includes parent and children metadata alongside the standard document fields. The body is added as a string field, respecting the same expand/raw toggle.

**src/cli/json.rs** @ `7b2e5ae` (doc_to_json_with_family)
```rust
pub fn doc_to_json_with_family(doc: &DocMeta, store: &Store) -> Value {
    let mut json = doc_to_json(doc);
    let obj = json.as_object_mut().unwrap();

    let child_paths = store.children_of(&doc.path);
    if !child_paths.is_empty() {
        let children: Vec<Value> = child_paths
            .iter()
            .filter_map(|cp| {
                store.get(cp).map(|child| {
                    serde_json::json!({
                        "path": child.path.to_string_lossy(),
                        "title": child.title,
                    })
                })
            })
            .collect();
        obj.insert("children".to_string(), Value::Array(children));
    }

    if let Some(parent_path) = store.parent_of(&doc.path) {
        if let Some(parent) = store.get(parent_path) {
            obj.insert(
                "parent".to_string(),
                serde_json::json!({
                    "path": parent.path.to_string_lossy(),
                    "title": parent.title,
                }),
            );
        }
    }

    if doc.virtual_doc {
        obj.insert("virtual_doc".to_string(), Value::Bool(true));
    }

    json
}
```

## List

The `list` command retrieves all documents from the store, applies optional `--type` and `--status` filters, and sorts by date ascending (with path as tiebreaker).

**src/cli/list.rs** @ `7b2e5ae` (run)
```rust
pub fn run(store: &Store, doc_type: Option<&str>, status: Option<&str>, json: bool) {
    let mut docs = store.list(&build_filter(doc_type, status));
    docs.sort_by(|a, b| DocMeta::sort_by_date(a, b));

    if json {
        let output = json_output(&docs, store);
        println!("{}", output);
    } else {
        let colors = StatusColors::load(store.root()).unwrap_or_default();
        for doc in docs {
            let card = doc_card(
                &colors,
                &doc.title,
                &doc.doc_type,
                &doc.status,
                doc.assignee.as_deref(),
                &doc.path,
            );
            if let Some(parent_path) = store.parent_of(&doc.path) {
                let parent_title = store
                    .get(parent_path)
                    .map(|p| p.title.as_str())
                    .unwrap_or("unknown");
                println!("{}  {}", card, dim(&format!("(child of {})", parent_title)));
            } else {
                println!("{}", card);
            }
        }
    }
}
```

Filtering is handled by constructing a `Filter` struct with optional `doc_type` and `status` fields. The store's `list` method applies these predicates over its document map.

**src/engine/store.rs** @ `7b2e5ae` (Filter)
```rust
pub struct Filter {
    pub doc_type: Option<DocType>,
    pub status: Option<Status>,
    pub tag: Option<String>,
}
```

Results are sorted via `DocMeta::sort_by_date`, which orders oldest-first and breaks ties lexicographically by path.

**src/engine/document.rs** @ `7b2e5ae` (sort_by_date)
```rust
pub fn sort_by_date(a: &DocMeta, b: &DocMeta) -> std::cmp::Ordering {
        a.date.cmp(&b.date).then_with(|| a.path.cmp(&b.path))
    }
```

For human output, each document renders as a `doc_card` (type badge, title, status, path). Child documents display a parentage annotation ("child of Parent Title") next to their card. JSON output uses `doc_to_json_with_family` for each document, producing an array that includes parent/children metadata.

## Search

The `search` command performs case-insensitive substring matching across three fields in priority order: title, tags, then body. A document appears at most once in results; the first matching field wins.

**src/cli/search.rs** @ `7b2e5ae` (run)
```rust
pub fn run(store: &Store, query: &str, doc_type: Option<&str>, json: bool, fs: &dyn FileSystem) {
    let mut results = store.search(query, fs);
    filter_results(&mut results, doc_type);

    if json {
        println!("{}", json_output(&results));
    } else {
        print!("{}", human_output(store, query, &results));
    }
}
```

**src/engine/store.rs** @ `7b2e5ae` (search)
```rust
pub fn search(&self, query: &str, fs: &dyn FileSystem) -> Vec<SearchResult<'_>> {
        let pattern = Pattern::parse(query, CaseMatching::Ignore, Normalization::Smart);
        let mut matcher = Matcher::new(NucleoConfig::DEFAULT);
        let mut buf: Vec<char> = Vec::new();
        let mut results = Vec::new();
        let as_path = relative_to_governs_root(&self.root, &self.governs_root, Path::new(query));

        for meta in self.docs.values() {
            let body = self.cached_or_read_body(meta, fs);
            if let Some((score, match_field, snippet)) = score_doc_fields(
                &pattern,
                &mut matcher,
                &mut buf,
                query,
                &meta.title,
                &meta.tags,
                &meta.path,
                body.as_deref(),
                as_path
                    .as_deref()
                    .and_then(|rel| matching_glob(self.governs_globs.get(&meta.path)?, rel)),
            ) {
                results.push(SearchResult {
                    doc: meta,
                    match_field,
                    snippet,
                    score,
                });
            }
        }

        results.sort_by(|a, b| {
            b.score
                .cmp(&a.score)
                .then_with(|| a.doc.path.cmp(&b.doc.path))
        });
        results
    }
```

Title matches use the full title as the snippet. Tag matches use the matched tag. Body matches extract a context window of roughly 40 characters before and after the match position, producing a trimmed snippet displayed between ellipses.

Results are sorted by date (same ordering as `list`). An optional `--type` filter narrows results after the search completes, retaining only documents of the specified type.

**src/cli/search.rs** @ `7b2e5ae` (filter_results)
```rust
fn filter_results<'a>(results: &mut Vec<SearchResult<'a>>, doc_type: Option<&str>) {
    if let Some(dt) = doc_type {
        if let Ok(ft) = dt.parse::<DocType>() {
            results.retain(|r| r.doc.doc_type == ft);
        }
    }
}
```

Human output renders each result as a `doc_card` annotated with the match field in brackets, followed by the snippet on a second line. When no results match, a "No results" message is printed. JSON output produces an array where each entry includes the standard document fields plus `match_field` and `snippet`.

---

<sub>Source: [docs/specs/SPEC-010-document-querying.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/specs/SPEC-010-document-querying.md) · mirror, do not edit here</sub>
