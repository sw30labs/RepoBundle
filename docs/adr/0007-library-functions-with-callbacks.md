# ADR-0007: Export and import as library functions with log and progress callbacks

## Status
Accepted (retrospective, inferred 2026-12-09)

## Context
Once a GUI was added, the export and import logic had to report progress to something other than stdout.

## Decision
`export_repository(root_dir, output_file=None, log=print, progress=None)` and `restore_repository(export_file, output_dir, log=print, progress=None)` take a `log` callable (`None` silences it, via `_emit`) and an optional `progress` callable that gets a copy of a running summary dict (`files`, `text_files`, `binary_files`, `errors`, `bytes`, `output_path`, plus `directories` on export). Both return the final summary. The CLI entry points (`__main__` blocks) are thin wrappers, and `web_gui.Dashboard.run_job` calls the same functions with thread-safe callbacks.

## Consequences
**Positive**
- CLI, dashboard and tests all exercise one code path.
- Tests can run silently (`log=None`).

**Negative**
- The CLI entry points themselves have no tests; the Nightshift brief's upgrade 2 (`tests/test_cli.py`) is marked not done (A-009).
- `export_repo.py`'s CLI takes only a positional path with no `--help` or `-o` (it does not use argparse), while `import_repo.py` does; the two CLIs are not symmetric.

## Alternatives considered
- Print-only scripts, as before 3ea0400. Replaced.

## Evidence
- `scripts/export_repo.py`, `scripts/import_repo.py`, `scripts/web_gui.py` (`run_job`)
- `tests/test_roundtrip.py` (`log=None`)
- `.nightshift/brief.json` (upgrade 2)
- Commit 3ea0400
