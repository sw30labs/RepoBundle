# ADR-0002: Detect binary files by sniffing and embed them as base64

## Status
Accepted (retrospective, inferred 2026-12-09)

## Context
A text bundle has to carry images and other binary files too, while keeping source files readable (ADR-0001).

## Decision
`is_binary` reads the first 8,000 bytes of a file. The file counts as binary if that chunk contains a NUL byte or does not decode as UTF-8; it also counts as binary if the check itself raises. Binary files are written as a `[Binary file - N bytes - base64 encoded]` marker plus a single base64 line. Everything else is written as UTF-8 text. On import, a section that starts with the marker is base64-decoded and written in `wb` mode; any other section is written as UTF-8 text.

## Consequences
**Positive**
- Simple and dependency-free; covers common binaries (images, compiled files) and all UTF-8 source.
- The tests check that a NUL-bearing binary round-trips byte for byte (`tests/test_roundtrip.py`, `tests/test_web_gui.py`).

**Negative**
- Text files in other encodings (e.g. Latin-1) are treated as binary and become unreadable base64. That keeps them byte-exact but less readable.
- A file whose first 8,000 bytes are valid UTF-8 but whose later bytes are not would be classed as text and then fail in `get_file_contents`, which writes an `[Error reading file: ...]` placeholder and counts an error (from reading; not run).
- Text is read and written with Python's default newline handling, so CRLF line endings probably do not survive the round trip byte for byte (A-004).

## Alternatives considered
- base64 for every file, as in the legacy pack format (ADR-0001). Rejected implicitly, since it gives up readability.
- No alternative detection heuristic (MIME types, extension lists) is evidenced in the repo.

## Evidence
- `scripts/export_repo.py` (`is_binary`, `get_file_contents`)
- `scripts/import_repo.py` (binary marker regex in `parse_export_file`; `restore_repository`)
- `tests/test_roundtrip.py`, `tests/test_web_gui.py`
- `.nightshift/brief.json` (upgrade 1, not done: CRLF fidelity)
