# Project Status

Status date: 2026-11-30 (evidence reconciliation: 2026-11-27; original matrix: 2026-09-21)

The [27 November 2026 evidence manifest](release/evidence-manifest-2026-11-27.md)
reconciles current and historical claims for the cleanup release candidate.
The [product reality and economics analysis](product/product-reality-and-economics-2026-11-29.md)
explains why the project is a real problem with an unvalidated product, not a
completed business, and defines the end-state success criteria.

`COMPLETE` means the repository implementation and its local verification are
complete. It does not mean independently audited, deployed to mainnet, or
validated by external users.

## Actual status matrix

| Area | Status | Evidence | Remaining |
|---|---|---|---|
| Registry V2 contract | COMPLETE | 5 Rust host tests and 11 CKB-VM lifecycle/attack tests; the candidate binary is deployed immutably on Pudge testnet | Obtain independent review of the exact deployed binary; mainnet is out of scope |
| Canonical identity path | COMPLETE | `receiver_identity` flows from type args through Python/TypeScript discovery, MLAT persistence/API, config, and UI types | External integrators must preserve the same field |
| V2 record and lifecycle validation | COMPLETE | Rust/Python/TypeScript enforce strict schema, exact sequence, terminal revoke, and `u64` bounds | No protocol change should occur without a new corpus/version review |
| Indexer discovery | COMPLETE | Cursor-exhaustive pagination, script binding, provenance, duplicate quarantine, and historical revoked filtering are tested in Python and TypeScript | Live RPC behavior remains an external service dependency |
| Cross-language corpus | COMPLETE | Corpus version 2 passes 171 Rust/Python/TypeScript assertions across 57 record, identity, Type ID, creation, transition, script, and discovery cases | Add vectors only when protocol scope changes |
| TypeScript SDK | COMPLETE | 72 tests cover codec, cursor-exhaustive discovery and history, Type ID, immutable deployment binding and binary preflight, mutable-deployment write rejection, CCC-signer lifecycle assembly, the complete documented journey, and public package metadata | Claim the npm scope and approve the first protected release; `@aircraft-malt/registry-v2@0.1.0` currently returns 404 |
| Historical CKB testnet lifecycle | COMPLETE | Frozen 2026-07-30 create-update-transfer-revoke and seven rejected attacks pass the offline verifier | Evidence is historical and uses the older tooling |
| Fresh immutable testnet lifecycle | COMPLETE | The CKB CLI-signed `data1` deployment, create, update, transfer, revoke, seven rejected attacks, source-review linkage, local CI, and 100 live-chain checks are preserved without private keys | GitHub CI provenance and independent review are still required for a stable release, but not for the factual testnet lifecycle claim |
| Browser/SDK-driven lifecycle | BLOCKED | The SDK and browser journey use the fresh immutable deployment and mutable deployments still fail closed | Connect a funded CCC testnet wallet and approve a new create-update-transfer-revoke rehearsal; no SDK-driven transaction is claimed yet |
| MLAT reference software | PARTIAL | Full 205-test repository Python suite passes; strict live gates and evidence verifier exist | Physical synchronized receiver run and independent reference data are absent |
| Operator frontend | PARTIAL | The shell starts on the Receiver Registry, keeps the selected receiver visible before owner actions, excludes malformed Registry identities from MLAT, preserves aircraft-receiver return context, and uses the SDK for lifecycle actions; 24 unit tests, type checking, a 17-route Node 22 build, and all 13 browser checks pass in public CI | Complete a funded wallet-signed browser run |
| Review evidence for current source | COMPLETE for `e92a341` | `evidence/registry-v2-review-2026-09-18-v2-final` is bound to commit `e92a341` and tree `adf6401`; it includes 16 stages, 57 conformance cases, exact binary hashes, 13 clean browser checks, and the successful public CI run/job/artifact identifiers | Saved CI artifacts have a recorded 18 October 2026 expiry; this is not cleanup-release provenance. Independent security review remains external to repository evidence |
| Pilot materials | PARTIAL | Browser workflow, readiness gate, owner/coordinator tasks, feedback form, evidence template, proposal, and recruitment research exist | Consent materials, a maintainer wallet rehearsal, recruitment, and observed sessions remain |
| Security/release baseline | PARTIAL | CodeQL, dependency review, SBOM, attestations, locked dependencies, MIT license, protected general release, and protected provenance-backed SDK release workflows exist; critical/high frontend npm advisories were cleared by pinning `next@16.4.6` and `sharp@0.35.6`; all PR #11 checks are green, including exact binary provenance and CodeQL | npm scope and first package release need maintainer approval; package lookup is 404; PR #10 is closed and replaced by PR #11; 13 remote CodeQL alerts remain on `main` after rescan; independent audit is absent; low `elliptic` advisories remain documented |
| Product demand | MISSING | No customer, partner, participant, revenue, or adoption evidence is claimed; see the [product analysis](product/product-reality-and-economics-2026-11-29.md) | Recruit and run the precommitted product-validation pilot; do not claim monetization before a signed design partner |

## Verification on this tree

- `python3 -m pytest -q`: 199 passed, 6 skipped.
- `python3 -m black --check src/ckb_registry src/mlat_reference tools tests`:
  passed.
