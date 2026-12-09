# ADR-0001: Single human-readable text bundle as the export format

## Status
Accepted (retrospective, inferred 2026-12-09)

## Context
RepoBundle exists to move a whole repository through channels that only carry text. The README lists the use cases: sharing code where direct file transfer is blocked, pasting a project into email, chat or forum posts, human-readable backups, and offline review. The first version (commit 7564b43, May 2025) packed each file as a JSON line holding its path and base64 content (`pack_repo.py` / `unpack_repo.py`), which is text, but nobody can read it.

## Decision
Export to one UTF-8 `.txt` file with a fixed, readable layout:
- a header block (`REPOSITORY EXPORT: <name>`, `Generated on: <ISO time>`) between 80-character `=` rules;
- a `DIRECTORY: <path>` block between 80-character `#` rules for each subdirectory;
- for each file, a `FILE: <relative path>` header between 60-character `-` rules, then the file contents verbatim (text) or a `[Binary file - N bytes - base64 encoded]` marker followed by one base64 line (binary), then a 60-character `=` rule.

Import (`scripts/import_repo.py`) recovers files by splitting on the `FILE:` header regex and cutting each section at the next `=` rule. The default output name is `<repo-name>_export_YYYYMMDD_HHMMSS.txt` in the current directory (`default_output_path`). The JSON-lines tools were moved to `scripts/.old_version/` (commit b153986) and kept for reference.

## Consequences
**Positive**
- Source files are readable and reviewable inside the bundle without any tool.
- One file, standard library only to produce and consume.
- Timestamped names let several exports of the same repo sit side by side (README example 3).

**Negative**
- The format is delimiter-based with no escaping. A text file that contains a line of 60 `=` characters, or text matching the `FILE:` header pattern, would probably be cut or split wrongly on import (from reading the code; not run; see A-005).
- No checksums or per-file sizes for text files, so truncation is not detected (the README lists checksum verification as a future enhancement).
- Binary files grow by about a third (base64), and the whole bundle is read into memory on import (`f.read()` in `parse_export_file`).

## Alternatives considered
- JSON lines with base64 for every file (`scripts/.old_version/pack_repo.py`). This was the first implementation and was replaced. That readability was the reason is inferred from the README use cases (A-001).
- Compressed archives (zip/tar) are not mentioned in the repo; the README lists "compression options" only as a future enhancement.

## Evidence
- `scripts/export_repo.py` (`default_output_path`, `export_repository`, `get_file_contents`)
- `scripts/import_repo.py` (`parse_export_file`)
- `scripts/.old_version/pack_repo.py`, `scripts/.old_version/unpack_repo.py`
- `README.md` ("Export Format", "Use Cases", "Future Enhancements")
- Commits 7564b43 (JSON-lines tools), b153986 (export/import scripts added, old tools moved to `.old_version`)
