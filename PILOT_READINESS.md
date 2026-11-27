# Pilot Readiness

Status date: 2026-11-27 (original assessment: 2026-09-21)
Overall status: `NOT READY`

The [public evidence manifest](docs/release/evidence-manifest-2026-11-27.md)
records which claims are current, historical, or unsupported.

## What happened

The repository now passes its contract, Python, TypeScript SDK, schema
conformance, and frontend compilation checks. Security tests also confirm that
MLAT refreshes Registry state while running, rejects identity mismatch, rejects
ambiguous shared WebSocket identities, and fails closed when discovery becomes
incomplete.

The older `hash_type=type` deployment remains historical and read-only. A fresh
Pudge testnet bundle records an immutable `data1` deployment and a CKB
CLI-signed create-update-transfer-revoke lifecycle for the current contract
binary. Its saved chain data passes the offline verifier, and saved live RPC and
indexer reports pass. Public CI run 10 passed for source commit `e92a341`, but
its artifacts have expired per saved metadata. The later HEAD run
`35846693547` failed at Homebrew toolchain linking; the cleanup branch patches
that conflict locally and still needs a public rerun. GitHub CI provenance for
the lifecycle bundle, a green run for the release commit, and an independent
security review are still missing; the stable release gate must repeat the live
check.

## Readiness by area

| Area | Status | Evidence | Required next action |
|---|---|---|---|
| Registry source | Prepared | 5 Rust host and 11 CKB-VM tests pass | Independent review |
| Registry deployment | Partial | Fresh evidence binds the deployed binary with `data1`, records the CLI-signed lifecycle, and includes passing live RPC/indexer and a local exact-hash rebuild | Add a GitHub CI record for the lifecycle bundle or cite the separate `e92a341` provenance without treating it as current-release evidence; repeat the live check; obtain independent review |
| Python discovery | Prepared | Pagination, duplicate, schema, and binding tests pass; the fresh revoked identity is excluded by live verification | Keep monitoring the public indexer during pilot runs |
| TypeScript SDK | Prepared | 72 SDK tests pass, discovery and history pagination fail closed, and the current testnet factory uses the immutable deployment | Run a funded CCC wallet lifecycle through the browser |
| MLAT replay | Prepared | Python integration suite passes | Keep replay labels visible |
| MLAT live field use | Blocked | Harness exists; no synchronized physical run | Obtain four qualified receiver feeds |
| UI | Partial | 24 unit/contract tests and the 17-route Node 22 production build pass; public Repository CI reproduced all 13 clean browser checks with zero accessibility findings for commit `e92a341` | Complete a funded wallet-signed lifecycle; do not treat the expired `e92a341` artifacts as current-release evidence |
| Public deployment | Blocked | No verified complete hosted URL | Deploy frontend, API, and processor |
| Recruitment | Prepared, not executed | 13 public leads; messages and tracker exist | Send authorized permission requests and invitations |
| Pilot | Not started | 0 contacted, 0 confirmed, 0 completed | Clear P0 gates before inviting |

## Security status

| Finding | Status | Meaning |
|---|---|---|
| H-01 mutable contract implementation | Fixed on the fresh testnet deployment | The new lifecycle uses `data1`, which binds the script to the deployed bytes; strict mode still rejects the historical `type` deployment, and independent review remains required |
| H-02 runtime Registry changes | Fixed and verified | A real testnet revocation was removed without restarting the process; a focused regression test proves owner transfer updates the running inventory |
| H-03 feed impersonation | Fixed for supported paths | Bound identity mismatch is rejected; shared WebSocket identity is rejected; local Beast bridge uses endpoint configuration |
| M-01 self-declared `updated_at` authority | Fixed | Capacity selection uses canonical identity ordering, not record time |
| M-02 pagination completeness | Fixed | Empty terminal page is required; missing, repeated, or excessive cursors fail closed |
| M-03 independent evidence derivation | Fixed for saved evidence | Verifier recalculates transaction hashes, Type ID, spend chain, locks, records, and binary hashes |
| M-04 V2 schema mismatch | Fixed in current source | Rust, Python, and TypeScript share corpus version 2 and pass 171 assertions |
| `u64` precision | Fixed | Python bounds and TypeScript `bigint` preserve exact values |
| Testnet evidence generation | Executed, provenance incomplete | A CKB CLI-signed immutable lifecycle, seven rejected attacks, checksums, live RPC/indexer reports, and a passing local rebuild are saved; the lifecycle bundle has no GitHub CI record |
| Ownership provenance | Fixed in current data path | Owner lock and change history are preserved and verified |
| Audited-revision reproducibility | Partial | The deployment manifest links the binary to a source-bound review candidate, and local CI rebuilt the exact deployed hashes | Add current-release GitHub CI evidence and an independent review attesting the same binary SHA-256 and CKB data hash |

