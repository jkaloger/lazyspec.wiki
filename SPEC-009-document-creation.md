# SPEC-009 — Document Creation

🟡 `draft` · [[spec|Specs]] · 2026-03-25 · jkaloger · edited 2026-03-27
[[#cli|Tag-cli]] [[#creation|Tag-creation]] [[#templates|Tag-templates]]

> **Related to** [[STORY-007|STORY-007-document-creation-on-submit]] Document Creation on Submit 🟢
>
> **Related to** [[STORY-043|STORY-043-cli-create-for-folder-based-documents]] CLI create for folder-based documents 🟡
>
> **Related to** [[STORY-064|STORY-064-sqids-numbering-and-config]] Sqids numbering and config 🟢
>
> **Related to** [[STORY-074|STORY-074-core-reservation-mechanism]] Core reservation mechanism 🟢
>
> **Related to** [[STORY-076|STORY-076-reservation-management]] Reservation management 🟢

## Summary

The `create` command produces a new document on disk from a template, handling type lookup, filename generation, numbering strategy dispatch, and optional subdirectory scaffolding. A companion `reservations` subcommand manages the remote reservation refs that accumulate when reserved numbering is in use.

## Create Command

The entry point is `run()`, which accepts a repo root, config, doc type name, title, author, and a progress callback. It returns the path of the created file.

> [unresolved: src/cli/create.rs#run]

The command does not load the Store. It only needs the parsed `Config` to look up the type definition and resolve templates. This makes it one of the lightest commands in the CLI.

### Type Lookup

The doc type string is matched against `config.documents.types` by name. If no match is found, the error message lists all valid type names. The type definition carries the target directory, prefix, numbering strategy, and a `subdirectory` flag.

**src/engine/config.rs** @ `a3fd605` (TypeDef)
```rust
pub struct TypeDef {
    /// The type's canonical singular name, used as its identifier in commands,
    /// relationships, and edges (e.g. `rfc`, `story`).
    pub name: String,
    /// The plural label shown in the TUI and used for grouping (e.g. `rfcs`).
    pub plural: String,
    /// The directory this type's documents live in, relative to the project
    /// root (e.g. `docs/rfcs`). Directories derive entirely from each type's
    /// own `dir`; there is no separate `[directories]` table.
    pub dir: String,
    /// The uppercase ID prefix for this type's document IDs (e.g. `RFC` yields
    /// `RFC-001`).
    pub prefix: String,
    /// An optional glyph shown beside this type in the TUI (e.g. `●`).
    pub icon: Option<String>,
    /// How new document numbers are assigned for this type: `incremental`
    /// (default), `sqids`, or `reserved`. See the `[numbering]` sections for
    /// the `sqids`/`reserved` configuration each strategy requires.
    #[serde(default)]
    pub numbering: NumberingStrategy,
    /// When true, documents of this type are authored as `PREFIX-n-slug/index.md`
    /// inside their own subdirectory rather than as a flat `.md` file.
    #[serde(default)]
    pub subdirectory: bool,
    /// The storage backend for this type's documents: `filesystem` (default),
    /// `github-issues`, `github-milestones`, `github-projects`, `git-ref`,
    /// `clickup-tasks`, or `git`.
    #[serde(default)]
    pub store: StoreBackend,
    /// The clone URL of the repository holding this type's documents. Required
    /// when `store = "git"`, rejected on every other store; `dir` is then
    /// relative to the clone root (RFC-072 "The git store").
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub remote: Option<String>,
    /// The branch checked out in the `git` store's clone. Absent means the
    /// remote's default branch. Only valid beside `remote`.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub branch: Option<String>,
    /// When true, this type holds at most one document (e.g. a project
    /// convention), so `create` and numbering treat it as a singleton.
    #[serde(default)]
    pub singleton: bool,
    /// The name of another declared type that contains this one, if any. This
    /// type's documents live under that type's `dir` and share its store
    /// backend, and that type must be a `singleton`; `validate` reports
    /// `ParentTypeNotSingleton` and `ParentTypeViolation` otherwise. Containment
    /// only: it constrains no relationship, since linking is governed by
    /// `[[edges]]` alone.
    #[serde(default)]
    pub parent_type: Option<String>,
    /// The ordered list of agent action skill names offered for this type. An
    /// absent or empty list turns agent mode off for the type.
    #[serde(default)]
    pub agents: Vec<String>,
    /// A short statement of what documents of this type are for, surfaced to
    /// authors and agents as authoring guidance.
    #[serde(default)]
    pub intent: Option<String>,
    /// The authorship ceiling for this type -- how much of a document's body an
    /// AI may write: `human`, `assisted` (default), or `generated`.
    #[serde(default)]
    pub authorship: Authorship,
    /// What drives this type's staleness band: `age` (default), banding by the
    /// `[staleness]` thresholds, or `drift`, going stale on any change under a
    /// document's `governs` globs since its review anchor.
    #[serde(default)]
    pub staleness: StalenessDriver,
    /// The valid statuses (`states`) and permitted transitions (`edges`) for
    /// this type. `update --status` is gated by these edges; a lifecycle with
    /// states but no edges is unconstrained.
    #[serde(default)]
    pub lifecycle: Lifecycle,
    /// Declared custom frontmatter attributes for this type, each with a name,
    /// kind, requiredness, and (for `enum` kinds) permitted values.
    #[serde(default)]
    pub attributes: Vec<AttrDef>,
    /// Overrides the default `lazyspec:{name}` GitHub label used to identify
    /// this type's issues, for `github-issues`-backed types. Unused by other
    /// stores.
    #[serde(default, rename = "github_label")]
    pub label_override: Option<String>,
    /// A GitHub label naming this type as a classification signal, distinct
    /// from `label_override`'s identity label. Drives discovery/matching and,
    /// when set, replaces the `lazyspec:{name}` identity label as the sole
    /// label attached on create (see `github_create_labels`).
    #[serde(default)]
    pub github_issue_tag: Option<String>,
    /// A GitHub native issue type naming this type as a classification signal.
    /// Drives discovery and classification, and is pushed on create; when set,
    /// it replaces the `lazyspec:{name}` identity label (see
    /// `github_create_labels`).
    #[serde(default)]
    pub github_issue_type: Option<String>,
    /// The id of a `github-projects`-backed document (e.g. `PROJECT-7`) whose
    /// board's `Status` single-select field is the authority for this type's
    /// lifecycle. That field's options become the type's `lifecycle` states,
    /// persisted at fetch, and each document's status is its own `Status` cell on
    /// that board -- so fetch adds a document of the type that is not yet an item
    /// of the board to it, leaving the new item's cell empty. Only the nominated
    /// board is authoritative: any other board a document belongs to still
    /// contributes plain `PROJECT-n.<field>` attributes and does not affect
    /// lifecycle. Unused by other stores.
    #[serde(default)]
    pub status_authority: Option<String>,
    /// The ClickUp List id this type binds to, for `clickup-tasks`-backed types.
    /// Each such type materializes exactly one bound List's tasks. Unused by
    /// other stores.
    #[serde(default)]
    pub clickup_list_id: Option<String>,
    /// The ClickUp custom task type (`custom_item_id`) stamped on this type's
    /// tasks, for `clickup-tasks`-backed types. A numeric id only -- name->id
    /// resolution is deferred. Setting it on any other store is a config error.
    /// Unused by other stores.
    #[serde(default)]
    pub clickup_task_type: Option<i64>,
    /// Maps a lazyspec name to the ClickUp custom-field uuid that holds it, for
    /// anything with no native ClickUp field (RFC-056 §Field mapping). The
    /// reserved key [`CLICKUP_RELATIONS_FIELD`] names the *text* field carrying
    /// the serialized relations block; every other key names a non-native
    /// attribute. Read via [`TypeDef::clickup_field_id`] (name -> uuid, the write
    /// direction) and [`TypeDef::clickup_field_name`] (uuid -> name, the decode
    /// direction). Unused by other stores.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub clickup_custom_field_map: Option<HashMap<String, String>>,
}
```

### Numbering Strategy Dispatch

Each type definition declares a `NumberingStrategy`: `Incremental`, `Sqids`, or `Reserved`. The `run()` function dispatches on this enum before calling `resolve_filename`.

**src/engine/config.rs** @ `a3fd605` (NumberingStrategy)
```rust
pub enum NumberingStrategy {
    #[default]
    Incremental,
    Sqids,
    Reserved,
}
```

For `Incremental`, no pre-computation occurs. The `resolve_filename` function scans the target directory for existing files with the type prefix and picks `max + 1`.

**src/engine/template.rs** @ `a3fd605` (next_number)
```rust
pub fn next_number(dir: &Path, prefix: &str) -> u32 {
    let mut max = 0u32;
    if let Ok(entries) = fs::read_dir(dir) {
        for entry in entries.flatten() {
            let name = entry.file_name();
            let name = name.to_string_lossy();
            if name.starts_with(prefix) {
                if let Some(rest) = name.strip_prefix(prefix) {
                    let rest = rest.trim_start_matches('-');
                    let num_str: String = rest.chars().take_while(|c| c.is_ascii_digit()).collect();
                    if let Ok(n) = num_str.parse::<u32>() {
                        max = max.max(n);
                    }
                }
            }
        }
    }
    max + 1
}
```

For `Sqids`, the sqids config (salt, min_length) is passed through to `resolve_filename`, which calls `next_sqids_id`. That function encodes the current Unix timestamp via the sqids crate, checks for filename collisions in the directory, and increments the input until no collision exists. All sqids IDs are lowercased.

**src/engine/template.rs** @ `a3fd605` (next_sqids_id)
```rust
pub fn next_sqids_id(
    dir: &Path,
    prefix: &str,
    sqids_config: &SqidsConfig,
) -> Result<String, Box<dyn std::error::Error + Send + Sync>> {
    let alphabet = shuffle_alphabet(&sqids_config.salt);
    let sqids = sqids::Sqids::builder()
        .alphabet(alphabet)
        .min_length(sqids_config.min_length)
        .blocklist(HashSet::new())
        .build()?;

    let ts = SystemTime::now().duration_since(UNIX_EPOCH)?.as_secs();
    let mut input = ts;

    loop {
        let id = sqids.encode(&[input])?.to_lowercase();
        let candidate_prefix = format!("{}-{}", prefix, id);
        if !file_exists_with_prefix(dir, &candidate_prefix) {
            return Ok(id);
        }
        input += 1;
    }
}
```

For `Reserved`, the command calls `reserve_next` before resolving the filename. This function queries the remote for existing reservation refs under `refs/reservations/{PREFIX}/*`, picks `max(remote_max, local_max) + 1`, creates a local ref, and atomically pushes it. If the push is rejected (another reservation claimed that number), the local ref is cleaned up, the candidate is incremented, and the push is retried up to `max_retries` times (default 5). Once reserved, the number is formatted according to `ReservedFormat` -- either zero-padded incremental (`{:03}`) or sqids-encoded -- and passed to `resolve_filename` as a pre-computed ID. The template layer never touches git.

**src/engine/reservation.rs** @ `a3fd605` (reserve_next)
```rust
pub fn reserve_next(
    repo_root: &Path,
    remote: &str,
    prefix: &str,
    max_retries: u8,
    docs_dir: &Path,
    on_progress: impl Fn(ReservationProgress),
) -> Result<u32> {
    on_progress(ReservationProgress::QueryingRemote);
    let remote_existing = ls_remote(repo_root, remote, prefix)?;
    let remote_max = remote_existing.iter().copied().max().unwrap_or(0);
    let local_max = template::next_number(docs_dir, prefix).saturating_sub(1);
    let base = remote_max.max(local_max);
    let mut candidate = base + 1;

    for attempt in 0..max_retries {
        create_local_ref(repo_root, prefix, candidate)?;

        on_progress(ReservationProgress::PushAttempt {
            attempt: attempt + 1,
            max: max_retries,
            candidate,
        });
        match push_ref(repo_root, remote, prefix, candidate) {
            Ok(true) => {
                on_progress(ReservationProgress::Reserved { number: candidate });
                return Ok(candidate);
            }
            Ok(false) => {
                on_progress(ReservationProgress::PushRejected { candidate });
                cleanup_local_ref(repo_root, prefix, candidate)?;
                candidate += 1;
            }
            Err(e) => {
                let _ = cleanup_local_ref(repo_root, prefix, candidate);
                return Err(e.context(format!(
                    "Push failed on attempt {} of {}",
                    attempt + 1,
                    max_retries
                )));
            }
        }
    }

    bail!(
        "Failed to reserve a document number for prefix '{}' after {} attempts \
         (tried numbers {} through {})",
        prefix,
        max_retries,
        base + 1,
        base + max_retries as u32
    )
}
```

**src/engine/config.rs** @ `a3fd605` (ReservedFormat)
```rust
pub enum ReservedFormat {
    Incremental,
    Sqids,
}
```

### Filename Resolution

`resolve_filename` applies the naming pattern from config (e.g. `{type}-{n:03}-{title}.md`), substituting `{type}` (uppercased), `{title}` (slugified), `{date}`, and `{n}`/`{n:03}`. When a pre-computed ID is provided, it replaces both `{n}` and `{n:03}` directly. When no number placeholder exists in the pattern, numbering is skipped entirely.

**src/engine/template.rs** @ `a3fd605` (resolve_filename)
```rust
pub fn resolve_filename(
    pattern: &str,
    doc_type: &str,
    title: &str,
    dir: &Path,
    numbering: Option<(&NumberingStrategy, &SqidsConfig)>,
    pre_computed_id: Option<&str>,
) -> Result<String, Box<dyn std::error::Error + Send + Sync>> {
    let slug = slugify(title);
    let date = chrono::Local::now().format("%Y-%m-%d").to_string();
    let type_upper = doc_type.to_uppercase();

    let mut filename = pattern.to_string();
    filename = filename.replace("{type}", &type_upper);
    filename = filename.replace("{title}", &slug);
    filename = filename.replace("{date}", &date);

    let has_number_placeholder = filename.contains("{n:03}") || filename.contains("{n}");
    if !has_number_placeholder {
        return Ok(filename);
    }

    if let Some(id) = pre_computed_id {
        filename = filename.replace("{n:03}", id);
        filename = filename.replace("{n}", id);
    } else {
        match numbering {
            Some((NumberingStrategy::Sqids, sqids_config)) => {
                let id = next_sqids_id(dir, &type_upper, sqids_config)?;
                filename = filename.replace("{n:03}", &id);
                filename = filename.replace("{n}", &id);
            }
            _ => {
                let n = next_number(dir, &type_upper);
                if filename.contains("{n:03}") {
                    filename = filename.replace("{n:03}", &format!("{:03}", n));
                } else if filename.contains("{n}") {
                    filename = filename.replace("{n}", &n.to_string());
                }
            }
        }
    }

    Ok(filename)
}
```

### Template Rendering

`load_template` looks for a file at `{templates_dir}/{type}.md`. If the file exists, it is read; otherwise `default_template` provides a built-in fallback. Built-in defaults exist for `story`, `iteration`, `spec`, and a generic catch-all. Template variables (`{title}`, `{author}`, `{date}`, `{type}`) are replaced via simple string substitution in `render_template`.

> [unresolved: src/cli/create.rs#load_template]

> [unresolved: src/cli/create.rs#default_template]

### Subdirectory Mode

When `type_def.subdirectory` is true, the command creates a directory named after the filename stem (minus `.md`) inside the type directory. It writes `index.md` using the standard template and `story.md` using a dedicated story template that includes an Acceptance Criteria skeleton. The returned path points to `index.md`.

> [unresolved: src/cli/create.rs#story_template]

### JSON Output

`run_json` wraps `run`, reads the created file back, parses its frontmatter into `DocMeta`, and serializes it as pretty-printed JSON. The path in the output is relative to the repo root.

**src/cli/create.rs** @ `a3fd605` (run_json)
```rust
pub fn run_json(
    root: &Path,
    config: &Config,
    store: &Store,
    doc_type: &str,
    title: &str,
    author: &str,
    git: &dyn GitRefOps,
    on_progress: impl Fn(reservation::ReservationProgress),
) -> Result<String> {
    run_json_with_body(
        root,
        config,
        store,
        doc_type,
        title,
        author,
        None,
        None,
        git,
        on_progress,
    )
}
```

## Reservations CLI

The `reservations` subcommand provides `list` and `prune` for managing remote reservation refs.

### List

`run_list` calls `list_reservations`, which runs `git ls-remote --refs {remote} refs/reservations/*` and parses each line into a `Reservation` struct (prefix, number, ref_path). Human output is tab-separated; `--json` produces a JSON array.

**src/cli/reservations.rs** @ `a3fd605` (run_list)
```rust
pub fn run_list(repo_root: &Path, config: &Config, json: bool) -> Result<()> {
    let Some(reserved_config) = config.documents.reserved.as_ref() else {
        bail!("reserved numbering is not configured");
    };

    let reservations = reservation::list_reservations(repo_root, &reserved_config.remote, |_| {})?;

    if json {
        println!("{}", serde_json::to_string_pretty(&reservations)?);
    } else {
        for r in &reservations {
            println!("{}\t{}\t{}", r.prefix, r.number, r.ref_path);
        }
    }

    Ok(())
}
```

### Prune

`run_prune` fetches all reservations, then for each one formats the number (using `ReservedFormat` dispatch) and checks whether a matching document exists in the local store by looking for `{PREFIX}-{formatted_number}` in any document path. Reservations with a local match are pruned (the remote ref is deleted via `git push --delete`). Those without a match are reported as orphans. `--dry-run` previews the actions without deleting. JSON output groups results into `pruned`, `orphaned`, and `errors` arrays.

**src/cli/reservations.rs** @ `a3fd605` (run_prune)
```rust
pub fn run_prune(
    repo_root: &Path,
    config: &Config,
    store: &Store,
    dry_run: bool,
    json: bool,
    spinner: Option<&ProgressBar>,
) -> Result<()> {
    let Some(reserved_config) = config.documents.reserved.as_ref() else {
        bail!("reserved numbering is not configured");
    };

    // Print a result line, suspending the spinner so its stderr redraw never
    // smears the stdout output.
    let emit = |line: String| match spinner {
        Some(pb) => pb.suspend(|| println!("{line}")),
        None => println!("{line}"),
    };

    if let Some(pb) = spinner {
        pb.set_message("querying remote reservations");
    }
    let reservations = reservation::list_reservations(repo_root, &reserved_config.remote, |_| {})?;

    let prunable: Vec<_> = reservations
        .iter()
        .filter(|r| {
            let Some(formatted) = format_number(r.number, config) else {
                return false;
            };
            has_local_document(store, &r.prefix, &formatted)
        })
        .collect();
    let total = prunable.len();

    let mut pruned = Vec::new();
    let mut orphaned = Vec::new();
    let mut errors = Vec::new();

    for r in &reservations {
        let Some(formatted) = format_number(r.number, config) else {
            continue;
        };
        if has_local_document(store, &r.prefix, &formatted) {
            if dry_run {
                if !json {
                    emit(format!(
                        "would prune\t{}\t{}\t{}",
                        r.prefix, r.number, r.ref_path
                    ));
                }
                pruned.push(PruneEntry::from(r));
            } else {
                if let Some(pb) = spinner {
                    pb.set_message(format!(
                        "deleting {}/{} {}",
                        pruned.len() + errors.len() + 1,
                        total,
                        r.ref_path
                    ));
                }
                match reservation::delete_remote_ref(
                    repo_root,
                    &reserved_config.remote,
                    &r.ref_path,
                ) {
                    Ok(()) => {
                        if !json {
                            emit(format!(
                                "pruned\t{}\t{}\t{}",
                                r.prefix, r.number, r.ref_path
                            ));
                        }
                        pruned.push(PruneEntry::from(r));
                    }
                    Err(e) => {
                        if !json {
                            emit(format!(
                                "error\t{}\t{}\t{}\t{}",
                                r.prefix, r.number, r.ref_path, e
                            ));
                        }
                        errors.push(PruneError {
                            prefix: r.prefix.clone(),
                            number: r.number,
                            ref_path: r.ref_path.clone(),
                            error: e.to_string(),
                        });
                    }
                }
            }
        } else {
            if !json {
                emit(format!(
                    "orphan\t{}\t{}\t{}",
                    r.prefix, r.number, r.ref_path
                ));
            }
            orphaned.push(PruneEntry::from(r));
        }
    }

    if json {
        let output = PruneOutput {
            pruned,
            orphaned,
            errors,
        };
        println!("{}", serde_json::to_string_pretty(&output)?);
    }

    Ok(())
}
```

---

## Relations

**Related to**

- 🟢 [[STORY-007|STORY-007-document-creation-on-submit]] Document Creation on Submit
- 🟡 [[STORY-043|STORY-043-cli-create-for-folder-based-documents]] CLI create for folder-based documents
- 🟢 [[STORY-064|STORY-064-sqids-numbering-and-config]] Sqids numbering and config
- 🟢 [[STORY-074|STORY-074-core-reservation-mechanism]] Core reservation mechanism
- 🟢 [[STORY-076|STORY-076-reservation-management]] Reservation management

<details><summary>Graph</summary>

```mermaid
graph LR
  SPEC_009["SPEC-009 Document Creation"]
  STORY_007["STORY-007 Document Creation on Submit"]
  STORY_043["STORY-043 CLI create for folder-based documents"]
  STORY_064["STORY-064 Sqids numbering and config"]
  STORY_074["STORY-074 Core reservation mechanism"]
  STORY_076["STORY-076 Reservation management"]
  SPEC_009 -->|related-to| STORY_007
  SPEC_009 -->|related-to| STORY_043
  SPEC_009 -->|related-to| STORY_064
  SPEC_009 -->|related-to| STORY_074
  SPEC_009 -->|related-to| STORY_076
  style SPEC_009 stroke-width:3px
```

</details>

<sub>Source: [docs/specs/SPEC-009-document-creation.md](https://github.com/jkaloger/lazyspec/blob/a3fd60553ae44b2ee57387e0cb922c9a43246b86/docs/specs/SPEC-009-document-creation.md) · mirror, do not edit here</sub>
