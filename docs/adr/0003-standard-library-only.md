# ADR-0003: Standard library only, no third-party dependencies

## Status
Accepted (retrospective, inferred 2026-12-09)

## Context
The tool is meant to run anywhere a repository needs moving, often on machines where installing packages may be awkward.

## Decision
All runtime code uses only the Python standard library: `os`, `pathlib`, `base64`, `re`, `argparse`, `datetime`, `json`, `secrets`, `threading`, `http.server`, `webbrowser`. There is no `requirements.txt` or `pyproject.toml`. `setup_and_run.sh` only checks for a Python 3.7+ interpreter, imports `web_gui` as a smoke check, and prints "no pip dependencies required". The README's development guidelines say "Keep the code simple and dependency-free". pytest is used only by the tests.

## Consequences
**Positive**
- Nothing to install; the scripts can be copied and run directly.
- No supply-chain surface at runtime.

**Negative**
- No packaging or entry points; the scripts import each other by putting `scripts/` on `sys.path` (tests, `setup_and_run.sh`), and `gui.py` depends on being run from inside `scripts/` or with it on the path.
- The minimum Python version is not stated the same way everywhere: the README badge and Installation section say 3.6+, the dashboard and launcher require 3.7+, and nothing is tested in CI (A-002).
- The test dependency (pytest) is not declared anywhere.

## Alternatives considered
- A Tkinter desktop GUI (also stdlib, but not always installed) was used and then replaced (ADR-0006).
- No third-party libraries are evidenced as having been considered.

## Evidence
- `README.md` (Installation, "Development Guidelines")
- `setup_and_run.sh`
- `scripts/export_repo.py`, `scripts/import_repo.py`, `scripts/web_gui.py` (imports)
- Commit 8c890e3 (launcher added)