No security finding is hidden. The contract remains unaudited. The Flask API's
rate limiter is process-local and therefore only suitable for the documented
single-worker deployment. The supported CKB JavaScript dependency chain has a
documented low-severity upstream advisory.

## Verification results

- Python: 205 passed with `python -m pytest`.
- Registry contract: 16 tests passed.
- TypeScript SDK: 72 tests passed.
- Cross-language conformance: 57 cases, 171 assertions, zero failures.
- Historical offline evidence verifier: passed all checks.
- Frontend type check: passed.
- Frontend: 24 unit/contract tests, type check, and a Node 22 production build
  passed and generated all 17 routes.
- Browser: all 13 Playwright checks passed from clean source commit `e92a341`.
  They cover the Registry landing route and stacked workflow, MLAT investigation
  and recovery paths, map degradation, accessibility, mobile layout, assets,
  and security headers. The source-bound report records zero serious or critical
  accessibility findings. Public Repository CI run 10 reproduced the suite and
  published a source-named browser artifact whose saved metadata records a
  18 October 2026 expiry. This is not evidence for the cleanup release commit.
- Current source-bound review bundle: 16 recorded verification stages passed,
  and its independent verifier passed 95 checks across 22 checksum-covered files.
- Fresh immutable lifecycle: 50 bundled files, local CI, and 100 live-chain
  checks passed. The lifecycle-bundle verifier now fails closed only because
  its GitHub CI record is missing. The stable release gate separately requires
  a final manifest and tag, independent review, and a healthy public deployment.
- Cleanup branch local checks: 199 Python tests passed with 6 skips, 72 SDK
  tests, 24 frontend unit tests, 5 host and 11 CKB-VM contract tests, and
  57 conformance cases / 171 assertions. The deployed binary hash was
  reproduced locally; public CI is still pending. See the
  [verification log](docs/release/verification-log-2026-11-27.md).

## Recruitment status

- Leads: 13
- Contacted: 0
- Permission requested: 0
- Invited: 0
- Interested: 0
- Confirmed: 0
- Scheduled: 0
- Pilot run: 0
- Interviewed: 0
- Follow-up: 0
- Potential clients or partners: 0

## Known limitations

- CKB proves authorized lifecycle state, not hardware, coordinates, custody,
  timing, stream honesty, or participant truthfulness.
- MLAT replay proves software integration, not live localization accuracy.
- A real MLAT solve needs at least four physically synchronized receivers.
- The current deployment topology is single-node and uses SQLite.
- A wallet-signed browser lifecycle has not been rehearsed on the hardened code.
- The TypeScript SDK package is not installed from npm; the current lookup returns 404.

## Next actions

1. After explicit authorization, publish the cleanup branch, confirm a green
   public CI run, and preserve the run and browser artifacts.
2. Obtain independent review attesting the deployed binary SHA-256 and CKB data hash.
3. Repeat live verification at release time using normal TLS verification.
4. Complete the funded CCC wallet acceptance lifecycle in the browser using the
   [wallet/npm plan](docs/release/wallet-npm-plan.md).
5. Resolve [PR #10](docs/release/pr-10-disposition.md) only through an authorized
   replacement or close action; do not merge it as-is.
6. Deploy a complete pilot environment.
7. Send permission requests and direct invitations from the maintainer's named
   public account, then update the tracker with actual responses.
