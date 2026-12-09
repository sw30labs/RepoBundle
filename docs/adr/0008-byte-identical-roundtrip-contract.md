# ADR-0008: Byte-identical round trip as the fidelity contract

## Status
Accepted (retrospective, inferred 2026-12-09)

## Context
Export appended a newline to any text file that did not end with one, so files without a trailing newline came back changed.

## Decision
Nightshift's turn 1 (commit 7a9ab43) added `tests/test_roundtrip.py`, which exports a temp tree (text with and without a trailing newline, a NUL-bearing binary, a nested file) to a bundle outside the tree, restores it, and asserts the restored tree is byte-identical. The same commit removed the trailing-newline append in `export_repository`. The import side strips exactly the one blank line after the `FILE:` header and cuts at the `\n====` rule, so the content is recovered exactly.

## Consequences
**Positive**
- A clear, tested definition of correctness for the core feature.
- Files without a trailing newline now round-trip unchanged.

**Negative**
- The contract is only tested for the cases above. CRLF files, multi-byte UTF-8 and empty files were proposed as fixtures in the frozen Nightshift brief (8ff0b58, upgrade 1) but not added, and CRLF probably fails today (A-004).

## Alternatives considered
- None recorded.

## Evidence
- `tests/test_roundtrip.py`
- `scripts/export_repo.py` (diff in 7a9ab43), `scripts/import_repo.py` (`parse_export_file`)
- `.nightshift/brief.json`, `.nightshift/turns.jsonl`
- Commits 7a9ab43, 8ff0b58
