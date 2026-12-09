# ADR-0005: Confine restores to the output directory

## Status
Accepted (retrospective, inferred 2026-12-09)

## Context
Import trusts file paths that come from a text file which may have been passed around by email or chat. A crafted bundle could hold `../` or absolute paths.

## Decision
Since commit 3ea0400, `restore_repository` resolves each target with `_safe_restore_path` and raises `ValueError` ("Refusing to restore outside output directory") when the resolved path is not under the resolved output directory. Missing or non-file bundle paths are rejected up front. The browser dashboard adds a second guard: an import must target an empty or new folder ("Choose an empty or new restore folder to avoid overwriting files").

## Consequences
**Positive**
- Path traversal out of the restore folder is blocked.
- The GUI cannot overwrite an existing tree.

**Negative**
- An escaping path aborts the whole restore (the `ValueError` is raised outside the per-file `try`), leaving a partial restore.
- The CLI (`import_repo.py`) has no empty-folder check and overwrites existing files silently. Only the GUI enforces it (A-006).
- Symlinks inside the restore folder that point outside it are followed by `resolve()`, so the check compares resolved paths; whether that is the intended behaviour is not documented.

## Alternatives considered
- Writing `output_path / file_path` unchecked, as before 3ea0400. Replaced.

## Evidence
- `scripts/import_repo.py` (`_safe_restore_path`, `restore_repository`)
- `scripts/web_gui.py` (`/api/run` validation)
- `tests/test_web_gui.py` (second import into a non-empty folder returns 400)
- Commit 3ea0400
