# Reviewer outreach draft — 30 November 2026

Status: **draft only**. No reviewer was contacted. No quote was requested or
received. Do not send until the maintainer approves the recipient list and
final wording.

## Target order

1. ScaleBit / BitsLab — strongest public CKB/RISC-V contract report history.
2. Officeyutong — public CKB core-dev review precedent on CrowdCell.
3. phroi — public 2026 iCKB review with fuzzer, exhaustive search, and chain replay.
4. T_Silva — `ckb-adversary` generic attack proposal; useful complement only.
5. Hacken / CoinFabrik / SlowMist — fallback capability, weaker CKB-specific evidence.

## Short message

> Hello [name],
>
> I am preparing a fixed-scope independent security review for CKB Registry V2,
> a receiver-specific CKB lifecycle contract with a strict cross-language
> conformance corpus and TypeScript SDK. This is not a full audit and not a
> mainnet launch request.
>
> The frozen target will be one commit, one exact deployed RISC-V binary,
> `contracts/registry-v2/src/{entry.rs,record.rs,error.rs}`, its CKB-VM
> lifecycle tests, the Python/TypeScript strict conformance path, and the SDK
> lifecycle journey. The deliverable would be a public report with
> severity-classified findings, at least one reviewer-authored adversarial
> test, a rebuild/hash comparison, a conformance result for 57 cases / 171
> assertions, one fix-verification pass, and a signed attestation in the
> repository's release-checker schema.
>
> Could you provide a fixed USD ceiling quote, availability, deliverables,
> disclosure policy, and whether you can meet the evidence requirements in
> about four weeks? Please include quote expiry and any subcontractors.
>
> The current budget ceiling is `$5,000` for the review, with a possible
> expanded ceiling of `$7,000` only if fix verification is included. No funds
> are committed yet.

## Follow-up questions

- Can you review CKB-VM/RISC-V Rust contracts directly, or would you subcontract?
- Can you reproduce the binary SHA-256 and CKB data hash from a pinned toolchain?
- Will you write at least one adversarial test not authored by the maintainer?
- Can you commit to public report plus private-first disclosure of exploitable findings?
- What exact fields can you sign in the attestation JSON?
- What is the quote expiry and payment currency preference?

## Acceptance criteria

- Named reviewer or firm with public identity.
- Comparable public CKB-VM/RISC-V contract report.
- Fixed ceiling within `$5,000–$7,000`.
- Reviewer-authored adversarial evidence.
- Fix-verification pass explicitly in scope.
- No "full audit" wording unless that scope is actually bought.
