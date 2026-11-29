# Local verification log — 29 November 2026

Scope: local work on `cleanup/dao-evidence-2026-11-27` after the 27 November
reconciliation. No push, public CI run, PR mutation, wallet connection or
signature, transaction broadcast, npm scope claim, npm publish, or deployment
was performed.

## Results

| Check | Command | Result |
|---|---|---|
| Python suite | `python3 -m pytest -q` | **199 passed, 6 skipped** in 10.99s; skips are Flask-SocketIO-absent API cases |
| Python formatting | `.venv/bin/python -m black --check src tools tests` | 89 files unchanged; pass after reformatting `database.py` |
| Python lint | `.venv/bin/python -m flake8 src tools tests` | pass; no findings |
| Frontend type check | `npm run lint` in `reference/mlat/frontend` | pass (`tsc --noEmit`) |
| Frontend unit tests | `npm test` in `reference/mlat/frontend` | 24 passed |
| Playwright discovery | `npx playwright test --list` | 13 tests discovered; syntax/imports load |
| Workflow YAML | Ruby `YAML.safe_load` on `pilot-readiness.yml` | pass |
| Documentation links | `.venv/bin/python tools/check_documentation.py` | pass; 108 Markdown files |
| npm package visibility | `npm view @aircraft-malt/registry-v2@0.1.0` | HTTP 404; still unpublished |
| npm pack dry run | `npm pack --dry-run --json` in `sdk/typescript` | `@aircraft-malt/registry-v2@0.1.0`; 16 files; 69,443 bytes unpacked; build succeeded |
| PR #10 state | `gh pr view 10` | still open draft at `d4459e25`; no mutation |
| Remote CodeQL state | `gh api .../code-scanning/alerts?state=open` | 14 alerts still open remotely; no push or rescan requested |

## Local CodeQL risk reduction

The 14 open remote alerts were reviewed against the current local source. The
following local changes were made; remote alert state will not change until the
cleanup branch is pushed and GitHub rescans.

| Alert(s) | Local action |
|---|---|
| `py/stack-trace-exposure` 1–3 | API error responses no longer echo exception text from query/body validation; generic messages are returned. |
| `py/clear-text-logging-sensitive-data` 6, 8, 10 | Logs no longer include receiver coordinates, aircraft identity, or position coordinates. Operational metrics remain. |
| `py/weak-sensitive-data-hashing` 9 | API keys now use salted PBKDF2-HMAC-SHA256 (`210,000` iterations) with legacy SHA-256 verification and transparent upgrade on successful authentication. |
| `js/incomplete-url-substring-sanitization` 11–13 | OpenStreetMap tile URLs are matched by parsed hostname instead of substring inclusion. |
| `js/insecure-temporary-file` 14 | The pilot workflow writes browser evidence inside the workspace artifact directory instead of `RUNNER_TEMP`; a suppression documents that the reporter output is an explicitly configured public evidence artifact. |
| `py/clear-text-storage-sensitive-data` 4–5 | Suppressed with rationale: the benchmark export and registry record/hex writer produce explicitly requested public or authorized artifacts, not hidden secrets. |

`reference/mlat/frontend/AGENTS.md` was left unchanged. The Next.js Playwright
guide in `node_modules/next/dist/docs/01-app/02-guides/testing/playwright.md`
was read before frontend test edits.

## Still blocked

- Public GitHub Actions result for the cleanup and CodeQL-fix commits;
- Public rescan confirming the remote alerts are closed;
- Funded CCC browser-wallet lifecycle;
- npm scope claim, publication, and attestation;
- Target-host TLS, monitoring, backup, restore, and rollback;
- Physical synchronized four-receiver MLAT with reference truth;
- Current fixed-scope independent review quote and report.
