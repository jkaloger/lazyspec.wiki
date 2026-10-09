# SPEC-013 — Frontmatter Fix and Repair

🟡 `draft` · [[spec|Specs]] · 2026-03-25 · jkaloger · edited 2026-09-07
[[#cli|Tag-cli]] [[#fix|Tag-fix]] [[#frontmatter|Tag-frontmatter]] [[#conflicts|Tag-conflicts]]

> **Related to** [[STORY-045|STORY-045-frontmatter-fix-command]] Frontmatter fix command 🟢
>
> **Related to** [[STORY-059|STORY-059-conflict-detection-and-renumbering]] Conflict detection and renumbering 🟢
>
> **Related to** [[STORY-060|STORY-060-reference-cascade]] Reference cascade 🟢
>
> **Related to** [[STORY-061|STORY-061-graceful-degradation-for-duplicate-ids]] Graceful degradation for duplicate IDs 🟢
>
> **Related to** [[STORY-062|STORY-062-validation-diagnostic-for-duplicate-ids]] Validation diagnostic for duplicate IDs 🟢

## Summary

The `lazyspec fix` command repairs broken or incomplete frontmatter and resolves document numbering conflicts that arise from concurrent branch work. It operates across three layers: field repair (filling missing required frontmatter), conflict resolution (detecting and renumbering duplicate IDs), and reference cascade (rewriting stale paths in other documents after a rename). The command supports `--dry-run` for previewing changes and `--json` for machine-readable output.

## Entry Point and Output Shape

**src/cli/fix.rs** @ `7b2e5ae` (run)
```rust
pub fn run(
    root: &Path,
    store: &Store,
    config: &Config,
    paths: &[String],
    dry_run: bool,
    json: bool,
    git: &dyn GitRefOps,
    fs: &dyn FileSystem,
) -> i32 {
    let output = plan_field_and_conflict_fixes(root, store, config, paths, dry_run, fs);
    let outcomes = match commit_written(root, config, git, output.written_paths(), "fix") {
        Ok(outcomes) => outcomes,
        Err(e) => {
            eprintln!("error: {e:#}");
            return 1;
        }
    };
    let has_fixes = !output.field_fixes.iter().all(|r| r.fields_added.is_empty())
        || !output.conflict_fixes.is_empty()
        || !output.relation_fixes.is_empty()
        || !output.status_fixes.is_empty();

    if json {
        let mut value = serde_json::to_value(&output).unwrap();
        crate::cli::json::merge_push_outcomes(&mut value, &outcomes);
        println!("{}", serde_json::to_string_pretty(&value).unwrap());
    } else {
        let human = format_human(&output, dry_run);
        if !human.is_empty() {
            print!("{}", human);
        }
        for warning in distinct_warnings(&outcomes) {
            eprintln!("{warning}");
        }
    }

    // A rewrite that could not reach its document is not a successful run, even
    // though the plan named fixes to make. Every collector, not just relations:
    // a run that failed to write is a failure whichever repair it was making.
    let failed = output.field_fixes.iter().any(|r| r.error.is_some())
        || output.conflict_fixes.iter().any(|r| r.error.is_some())
        || output.relation_fixes.iter().any(|r| r.error.is_some())
        || output.status_fixes.iter().any(|r| r.error.is_some());

    if has_fixes && !failed {
        0
    } else {
        1
    }
}
```

The top-level `run` function orchestrates both field fixes and conflict fixes in a single pass. It delegates to `plan_field_and_conflict_fixes`, which calls the field and conflict collectors sequentially, then returns a `FixOutput` struct.

> [unresolved: src/cli/fix.rs#FixOutput]

`FixOutput` contains two vectors: `field_fixes` (one `FieldFixResult` per document that was repaired) and `conflict_fixes` (one `ConflictFixResult` per document that was renumbered). The human-readable formatter in `output.rs` iterates both vectors and prints one line per action, prefixed with "Would" in dry-run mode.

## Field Repair

> [unresolved: src/cli/fix.rs#FieldFixResult]

When called with explicit paths, `collect_field_fixes` operates on those files. When called with no paths, it targets every document that has a parse error in the store. For each file, the function parses the YAML frontmatter (or creates an empty mapping if none exists) and inserts any missing fields from a fixed required-fields list.

> [unresolved: src/cli/fix/fields.rs#REQUIRED_FIELDS]

The six required fields are `title`, `type`, `status`, `author`, `date`, and `tags`. Default values are derived contextually: `title` is extracted from the filename by stripping the type prefix and numeric segment, `type` is inferred by matching the file's parent directory against the configured type definitions, `status` defaults to `"draft"`, `author` comes from `git config user.name`, `date` is today's date, and `tags` is an empty sequence.

> [unresolved: src/cli/fix/fields.rs#default_for_field]

The function `split_frontmatter` handles the parse boundary. If the file has no `---` delimiters at all, the entire content is treated as the body and a fresh frontmatter block is generated. Existing fields are never overwritten; only missing keys are inserted.

## Conflict Detection and Renumbering

> [unresolved: src/cli/fix/conflicts.rs#collect_conflict_fixes]

Numbering conflicts occur when two contributors independently create documents of the same type on separate branches. After merge, both documents share an ID (e.g. two `RFC-020` files). The conflict detector groups all non-virtual documents by their extracted ID using `extract_id_from_name`, then processes any group with two or more members.

> [unresolved: src/cli/fix/conflicts.rs#renumber_doc]

Within a conflict group, the oldest document wins. Documents are sorted first by their `date` frontmatter value, then by filesystem mtime as a tiebreaker. The first document in sort order keeps its number; all others are renumbered. The new ID is generated using the type's configured numbering strategy (incremental or sqids). Types using the `Reserved` strategy are skipped entirely.

Both flat files and subfolder documents (where the document is `index.md` inside a named directory) are handled. For subfolder documents, the entire directory is renamed rather than just the file. After renaming, the frontmatter title is updated if it contains the old ID prefix.

## Renumber Subcommand

**src/cli/fix.rs** @ `7b2e5ae` (run_renumber)
```rust
pub fn run_renumber(
    root: &Path,
    store: &Store,
    config: &Config,
    format: &RenumberFormat,
    doc_type: Option<&str>,
    dry_run: bool,
    json: bool,
    git: &dyn GitRefOps,
    fs: &dyn FileSystem,
) -> i32 {
    let output = collect_renumber_output(root, store, config, format, doc_type, dry_run, fs);
    let written = output.changes.iter().filter(|c| c.written).flat_map(|c| {
        std::iter::once(c.new_path.as_str())
            .chain(c.references_updated.iter().map(|u| u.file.as_str()))
    });
    let outcomes = match commit_written(root, config, git, written, "fix renumber") {
        Ok(outcomes) => outcomes,
        Err(e) => {
            eprintln!("error: {e:#}");
            return 1;
        }
    };

    if json {
        let mut wrapper = serde_json::json!({ "renumber": output });
        crate::cli::json::merge_push_outcomes(&mut wrapper, &outcomes);
        println!("{}", serde_json::to_string_pretty(&wrapper).unwrap());
    } else {
        for c in &output.changes {
            if let Some(e) = &c.error {
                println!(
                    "error: could not rename {} -> {}: {}",
                    c.old_path, c.new_path, e
                );
                continue;
            }
            if dry_run {
                println!("Would rename {} -> {}", c.old_path, c.new_path);
            } else {
                println!("Renamed {} -> {}", c.old_path, c.new_path);
            }
            for r in &c.references_updated {
                if dry_run {
                    println!(
                        "  Would update ref in {}: {} -> {}",
                        r.file, r.old_value, r.new_value
                    );
                } else {
                    println!(
                        "  Updated ref in {}: {} -> {}",
                        r.file, r.old_value, r.new_value
                    );
                }
            }
        }
        if output.changes.is_empty() {
            let type_filter = doc_type
                .map(|t| format!(" (type: {})", t))
                .unwrap_or_default();
            println!("No documents to renumber{}", type_filter);
        }
        if !output.external_references.is_empty() {
            println!(
                "Warning: {} external references found that could not be auto-updated",
                output.external_references.len()
            );
            for ext in &output.external_references {
                println!("  {}:{} references {}", ext.file, ext.line, ext.old_name);
            }
        }
        for warning in distinct_warnings(&outcomes) {
            eprintln!("{warning}");
        }
    }

    // A rename that could not reach its document is a failed run, like every
    // other `fix` sub-mode.
    if output.changes.iter().any(|c| c.error.is_some()) {
        1
    } else {
        0
    }
}
```

A separate `fix renumber` subcommand converts all documents of a given type between numbering formats. It supports two formats: `incremental` (zero-padded three-digit numbers) and `sqids` (short hash-like IDs derived from the document's original number and a salt). The renumber operation also triggers reference cascade for every renamed document, and scans for external references that could not be auto-updated.

**src/cli/fix/renumber.rs** @ `7b2e5ae` (scan_external_references)
```rust
pub fn scan_external_references(
    root: &Path,
    store: &Store,
    config: &Config,
    changes: &[RenumberFixResult],
    fs: &dyn FileSystem,
) -> Vec<ExternalReference> {
    if changes.is_empty() {
        return vec![];
    }

    let old_names: Vec<String> = changes
        .iter()
        .map(|c| {
            Path::new(&c.old_path)
                .file_name()
                .and_then(|f| f.to_str())
                .unwrap_or(&c.old_path)
                .to_string()
        })
        .collect();

    let managed_dirs: HashSet<String> = config
        .documents
        .types
        .iter()
        .map(|t| t.dir.clone())
        .collect();

    let managed_paths: HashSet<String> = store
        .all_docs()
        .iter()
        .map(|d| d.path.display().to_string())
        .collect();

    let mut refs = Vec::new();
    scan_dir_for_references(
        root,
        root,
        &managed_dirs,
        &managed_paths,
        &old_names,
        &mut refs,
        fs,
    );
    refs
}
```

External reference scanning walks the project tree outside managed document directories, checking `.md`, `.wiki`, and `README` files for occurrences of old document filenames. These are reported as warnings since they live outside the store and cannot be safely rewritten.

## Reference Cascade

> [unresolved: src/cli/fix/renumber.rs#cascade_references]

When a document is renamed, all other documents in the store are scanned for stale references. The cascade targets two locations: `related` frontmatter entries (where the value is a path string) and `@ref` body directives (matched via `REF_PATTERN`). For each match containing the old path, the old path substring is replaced with the new path. In dry-run mode, the `ReferenceUpdate` entries are still collected and reported but no files are written.

> [unresolved: src/cli/fix.rs#ReferenceUpdate]

Each `ReferenceUpdate` records the file that was updated, which field was changed (`"related"` or `"body"`), and the old and new values. These are nested inside the parent rename result's `references_updated` vector, giving callers a complete audit trail of every path rewrite.

## Duplicate ID Graceful Degradation

Duplicate IDs affect more than just the fix command. When `resolve_shorthand` encounters an ambiguous ID, it returns an error listing all matching document paths rather than silently picking one. The `show` command surfaces this as a user-facing error with instructions to use the full path. The `list` and `context` commands continue to display all documents, including duplicates, without filtering or crashing.

The validation engine also participates: `validate_full` groups documents by extracted ID and emits a `DuplicateId` error for any ID shared by two or more documents. Documents with `validate_ignore: true` are excluded from this grouping. This diagnostic appears in both human-readable and JSON validation output.

**src/engine/validation.rs** @ `7b2e5ae` (ValidationIssue)
```rust
pub enum ValidationIssue {
    BrokenLink {
        source: PathBuf,
        target: String,
    },
    UnsatisfiedEdge {
        path: PathBuf,
        edge_name: String,
        from_type: String,
        to: TypeSelector,
        via: RelSelector,
    },
    SupersededParent {
        path: PathBuf,
        parent: PathBuf,
    },
    RejectedParent {
        path: PathBuf,
        parent: PathBuf,
    },
    DuplicateId {
        id: String,
        paths: Vec<PathBuf>,
    },
    InvalidAcSlug {
        path: PathBuf,
        slug: String,
        reason: String,
    },
    RefCountExceeded {
        path: PathBuf,
        count: usize,
        ceiling: usize,
    },
    CrossModuleRefs {
        path: PathBuf,
        module_count: usize,
    },
    OrphanRef {
        path: PathBuf,
        ref_target: String,
    },
    SingletonViolation {
        type_name: String,
        paths: Vec<PathBuf>,
    },
    ParentTypeViolation {
        path: PathBuf,
        type_name: String,
        expected_dir: String,
    },
    ParentTypeNotSingleton {
        type_name: String,
        parent_type: String,
    },
    UnknownRelationship {
        path: PathBuf,
        name: String,
    },
    AttributeKindMismatch {
        path: PathBuf,
        attr: String,
        expected: String,
    },
    AttributeBadEnumValue {
        path: PathBuf,
        attr: String,
        allowed: Vec<String>,
    },
    MissingRequiredAttribute {
        path: PathBuf,
        attr: String,
    },
    UndeclaredAttribute {
        path: PathBuf,
        attr: String,
    },
    UnknownProjectFieldOption {
        path: PathBuf,
        attr: String,
        allowed: Vec<String>,
    },
    StatusAuthorityLifecycleConflict {
        type_name: String,
        status_authority: String,
    },
    StatusAuthorityWrongStore {
        type_name: String,
        store: String,
        status_authority: String,
    },
    StatusAuthorityNotABoard {
        type_name: String,
        status_authority: String,
    },
    /// A `governs` glob that matches no file under `[governs] root` (RFC-068):
    /// a pin the code moved out from under. `renamed` names where the files the
    /// glob used to match went and `suggested_glob` is the glob to try instead,
    /// both empty unless the document carries a `reviewed` anchor to diff from.
    ///
    /// `rename_lookup_error` is set when the document *did* carry an anchor and
    /// git could not diff from it -- a `reviewed` sha the code repo has never
    /// heard of. Without it that case is indistinguishable from a document with
    /// no anchor at all, and the author is left wondering why `fix --governs`
    /// does nothing.
    GovernsNoMatch {
        path: PathBuf,
        glob: String,
        renamed: Vec<Rename>,
        suggested_glob: Option<String>,
        rename_lookup_error: Option<String>,
    },
    /// A file under `[governs] scope` that no document's `governs` glob matches
    /// (RFC-068): code nothing speaks for. `file` is relative to
    /// `[governs] root`, as the globs are. Severity comes from
    /// `[governs] unowned`, so this variant reaches either array.
    GovernsUnowned {
        file: PathBuf,
    },
    /// A document whose band is `stale` (RFC-069): its review anchor is old
    /// enough, or enough has moved under its `governs` globs since, that it can
    /// no longer be trusted to describe the code. `aging` is a fact `show`
    /// reports and never a finding. Severity comes from `[staleness] finding`.
    Stale {
        path: PathBuf,
        staleness: Staleness,
    },
    /// A file a document's type directory template declares (other than
    /// `index.md`) that the document's own folder lacks (RFC-074 AC1): a
    /// part or a sidecar the bundle is missing. `part` is the declared file's
    /// name, e.g. `"design.md"` or `"notes.yaml"`. Always a warning (AC3);
    /// there is no per-part severity to read instead. Fires for a document
    /// whose type's template only later became a directory just as it does
    /// for one scaffolded against today's template -- there is no migration
    /// step and nothing to ignore (AC4).
    MissingPart {
        path: PathBuf,
        part: String,
    },
    /// A finding a `validate` hook reported (RFC-075). `hook` names the hook that
    /// raised it; `id`, `part` and `line` locate it when the hook could. Severity
    /// is the hook's own, carried beside the issue like every other rule's.
    Hook {
        hook: String,
        id: Option<String>,
        part: Option<String>,
        line: Option<u32>,
        message: String,
    },
    /// `validate` hooks are configured but not trusted, so none ran (RFC-075
    /// Trust). One warning per validation, naming the hooks it skipped.
    HooksUntrusted {
        hooks: Vec<String>,
    },
}
```

---

## Relations

**Related to**

- 🟢 [[STORY-045|STORY-045-frontmatter-fix-command]] Frontmatter fix command
- 🟢 [[STORY-059|STORY-059-conflict-detection-and-renumbering]] Conflict detection and renumbering
- 🟢 [[STORY-060|STORY-060-reference-cascade]] Reference cascade
- 🟢 [[STORY-061|STORY-061-graceful-degradation-for-duplicate-ids]] Graceful degradation for duplicate IDs
- 🟢 [[STORY-062|STORY-062-validation-diagnostic-for-duplicate-ids]] Validation diagnostic for duplicate IDs

<details><summary>Graph</summary>

```mermaid
graph LR
  SPEC_013["SPEC-013 Frontmatter Fix and Repair"]
  STORY_045["STORY-045 Frontmatter fix command"]
  STORY_059["STORY-059 Conflict detection and renumbering"]
  STORY_060["STORY-060 Reference cascade"]
  STORY_061["STORY-061 Graceful degradation for duplicate IDs"]
  STORY_062["STORY-062 Validation diagnostic for duplicate IDs"]
  SPEC_013 -->|related-to| STORY_045
  SPEC_013 -->|related-to| STORY_059
  SPEC_013 -->|related-to| STORY_060
  SPEC_013 -->|related-to| STORY_061
  SPEC_013 -->|related-to| STORY_062
  style SPEC_013 stroke-width:3px
```

</details>

<sub>Source: [docs/specs/SPEC-013-frontmatter-fix-and-repair.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/specs/SPEC-013-frontmatter-fix-and-repair.md) · mirror, do not edit here</sub>
