# Architecture Decision Records

Retrospective ADRs for RepoBundle, written on 2026-12-09 from a full read of `main` at 8c890e3 (every script, test, static asset and the README) and its whole commit history. Decisions were inferred from code and commits; where a reason is inferred rather than stated, it is labelled and logged in [../assumptions.md](../assumptions.md).

Format: Title; Status; Context; Decision; Consequences (positive/negative); Alternatives considered; Evidence.

| ADR | Title | Status |
|---|---|---|
| [0001](0001-single-text-bundle-format.md) | Single human-readable text bundle as the export format | Accepted (retrospective, inferred 2026-12-09) |
| [0002](0002-text-binary-detection-base64.md) | Detect binary files by sniffing and embed them as base64 | Accepted (retrospective, inferred 2026-12-09) |
| [0003](0003-standard-library-only.md) | Standard library only, no third-party dependencies | Accepted (retrospective, inferred 2026-12-09) |
| [0004](0004-exclude-hidden-files.md) | Exclude hidden files and directories from exports | Accepted (retrospective, inferred 2026-12-09) |
| [0005](0005-restore-path-safety.md) | Confine restores to the output directory | Accepted (retrospective, inferred 2026-12-09) |
| [0006](0006-localhost-browser-dashboard.md) | Local browser dashboard on the stdlib HTTP server instead of Tkinter | Accepted (retrospective, inferred 2026-12-09) |
| [0007](0007-library-functions-with-callbacks.md) | Export and import as library functions with log and progress callbacks | Accepted (retrospective, inferred 2026-12-09) |
| [0008](0008-byte-identical-roundtrip-contract.md) | Byte-identical round trip as the fidelity contract | Accepted (retrospective, inferred 2026-12-09) |
