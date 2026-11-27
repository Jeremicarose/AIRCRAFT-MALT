# Evidence

## Evidence Policy

Evidence is retained only when it supports a bounded, reproducible, or
independently verifiable claim. Filenames such as `latest` do not make a local
capture authoritative.

Evidence does not replace an independent security audit or prove physical-world
metadata.

## Reconciliation for the 27 November 2026 cleanup

The [public evidence manifest](docs/release/evidence-manifest-2026-11-27.md)
separates current, historical, and unsupported claims for the cleanup release
candidate. It does not add new evidence or rewrite historical bundles.

## Current Source-Bound Review Bundle

Path: `evidence/registry-v2-review-2026-09-18-v2-final`

This bundle is bound to source commit `e92a341e01c2637bfaf8e218f748c33bab81e0cf`
and Git tree `adf6401c3d16f86e19979550437ed474e14b90f4`. It records 16 passing
repository checks, the exact deployed contract binary hashes, 57 shared
conformance cases, and a clean Node 22 browser report with 13 passing tests and
0 serious or critical accessibility findings. Verify it with:

```bash
python3 tools/registry/verify_registry_v2_review_evidence.py \
  --bundle evidence/registry-v2-review-2026-09-18-v2-final
```

The bundle does not claim a browser-wallet lifecycle or independent security
review. Those remain external dependencies.

Public [Repository CI run 10](https://github.com/Jeremicarose/AIRCRAFT-MALT/actions/runs/35301872760)
passed for the exact source commit. Its `frontend-browser` job built the
production application, passed the complete browser/accessibility suite, and
published `browser-qa-e92a341e01c2637bfaf8e218f748c33bab81e0cf`. The bundle
stores checksum-covered CI metadata so the offline verifier can bind that run,
job, and artifact to the same source SHA. The saved metadata records a 18
October 2026 artifact expiry, so those artifacts are historical metadata and
are not re-downloadable now. This provenance applies to `e92a341`, not to the
cleanup release candidate or [PR #10](docs/release/pr-10-disposition.md).

## Historical Source-Bound Review Bundle

Path: `evidence/registry-v2-review-2026-09-18-final`

This unchanged bundle remains valid for source commit `e99ea8d` and tree
`e50bd66`. It predates the GitHub frontend dependency-order correction in
`e92a341`, so it is retained as historical evidence rather than the current
review candidate.

## Current Registry V2 Testnet Package

Path: `evidence/registry-v2-testnet-2026-09-11-data1-final`

Status: immutable `data1` deployment and CKB CLI-signed lifecycle verified from
saved evidence and the public CKB testnet RPC. The bundle records
`github_ci: null`; it does not contain GitHub CI provenance. The separate
source-bound review bundle records CI success for `e92a341`, and the cleanup
branch locally rebuilds the exact deployed binary hash, but neither substitutes
for a green public provenance run on the release commit. Independent review is
still missing.

It contains the exact hardened contract binary, deployment and lifecycle
transactions, seven signed rejected attacks, exhaustive indexer pagination,
API snapshots, and same-process removal of the revoked identity from the MLAT
runtime. It does not contain private keys and is not presented as a browser or
TypeScript-SDK signed run.

Verify the saved package offline:

```bash
python3 tools/registry/verify_registry_v2_evidence.py \
  --bundle evidence/registry-v2-testnet-2026-09-11-data1-final \
  --saved-chain-only
```

Use `--live-chain-only` for the public RPC recheck. The full verifier remains
fail-closed until the GitHub CI record is added.

## Historical Registry V2 Testnet Package

Path: `evidence/registry-v2-testnet-2026-07-30-final`

Status: complete historical package; offline and recorded live verification pass.

It contains:

- canonical Ubuntu CI contract binary and local macOS comparison binary
- deployment, create, update, transfer, and revoke RPC responses
- signed accepted transactions
- seven signed rejected attack transactions and node responses
- indexer and application discovery snapshots
- API responses
- local and GitHub CI metadata
- manifest, checksums, and offline/live verification reports

Supported claims:

- one Registry V2 binary was deployed to CKB testnet
- one identity completed the accepted lifecycle in order
- owner lock changed during the transfer
- the revocation tombstone is the final accepted state
- the captured attack transactions were signed and rejected with the recorded
  contract errors

Unsupported claims:

- independent audit or formal verification
- mainnet readiness
- truthful receiver location, custody, timing, or stream data
- generic non-aviation schema support
- continuous availability of public RPC providers

Verify offline:

```bash
python3 tools/registry/verify_registry_v2_evidence.py \
  --bundle evidence/registry-v2-testnet-2026-07-30-final
```

## MLAT Deterministic Package

Path: `evidence/mlat-reference/reproducible-benchmark-v2`

Status: byte-reproducible synthetic regression evidence.

The previous `reproducible-benchmark-v1` package remains unchanged as
historical evidence from the earlier dependency lock set.

Supported claims:

- the benchmark tool performs deterministic one-to-one timestamp matching
- generated JSON and checksums are stable for the saved fixtures/source
- evidence labeling prevents the fixture from being marked live/publishable

Unsupported claims:

- live receiver accuracy
- actual airspace coverage
- comparison with OpenSky or another incumbent
- clock synchronization performance

## Experimental MLAT Evidence

Path: `evidence/mlat-reference/experimental`

The performance baseline was captured on a dirty macOS worktree using simulation.
The reliability file contains three samples over about two seconds. Both are
retained as historical local measurements, not release benchmarks.

They must not be surfaced as current operational or grant evidence.

## MLAT UI Review

Path: `evidence/mlat-reference/ui-review-2026-08-05`

Status: validation-only desktop screenshot package captured from a dirty
worktree before the TypeScript redesign was committed. The package records route
rendering and visible state only. It does not establish live operation, solver
accuracy, accessibility conformance, responsive behavior, or backend data
integrity. Its manifest and checksum file make the capture reviewable without
expanding its claim scope.

## Missing Evidence

- independent fixed-scope review quote and report for the exact deployed binary
- public GitHub CI provenance for the cleanup release commit, including a green
  `deployed-binary-provenance` job
- funded CCC browser/TypeScript-SDK lifecycle with real transaction hashes
- npm scope claim and successful protected first release with attestations
- verified target-host deployment, monitoring, backup restore, and rollback
- generalized physical-infrastructure integration
- synchronized physical four-receiver MLAT input
- aligned trusted reference dataset
- statistically useful live reliability window
- mainnet deployment (out of scope for this funding request)
- signed release/SBOM/provenance attestations for the final tag

## Adding Evidence

New evidence must include:

- immutable input files or public transaction identifiers
- source commit and dirty-worktree status
- toolchain/dependency versions
- exact commands
- hashes for all artifacts
- explicit claim scope and limitations
- a verifier that fails closed on provenance mismatch

For a physical MLAT trial, use `tools/mlat/capture_grant_evidence.py`. Its V2
bundle additionally pins the strict preflight, exact receiver config,
per-receiver clock qualification artifacts, raw Beast-derived observations,
live registry/API snapshots, solver output, reference data, and reliability
measurements. `tools/mlat/verify_live_evidence.py` verifies all hashes and
re-solves every exported position from the raw arrival times and captured
receiver geometry.

Never rewrite a historical evidence directory. Publish a new dated/versioned
directory and link it from this document.
