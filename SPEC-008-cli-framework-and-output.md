# SPEC-008 — CLI Framework and Output

🟡 `draft` · [[spec|Specs]] · 2026-03-25 · jkaloger · edited 2026-03-27
[[#cli|Tag-cli]] [[#json|Tag-json]] [[#styling|Tag-styling]] [[#completions|Tag-completions]]

> **Related to** [[STORY-002|STORY-002-cli-commands]] CLI Commands 🟢
>
> **Related to** [[STORY-021|STORY-021-json-everywhere]] JSON Everywhere 🟢
>
> **Related to** [[STORY-023|STORY-023-styled-cli-output]] Styled CLI Output 🟢
>
> **Related to** [[STORY-068|STORY-068-universal-id-resolution]] Universal ID Resolution 🟢
>
> **Related to** [[STORY-070|STORY-070-shell-completions]] Shell Completions 🟢

## Summary

The CLI is a Clap-derived command router that dispatches to per-command modules under `src/cli/`. Every command that produces output supports two modes: human-readable with ANSI styling, and machine-readable JSON via `--json`. Document arguments accept either full relative paths or shorthand IDs (e.g. `RFC-001`), resolved through a shared helper. Shell completions provide dynamic tab-completion for document IDs and relationship types.

## Command Routing

The top-level `Cli` struct contains an optional `Commands` enum. When no subcommand is provided, the TUI launches. When a subcommand is present, `main()` dispatches to the corresponding module.

**src/cli.rs** @ `ad44f28` (Cli)
```rust
pub struct Cli {
    /// Skip every `[[hooks]]` entry for this run
    #[arg(long, global = true)]
    pub no_hooks: bool,

    #[command(subcommand)]
    pub command: Option<Commands>,
}
```

**src/cli.rs** @ `ad44f28` (Commands)
```rust
pub enum Commands {
    /// Initialize lazyspec in the current project. On a TTY with neither flag,
    /// walks an interactive wizard: it designs a blank DAG -- types, lifecycles,
    /// and [[edges]] rows once two types are declared -- unless --template
    /// starter picks the starter config to tweak instead. --template <dir|url>
    /// adopts a workflow pack instead of running any wizard: it copies that
    /// pack's .lazyspec.toml and .lazyspec/templates/ into the project.
    Init {
        /// Skip the wizard and write the starter config unchanged
        #[arg(long)]
        non_interactive: bool,
        /// Suppress the wizard (implies --non-interactive) and write the starter config unchanged
        #[arg(long)]
        json: bool,
        /// `starter` pre-selects the starter designer for the interactive wizard.
        /// Any other value is a workflow pack to adopt: a local directory or a
        /// clone URL, each carrying its own `.lazyspec.toml` and
        /// `.lazyspec/templates/`. A pack skips the wizard entirely.
        #[arg(long)]
        template: Option<String>,
        /// With --template, overwrite an existing .lazyspec.toml instead of refusing
        #[arg(long)]
        force: bool,
    },
    /// Create a new document from template
    Create {
        /// Document type (rfc, adr, story, iteration)
        #[arg()]
        doc_type: String,
        /// Document title
        #[arg()]
        title: String,
        /// Author name
        #[arg(long, default_value = "unknown")]
        author: String,
        /// Place the new document under a parent doc, as a subdir child.
        #[arg(long)]
        parent: Option<String>,
        /// Set body content inline
        #[arg(long)]
        body: Option<String>,
        /// Read body from file (use `-` for stdin)
        #[arg(long)]
        body_file: Option<String>,
        /// Output as JSON
        #[arg(long)]
        json: bool,
    },
    /// List documents
    List {
        /// Filter by type (rfc, adr, story, iteration)
        #[arg()]
        doc_type: Option<String>,
        /// Filter by status
        #[arg(long)]
        status: Option<String>,
        /// Output as JSON
        #[arg(long)]
        json: bool,
    },
    /// Show a document
    Show {
        /// Document path or shorthand ID (e.g. RFC-001)
        #[arg(add = ArgValueCompleter::new(completions::complete_doc_id))]
        id: String,
        /// Output as JSON
        #[arg(long)]
        json: bool,
        /// Expand @ref directives into fenced code blocks
        #[arg(short = 'e', long = "expand-references")]
        expand_references: bool,
        /// Maximum lines per expanded @ref block
        #[arg(long, default_value_t = 25)]
        max_ref_lines: usize,
        /// Open the document externally: a browser on its web URL, else the
        /// `[tui] viewer` command on its file. With --json, print the resolved
        /// target and spawn nothing.
        #[arg(long)]
        open: bool,
        /// Render the concatenated form (RFC-074): the index body, then each
        /// part's body under a `## <name>` heading, in part order. With
        /// --json, each `parts[]` entry gains a `body` field instead.
        #[arg(long)]
        parts: bool,
    },
    /// Update document frontmatter
    Update {
        /// Document path or shorthand ID (e.g. RFC-001)
        #[arg(add = ArgValueCompleter::new(completions::complete_doc_id))]
        path: String,
        /// Set status
        #[arg(long)]
        status: Option<String>,
        /// Set title
        #[arg(long)]
        title: Option<String>,
        /// Set assignee (empty string clears)
        #[arg(long)]
        assignee: Option<String>,
        /// Set body content inline
        #[arg(long)]
        body: Option<String>,
        /// Read body from file (use `-` for stdin)
        #[arg(long)]
        body_file: Option<String>,
        /// Write a part's body instead of the document's own (RFC-074):
        /// requires --body or --body-file, creates the part if absent
        #[arg(long)]
        part: Option<String>,
        /// Set a custom attribute (repeatable): --attr key=value
        #[arg(long = "attr", value_name = "KEY=VALUE")]
        attr: Vec<String>,
        /// Output as JSON
        #[arg(long)]
        json: bool,
    },
    /// Delete a document
    Delete {
        /// Document path or shorthand ID (e.g. RFC-001)
        #[arg(add = ArgValueCompleter::new(completions::complete_doc_id))]
        path: String,
        /// Output as JSON
        #[arg(long)]
        json: bool,
    },
    /// Add a relationship between documents
    Link {
        /// Source document path or shorthand ID (e.g. RFC-001)
        #[arg(add = ArgValueCompleter::new(completions::complete_doc_id))]
        from: String,
        /// Relationship type: canonical (implements, supersedes, blocks, related-to) or inverse alias (implemented-by, superseded-by, blocked-by)
        #[arg(add = ArgValueCompleter::new(completions::complete_rel_type))]
        rel_type: String,
        /// Target document path or shorthand ID (e.g. RFC-001)
        #[arg(add = ArgValueCompleter::new(completions::complete_doc_id))]
        to: String,
        /// Output as JSON
        #[arg(long)]
        json: bool,
    },
    /// Remove a relationship between documents
    Unlink {
        /// Source document path or shorthand ID (e.g. RFC-001)
        #[arg(add = ArgValueCompleter::new(completions::complete_doc_id))]
        from: String,
        /// Relationship type: canonical or inverse alias (mirrors `link`)
        #[arg(add = ArgValueCompleter::new(completions::complete_rel_type))]
        rel_type: String,
        /// Target document path or shorthand ID (e.g. RFC-001)
        #[arg(add = ArgValueCompleter::new(completions::complete_doc_id))]
        to: String,
        /// Output as JSON
        #[arg(long)]
        json: bool,
    },
    /// Add or remove tags on a document
    Tag {
        #[command(subcommand)]
        action: TagAction,
    },
    /// Search across all documents
    Search {
        /// Search query
        #[arg()]
        query: String,
        /// Filter by type (rfc, adr, story, iteration)
        #[arg(long, name = "type")]
        doc_type: Option<String>,
        /// Output as JSON
        #[arg(long)]
        json: bool,
    },
    /// List the documents that govern a source file
    ///
    /// Takes a file path, not a document ID, and reports every document whose
    /// `governs` globs match it, with the glob that matched. A path no glob
    /// matches lists nothing and exits zero.
    Why {
        /// Path to a source file, relative to the project root or absolute
        #[arg(value_hint = clap::ValueHint::AnyPath)]
        path: std::path::PathBuf,
        /// Output as JSON
        #[arg(long)]
        json: bool,
    },
    /// Show full project status with all documents and validation
    Status {
        /// Output as JSON
        #[arg(long)]
        json: bool,
    },
    /// Show the full document chain (RFC -> Story -> Iteration)
    ///
    /// With an ID, shows that document's chain. With no ID, emits the
    /// whole-store context forest; pass `--anchor <type>` to re-root the forest
    /// on documents of that type, emitting each anchor with its chain
    /// descendants nested below it and its chain ancestors below it too as an
    /// inverted subtree (marked `↑` in the tree, `reverse_in_context` in JSON).
    Context {
        /// Document path or shorthand ID (e.g. ITERATION-001). Omit to emit the context forest.
        #[arg(add = ArgValueCompleter::new(completions::complete_doc_id))]
        id: Option<String>,
        /// Re-root the forest on documents of this type (forest mode only; ignored when an ID is given)
        #[arg(long, conflicts_with = "id")]
        anchor: Option<String>,
        /// Maximum hops to follow `related-to` links when collecting related records
        #[arg(long, default_value_t = 1)]
        depth: usize,
        /// Output as JSON
        #[arg(long)]
        json: bool,
    },
    /// Mark a document to skip validation
    Ignore {
        /// Document path
        #[arg(add = ArgValueCompleter::new(completions::complete_doc_id))]
        path: String,
        /// Output as JSON
        #[arg(long)]
        json: bool,
    },
    /// Remove validation skip from a document
    Unignore {
        /// Document path
        #[arg(add = ArgValueCompleter::new(completions::complete_doc_id))]
        path: String,
        /// Output as JSON
        #[arg(long)]
        json: bool,
    },
    /// Fix documents with broken or incomplete frontmatter
    ///
    /// The sub-modes are mutually exclusive, and each reads a different subset
    /// of the remaining arguments. Declaring the incompatible combinations here
    /// makes clap reject them, rather than letting a precedence chain in
    /// `main.rs` silently run one and drop the other (DICTUM-006).
    Fix {
        /// Document paths to fix (fixes all broken docs if none given)
        #[arg()]
        paths: Vec<String>,
        /// Show what would change without writing
        #[arg(long)]
        dry_run: bool,
        /// Output as JSON
        #[arg(long)]
        json: bool,
        /// Renumber all documents to the given format
        #[arg(long, conflicts_with_all = ["config", "governs", "paths"])]
        renumber: Option<RenumberFormat>,
        /// Filter to a single document type (e.g. rfc, story)
        #[arg(long = "type", requires = "renumber")]
        doc_type: Option<String>,
        /// Repair `.lazyspec.toml` instead of documents (injects missing standard relationships/edges)
        #[arg(long, conflicts_with_all = ["governs", "paths"])]
        config: bool,
        /// Rewrite every `governs` glob that matches nothing to its suggested replacement
        #[arg(long, conflicts_with = "paths")]
        governs: bool,
    },
    /// Generate shell completion scripts
    Completions {
        /// Shell to generate completions for
        #[arg(value_enum)]
        shell: clap_complete::Shell,
    },
    /// Validate all documents
    Validate {
        /// Scope findings to a single document (path or shorthand ID, e.g. STORY-292)
        #[arg(long, add = ArgValueCompleter::new(completions::complete_doc_id))]
        id: Option<String>,
        /// Output as JSON
        #[arg(long)]
        json: bool,
        /// Show warnings in addition to errors
        #[arg(long)]
        warnings: bool,
    },
    /// Pin blob hashes onto @ref directives and stamp reviewed with the current HEAD
    Pin {
        /// Document path or shorthand ID (e.g. ITERATION-114)
        #[arg(add = ArgValueCompleter::new(completions::complete_doc_id))]
        id: String,
        /// Output as JSON
        #[arg(long)]
        json: bool,
    },
    /// Fetch remote documents (github-issues, github-milestones, git-ref, git,
    /// and clickup-tasks types)
    Fetch {
        /// Output as JSON
        #[arg(long)]
        json: bool,
        /// Filter to a single document type
        #[arg(long = "type")]
        doc_type: Option<String>,
    },
    /// Publish locally committed `git`-store writes: rebase each shared clone
    /// onto its remote, then push
    Push {
        /// Output as JSON
        #[arg(long)]
        json: bool,
    },
    /// Set up a store backend. Bare `setup` runs github-issues auth + fetch;
    /// `setup clickup` captures and stores a ClickUp personal API token.
    Setup {
        #[command(subcommand)]
        command: Option<SetupCommand>,
    },
    /// Show convention and dictum content
    Convention {
        /// Show only the convention preamble (no dictum)
        #[arg(long)]
        preamble: bool,
        /// Filter dictum by tags (comma-separated, OR logic)
        #[arg(long)]
        tags: Option<String>,
        /// Output as JSON
        #[arg(long)]
        json: bool,
    },
    /// Manage reservation refs
    Reservations {
        #[command(subcommand)]
        command: ReservationsCommand,
    },
    /// Inspect and trust the hooks declared in .lazyspec.toml
    Hook {
        #[command(subcommand)]
        command: HookCommand,
    },
    /// Manage the source globs a document governs
    Govern {
        #[command(subcommand)]
        command: GovernCommand,
    },
    /// Manage document provenance citations
    Provenance {
        #[command(subcommand)]
        command: ProvenanceCommand,
    },
    /// Install and manage agent skills
    Skills {
        #[command(subcommand)]
        command: SkillsCommand,
    },
    /// Inspect and edit .lazyspec.toml
    Config {
        #[command(subcommand)]
        command: Option<ConfigCommand>,
        /// Print the resolved configuration as JSON (the default when no subcommand is given)
        #[arg(long)]
        json: bool,
    },
}
```

Two commands skip `Store::load` entirely: `init` (no project exists yet) and `create` (only needs `Config` for type lookup and template rendering). All other commands load both `Config` and `Store` before dispatch.

## Output Modes

### JSON Serialization

Commands that accept `--json` serialize documents through `doc_to_json`, which produces a consistent schema: path, title, type, status, author, date, tags, related, and validate_ignore. The `doc_to_json_with_family` variant adds parent/children fields by querying the store's hierarchical relationships, and includes a `virtual_doc` flag when applicable.

> [unresolved: src/cli/json.rs#doc_to_json]

**src/cli/json.rs** @ `ad44f28` (doc_to_json_with_family)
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

### Human-Readable Styling

The `style` module provides primitives used across all human-mode output. The `console` crate handles ANSI detection -- when colors are disabled (piped output, dumb terminal), all styling functions fall back to plain text.

**src/cli/style.rs** @ `ad44f28` (doc_card)
```rust
pub fn doc_card(
    colors: &StatusColors,
    title: &str,
    doc_type: &DocType,
    status: &Status,
    assignee: Option<&str>,
    path: &Path,
) -> String {
    let path_str = path.display().to_string();
    let assignee_str = match assignee {
        Some(a) => format!(" {}", dim(&format!("@{}", a))),
        None => String::new(),
    };
    format!(
        "{} {} [{}]{} {}",
        bold(&format!("[{}]", doc_type)),
        bold(title),
        styled_status(colors, doc_type.as_str(), status),
        assignee_str,
        dim(&path_str),
    )
}
```

**src/cli/style.rs** @ `ad44f28` (styled_status)
```rust
pub fn styled_status(colors: &StatusColors, type_name: &str, status: &Status) -> String {
    status_style(colors, type_name, status)
        .apply_to(status)
        .to_string()
}
```

Status colors follow a fixed mapping: green for Accepted, yellow for Draft, blue for Review, red for Rejected, and color256(8) (gray) for Superseded. The `doc_card` function composes bold type prefix, bold title, colored status, and dimmed path into a single line used by list, status, and context output. Error and warning prefixes use red cross-mark and yellow exclamation respectively, falling back to `error:` and `warning:` text when colors are unavailable.

## ID Resolution

All commands that accept a document reference route through `resolve_shorthand_or_path` in the shared resolve module. This function first attempts a direct path lookup in the store. If that fails, it delegates to `Store::resolve_shorthand`, which matches the input against canonical document names.

> [unresolved: src/cli/resolve.rs#resolve_shorthand_or_path]

Resolution produces two error variants. `ResolveError::NotFound` is returned when no document matches. `ResolveError::Ambiguous` is returned when multiple documents share a prefix, and the error message lists all matching paths so the user can disambiguate.

The resolve module also exposes `resolve_to_path`, a convenience wrapper that returns the owned `PathBuf` rather than a reference to the `DocMeta`. Commands like delete, update, link, unlink, ignore, and unignore use this variant since they need the path for filesystem operations.

## Shell Completions

The `completions` subcommand generates shell-specific completion scripts. For shells that support dynamic completions, `CompleteEnv` hooks into clap's runtime completion protocol. For other shells, static scripts are generated via `clap_complete::generate`.

**src/cli/completions.rs** @ `ad44f28` (complete_doc_id)
```rust
pub fn complete_doc_id(current: &OsStr) -> Vec<CompletionCandidate> {
    let cwd = match std::env::current_dir() {
        Ok(d) => d,
        Err(_) => return vec![],
    };
    complete_doc_id_in(&cwd, current)
}
```

Dynamic document ID completion loads `Config` and `Store` from the current directory at completion time, then filters all documents whose `id` field starts with the current input. Relationship type completion filters against `RelationType::ALL_STRS`. Both completers degrade gracefully -- if the store fails to load, they return an empty candidate list rather than erroring.

## Trivial Commands

### init

Creates `.lazyspec.toml` with default configuration, all document-type directories, and the template directory. Fails immediately if `.lazyspec.toml` already exists.

**src/cli/init.rs** @ `ad44f28` (run)
```rust
pub fn run(root: &Path, force: bool) -> Result<()> {
    ensure_no_config(root, force)?;
    write_project(root, &starter_config())
}
```

### delete

Resolves the document via shorthand or path, then removes the file from disk. Returns an error if the resolved file does not exist.

### update

Resolves the document, reads its content, splits frontmatter from body using `split_frontmatter`, applies key-value updates to matching YAML lines, and writes the modified file back. Currently supports `--status` and `--title`.

> [unresolved: src/cli/update.rs#run]

### link / unlink

Both commands resolve the `from` and `to` arguments via shorthand or path. `link` appends a new mapping entry to the source document's `related` YAML sequence, creating the sequence if absent. `unlink` retains all entries except the one matching the given relationship type and target path.

> [unresolved: src/cli/link.rs#link]

### ignore / unignore

`ignore` sets `validate-ignore: true` in the document's frontmatter. `unignore` removes the `validate-ignore` key entirely from the YAML mapping. Both use `rewrite_frontmatter` for safe YAML mutation.

---

## Relations

**Related to**

- 🟢 [[STORY-002|STORY-002-cli-commands]] CLI Commands
- 🟢 [[STORY-021|STORY-021-json-everywhere]] JSON Everywhere
- 🟢 [[STORY-023|STORY-023-styled-cli-output]] Styled CLI Output
- 🟢 [[STORY-068|STORY-068-universal-id-resolution]] Universal ID Resolution
- 🟢 [[STORY-070|STORY-070-shell-completions]] Shell Completions

<details><summary>Graph</summary>

```mermaid
graph LR
  SPEC_008["SPEC-008 CLI Framework and Output"]
  STORY_002["STORY-002 CLI Commands"]
  STORY_021["STORY-021 JSON Everywhere"]
  STORY_023["STORY-023 Styled CLI Output"]
  STORY_068["STORY-068 Universal ID Resolution"]
  STORY_070["STORY-070 Shell Completions"]
  SPEC_008 -->|related-to| STORY_002
  SPEC_008 -->|related-to| STORY_021
  SPEC_008 -->|related-to| STORY_023
  SPEC_008 -->|related-to| STORY_068
  SPEC_008 -->|related-to| STORY_070
  style SPEC_008 stroke-width:3px
```

</details>

<sub>Source: [docs/specs/SPEC-008-cli-framework-and-output.md](https://github.com/jkaloger/lazyspec/blob/ad44f287237e29466c5c29ab015a10d15325d479/docs/specs/SPEC-008-cli-framework-and-output.md) · mirror, do not edit here</sub>
