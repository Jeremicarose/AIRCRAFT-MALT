# Public evidence manifest — 27 November 2026

Status: reconciliation for the CKB DAO funding assessment. This manifest
organizes evidence that already exists; it does not create new evidence, alter
historical bundles, or make a release approval.

## Cleanup scope

| Item | Value |
|---|---|
| Clean base commit | `df82f6cfa23be85eed7ca0f2da61db2fb8409889` |
| Cleanup branch | `cleanup/dao-evidence-2026-11-27` |
| Raw pre-cleanup backup | `backup/raw-2026-11-27` at `0f10b51` |
| Source/contract changes in cleanup | None; cleanup touches CI, documentation, and hygiene files only |
| Remote actions | None; no push, merge, PR mutation, publish, or wallet signing |

The backup branch preserves the full dirty pre-cleanup worktree, including
untracked material that is intentionally excluded from the clean release
candidate. Historical evidence directories are not rewritten.

## Evidence in the clean release candidate

| Evidence | Bound source or date | Supported claim | Boundary |
|---|---|---|---|
| `evidence/registry-v2-review-2026-09-18-v2-final` | Source `e92a341e01c2637bfaf8e218f748c33bab81e0cf`, tree `adf6401c3d16f86e19979550437ed474e14b90f4` | 16 recorded checks, 57 conformance cases / 171 assertions, exact contract hashes, 13 browser checks with zero serious/critical accessibility findings | Not an independent audit; no wallet lifecycle; not bound to the cleanup commit |
| `evidence/registry-v2-review-2026-09-18-v2-final/github-ci-provenance.json` | Repository CI run 10, 18 September 2026 | Public CI run and source-named browser/reproducibility artifacts existed for `e92a341` | Saved metadata states a 18 October 2026 artifact expiry; artifacts are not re-downloadable now. Does not cover PR #10 or the cleanup commit |
| `evidence/registry-v2-testnet-2026-09-11-data1-final` | Immutable `data1` deployment `0xc2241446c19b61293b0901f801898ebeade7df9f4fd52669fc1eeebebee450bf` | CKB CLI-signed create/update/transfer/revoke lifecycle, seven rejected attacks, live RPC/indexer recheck, binary SHA-256 `087a8b19ca99170d8d1e8c018b749259ce067ad3cb1cc8cef3b4a490ccae0465` | Manifest records `github_ci: null`; not browser-wallet or SDK-signed |
| `evidence/registry-v2-testnet-2026-07-30-final` | July 2026 mutable `type` deployment | Historical signed lifecycle and rejected attacks | Historical, read-only, superseded by the immutable `data1` deployment |
| `evidence/mlat-reference/reproducible-benchmark-v2` | Synthetic fixtures | Deterministic timestamp matching and stable checksums | No live receiver accuracy, coverage, or reference-truth evidence |
| `evidence/mlat-reference/experimental` | Dirty-worktree local measurements | Historical local baseline only | Not a release benchmark; must not be used as operational evidence |
| `evidence/mlat-reference/ui-review-2026-08-05` | 5 August 2026 dirty worktree | Route rendering and visible state only | No live operation, accuracy, accessibility conformance, or backend integrity |

## Historical material preserved only in the backup

The following material remains available on `backup/raw-2026-11-27` but is not
part of the clean release candidate:

- the full pre-cleanup modified/untracked tree;
- October 2026 production-readiness documentation and blocker evidence,
  including candidate `57a0c7f` local browser/container checks;
- hosted demo and experience artifacts, including synthetic failure captures;
- generated documentation sites, video-state locks, and local dependency
  caches.

These items are preserved for disposition but are not cited as current release
evidence. A candidate SHA or a local pass is not the same as a green public CI
run on the final commit.

## Current provenance gaps

| Gap | Status on 27 November 2026 |
|---|---|
| Public CI for the cleanup release commit | Not run; local checks are recorded in [verification log](verification-log-2026-11-27.md) |
| `deployed-binary-provenance` job | HEAD run `35846693547` failed at Homebrew linking; cleanup branch patches the conflict locally and still requires a public rerun |
| GitHub CI record for the `data1` lifecycle bundle | Missing (`github_ci: null`) |
| Independent fixed-scope review | No current quote and no report; expired Scalebit/BitsLab CrowdCell quote is not a quote for this project |
| Browser-wallet lifecycle | No funded CCC wallet transaction evidence; SDK tests use fake signers |
| npm package | `@aircraft-malt/registry-v2@0.1.0` returns HTTP 404; scope not published |
| PR #10 | Open draft, unmerged, oversized, with failing checks; see [PR #10 disposition](pr-10-disposition.md) |
| Remote CodeQL alerts | 14 alerts remain open remotely; local risk reduction is recorded in the [29 November verification log](verification-log-2026-11-29.md) and awaits a public rescan |
| Physical MLAT validation | No synchronized four-receiver run, surveyed geometry, qualified clocks, or aligned reference truth |
| Product demand and revenue | No customer, participant, or adoption evidence; see the [product reality and economics analysis](../product/product-reality-and-economics-2026-11-29.md) |

## Interpretation for the funding request

The fundable object is a focused independent review of the strict
cross-language Registry V2 profile and a small developer-validated evidence
pass. The repository supports that request with reproducible software evidence,
but it does **not** support claims of audit completion, mainnet readiness,
browser-wallet operation, npm availability, external adoption, or physical
aviation validation.

See [release gates](../production-readiness/release-checklist.md), the
[wallet/npm plan](wallet-npm-plan.md), the
[fixed-scope review RFP](../funding/registry-v2-review-rfp-2026-11-29.md), and
the [product reality and economics analysis](../product/product-reality-and-economics-2026-11-29.md)
for the remaining actions and the bounded monetization hypothesis.
