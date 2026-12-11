# Official project catalog

This JSON on `Jarvis-Examples/main` is the **live source of truth** for
`Jarvis project browse|info|fetch`. It contains project metadata and the
Release URL for each fetchable project; it does **not** contain project archives.

```text
Jarvis project browse / info
        ↓
Jarvis-Examples/main/catalog/official_project_library.json
        ↓  (project metadata + archive_url)
Jarvis project fetch NAME
        ↓
GitHub Release asset (.tar.gz or .tar.gz.jenc)
```

There is no PyPI catalog package. `Jarvis-HEP` supplies the client, decrypt, and
unpack code only. End users and maintainers use the Jarvis CLI, not raw
`openssl` commands.

## Index URL

```text
https://raw.githubusercontent.com/Pengxuan-Zhu-Phys/Jarvis-Examples/main/catalog/official_project_library.json
```

```bash
# Optional override for local testing or a private mirror.
export JARVIS_OFFICIAL_LIBRARY_INDEX_URL=file:///path/to/official_project_library.json
```

## Resolution and offline behavior

The client resolves catalog metadata in this order:

1. The selected index URL.
2. Its last valid copy under `~/.jarvis/cache/project-catalogs/`. Each URL has its own cache file.
3. For the default official index, the snapshot shipped with Jarvis-HEP.

The snapshot contains project metadata. `fetch` downloads the archive from the
selected entry's `archive_url`. If that download fails, the client refreshes the
index and retries once.

## End-user commands (only these)

```bash
# See which projects need a key.
Jarvis project browse

# Public
Jarvis project fetch EggBox

# Restricted (pick one)
Jarvis project fetch GMFit --key 'YOUR_KEY'
export JARVIS_PROJECT_FETCH_KEY='YOUR_KEY'
Jarvis project fetch GMFit

Jarvis project info GMFit
```

`browse` shows **Access** (`public` / `restricted`) and **Key** (`no` / `required`).

## Maintainer commands (also CLI only)

```bash
# Pack + encrypt in one step → *.tar.gz.jenc.
Jarvis project pack MyPrivate --repro --encrypt --key 'YOUR_KEY'

# Or encrypt an existing tarball
Jarvis project pack MyPrivate --repro
Jarvis project encrypt MyPrivate_repro_….tar.gz --key 'YOUR_KEY'
```

Upload the resulting `.tar.gz` or `.jenc` to a GitHub Release first, then add
or update the catalog row with its current asset URL. Update the EggBox entry
when a new sampler example changes the published archive. Do not commit official
project archives **or project worktrees** to this repository, and do not add a
row before its asset exists.

The [EggBox card rename list](eggbox-card-renames.json) maps old filenames to their replacements under `bin/` in the working project. Update the catalog entrypoint after uploading the archive that contains its new filename.

For example:

```json
{
  "name": "MyPrivate",
  "access": "restricted",
  "requires_key": true,
  "encryption": {
    "scheme": "openssl-aes-256-cbc",
    "hint": "Ask the collaboration lead for the fetch key"
  },
  "archive_url": "https://github.com/OWNER/Jarvis-Examples/releases/download/TAG/MyPrivate_repro_….tar.gz.jenc",
  "archive_root": ".",
  "entrypoint": "bin/….yaml",
  "summary": "…"
}
```

Do **not** push any project tree or archive to this repository. Keep project
sources local; GitHub stores only this catalog on `main` and the published
packages as Release assets. Restricted packages must be uploaded only as their
encrypted `.jenc` asset.

## Schema notes

| Field | Meaning |
|-------|---------|
| `name` | CLI project identifier; unique case-insensitively |
| `category` | Free-form grouping shown by `browse` |
| `summary` | One-line description |
| `entrypoint` | Relative YAML path shown after a successful fetch |
| `archive_url` | Release URL for the actual `.tar.gz` or `.jenc` package |
| `archive_root` | Root path inside the archive; use `.` for standard project packs |
| `access` | `public` or `restricted` |
| `requires_key` | if true, `fetch` needs `--key` / `JARVIS_PROJECT_FETCH_KEY` |
| `encryption.scheme` | `none` or `openssl-aes-256-cbc` |
| `encryption.hint` | shown in `info` / fetch error |
| `compatibility_notes` | Runtime or package-boundary notes shown by `info` |

Backend format is OpenSSL-compatible AES-256-CBC (PBKDF2). Jarvis uses system
`openssl` or optional `cryptography`; users only call `Jarvis project …`.
