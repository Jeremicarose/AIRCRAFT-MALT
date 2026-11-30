# Local verification log — 27 November 2026

Scope: local checks on `cleanup/dao-evidence-2026-11-27`, based on clean commit
`df82f6cfa23be85eed7ca0f2da61db2fb8409889`. No push, public CI run, PR
mutation, wallet signature, transaction broadcast, npm publish, or deployment
was performed.

## Environment

| Tool | Version |
|---|---|
| Rust | `rustc 1.95.0 (59807616e 2026-04-14)` |
| Cargo | `cargo 1.95.0 (f2d3ce0bd 2026-03-21)` |
| Rust toolchain | `stable-x86_64-apple-darwin` |
| Python | `3.13.7` (repository `.venv` used for format/lint) |
| Node | `v22.23.5` |
| npm | `10.9.9` |
| Homebrew | `7.0.16` |

## Results

All commands were run from the repository root unless noted.

| Check | Command | Result |
|---|---|---|
| Python suite | `python3 -m pytest -q` | **199 passed, 6 skipped** in 9.60s. Skips are Flask-SocketIO-absent API cases. |
| Python formatting | `.venv/bin/python -m black --check src/ckb_registry src/mlat_reference tools tests` | 89 files unchanged; pass |
| Python lint | `.venv/bin/python -m flake8 src tools tests` | pass; no findings |
| Documentation links | `python3 tools/check_documentation.py` | pass; 108 Markdown files |
| Repository hygiene | `python3 tools/check_release_readiness.py --profile repository` | pass; 6/6 checks |
| Review evidence verifier | `python3 tools/registry/verify_registry_v2_review_evidence.py --bundle evidence/registry-v2-review-2026-09-18-v2-final` | pass; 95 checks |
| Cross-language conformance | `python3 tools/registry/generate_registry_v2_conformance_report.py` | 57 cases, 171 assertions, 3 implementations, zero failures |
| Contract host tests | `make test` in `contracts/registry-v2` | 5 passed |
| Contract CKB-VM tests | `make test` in `contracts/registry-v2` | 11 passed |
| Contract check | `make check` in `contracts/registry-v2` | pass |
| Exact binary rebuild | `make clean && make build` in `contracts/registry-v2` | SHA-256 `087a8b19ca99170d8d1e8c018b749259ce067ad3cb1cc8cef3b4a490ccae0465`, matching the deployed binary |
| TypeScript SDK | `npm test --prefix sdk/typescript` | 72 tests passed |
| Frontend unit tests | `npm test --prefix reference/mlat/frontend` | 24 tests passed |
| Frontend type check | `npm run typecheck --prefix reference/mlat/frontend` | pass after clearing stale generated Next.js type directories |
| Frontend production build | `npm run build --prefix reference/mlat/frontend` | pass; 17 routes generated |
| Workflow YAML | Ruby `YAML.load_file('.github/workflows/registry-v2.yml')` | pass |
| Patch hygiene | `git diff --check` | pass |

## Repairs made during verification

1. The initial Python run failed because the ignored local `artifacts/` cache
   contains third-party Markdown with broken relative links.
   `tools/check_documentation.py` now skips the generated `artifacts/` tree.
2. The initial frontend type check failed against stale `.next` and
   `.next-production` generated type files. No source change was needed; those
   generated directories were cleared before the successful run.
3. Public HEAD run `35846693547` failed when Homebrew tried to link unversioned
   `riscv64-elf-binutils` 2.47 over the pinned 2.46.0 binaries while installing
   GCC 16.1.0. The workflow now extracts both exact versions into a local tap
   and rewrites GCC's dependency to the pinned formula. The local rebuild with
   the exact installed toolchain reproduced the deployed hash, but a public
   rerun remains outstanding.

## Not verified locally

- public GitHub Actions result for the cleanup commit;
- funded CCC browser-wallet lifecycle;
- npm scope, publication, or attestation;
- target-host TLS, monitoring, backup, restore, or rollback;
- synchronized physical four-receiver MLAT or reference-truth accuracy.
