# SPEC-001 — Document Model and Organization

🟡 `draft` · [[spec|Specs]] · 2026-03-25 · jkaloger · edited 2026-09-07
[[#engine|Tag-engine]] [[#document|Tag-document]] [[#frontmatter|Tag-frontmatter]]

## Overview

Every document in lazyspec is a markdown file with YAML frontmatter. The frontmatter is parsed into a **src/engine/document.rs** @ `7b2e5ae` (DocMeta)
```rust
pub struct DocMeta {
    pub path: PathBuf,
    pub title: String,
    pub doc_type: DocType,
    pub status: Status,
    pub author: String,
    pub date: NaiveDate,
    pub tags: Vec<String>,
    /// Optional single assignee. First-class field mirroring `tags`/`status`,
    /// but absent from frontmatter when unset (serializers skip `None`), unlike
    /// `tags` which always emits `tags: []`.
    pub assignee: Option<String>,
    pub provenance: Vec<String>,
    /// Coarse globs naming the source files this document governs (RFC-068).
    /// Matched relative to `[governs] root`. Empty when unset.
    pub governs: Vec<String>,
    /// The commit this document was last reviewed against. Parsed here, judged
    /// by RFC-069.
    pub reviewed: Option<String>,
    pub related: Vec<Relation>,
    pub validate_ignore: bool,
    pub virtual_doc: bool,
    pub id: String,
    /// Custom frontmatter attributes, keyed by their frontmatter name. Declared
    /// attributes carry a coerced [`AttrValue`]; undeclared keys are preserved as
    /// [`AttrValue::Raw`].
    pub attributes: BTreeMap<String, AttrValue>,
    /// Parts of this document (RFC-074): frontmatter-less `.md` files in the
    /// same folder as an `index.md`, in template-declared order then extra
    /// parts alphabetically. Empty for a document that is not a bundle.
    pub parts: Vec<Part>,
    /// Sidecar files of this document (RFC-074): non-`.md` files in the same
    /// folder as an `index.md`, copied from the template on create and never
    /// parsed. Empty for a document that is not a bundle.
    pub sidecars: Vec<PathBuf>,
}
``` struct that carries all metadata the engine needs: path, title, type, status, author, date, tags, relations, and two internal flags (`validate_ignore` and `virtual_doc`). The `id` field is derived from the filename at load time, never stored in frontmatter.

## Frontmatter Parsing

The **src/engine/document.rs** @ `7b2e5ae` (split_frontmatter)
```rust
pub fn split_frontmatter(content: &str) -> Result<(String, String)> {
    let trimmed = content.trim_start();
    if !trimmed.starts_with("---") {
        return Err(anyhow!("no frontmatter found"));
    }

    let after_first = &trimmed[3..];
    let end = after_first
        .find("\n---")
        .ok_or_else(|| anyhow!("no closing frontmatter delimiter"))?;

    let frontmatter = after_first[..end].trim().to_string();
    let body = after_first[end + 4..].to_string();

    Ok((frontmatter, body))
}
``` function extracts YAML from the leading `---` delimiters. It trims leading whitespace, expects an opening `---`, and searches for a closing `\n---`. If either delimiter is missing, it returns an error. The YAML string and the remaining body are returned as a tuple.

`DocMeta::parse` deserializes the YAML through a **src/engine/document.rs** @ `7b2e5ae` (RawFrontmatter)
```rust
struct RawFrontmatter {
    title: String,
    #[serde(rename = "type")]
    doc_type: DocType,
    status: Status,
    author: String,
    #[serde(deserialize_with = "deserialize_naive_date")]
    date: NaiveDate,
    tags: Vec<String>,
    #[serde(default)]
    assignee: Option<String>,
    #[serde(default)]
    provenance: Vec<String>,
    #[serde(default)]
    governs: Vec<String>,
    #[serde(default)]
    reviewed: Option<String>,
    #[serde(default)]
    related: Vec<serde_yaml::Value>,
    #[serde(default, rename = "validate-ignore")]
    validate_ignore: bool,
    #[serde(flatten)]
    extra: BTreeMap<String, serde_yaml::Value>,
}
``` intermediate struct. `RawFrontmatter` uses serde to map the `type` field (via `#[serde(rename)]`) to `DocType`, the `validate-ignore` field (via `#[serde(rename, default)]`) to a bool, and the `related` field to a `Vec<serde_yaml::Value>` that is parsed in a second pass by `parse_relation`. The path and id are not set during parsing; they are assigned by the loader after the fact.

The **src/engine/document.rs** @ `7b2e5ae` (rewrite_frontmatter)
```rust
pub fn rewrite_frontmatter<F>(path: &Path, fs: &dyn FileSystem, mutate: F) -> Result<()>
where
    F: FnOnce(&mut serde_yaml::Value) -> Result<()>,
{
    let content = fs.read_to_string(path)?;
    let (yaml, body) = split_frontmatter(&content)?;
    let mut value: serde_yaml::Value = serde_yaml::from_str(&yaml)?;
    mutate(&mut value)?;
    let new_yaml = serde_yaml::to_string(&value)?;
    let output = compose_frontmatter(&new_yaml, &body);
    fs.write(path, &output)?;
    Ok(())
}
``` function provides in-place mutation of a document's frontmatter. It reads the file, splits it, deserializes the YAML into a `serde_yaml::Value`, applies a caller-supplied closure, re-serializes, and writes the file back. The body is preserved verbatim.

## DocType

**src/engine/document.rs** @ `7b2e5ae` (DocType)
```rust
pub struct DocType(String);
``` is a newtype around `String`, always lowercased on construction and deserialization. It defines string constants for the built-in types (`rfc`, `story`, `iteration`, `adr`, `spec`) but accepts any string. The set of valid types is determined by the project's `.lazyspec.toml` configuration, not by the Rust type system. `FromStr` succeeds for any input; validation against configured types happens elsewhere.

## Status

**src/engine/document.rs** @ `7b2e5ae` (Status)
```rust
pub struct Status(String);
``` is a closed enum with five variants: `Draft`, `Review`, `Accepted`, `Rejected`, and `Superseded`. Deserialization is case-insensitive via a custom `FromStr` implementation that lowercases input before matching. Unrecognized values produce an error. Status controls virtual parent synthesis and appears in listing/filtering output.

## Relations

**src/engine/document.rs** @ `7b2e5ae` (RelationType)
```rust
pub struct RelationType(String);
``` is an enum with four variants: `Implements`, `Supersedes`, `Blocks`, and `RelatedTo`. The `FromStr` implementation accepts `"related-to"` and `"related to"` as synonyms. Each relation in frontmatter is a single-key YAML mapping (e.g. `- implements: "docs/rfcs/RFC-001.md"`), parsed by `parse_relation` into a **src/engine/document.rs** @ `7b2e5ae` (Relation)
```rust
pub struct Relation {
    pub rel_type: RelationType,
    pub target: String,
}
``` struct containing a `RelationType` and a target path string.

## Document ID Derivation

IDs are extracted from filenames by > [unresolved: src/engine/store.rs#extract_id,] not stored in frontmatter. The algorithm handles three cases:

- For `index.md` or `.virtual` files, the ID comes from the parent folder name.
- For child documents (files inside a folder whose name itself has a type prefix), the file stem is used as-is. This preserves short names like `threat-model` rather than truncating.
- For flat files, `extract_id_from_name` splits the stem on `-` and returns segments up to and including the first segment that is not all-uppercase (e.g. `RFC-001-my-feature` yields `RFC-001`).

## Directory Layout

The loader in **src/engine/store/loader.rs** @ `7b2e5ae` (load_type_directory)
```rust
pub fn load_type_directory(
    root: &Path,
    full_path: &Path,
    type_def: &TypeDef,
    declared_parts: &[String],
    docs: &mut HashMap<PathBuf, DocMeta>,
    children: &mut HashMap<PathBuf, Vec<PathBuf>>,
    parent_of: &mut HashMap<PathBuf, PathBuf>,
    parse_errors: &mut Vec<ParseError>,
    fs: &dyn FileSystem,
) -> Result<()> {
    for path in fs.read_dir(full_path)? {
        if fs.is_dir(&path) {
            load_subdirectory(
                root,
                &path,
                type_def,
                declared_parts,
                docs,
                children,
                parent_of,
                parse_errors,
                fs,
            )?;
            continue;
        }

        if path.extension().and_then(|e| e.to_str()) != Some("md") {
            continue;
        }
        parse_document_entry(root, &path, &type_def.attributes, docs, parse_errors, fs)?;
    }
    Ok(())
}
``` iterates each configured type directory. Top-level `.md` files are parsed directly (flat layout). Subdirectories trigger `load_subdirectory`, which checks for `index.md`.

When `index.md` exists, it becomes the parent document. All other `.md` files in that directory (excluding `index.md` itself and subdirectories) are loaded as children. The **src/engine/store/loader.rs** @ `7b2e5ae` (load_subdirectory)
```rust
fn load_subdirectory(
    root: &Path,
    path: &Path,
    type_def: &TypeDef,
    declared_parts: &[String],
    docs: &mut HashMap<PathBuf, DocMeta>,
    children: &mut HashMap<PathBuf, Vec<PathBuf>>,
    parent_of: &mut HashMap<PathBuf, PathBuf>,
    parse_errors: &mut Vec<ParseError>,
    fs: &dyn FileSystem,
) -> Result<()> {
    let index_path = path.join("index.md");

    if fs.exists(&index_path) {
        let parent_relative = index_path
            .strip_prefix(root)
            .unwrap_or(&index_path)
            .to_path_buf();
        parse_document_entry(
            root,
            &index_path,
            &type_def.attributes,
            docs,
            parse_errors,
            fs,
        )?;
        let FolderContents {
            child_paths,
            parts,
            sidecars,
        } = scan_document_folder(
            root,
            path,
            &type_def.attributes,
            declared_parts,
            docs,
            parse_errors,
            fs,
        )?;
        for cp in &child_paths {
            parent_of.insert(cp.clone(), parent_relative.clone());
        }
        if !child_paths.is_empty() {
            children.insert(parent_relative.clone(), child_paths);
        }
        if let Some(index_meta) = docs.get_mut(&parent_relative) {
            index_meta.parts = parts;
            index_meta.sidecars = sidecars;
        }
        return Ok(());
    }

    let child_paths = load_child_markdown_files(
        root,
        path,
        false,
        &type_def.attributes,
        docs,
        parse_errors,
        fs,
    )?;
    if child_paths.is_empty() {
        return Ok(());
    }

    let folder_name = path.file_name().and_then(|f| f.to_str()).unwrap_or("");
    let folder_relative = path.strip_prefix(root).unwrap_or(path);
    let parent_relative = folder_relative.join(".virtual");

    let all_accepted = child_paths.iter().all(|cp| {
        docs.get(cp)
            .map(|d| d.status == Status::new("accepted"))
            .unwrap_or(false)
    });

    let virtual_meta = DocMeta {
        path: parent_relative.clone(),
        title: title_from_folder_name(folder_name),
        doc_type: DocType::new(&type_def.name),
        status: if all_accepted {
            Status::new("accepted")
        } else {
            Status::new("draft")
        },
        author: "".to_string(),
        date: Utc::now().date_naive(),
        tags: vec![],
        provenance: vec![],
        governs: vec![],
        reviewed: None,
        related: vec![],
        validate_ignore: false,
        virtual_doc: true,
        assignee: None,
        attributes: Default::default(),
        id: extract_id(&parent_relative),
        parts: Vec::new(),
        sidecars: Vec::new(),
    };
    docs.insert(parent_relative.clone(), virtual_meta);

    for cp in &child_paths {
        parent_of.insert(cp.clone(), parent_relative.clone());
    }
    children.insert(parent_relative, child_paths);

    Ok(())
}
``` function populates two maps: `children` maps a parent path to its child paths, and `parent_of` maps each child path back to its parent. Non-markdown files are ignored. Subdirectories within document folders are also ignored, preventing recursive nesting.

## Virtual Parent Synthesis

When a subdirectory has no `index.md`, the loader synthesizes a virtual parent. The virtual document's path is set to `<folder_relative>/.virtual`, its title is derived from the folder name via `title_from_folder_name` (which strips the type prefix and sqid, then title-cases the first word), and its type is set to the containing type directory's configured name.

The virtual parent's status is computed from its children: if every child has `Status::Accepted`, the virtual parent is `Accepted`; otherwise it is `Draft`. The `virtual_doc` flag is set to `true`, and the document is inserted into the docs map but never written to disk. The `date` is set to the current UTC date.

## Sorting

**src/engine/document.rs** @ `7b2e5ae` (sort_by_date)
```rust
pub fn sort_by_date(a: &DocMeta, b: &DocMeta) -> std::cmp::Ordering {
        a.date.cmp(&b.date).then_with(|| a.path.cmp(&b.path))
    }
``` orders documents by date ascending, with path as a tiebreaker when dates are equal. This is a static method on `DocMeta` intended for use with `Vec::sort_by`.

---

## Relations

**Implemented by** — 0/1 complete

- 🟢 [[STORY-092|STORY-092-id-based-relationship-targets]] ID-based relationship targets

<details><summary>Graph</summary>

```mermaid
graph LR
  SPEC_001["SPEC-001 Document Model and Organization"]
  STORY_092["STORY-092 ID-based relationship targets"]
  STORY_092 -->|implements| SPEC_001
  style SPEC_001 stroke-width:3px
```

</details>

<sub>Source: [docs/specs/SPEC-001-document-model-and-organization.md](https://github.com/jkaloger/lazyspec/blob/7b2e5aefa606dfdc8cabcaad7c42df392818436b/docs/specs/SPEC-001-document-model-and-organization.md) · mirror, do not edit here</sub>
