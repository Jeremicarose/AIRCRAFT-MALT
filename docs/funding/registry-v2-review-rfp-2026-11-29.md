# Registry V2 fixed-scope review RFP and budget basis — 29 November 2026

Status: local preparation only. No reviewer was contacted, no quote was
accepted, no DAO proposal was posted, and no funds were requested or received.

## Funding decision

| Option | Amount | Use | Verdict |
|---|---:|---|---|
| Minimum credible | `$5,000` | Independent fixed-scope review cap only | Credible but leaves no validation budget |
| Recommended | `$5,765` | `$5,000` review + `$765` developer validation | **Recommended** for a first DAO ask |
| Expanded | `$7,670` | `$5,000–$7,000` review + validation + fix-verification contingency | Credible only with a current quote and explicit fix-verification scope |

The earlier ScaleBit/BitsLab `$5,000` figure was a **dated public quote**
(2026-06-24) for five CrowdCell contracts, not a Registry V2 quote. A later
thread cites an indicative `$7,000` for a six-contract v1.2. Both are anchors,
not current offers. No current fixed-scope Registry V2 quote exists.

## Public cost anchors

| Anchor | Evidence | Confidence |
|---|---|---|
| CKB small audit floor | iCKB paid `$4,000` for an external audit; later independently re-reviewed with fuzzing, exhaustive search, and chain replay ([DAO thread](https://talk.nervos.org/t/dis-ickb-dckb-rescuer-funding-proposal-non-coding-expenses/8369), [ScaleBit report](https://scalebit.xyz/reports/20240911-ICKB-Final-Audit-Report.pdf), [2026 review](https://talk.nervos.org/t/ickb-contracts-revisited-old-code-new-audit/10225)) | High |
| CKB-specific quote | ScaleBit `$5,000` / 5 contracts, 2026-06-24; indicative `$7,000` / 6 contracts later ([CrowdCell proposal](https://talk.nervos.org/t/dis-crowdcell-mainnet-launch-of-trustless-all-or-nothing-crowdfunding-on-ckb/10609), [rescoped proposal](https://talk.nervos.org/t/dis-crowdcell-from-testnet-demo-to-a-crowdfunding-product-on-ckb-crowdcell-ckb/10937)) | High that it was published; medium that it is still honored |
| Generic market floor | Hacken `$3,000–$100,000+`; Fidesium `$5,000` manual floor; Zealynx `$1,500` pre-audit; Sherlock 2026 `$5k` simple → `$40k–$100k` mid DeFi ([Hacken](https://hacken.io/services/blockchain-security/smart-contract-security-audit), [Fidesium](https://fidesium.com/pricing), [Zealynx](https://www.zealynx.io/services/smart-contract-audits/rust-audit), [Sherlock](https://sherlock.xyz/post/smart-contract-audit-pricing-a-market-reference-for-2026)) | Medium–high |
| DAO norms | `[DIS]` needs 30 likes in 1 week; `[VOT]` needs 7 days, ≥51% yes, quorum ≥3× requested budget in CKB; staged payments only above `$10,000` ([DAO rules](https://talk.nervos.org/t/ckb-community-fund-dao-rules-and-process/6874)) | High |
| Participation reality | Median vote in recent DAO history is ~15 voters / 94.0M CKB; `$5,765` is roughly 7.3–7.4M CKB at late-November 2026 rates, `$7,670` roughly 9.7–9.8M CKB | High for participation; medium for volatile rate |

Spark is not appropriate: its typical grant is `~$1,000` with a `$2,000` hard
cap ([Spark rules](https://talk.nervos.org/t/spark-program-mini-grant-initiative/8752)).

## RFP

**Title:** Fixed-scope independent security review of CKB Registry V2 strict
cross-language profile — no mainnet claim.

**Objective:** Verify that the pinned Registry V2 source, exact deployed RISC-V
binary, shared conformance corpus, and TypeScript SDK lifecycle journey enforce
the documented invariants and fail closed on adversarial inputs.

**Reviewer qualifications:** Named individual or firm; public identity; at least
one comparable Rust/CKB-VM or RISC-V contract report; no author or
funding-recipient conflict; disclose subcontractors.

**Frozen target:** Full commit SHA, tree hash, clean `git status --short`,
toolchain versions, rebuild steps, binary SHA-256, and CKB data hash fixed
before work begins. No code changes during review except agreed fixes.

**In scope:**

- `contracts/registry-v2/src/{entry.rs,record.rs,error.rs}`;
- `contracts/registry-v2/tests/lifecycle.rs`;
- `src/ckb_registry/{record.py,discovery.py}`;
- `tools/registry/{registry_v2_testnet_lifecycle.py,verify_registry_v2_evidence.py}`;
- `tests/registry/fixtures/registry_v2_conformance.json`;
- TypeScript SDK lifecycle/conformance path;
- `docs/adr/0001-receiver-identity-and-lifecycle.md`.

**In-scope questions:**

- Type-ID bypass, duplicate/burn/resurrection, sequence rollback or jump;
- label mutation, owner-lock authorization, tombstone terminality;
- strict JSON, u64 bounds, escapes, unknown fields;
- script hash vs binary hash vs identity-argument confusion;
- indexer failure and duplicate-live quarantine;
- SDK signer/network/deployment-binding mistakes.

**Out of scope:** No mainnet deployment, full formal verification, browser-wallet
signed lifecycle, npm publication, physical receiver truth, MLAT field trial,
generic physical-infrastructure protocol claim, or "audit complete" wording.

**Required deliverables:**

- Signed public Markdown/PDF report;
- severity-classified findings with reproduction steps;
- at least one reviewer-authored attack, fuzz, or property test;
- conformance result for all 57 cases / 171 assertions;
- rebuild and hash comparison against the deployed binary;
- test logs and one fix-verification note;
- attestation JSON matching the repository release-checker schema, with
  unresolved critical/high = 0 for any pass conclusion.

**Payment terms:** USD-denominated ceiling with CKB equivalent stated at
disbursement. Publish the final quote and invoice. Unspent funds are returned or
publicly accounted for. Payment follows report + attestation + verifier output
on Nervos Talk and a community review period.

**Timeline:** Quote and scope lock (week 0); review (weeks 1–2); findings and
author fixes (week 3); fix verification and public report (week 4); developer
validation in parallel; final status update and milestone request.

**Disclosure policy:** Public report by default. Exploitable findings are
disclosed privately to the maintainer first, then published after fix or 30 days
unless agreed earlier. No private keys; no out-of-scope chain attacks.

**Selection criteria:** CKB-VM/RISC-V relevance, named reviewer, comparable
public report, reviewer-authored adversarial evidence, inclusion of
re-review, and fixed price — not brand name alone.

## Reviewer landscape

| Reviewer | Evidence | Public pricing |
|---|---|---|
| ScaleBit / BitsLab | CKB Bitcoin SPV, iCKB, quantum-resistant lock reports; public CrowdCell quote | Quote only |
| Officeyutong | Public CrowdCell v1.1/v1.2 CKB core-dev reviews with concrete findings | None published |
| phroi | 2026 iCKB review with fuzzer, exhaustive search, chain replay | None published |
| T_Silva | Proposed `ckb-adversary` generic attack work, `$1,000`, pending | Proposed only |
| CertiK / Hacken / CoinFabrik / SlowMist | General or older Rust/CKB experience; no current Registry V2 quote | Quote-only or generic floors |

## Proposal framing

Use **independent focused review**, not "full audit". State the `$5,000` review
cap, `$765` developer validation, USD ceiling, CKB conversion date, explicit
out-of-scope claims, and the fact that the quote must be attached before the
vote. If a current fixed quote above `$5,000` is obtained and fix-verification
is included, the expanded `$7,670` ceiling becomes defensible.
