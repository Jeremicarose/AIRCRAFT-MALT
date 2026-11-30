# Release gates — 27 November 2026 cleanup candidate

Status: local release candidate only. No public CI run, wallet transaction, npm
publication, target-host deployment, merge, or push was performed.

The [evidence manifest](../release/evidence-manifest-2026-11-27.md) separates
current evidence from historical material. The
[verification log](../release/verification-log-2026-11-27.md) records the exact
local commands and results for this candidate.

**Gate A: PASS for the local internal-validation scope.**
**Gate B: NOT PASSED; controlled external evidence is incomplete.**
**Gate C: NOT PASSED. No production-readiness claim is made.**

Each gate is independent. A configured workflow, a historical signed
transaction, a fake-signer test, or a passing synthetic solve does not satisfy a
later gate.

## Gate A — Internal validation

- [x] Python suite, formatting, lint, documentation links, and repository
      hygiene checks pass locally. Results are in the verification log.
- [x] Registry contract host and CKB-VM tests pass.
- [x] TypeScript SDK tests pass; the documented journey uses test doubles and
      is not presented as wallet evidence.
- [x] Frontend unit tests, type check, and production build pass locally after
      stale generated Next.js type files are cleared.
- [x] Cross-language conformance passes 57 cases / 171 assertions.
- [x] Source-bound review-bundle verifier passes for `e92a341`.
- [x] The deployed contract binary SHA-256
      `087a8b19ca99170d8d1e8c018b749259ce067ad3cb1cc8cef3b4a490ccae0465`
      is reproduced locally from clean source.
- [x] The Homebrew toolchain linking conflict is diagnosed and the workflow is
      patched to pin GCC to the exact binutils formula. A public rerun is still
      required.

Limits: no coverage percentage, no production crash/power-loss test, no
independent review, and no public CI evidence for this cleanup commit. Gate A is
an engineering result, not a proof of absence of defects.

## Gate B — Controlled external testing

- [x] Safe local/replay configuration and evidence labels are documented.
- [x] Offline evidence verifiers are available and pass for their stated scope.
- [ ] Publish the cleanup branch and obtain a green public CI run, including
      `deployed-binary-provenance`.
- [ ] Execute the tester guide from a clean checkout in a fresh environment.
- [ ] Complete a freshly authorized, funded testnet owner-wallet lifecycle and
      record failures and recovery.
- [ ] Assign an operator to accept tester reports and approve any real feed
      access.
- [ ] Resolve [PR #10](../release/pr-10-disposition.md) through an authorized
      replacement or close action; do not merge it as-is.

Local walkthroughs are available now. Gate B remains unpassed until the
unchecked evidence exists.

## Gate C — Production consideration

- [ ] Independent security/contract review and approved owner-lock policy.
- [ ] Actual deployment on target infrastructure verified, including non-root
      permissions, TLS, access control, secrets, edge HTTP/WebSocket limits and
      quotas.
- [ ] Monitoring, alert routing, operational ownership, and incident-response
      rehearsal.
- [ ] Scheduled encrypted off-host backups, measured restore, application/schema
      rollback, and recovery objectives verified on the target host.
- [ ] Sustained load/soak, network partitions, and disk/crash recovery.
- [ ] Documented chain-confirmation/reorganization policy and measured registry
      scan capacity.
- [ ] Private-data exposure and retention approved for the actual deployment.
- [ ] Real multi-receiver frames, surveyed geometry, qualified clocks, and
      suitable reference truth if live MLAT is claimed.
- [ ] Accuracy acceptance criteria met, including vertical error and rejection
      rate.
- [ ] Clean immutable release artifacts, current CI, SBOM/provenance, and
      rollback package verified. No unresolved critical/high defect without
      explicit mitigation.
- [ ] npm scope claim and protected first release with attestations, per the
      [wallet/npm plan](../release/wallet-npm-plan.md).

## Three highest-priority remaining blockers

1. **Public CI and provenance:** the cleanup workflow fixes the diagnosed
   Homebrew linking conflict locally, but a public green run on the release
   commit is still required. The lifecycle bundle still records `github_ci: null`.
2. **Independent review and release signing:** no current fixed-scope quote or
   report exists, no browser-wallet lifecycle has been rehearsed, and npm scope
   publication is blocked on maintainer approval.
3. **Physical and operational validation:** no synchronized receiver campaign,
   independent reference window, or sustained target-host operation exists.
