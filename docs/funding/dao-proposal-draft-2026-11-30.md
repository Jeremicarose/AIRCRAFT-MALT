# DAO `[DIS]` proposal draft — 30 November 2026

Status: **draft only**. Not posted. No vote, funds, reviewer engagement, or
disbursement is requested by this file.

## Title

`[DIS] Fixed-scope independent review of CKB Registry V2 strict receiver lifecycle profile`

## English body

### Summary

This proposal requests a USD-denominated ceiling of **$5,765** to fund a
fixed-scope independent security review of CKB Registry V2 plus a small
developer-validated evidence pass. Registry V2 is a receiver-specific CKB
lifecycle contract with Type ID identity, strict schema, sequence `+1`,
immutable receiver label, owner-lock authorization, terminal revocation,
duplicate quarantine, and a shared Rust/Python/TypeScript conformance corpus.

This is **not** a full audit and **not** a mainnet launch request. It funds a
focused review of the exact source, exact deployed binary, conformance corpus,
and SDK lifecycle journey.

### Motivation

The repository already provides reproducible software evidence, but it does
not provide independent review. The closest public CKB quote is a dated
ScaleBit/BitsLab `$5,000` quote for five CrowdCell contracts, which is a
different scope and is not a quote for this project. Public CKB and general
Rust-review anchors support a `$5,000` review cap. See the
[review RFP and budget basis](registry-v2-review-rfp-2026-11-29.md).

### Scope

- Frozen commit and tree hash; clean worktree; pinned toolchain versions.
- Rebuild and compare binary SHA-256 and CKB data hash against the immutable
  `data1` deployment.
- Review `contracts/registry-v2/src/{entry.rs,record.rs,error.rs}`, lifecycle
  and attack tests, Python discovery/record validation, the conformance
  corpus, and the TypeScript SDK lifecycle path.
- Questions: Type-ID bypass, duplicate/burn/resurrect, sequence rollback/jump,
  label mutation, owner-lock authorization, tombstone terminality, strict
  JSON/u64/escapes/unknown fields, script-hash vs identity-arg confusion,
  indexer failure/duplicate quarantine, and SDK signer/network binding.

### Out of scope

- No mainnet deployment or mainnet claim.
- No full formal verification or full audit.
- No browser-wallet signed lifecycle, npm publication, or deployment.
- No physical receiver truth, clock, coordinate, stream, or MLAT accuracy claim.
- No generic physical-infrastructure protocol claim.
- No ATC or aviation-safety claim.

### Deliverables

1. Named reviewer and independence statement.
2. Public report with severity, reproduction steps, fix status, and residual risk.
3. At least one reviewer-authored adversarial, fuzz, or property test.
4. Conformance result for 57 cases / 171 assertions.
5. Rebuild and hash-comparison evidence.
6. One fix-verification note.
7. Attestation JSON with reviewer, source commit, binary SHA-256, CKB data hash,
   report hash/URL, and unresolved critical/high = 0 for any pass conclusion.

### Budget

| Line item | USD ceiling | Notes |
|---|---:|---|
| Fixed-scope independent review | `$5,000` | Quote must be attached before the vote |
| Developer validation and evidence packaging | `$765` | Local verification, hash checks, final report indexing |
| **Total** | **`$5,765`** | USD ceiling; CKB equivalent stated at disbursement |

The expanded `$7,670` option is not requested here. It would require a current
quote above `$5,000` and explicit fix-verification scope.

### Timeline

- Week 0: quote and scope lock.
- Weeks 1–2: review.
- Week 3: findings call and author fixes.
- Week 4: fix verification, public report, status update, milestone request.

### Payment and disclosure

- USD-denominated ceiling, CKB equivalent at disbursement with rate/date stated.
- Final quote and invoice published in the thread.
- Report public by default; exploitable findings disclosed privately to the
  maintainer first, then published after fix or 30 days unless agreed earlier.
- Payment only after report + attestation + verifier output are posted and the
  community review period has elapsed without unresolved objections.

### Evidence links

- [Evidence manifest](../release/evidence-manifest-2026-11-27.md)
- [Verification log](../release/verification-log-2026-11-29.md)
- [Product reality and economics](../product/product-reality-and-economics-2026-11-29.md)
- [PR #10 disposition](../release/pr-10-disposition.md)

## Chinese summary

本提案申请上限 **5,765 美元**，用于对 CKB Registry V2 严格接收机生命周期配置进行固定范围独立审查，并完成小规模开发者验证。它不是一个完整审计，也不是主网上线申请。成果包括公开报告、边界明确的验证结论、至少一项审查方编写的对抗测试、57 个一致性用例 / 171 项断言的验证结果、二进制重建与哈希比对、一次修复复核，以及符合仓库校验器的证明 JSON。所有声明均限定为“已授权注册表状态”，不声称硬件、位置、时钟、数据流、MLAT 精度或航空安全真实性。