- `python3 -m flake8 src tools tests`: passed.
- `make test && make check` in `contracts/registry-v2`: 5 host tests,
  11 CKB-VM tests, and the RISC-V contract check passed.
- `npm test && npm run build` in `sdk/typescript`: 72 tests and TypeScript
  compilation passed.
- `npm test` in the frontend: 24 canonical-identity, API-error, fail-closed discovery, precision,
  freshness, map-configuration, receiver-reference, standalone-asset, and
  browser-evidence contract tests passed.
- `npm run test:e2e` plus a clean isolated rerun from Node 22 source commit
  `e92a341` passed all 13 Registry, MLAT reference, investigation-flow,
  accessibility, responsive-layout, asset, and security-header checks. The
  source-bound report records commit `e92a341`, tree `adf6401`, a clean
  worktree, and zero serious or critical accessibility
  findings. Public Repository CI run 10 reproduced the suite and published
  source-named browser and reproducibility artifacts.
- `python3 tools/registry/generate_registry_v2_conformance_report.py`: 57
  shared cases, 171 runtime assertions, and zero failures.
- `npm run typecheck` and `next build --webpack` in the current frontend passed
  under Node 22.23.1 and generated all 17 routes.
- `python3 tools/check_documentation.py`: all checked Markdown links passed.
- `npm audit --audit-level=moderate` passes for both npm projects after the
  30 November remediation; the known low-severity `elliptic` advisory remains
  documented in `SECURITY.md`. See the
  [30 November verification log](release/verification-log-2026-11-30.md).
- `python3 -m pip check`: no broken Python requirements.
- `python3 tools/registry/verify_registry_v2_review_evidence.py --bundle
  evidence/registry-v2-review-2026-09-18-v2-final`: 95 verification checks across
  22 checksum-covered files passed for commit `e92a341` and tree `adf6401`, including the
  clean browser report and exact deployed binary hashes.
- The fresh `data1` lifecycle bundle verifies 50 checksummed files, a passing
  local CI rebuild, and 100 chain, binary, lifecycle, rejection, discovery, API,
  live RPC, and indexer checks. The lifecycle-bundle verifier now fails only on
  its missing GitHub CI record. The separate stable release gate also requires
  a final release manifest and tag, independent review, and a healthy public
  deployment.
The source-bound bundle records local clean-tree results. Public CI passed for
`e92a341`; later HEAD run `35846693547` failed at toolchain installation and is
not release evidence. Cleanup-local results are recorded in the
[27 November verification log](release/verification-log-2026-11-27.md), the
[29 November verification log](release/verification-log-2026-11-29.md), and the
[30 November verification/CI log](release/verification-log-2026-11-30.md).

## Claim boundaries

- The deployed V2 schema is receiver-specific and requires `mode-s`. It is not
  a general physical-infrastructure protocol.
- CKB proves the authorized record lifecycle. It does not prove that hardware,
  coordinates, streams, timing, or participant statements are truthful.
- The MLAT replay and deterministic benchmark are software evidence, not live
  receiver accuracy evidence.
- The testnet contract is unaudited. Nothing in this repository is an
  air-traffic-control or aviation-safety service.
- The TypeScript SDK is configured as a public package, but cannot be installed
  from npm until the maintainer claims the scope and approves its first release;
  the current registry lookup returns 404.

## External blockers

- A browser/SDK lifecycle needs a connected funded CCC wallet and explicit
  approvals from the current and recipient owners.
- The immutable deployment bundle needs a GitHub CI record, a release-time live
  recheck, and independent review attesting the exact deployed binary hashes.
  PR #11 now supplies a green public provenance run and attestation; the bundle
  still lacks the GitHub CI record field and independent review.
- The first npm release needs ownership of the `aircraft-malt` npm scope and a
  maintainer-approved `npm-release` environment run; see the
  [wallet/npm plan](release/wallet-npm-plan.md).
- PR #10 was closed with a disposition comment and replaced by
  [PR #11](https://github.com/Jeremicarose/AIRCRAFT-MALT/pull/11); see the
  [disposition](release/pr-10-disposition.md). PR #11 passes public CI; no merge
  has been performed.
- A physical MLAT trial needs at least four receivers on qualified common clocks
  plus aligned independent aircraft reference data.
- Product validation needs consenting receiver operators and network
  coordinators. Recruitment channels are not partners. See the
  [customer outreach draft](funding/customer-outreach-draft-2026-11-30.md); no
  contact has been made.
- Security readiness needs an independent contract reviewer and remediation
  cycle; use the [fixed-scope review RFP](funding/registry-v2-review-rfp-2026-11-29.md)
  and [reviewer outreach draft](funding/reviewer-outreach-draft-2026-11-30.md),
  and do not describe it as a full audit. No quote has been requested.
- The DAO proposal is prepared as a
  [draft](funding/dao-proposal-draft-2026-11-30.md) only; it has not been posted
  or voted on.
- Release provenance needs a pushed tag so GitHub can execute the attestation
  workflow against the final commit.

Remaining work is ordered in [ROADMAP.md](../ROADMAP.md). No external result
should be marked complete until its evidence is committed or linked.
