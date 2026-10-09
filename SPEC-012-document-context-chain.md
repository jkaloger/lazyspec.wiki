# SPEC-012 — Document Context Chain

🟡 `draft` · [[spec|Specs]] · 2026-03-25 · jkaloger · edited 2026-09-07
[[#cli|Tag-cli]] [[#context|Tag-context]] [[#relationships|Tag-relationships]]

> **Related to** [[STORY-019|STORY-019-context-command]] Context Command 🟢
>
> **Related to** [[STORY-054|STORY-054-forward-and-backward-context-with-related-records]] Forward and Backward Context with Related Records 🟢

## Summary

The `lazyspec context` command resolves a document's full lineage by walking `implements` relationships upward and collecting forward implementors and related documents. The result is a `ResolvedContext` describing the backward ancestor *set* as a directed graph, the forward implementors, the related records, and an explicit reference to the requested `target` document.

> [unresolved: src/cli/context.rs#ResolvedContext]

The backward ancestor set is a list of `ContextNode` entries, each carrying its in-graph `implements` edges (the resolved paths of the parents it points at). This makes the lineage an addressable graph rather than a positional chain: there is no `chain` vector and no `target_index`, only the node set, its edges, and the explicit `target`. Two output modes render this structure for human and machine consumers.

> [unresolved: src/cli/context.rs#ContextNode]

## Chain Resolution

> [unresolved: src/cli/context.rs#resolve_chain]

`resolve_chain` accepts a `Store` and a shorthand ID string. It first calls `resolve_shorthand` to locate the target document, mapping `ResolveError` variants into `anyhow` errors. For `NotFound`, the message is `"document not found: {id}"`. For `Ambiguous`, the message lists all matching paths and prompts the user to specify the full path.

**src/engine/store.rs** @ `7b2e5ae` (resolve_shorthand)
```rust
pub fn resolve_shorthand(&self, id: &str) -> Result<&DocMeta, ResolveError> {
        let Some((parent_id, child_stem)) = id.split_once('/') else {
            return self.resolve_unqualified(id);
        };

        // Mirror resolve_unqualified: collect every prefix match, prefer an
        // exact parent id, and error on genuine ambiguity rather than letting
        // HashMap iteration order pick RFC-12 for `RFC-1/...` (AUDIT-018 C6).
        let parent_matches: Vec<&DocMeta> = self
            .docs
            .values()
            .filter(|d| {
                !self.parent_of.contains_key(&d.path)
                    && canonical_name(&d.path)
                        .map(|n| n.starts_with(parent_id))
                        .unwrap_or(false)
            })
            .collect();

        let parent = match parent_matches.len() {
            0 => return Err(ResolveError::NotFound(id.to_string())),
            1 => parent_matches[0],
            _ => parent_matches
                .iter()
                .find(|d| d.id == parent_id)
                .copied()
                .ok_or_else(|| ResolveError::Ambiguous {
                    id: parent_id.to_string(),
                    matches: parent_matches.iter().map(|d| d.path.clone()).collect(),
                })?,
        };

        let child_paths = self
            .children
            .get(&parent.path)
            .ok_or_else(|| ResolveError::NotFound(id.to_string()))?;

        child_paths
            .iter()
            .find_map(|cp| {
                let stem = cp.file_stem().and_then(|f| f.to_str())?;
                if stem.starts_with(child_stem) {
                    self.docs.get(cp)
                } else {
                    None
                }
            })
            .ok_or_else(|| ResolveError::NotFound(id.to_string()))
    }
```

From the resolved document, the function performs a breadth-first traversal upward over *all* `implements` relations, not just a single parent. Each node's `related` entries are inspected for `Implements` relations, and every relation whose `target` path resolves through `Store::get` contributes a DAG edge to that parent; the parent is then enqueued for its own ancestor walk. A parent listed more than once on a single node contributes a single edge. This allows a document to implement multiple parents, so the lineage is a directed acyclic graph rather than a linear chain. Parents are followed only when `Store::get` resolves the relation target; unresolvable targets are skipped.

A `HashSet<PathBuf>` seen-set governs the traversal. It serves two purposes: it deduplicates shared ancestors so a diamond (two paths converging on the same ancestor) visits that ancestor only once, and it guards against cycles — a node that has already been seen is not re-enqueued, so cyclic `implements` input terminates instead of looping forever.

The discovered nodes are emitted in a deterministic root-first topological order. A node appears only after all of its in-graph parents, with ready nodes broken by path for stability. For a single-parent graph this reduces to the old chain order (root first, requested document last). Cyclic input has no valid topological order, so once no node has all its parents satisfied the remaining nodes are appended path-ordered; the node set is always complete, with each node present exactly once.

> [unresolved: src/cli/context.rs#topo_order]

The `target` field is an explicit reference to the originally-requested document, replacing the old positional `target_index`. Renderers and consumers identify the requested document by matching `doc.path` against `target.path` rather than relying on a position in a chain.

## Forward Context

After building the backward node set, `resolve_chain` collects forward context: documents that implement the target. It queries `Store.reverse_links` for the target's path, filters to entries where the relation type is `Implements`, and resolves each source path through the store. Only direct implementors of the target are included; the traversal does not recurse transitively.

**src/engine/store.rs** @ `7b2e5ae` (Store)
```rust
pub struct Store {
    pub(crate) root: PathBuf,
    pub(crate) docs: HashMap<PathBuf, DocMeta>,
    pub(crate) forward_links: HashMap<PathBuf, Vec<Link>>,
    pub(crate) reverse_links: HashMap<PathBuf, Vec<Link>>,
    pub(crate) children: HashMap<PathBuf, Vec<PathBuf>>,
    pub(crate) parent_of: HashMap<PathBuf, PathBuf>,
    pub(crate) parse_errors: Vec<ParseError>,
    /// Load-time conditions that are not parse errors and not fatal: today, an
    /// absolute external `dir` that does not exist (STORY-283 AC6). The engine
    /// records them; CLI and TUI print them.
    pub(crate) warnings: Vec<String>,
    /// Which (source type, relationship, target type) triples form the
    /// parent-child DAG walked by
    /// [`resolve_chain`](crate::engine::context::resolve_chain) and
    /// [`resolve_forest`](crate::engine::context::resolve_forest), and which
    /// join the related neighbourhood `resolve_chain` surfaces beside it.
    pub(crate) traversal_walk: TraversalWalk,
    /// Raw document bodies memoized on first read during [`search`](Store::search),
    /// so repeated fuzzy queries (a live TUI filter re-runs on every keystroke)
    /// score body text from memory instead of re-reading each file from disk.
    /// Startup stays metadata-only (ADR-013): nothing is loaded here until a
    /// search touches the body. Entries are dropped on `reload_file`/`remove_file`
    /// so a changed body is re-read (file-watch invalidation).
    pub(crate) body_cache: std::sync::Mutex<HashMap<PathBuf, String>>,
    /// The code root `governs` globs are matched relative to: `[governs] root`
    /// resolved against the docs root and lexically normalized, so a docs-repo
    /// split (`root = "../app"`) points outside the store (RFC-068).
    pub(crate) governs_root: PathBuf,
    /// Each document's compiled `governs` globs, paired with the source text of
    /// the entry they came from. Documents with no pins are absent.
    pub(crate) governs_globs: HashMap<PathBuf, Vec<(String, GlobMatcher)>>,
    /// Each loaded type directory, in the same path form as document paths, so
    /// [`reload_file`](Store::reload_file) classifies bundles as the loader did.
    pub(crate) type_dirs: Vec<PathBuf>,
}
```

## Related Records

Related records are gathered by a breadth-first traversal over `related-to` links, bounded by the `--depth N` flag (default `1`). Frontier 0 is the set of context documents in `nodes`. Each hop examines the current frontier's `related-to` links in *both* directions — `Store.forward_links` and `Store.reverse_links`, selecting entries with `RelationType::RelatedTo` — and follows them to undiscovered documents. A document discovered at hop `h` is recorded with `distance = h` and `via = <path of the document it was reached through>`, and joins the next frontier. The traversal stops after `depth` hops, so nothing more than `depth` `related-to` links away from the chain appears.

Documents already present among the context nodes are excluded from related records entirely; they are never recorded regardless of distance. Dedup is by path with first-discovery-wins semantics: a document reachable by several routes is recorded exactly once, at the *shortest* hop count, so its `distance` is always the minimum number of `related-to` links from the chain (a document reachable at both 1 and 2 hops is recorded once at distance 1). The traversal is deterministic: the frontier and each node's neighbours are path-sorted before expansion, so on a same-hop tie the lexicographically-smallest `via` wins.

With the default `depth == 1` this reduces exactly to the prior behaviour — the direct `related-to` neighbours of the context documents, each at distance 1 — so the default is backward compatible. Every related entry carries three tags alongside its frontmatter: `relation` (always `"related-to"`), `distance` (the shortest hop count), and `via` (the path of the document it was reached through). See [JSON Output](#json-output) for the serialized shape.

**src/engine/document.rs** @ `7b2e5ae` (RelationType)
```rust
pub struct RelationType(String);
```

## Human Output

**src/cli/context.rs** @ `7b2e5ae` (run_human)
```rust
pub fn run_human(store: &Store, id: &str, depth: usize) -> Result<String> {
    let mut resolved = resolve_chain(store, id, depth)?;
    merge_declared_related(store, &mut resolved);
    let colors = StatusColors::load(store.root()).unwrap_or_default();
    let mut output = String::new();

    let linear = resolved.nodes.iter().all(|n| n.parents.len() <= 1);
    if linear {
        render_stack(&resolved, store, &colors, &mut output);
    } else {
        render_tree(&resolved, store, &colors, &mut output);
    }

    if !resolved.forward.is_empty() {
        output.push_str(&chain_connector());
        output.push('\n');
        for (j, f) in resolved.forward.iter().enumerate() {
            let connector = if j == resolved.forward.len() - 1 {
                "\u{2514}\u{2500}"
            } else {
                "\u{251c}\u{2500}"
            };
            let shorthand = f.doc.id.to_uppercase();
            let title = &f.doc.title;
            let status_display = if colors_enabled() {
                styled_status(&colors, f.doc.doc_type.as_str(), &f.doc.status)
            } else {
                format!("{}", f.doc.status)
            };
            output.push_str(&format!(
                "  {} {} {} [{}]\n",
                connector, shorthand, title, status_display
            ));
        }
    }

    if !resolved.related.is_empty() {
        output.push('\n');
        if colors_enabled() {
            output.push_str(&format!(
                "{}\n",
                dim("\u{2500}\u{2500}\u{2500} related \u{2500}\u{2500}\u{2500}")
            ));
        } else {
            output.push_str("--- related ---\n");
        }
        for rel in &resolved.related {
            let shorthand = rel.doc.id.to_uppercase();
            let status_display = if colors_enabled() {
                styled_status(&colors, rel.doc.doc_type.as_str(), &rel.doc.status)
            } else {
                format!("{}", rel.doc.status)
            };
            let suffix = if rel.distance > 1 {
                let via = store
                    .get(&rel.via)
                    .map(|d| d.id.to_uppercase())
                    .unwrap_or_else(|| rel.via.to_string_lossy().to_string());
                format!(" (via {}, d{})", via, rel.distance)
            } else {
                String::new()
            };
            output.push_str(&format!(
                "  {}  {} [{}]{}\n",
                shorthand, rel.doc.title, status_display, suffix
            ));
        }
    }

    Ok(output)
}
```

`run_human` chooses one of two render modes based on the graph shape. When every node has at most one in-graph parent the lineage is linear and `render_stack` draws the existing vertical stack of mini-cards, backward compatible with the previous output. When some node has more than one parent the lineage is a DAG and `render_tree` draws an indented tree instead.

**src/cli/context.rs** @ `7b2e5ae` (render_stack)
```rust
fn render_stack(
    resolved: &ResolvedContext,
    store: &Store,
    colors: &StatusColors,
    output: &mut String,
) {
    for (i, node) in resolved.nodes.iter().enumerate() {
        let doc = node.doc;
        if i > 0 {
            output.push_str(&chain_connector());
            output.push('\n');
        }
        output.push_str(&mini_card(colors, doc, doc.path == resolved.target.path));
        output.push('\n');
        push_card_children(store, colors, &doc.path, "", output);
    }
}
```

**src/cli/context.rs** @ `7b2e5ae` (render_tree)
```rust
fn render_tree(
    resolved: &ResolvedContext,
    store: &Store,
    colors: &StatusColors,
    output: &mut String,
) {
    // child adjacency: parent path -> child paths (a child is a node whose
    // `parents` contains the parent's path).
    let mut children: HashMap<&PathBuf, Vec<&PathBuf>> = HashMap::new();
    for node in &resolved.nodes {
        for parent in &node.parents {
            children.entry(parent).or_default().push(&node.doc.path);
        }
    }
    for kids in children.values_mut() {
        kids.sort();
    }

    let mut roots: Vec<&ContextNode> = resolved
        .nodes
        .iter()
        .filter(|n| n.parents.is_empty())
        .collect();
    roots.sort_by(|a, b| a.doc.path.cmp(&b.doc.path));

    let by_path: HashMap<&PathBuf, &ContextNode> =
        resolved.nodes.iter().map(|n| (&n.doc.path, n)).collect();

    let mut walk = TreeWalk {
        drawn: HashSet::new(),
        on_stack: HashSet::new(),
        reverse_rows: 0,
    };
    for root in roots {
        render_tree_node(
            root, 0, false, resolved, store, colors, &children, &by_path, &mut walk, output,
        );
    }

    // Cyclic input can leave a strongly-connected component with no root, so
    // the root traversal never reaches it. Draw any still-undrawn node as a
    // depth-0 subtree (in topological/path order) so the render is complete.
    // Like a root it carries no reverse marker: it was reached by no edge, and
    // anchoring can only re-root an inverted ancestor here when the anchor that
    // owns it sits in a rootless cycle.
    for node in &resolved.nodes {
        if !walk.drawn.contains(&node.doc.path) {
            render_tree_node(
                node, 0, false, resolved, store, colors, &children, &by_path, &mut walk, output,
            );
        }
    }
}
```

Each node is rendered by `mini_card`, which draws a bordered box containing the document title and a line with the uppercased shorthand ID, lowercase doc type, and status in brackets. When `colors_enabled()` returns true, the box uses Unicode box-drawing characters and the status receives colour styling via `styled_status`. When colours are disabled, the box falls back to ASCII (`+`, `-`, `|`).

**src/cli/context.rs** @ `7b2e5ae` (mini_card)
```rust
fn mini_card(colors: &StatusColors, doc: &DocMeta, marker: bool) -> String {
    let title = &doc.title;
    let doc_type = format!("{}", doc.doc_type).to_lowercase();
    let shorthand = doc.id.to_uppercase();
    let status = &doc.status;
    let status_str = format!("{}", status);
    let line2_plain = format!("{} {} [{}]", shorthand, doc_type, status_str);
    let content_width = title.len().max(line2_plain.len()) + 2;
    let marker_suffix = if marker {
        "  \u{2190} you are here"
    } else {
        ""
    };

    if !colors_enabled() {
        let border = "-".repeat(content_width);
        return format!(
            "+{}+\n| {:<width$}|{}\n| {:<width$}|\n+{}+",
            border,
            format!("{} ", title),
            marker_suffix,
            format!("{} ", line2_plain),
            border,
            width = content_width - 1,
        );
    }

    let styled_marker = if marker {
        format!("  {}", dim("\u{2190} you are here"))
    } else {
        String::new()
    };
    let top = format!("\u{256d}{}\u{256e}", "\u{2500}".repeat(content_width));
    let pad1 = " ".repeat(content_width - 1 - title.len());
    let mid1 = format!("\u{2502} {}{}\u{2502}{}", bold(title), pad1, styled_marker);
    let pad2 = " ".repeat(content_width - 1 - line2_plain.len());
    let line2_styled = format!(
        "{} {} [{}]",
        shorthand,
        doc_type,
        styled_status(colors, doc.doc_type.as_str(), status)
    );
    let mid2 = format!("\u{2502} {}{}\u{2502}", line2_styled, pad2);
    let bot = format!("\u{2570}{}\u{256f}", "\u{2500}".repeat(content_width));
    format!("{}\n{}\n{}\n{}", top, mid1, mid2, bot)
}
```

The target document's mini-card receives a single `"<- you are here"` marker appended to its title line. The marker is driven by comparing each node's `doc.path` against `resolved.target.path`, not by a positional index, so exactly one card is marked regardless of render mode.

In the linear stack, `chain_connector` separates cards with a vertical pipe character, and below each card the forward children are listed via `push_card_children` — indented lines with tree connectors (`├─` / `└─`) showing each child's shorthand, title, and status.

**src/cli/context.rs** @ `7b2e5ae` (chain_connector)
```rust
fn chain_connector() -> String {
    if colors_enabled() {
        format!("  {}", dim("\u{2502}"))
    } else {
        "  \u{2193}".to_string()
    }
}
```

**src/cli/context.rs** @ `7b2e5ae` (push_card_children)
```rust
fn push_card_children(
    store: &Store,
    colors: &StatusColors,
    path: &Path,
    indent: &str,
    output: &mut String,
) {
    let child_paths = store.children_of(path);
    if child_paths.is_empty() {
        return;
    }
    let children: Vec<_> = child_paths.iter().filter_map(|cp| store.get(cp)).collect();
    for (j, child) in children.iter().enumerate() {
        let connector = if j == children.len() - 1 {
            "\u{2514}\u{2500}"
        } else {
            "\u{251c}\u{2500}"
        };
        let shorthand = child.id.to_uppercase();
        let title = &child.title;
        let status_display = if colors_enabled() {
            styled_status(colors, child.doc_type.as_str(), &child.status)
        } else {
            format!("{}", child.status)
        };
        output.push_str(&format!(
            "{}  {} {} {} [{}]\n",
            indent, connector, shorthand, title, status_display
        ));
    }
}
```

In the DAG tree, the graph roots (nodes with no in-graph parents) are drawn first, and children descend along the `implements` edges with increasing indentation. Roots and each node's children are path-sorted for determinism. Each node is drawn exactly once: a node reachable by multiple paths (a diamond's shared node) is drawn in full on first encounter, and on every subsequent encounter it renders as a one-line shorthand reference (`↳ <ID> (see above)`) without recursing into its subtree. The `<- you are here` marker is never placed on a shorthand reference. Cyclic input can leave a strongly-connected component with no root; after the root traversal any still-undrawn node is drawn as a depth-0 subtree in node order, so every node appears even when no root reaches it.

After the nodes, forward implementors are rendered in the same tree-connector style in both modes, preceded by a chain connector. If the forward list is empty, this section is omitted entirely.

Related records appear after a blank line and a `"--- related ---"` separator (or its Unicode equivalent when colours are enabled). Each related document is printed as `SHORTHAND  Title [status]`. Entries at distance 1 render exactly as before, unannotated. Entries discovered beyond depth 1 receive a trailing ` (via SHORTHAND, dN)`, where `SHORTHAND` is the uppercased shorthand ID of the `via` document (its raw path when the shorthand cannot be resolved) and `N` is the distance — for example `STORY-054  Forward and Backward Context with Related Records [accepted] (via SPEC-012, d2)`. The forward section is rendered unchanged and carries no distance annotation. The section is omitted when there are no related records.

## JSON Output

**src/cli/context.rs** @ `7b2e5ae` (run_json)
```rust
pub fn run_json(store: &Store, id: &str, depth: usize) -> Result<String> {
    let mut resolved = resolve_chain(store, id, depth)?;
    merge_declared_related(store, &mut resolved);
    let chain: Vec<_> = resolved
        .nodes
        .iter()
        .map(|n| {
            let mut value = doc_to_json_with_family(n.doc, store);
            let edges: Vec<_> = n
                .parents
                .iter()
                .map(|p| serde_json::Value::String(p.to_string_lossy().to_string()))
                .collect();
            value.as_object_mut().unwrap().insert(
                "implements_in_context".to_string(),
                serde_json::Value::Array(edges),
            );
            value
        })
        .collect();
    let tag = |r: &RelatedRef| {
        let mut value = doc_to_json_with_family(r.doc, store);
        let obj = value.as_object_mut().unwrap();
        obj.insert(
            "relation".to_string(),
            serde_json::Value::String(r.relation.to_string()),
        );
        obj.insert("distance".to_string(), serde_json::json!(r.distance));
        obj.insert(
            "via".to_string(),
            serde_json::Value::String(r.via.to_string_lossy().to_string()),
        );
        value
    };
    let forward: Vec<_> = resolved.forward.iter().map(tag).collect();
    let related: Vec<_> = resolved.related.iter().map(tag).collect();
    let output = serde_json::json!({
        "chain": chain,
        "forward": forward,
        "related": related,
        "target": resolved.target.path.to_string_lossy(),
    });
    Ok(serde_json::to_string_pretty(&output)?)
}
```

`run_json` serializes the resolved context into a JSON object with four top-level keys: `chain`, `forward`, `related`, and `target`.

- `chain` is an array of node objects in `nodes` (topological) order. Each is produced by `doc_to_json_with_family` — full frontmatter fields plus any children and parent information — with an added `implements_in_context` array carrying that node's in-graph `implements` edge targets as path strings. A root or ancestor with no in-graph parents carries an empty `[]`. This lets a consumer reconstruct the DAG directly from `chain` and its edges without re-walking the store.
- `forward` is an array of direct forward implementors. It is always present and is an empty array `[]` when nothing implements the target, giving a stable schema.
- `related` is an array of the related documents discovered by the depth-bounded BFS.
- `target` is the requested document's path as a string (a relative path such as `docs/...md`). Consumers locate the requested document within `chain` by matching `target` against each element's `path`, replacing the old positional `target_index`.

Entries in `forward` and `related` share one schema: the full frontmatter object produced by `doc_to_json_with_family`, plus three tag keys describing how the document was reached:

- `relation` — string, the link type: `"implements"` for `forward` entries, `"related-to"` for `related` entries.
- `distance` — number, the hop count from the chain. For `forward` this is always `1`. For `related` it is the shortest number of `related-to` links from the chain (see [Related Records](#related-records)).
- `via` — string, the path of the document the entry was reached through. For `related` this is the neighbouring document that linked to it. For `forward` it is the *target document's own path* — the document `context` was run on — since forward implementors are reached "through" the target they implement; this is expected, not a bug.

A `related` entry therefore looks like:

```json
{
  "title": "Forward and Backward Context with Related Records",
  "type": "story",
  "status": "accepted",
  "path": "docs/stories/STORY-054-forward-and-backward-context-with-related-records.md",
  "relation": "related-to",
  "distance": 2,
  "via": "docs/specs/SPEC-012-document-context-chain.md"
}
```

and a `forward` entry carries the same three keys with `"relation": "implements"`, `"distance": 1`, and `via` set to the target's path. (Frontmatter fields above are abbreviated; the real object also carries `author`, `date`, `tags`, `related`, and family information.)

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

The order of entries within `forward` and within each `implements_in_context` array is not a guaranteed contract — only their membership is. The DAG is fully reconstructable from `chain` plus the per-node `implements_in_context` edges, and `target` identifies which node was requested. Forward implementors are now surfaced in JSON via the `forward` key, no longer only in the human render.

---

## Relations

**Related to**

- 🟢 [[ITERATION-174|ITERATION-174-extract-context-resolution-into-engine]] Extract context resolution into engine
- 🟢 [[STORY-019|STORY-019-context-command]] Context Command
- 🟢 [[STORY-054|STORY-054-forward-and-backward-context-with-related-records]] Forward and Backward Context with Related Records
- 🟢 [[STORY-124|STORY-124-tui-relations-tab-consumes-unified-context-resolution]] TUI relations tab consumes unified context resolution

<details><summary>Graph</summary>

```mermaid
graph LR
  ITERATION_174["ITERATION-174 Extract context resolution into engine"]
  SPEC_012["SPEC-012 Document Context Chain"]
  STORY_019["STORY-019 Context Command"]
  STORY_054["STORY-054 Forward and Backward Context with Related Records"]
  STORY_124["STORY-124 TUI relations tab consumes unified context resolution"]
  SPEC_012 -->|related-to| STORY_019
  SPEC_012 -->|related-to| STORY_054
  ITERATION_174 -->|related-to| SPEC_012
  STORY_124 -->|related-to| SPEC_012
  style SPEC_012 stroke-width:3px
```

</details>

<sub>Source: [docs/specs/SPEC-012-document-context-chain.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/specs/SPEC-012-document-context-chain.md) · mirror, do not edit here</sub>
