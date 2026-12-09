# ADR-0004: Exclude hidden files and directories from exports

## Status
Accepted (retrospective, inferred 2026-12-09)

## Context
A working copy contains `.git` and often other dot-files (tool caches, local config, environment files) that should not travel inside a shareable bundle.

## Decision
`export_repository` prunes every directory whose name starts with `.` (which covers `.git`) and skips every file whose name starts with `.`. Directories and files are walked in sorted order. The bundle being written is skipped if it lands inside the source tree (`file_path.resolve() == output_path`). The legacy packer skipped only `.git`.

## Consequences
**Positive**
- Git history and most local tool state stay out of the bundle; output is deterministic in order.
- `tests/test_web_gui.py` checks that a `.secret` file is not exported (2 files exported, not 3).
- Exporting into the repository being exported does not swallow its own output.

**Negative**
- Legitimate dot-files are lost: `.gitignore`, `.github/` workflows, `.env.example`, editor configs. A restored repo is not a faithful copy of the working tree (RepoBundle's own `.gitignore` and `.nightshift/` would be dropped).
- `.gitignore` rules are not honoured, so ignored build output, virtualenvs that are not dot-named, and large data are exported.
- There is no custom ignore option (listed as a future enhancement).

## Alternatives considered
- Skipping only `.git` (legacy `pack_repo.py`). Replaced by the broader rule in b153986.
- Honouring `.gitignore` or a custom ignore list: not implemented; "custom ignore patterns" is on the README's future list.

## Evidence
- `scripts/export_repo.py` (`export_repository` walk loop)
- `scripts/.old_version/pack_repo.py`
- `tests/test_web_gui.py` (`test_browser_export_restore`)
- `README.md` ("Hidden File Filtering", "Future Enhancements")
- Commit b153986
