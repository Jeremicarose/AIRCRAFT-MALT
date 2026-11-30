# Wallet and npm release plan — 27 November 2026

Status: plan only. No wallet connection, signature, transaction broadcast, npm
scope claim, or package publication was performed.

## Browser-wallet lifecycle preconditions

| Requirement | Why it matters |
|---|---|
| Funded CKB testnet CCC wallet with explicit owner approval | SDK tests use fake signers; they are not wallet evidence |
| Current and recipient owner lock approvals | Transfer changes lock ownership; approvals must be recorded |
| Sufficient testnet capacity for deployment cell, lifecycle cells, and fees | Avoid confusing an underfunded run with a contract failure |
| Immutable `data1` deployment only | Mutable `type` deployments must fail closed |
| Pinned browser, wallet, SDK, and RPC versions | Evidence must be reproducible and attributable |
| New dated evidence directory with checksums | Historical evidence directories must not be rewritten |

## Proposed lifecycle run

1. Start from the clean release commit and the documented browser route
   `/app/registry`.
2. Connect the funded CCC wallet on testnet and record the wallet version and
   owner lock arguments. Confirm that mutable registry deployments are
   rejected before any state-changing action.
3. Perform create, update, transfer, and revoke in order. Record each
   transaction hash, block number, capacity, lock arguments, record payload,
   sequence, and node confirmation.
4. Exercise at least one rejected case, such as sequence jump or identity
   mismatch, and record the node/contract error.
5. Confirm discovery sees the live record and then excludes the terminal
   revocation tombstone from the live set while retaining history.
6. Save screenshots, browser console output, RPC/indexer responses, exact
   commands, tool versions, and checksums in a new evidence directory.
7. Run the offline verifier against the saved bundle and a live recheck at
   release time. Mark provenance as funded browser wallet only if every write
   was signed and broadcast by the wallet.

Nothing in this plan authorizes mainnet use. The supported claim remains a
testnet registry lifecycle, not hardware, location, timing, or stream truth.

## npm release preconditions

- The package name is `@aircraft-malt/registry-v2@0.1.0`; a registry lookup
  currently returns HTTP 404.
- Claim and verify the `aircraft-malt` npm scope with two-factor authentication.
- Protect the `npm-release` GitHub environment and require maintainer approval.
- Confirm the workflow uses npm provenance/OIDC and a clean checkout of the
  final release commit.
- Review the packed file list, `package.json` metadata, and dependency lockfile
  before publishing.
- Verify the published tarball and attestations after release.
- Record a rollback path (deprecate or unpublish according to npm policy).

## Proposed npm sequence

1. Finish the cleanup branch and obtain green public CI.
2. Maintainer claims the npm scope and enables 2FA.
3. Maintainer approves one protected `npm-release` run from the final tag.
4. Confirm `npm view @aircraft-malt/registry-v2@0.1.0` returns the package and
   that the attestation links to the expected commit and workflow run.
5. Install the package in a clean temporary project and rerun a smoke test.
6. Link the release evidence from [the manifest](evidence-manifest-2026-11-27.md).

## Actions explicitly not taken

- no wallet connection or signature request;
- no transaction construction or broadcast beyond existing local test stubs;
- no npm login, scope claim, `npm publish`, or workflow dispatch;
- no remote tag, push, or environment approval.
