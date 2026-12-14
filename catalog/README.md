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
unpack code only. Use the Jarvis CLI, not raw `openssl` commands.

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

## Commands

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
