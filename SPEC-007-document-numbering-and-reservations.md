# SPEC-007 — Document Numbering and Reservations

🟡 `draft` · [[spec|Specs]] · 2026-03-25 · jkaloger · edited 2026-09-07
[[#engine|Tag-engine]] [[#numbering|Tag-numbering]] [[#sqids|Tag-sqids]] [[#reservations|Tag-reservations]]

## Summary

Every document created by lazyspec needs a unique identifier embedded in its filename. The engine supports three numbering strategies -- incremental, sqids, and reserved -- each configured per document type in `.lazyspec.toml`. The `resolve_filename` function is the single entry point that dispatches to the appropriate strategy and produces the final filename by substituting pattern placeholders.

## Numbering Strategies

The `NumberingStrategy` enum has three variants: `Incremental` (default), `Sqids`, and `Reserved`. Each type definition in `[[types]]` declares its strategy via the `numbering` field. When no value is set, `Incremental` is used.

**src/engine/config.rs** @ `a6983d9` (NumberingStrategy)
```rust
pub enum NumberingStrategy {
    #[default]
    Incremental,
    Sqids,
    Reserved,
}
```

### Incremental

`next_number` scans the target directory for files matching the type prefix, extracts the numeric segment from each filename, and returns one greater than the highest number found. If no matching files exist, it returns 1. The number is zero-padded to three digits when the pattern contains `{n:03}`.

**src/engine/template.rs** @ `a6983d9` (next_number)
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

### Sqids

Sqids-based numbering produces short, non-sequential alphanumeric identifiers. The `next_sqids_id` function seeds the sqids encoder with the current Unix timestamp, encodes it, lowercases the result, and checks whether a file with that prefix already exists in the directory. If a collision is detected, the input is incremented and the loop retries until a unique ID is found.

**src/engine/template.rs** @ `a6983d9` (next_sqids_id)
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

Configuration lives in a global `[numbering.sqids]` section. Two fields are required when any type uses sqids: `salt` (a non-empty string) and `min_length` (an integer between 1 and 10, defaulting to 3).

**src/engine/config.rs** @ `a6983d9` (SqidsConfig)
```rust
pub struct SqidsConfig {
    pub salt: String,
    #[serde(default = "default_sqids_min_length")]
    pub min_length: u8,
}
```

### Alphabet Shuffling

The `shuffle_alphabet` function deterministically reorders the default sqids alphabet using the configured salt. It iterates the alphabet in reverse, computing swap indices from salt byte values. An empty salt returns the alphabet unchanged. This ensures that different projects produce different ID sequences from the same numeric input.

**src/engine/template.rs** @ `a6983d9` (shuffle_alphabet)
```rust
pub fn shuffle_alphabet(salt: &str) -> Vec<char> {
    let mut alphabet: Vec<char> = sqids::DEFAULT_ALPHABET.chars().collect();
    if salt.is_empty() {
        return alphabet;
    }
    let salt_bytes = salt.as_bytes();
    let len = alphabet.len();
    for i in (1..len).rev() {
        let salt_idx = (len - 1 - i) % salt_bytes.len();
        let j = (salt_bytes[salt_idx] as usize + salt_idx + i) % (i + 1);
        alphabet.swap(i, j);
    }
    alphabet
}
```

## Filename Resolution

`resolve_filename` is the central function that assembles a document filename from a naming pattern. It slugifies the title (lowercase, non-alphanumeric characters replaced with hyphens, consecutive hyphens collapsed), formats the current date, uppercases the document type, and substitutes the `{type}`, `{title}`, `{date}`, `{n:03}`, and `{n}` placeholders.

**src/engine/template.rs** @ `a6983d9` (resolve_filename)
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

When the pattern contains no number placeholder (`{n:03}` or `{n}`), the function returns immediately without consulting any numbering strategy. If a `pre_computed_id` is provided (as happens with reserved numbering), it is substituted directly. Otherwise, the function dispatches to `next_sqids_id` or `next_number` based on the strategy.

**src/engine/template.rs** @ `a6983d9` (slugify)
```rust
pub fn slugify(title: &str) -> String {
    title
        .to_lowercase()
        .chars()
        .map(|c| if c.is_alphanumeric() { c } else { '-' })
        .collect::<String>()
        .split('-')
        .filter(|s| !s.is_empty())
        .collect::<Vec<_>>()
        .join("-")
}
```

## Reserved Numbering

The `Reserved` strategy coordinates number allocation across distributed contributors using git custom refs under the `refs/reservations/{PREFIX}/{NUM}` namespace. Unlike incremental and sqids, reservation requires network access to the git remote.

**src/engine/reservation.rs** @ `a6983d9` (reserve_next)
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

The `reserve_next` function follows this protocol:

1. Query the remote with `git ls-remote --refs` to discover existing reservations for the prefix.
2. Compute the candidate as one greater than the maximum of the remote reservations and the local filesystem scan.
3. Create a local ref by writing an empty blob with `git hash-object` and pointing a ref at it with `git update-ref`.
4. Attempt an atomic `git push` of the ref. If the push succeeds, the number is reserved.
5. If the push is rejected (another contributor claimed the same number), clean up the local ref, increment the candidate, and retry.
6. If all retries are exhausted, fail with an error listing the range of attempted numbers.

**src/engine/reservation.rs** @ `a6983d9` (ReservationProgress)
```rust
pub enum ReservationProgress {
    QueryingRemote,
    PushAttempt {
        attempt: u8,
        max: u8,
        candidate: u32,
    },
    PushRejected {
        candidate: u32,
    },
    Reserved {
        number: u32,
    },
}
```

The `ReservationProgress` enum provides structured progress callbacks at each stage: querying the remote, each push attempt, push rejections, and the final reserved number.

### Configuration

Reserved numbering is configured in `[numbering.reserved]` with three fields: `remote` (defaults to `"origin"`), `format` (either `incremental` or `sqids`), and `max_retries` (defaults to 5). The `format` field controls how the raw reserved integer is rendered in the filename -- as a zero-padded number or as a sqids-encoded string.

**src/engine/config.rs** @ `a6983d9` (ReservedConfig)
```rust
pub struct ReservedConfig {
    #[serde(default = "default_reserved_remote")]
    pub remote: String,
    pub format: ReservedFormat,
    #[serde(default = "default_reserved_max_retries")]
    pub max_retries: u8,
}
```

When `format = "sqids"`, validation requires a `[numbering.sqids]` section with a non-empty salt. When `format = "incremental"`, no sqids configuration is needed.

## Reservation Management

Two operations support lifecycle management of reservation refs.

`list_reservations` queries the remote for all refs under `refs/reservations/*`, parses each into a `Reservation` struct (prefix, number, ref path), and returns them. Unreachable remotes produce an error that inspects stderr for connection-related keywords.

**src/engine/reservation.rs** @ `a6983d9` (list_reservations)
```rust
pub fn list_reservations(
    repo_root: &Path,
    remote: &str,
    on_progress: impl Fn(ReservationProgress),
) -> Result<Vec<Reservation>> {
    on_progress(ReservationProgress::QueryingRemote);
    let output = Command::new("git")
        .args(["ls-remote", "--refs", remote, "refs/reservations/*"])
        .current_dir(repo_root)
        .output()?;

    if !output.status.success() {
        let stderr = String::from_utf8_lossy(&output.stderr);
        let lower = stderr.to_lowercase();
        if lower.contains("could not read")
            || lower.contains("fatal:")
            || lower.contains("connection")
            || lower.contains("timeout")
            || lower.contains("auth")
            || lower.contains("resolve host")
        {
            bail!("Remote '{}' is unreachable: {}", remote, stderr.trim());
        }
        bail!("git ls-remote failed: {}", stderr.trim());
    }

    let stdout = String::from_utf8_lossy(&output.stdout);

    let reservations = stdout
        .lines()
        .filter_map(|line| {
            let refname = line.split_whitespace().nth(1)?;
            let rest = refname.strip_prefix("refs/reservations/")?;
            let (prefix, num_str) = rest.rsplit_once('/')?;
            let number = num_str.parse::<u32>().ok()?;
            Some(Reservation {
                prefix: prefix.to_string(),
                number,
                ref_path: refname.to_string(),
            })
        })
        .collect();

    Ok(reservations)
}
```
**src/engine/reservation.rs** @ `a6983d9` (Reservation)
```rust
pub struct Reservation {
    pub prefix: String,
    pub number: u32,
    pub ref_path: String,
}
```

`delete_remote_ref` removes a single reservation ref from the remote via `git push --delete`. This is the primitive used by the `reservations prune` subcommand, which deletes refs whose corresponding documents already exist locally and flags orphaned refs (reservations with no matching local file) without deleting them.

**src/engine/reservation.rs** @ `a6983d9` (delete_remote_ref)
```rust
pub fn delete_remote_ref(repo_root: &Path, remote: &str, ref_path: &str) -> Result<()> {
    let output = Command::new("git")
        .args(["push", remote, "--delete", ref_path])
        .current_dir(repo_root)
        .output()?;

    if !output.status.success() {
        let stderr = String::from_utf8_lossy(&output.stderr);
        bail!("git push --delete failed: {}", stderr.trim());
    }

    Ok(())
}
```

---

<sub>Source: [docs/specs/SPEC-007-document-numbering-and-reservations.md](https://github.com/jkaloger/lazyspec/blob/a6983d9cb6cbf9c5c2a647cfca0703ff0b38da8b/docs/specs/SPEC-007-document-numbering-and-reservations.md) · mirror, do not edit here</sub>
