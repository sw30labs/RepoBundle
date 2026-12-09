# ADR-0006: Local browser dashboard on the stdlib HTTP server instead of Tkinter

## Status
Accepted (retrospective, inferred 2026-12-09)

## Context
Commit 3ea0400 (April 2026) added a 556-line Tkinter GUI (`scripts/gui.py`). Commit 8c890e3 (September 2026) replaced it with a browser dashboard and `setup_and_run.sh`; the README now says the dashboard needs "no pip or Tkinter dependencies".

## Decision
`scripts/web_gui.py` serves a static single-page app (`scripts/static/index.html`, `app.js`, `style.css`) from `ThreadingHTTPServer`, bound to `127.0.0.1` (default port 7790, `--port`, `REPOBUNDLE_PORT`). Requests are locked down:
- the `Host` header must be exactly `127.0.0.1:<port>`, and any `Origin` must match it (DNS-rebinding and cross-site defence);
- every POST must carry `X-RepoBundle-Token`, a per-process `secrets.token_urlsafe(32)` handed out by `GET /api/bootstrap` and checked with `compare_digest`;
- request bodies are limited to 16 KB of JSON objects; responses carry `no-store`, `nosniff` and a strict CSP.

One job runs at a time (409 otherwise) on a daemon thread; the page polls `/api/state` every 600 ms and the server keeps the last 300 log lines. A folder browser (`/api/browse`) lists non-hidden directories and `.txt` files. `scripts/gui.py` is now a 6-line shim that calls `web_gui.main`. The visual design follows "Loopscope's dashboard design" (README).

## Consequences
**Positive**
- Works wherever Python 3.7+ and a browser exist, with no Tkinter.
- Files stay on the local machine; the API is not reachable from other hosts or other sites' pages.
- Covered by `tests/test_web_gui.py` (end-to-end export/restore, foreign token/Origin/Host rejected, invalid paths, busy server).

**Negative**
- `/api/bootstrap` hands the token to any client that sends the right `Host` header, so any local process can drive the dashboard. That is in keeping with the local-only threat model, but it is not stated in the repo.
- `/api/browse` can list any directory the user can read.
- On Windows the shell launcher does not apply; the README says to run `python scripts/gui.py` directly.

## Alternatives considered
- The Tkinter desktop GUI from 3ea0400, which this replaced. The Tkinter dependency being the reason is inferred from the README wording (A-007).

## Evidence
- `scripts/web_gui.py`, `scripts/gui.py`, `scripts/static/index.html`, `scripts/static/app.js`, `scripts/static/style.css`
- `setup_and_run.sh`
- `tests/test_web_gui.py`
- `README.md` ("Launch the GUI", "Using the GUI")
- Commits 3ea0400 (Tkinter GUI), 8c890e3 (browser dashboard replaces it)
