# Product reality, economics, and end state — 29 November 2026

## Decision in one paragraph

This project is **not "just fun"**: it sits on a real operational problem —
crowdsourced receiver networks need durable receiver identity, ownership,
authorization, and provenance for the data they contribute. But the repository
currently proves only a **narrow technical primitive**: an authorized, ordered
CKB lifecycle for a receiver record. It does not prove hardware existence,
coordinate truth, clock quality, stream honesty, buyer preference, or field
accuracy. The honest classification is **hybrid: real problem, unvalidated
product**. The fundable near-term object is a focused independent review plus
validation evidence; the monetizable object, if one emerges, will be a
**provenance/integration service layer around the contract**, not the contract
itself.

## What is real

| Need | Evidence | Confidence |
|---|---|---|
| Receiver identity and trust matter in crowdsourced MLAT. | [OpenSky MLAT feed](https://opensky-network.org/feed/mlat) requires known receiver coordinates, original receiver timestamps, and one client per physical receiver; aggregated or pre-solved streams are unsuitable. | High |
| Crowdsourced sensors can expose spoofing and Sybil behavior. | [NDSS "Trust the Crowd"](https://www.ndss-symposium.org/ndss-paper/trust-the-crowd-wireless-witnessing-to-detect-attacks-on-ads-b-based-air-traffic-surveillance/) shows cross-validation with at least three benign sensors can detect ADS-B/GPS spoofing and Sybil attacks. | High |
| Receiver data is valuable enough to license and incentivize. | [ADS-B Exchange data products](https://www.adsbexchange.com/data-products/), [FlightAware AeroAPI](https://flightaware.com/commercial/aeroapi/), [OpenSky terms](https://opensky-network.org/about/terms-of-use), and [FR24 receiver program](https://www.flightradar24.com/apply-for-receiver) all monetize or qualify receiver supply. | High |
| Crypto-native receiver supply has investor interest. | [Wingbits](https://wingbits.com/blog/wingbits-raises-5.6m-to-revolutionize-flight-tracking) raised $5.6M in January 2025 (total $9.2M) and reports 2,100 active stations using approved hardware with ECC P-256 chips, GNSS, and whitelisting. | High |
| Safety-critical ATC is a different market. | [EUROCONTROL](https://www.eurocontrol.int/service/automatic-dependent-surveillance-broadcast) describes 1,000+ ANSP-deployed stations, EUROCAE/RTCA standardization, and formal validation; [EASA/IATA](https://www.easa.europa.eu/en/newsroom-and-events/press-releases/easa-partners-iata-counter-aviation-safety-threat-gnss-spoofing) treat GNSS interference as a certified-safety problem. | High |

The strongest credible users are therefore **non-safety-critical**:
research institutions, UAV test ranges, independent multi-owner receiver
networks, data-provenance teams, and aviation-data startups that need an
auditable lifecycle record. Regulators and ATC are not realistic early buyers.

## What the repository does not prove

- It proves **authorized registry state**, not physical receiver truth.
- It does not prove coordinates, clocks, custody, or stream honesty.
- It has no independent review, mainnet deployment, funded browser-wallet
  lifecycle, or npm package.
- It has no synchronized four-receiver field run, surveyed geometry, qualified
  clocks, or independent reference truth.
- It has no contacted users, confirmed participants, pilots, partners, or
  customers. Recruitment channels are not demand.
- The V2 schema requires `mode-s`; generalization to other infrastructure needs
  a new contract version and new evidence.

This is why the current work should not be called a product-market fit story.
It is a credible foundation for a product hypothesis.

## Target user hypothesis

| Priority | User | Problem they might pay to solve | Why plausible |
|---|---|---|---|
| 1 | Coordinators of small independent receiver networks | "Who owns each receiver record, is it still authorized, and can I export an auditable lifecycle?" | Directly matches the registry's demonstrated invariants; does not require owning ADS-B data. |
| 2 | Research/UAV test-range operators | "Can we qualify a receiver set and attach provenance to observations?" | Clock/site qualification is a real MLAT blocker and can be sold as an evidence service. |
| 3 | Aviation-data startups / DePIN projects | "Can we show lifecycle provenance alongside data feeds?" | Adjacent businesses already sell provenance-adjacent data services, but rights and scale are unresolved. |
| 4 | Regulators / ATC | "Can we trust surveillance inputs?" | Not a near-term market; certified institutional systems dominate. Avoid safety claims. |

## Money: honest horizons

### Now (0–6 months): no product revenue; grants and validation funding

Realistic funding is non-dilutive: CKB Spark (`~$1,000`, up to `~$2,000` with
justification) and Community Fund DAO review support. The credible Registry V2
ask remains **$5,765** ($5,000 fixed-scope review + $765 developer validation),
with an expanded **$7,670** ceiling if a current quote and a fix-verification
pass are secured first. See
[the review RFP](../funding/registry-v2-review-rfp-2026-11-29.md).

### Near term (6–18 months): services, not a data product

| Path | What is sold | Speculative price anchor | Confidence |
|---|---|---|---|
| Paid validation / implementation | Inventory migration, owner onboarding, wallet rehearsal, directory export, consent/privacy setup, evidence pack | `~$1k–$5k` single network; `~$5k–$15k` multi-network if pilot thresholds pass | Low–medium |
| Receiver onboarding + clock/site qualification | Per-receiver configuration, clock-source evidence, timing uncertainty, geometry checks, verifiable evidence bundle | NIST time/frequency anchors: `~$1,500` initial + `~$501/mo`; general lab calibration `~$100–$600` | Medium for anchor, low for direct analog |
| Managed directory / operator console | Coordinator-facing subscription for registry lifecycle, exports, and receiver status | No direct anchor; inferred from SaaS/API patterns | Low |

These prices are **hypotheses**, not observed market prices for this exact
work. Charge only after a design partner signs a scoped statement of work.

### Long term (18–36 months): conditional platform paths

| Path | Condition | Risk |
|---|---|---|
| Provenance-tagged data/API licensing | Signed data rights, real operator consent, mainnet/audit decision, SLA, and a buyer who values lifecycle provenance | Incumbents have 10,000–58,000 receivers and established enterprise sales; this project has none. |
| Commercial SDK/support | New proprietary component, hosted indexer/support, and external developers; MIT code cannot be retroactively restricted | SDK is unpublished; no developer demand shown. |
| Generalized physical-infrastructure registry V3 | New contract version and deployment, cross-language corpus, review, and a vertical partner | V2 evidence does not carry over; `mode-s` constraint is invalid for other verticals. |

Public API anchors for context only: ADS-B Exchange `~$10/mo` for 10k
non-commercial requests; FR24 `~$9 / $90 / $900 per month` API tiers;
FlightAware AeroAPI `~$100 / $1,000` monthly minimums. These price **flight
data**, not receiver-lifecycle provenance, and must not be copied as a price for
this project.

## What must be true before charging money

1. **Legal and data rights:** written permission for capture, processing,
   retention, publication, redistribution, receiver-coordinate handling, and CKB
   identity registration. Third-party network terms do not grant rights to their
   data.
2. **Operator agreements:** modeled on [ADS-B Exchange sponsored receiver
   terms](https://adsbexchange.com/sponsored-receiver-terms-of-use/) and
   [OpenSky terms](https://opensky-network.org/about/terms-of-use), covering
   consent, status declarations, equipment duties, termination, and what may be
   published.
3. **Privacy:** aircraft identifiers can be indirect personal data; see the
   [2025 Swedish DPA decision on Flightradar24](https://www.edpb.europa.eu/system/files/2025-08/se-2025-06-decision-public_0.pdf).
   Avoid safety and surveillance claims.
4. **Validation:** at least four physically synchronized receivers, qualified
   clocks, surveyed positions, raw captures, and independent truth data before
   any accuracy claim.
5. **Operations:** published SDK, public deployment, TLS, monitoring, backup,
   restore, rollback, and support ownership before any recurring fee.
6. **Claim boundary:** every commercial artifact must say "authorized registry
   state", not "verified receiver truth".

## What success looks like

### 12-month success state

- Independent fixed-scope review published with unresolved critical/high = 0,
  bound to the exact deployed binary hashes.
- Funded browser-wallet create → update → transfer → revoke evidence with
  real transaction hashes and no fake-signer claims.
- Public green CI for the final release commit; npm package installable with
  provenance; release gates no longer blocked on artifacts that cannot be
  regenerated.
- One signed design-partner discovery, at least 10 operator/coordinator
  conversations, and at least 3 written statements of a concrete problem that
  a central database or Wingbits/OpenSky/FR24 does not solve.
- A four-receiver synchronized field harness run with surveyed geometry,
  qualified clocks, raw captures, and independent truth data. The output may be
  a bounded diagnostic, not an ATC claim.

### 24–36 month successful end state

The project becomes a **small provenance and qualification service for
independent receiver networks**, not a flight-tracking giant:

- A neutral lifecycle record is the shared source of truth for a consortium of
  mutually distrusting operators.
- Coordinator dashboards export authoritative receiver ownership/status history
  and provenance-tagged observation bundles.
- Receiver onboarding and clock/site qualification are repeatable paid services
  with signed evidence artifacts.
- A published SDK and hosted indexer let integrators consume the lifecycle
  without running CKB infrastructure.
- Optional provenance metadata is licensed alongside, never in place of,
  properly licensed flight data.
- All claims remain bounded: research/data operations, not safety-critical ATC.

### Kill or pivot criteria

- No coordinator will sign a paid discovery or provide written problem
  statement after 10 conversations.
- Four qualified synchronized feeds cannot be obtained with written consent.
- Users say a spreadsheet or central database is sufficient.
- Review cannot reach unresolved critical/high = 0 without a protocol redesign.
- Legal/data-rights review blocks publication or licensing of the evidence
  artifacts.

## Recommended next 90 days

1. Obtain the fixed-scope review quote and submit the $5,765 DAO ask; do not
   call it an audit.
2. Run the precommitted pilot recruitment protocol: 10 conversations, 3
   written problem statements, 1 paid or signed design partner.
3. Complete the four-receiver synchronized harness run with truth data and
   publish bounded results even if accuracy is poor.
4. Package the existing evidence into a coordinator-facing "receiver lifecycle
   dossier" and test whether anyone will pay for it.
5. Re-decide monetization only after steps 2–4. Do not build a generalized V3
   contract before a vertical buyer exists.

## Sources

- [OpenSky MLAT feed](https://opensky-network.org/feed/mlat) — MLAT requirements; high confidence.
- [NDSS Trust the Crowd](https://www.ndss-symposium.org/ndss-paper/trust-the-crowd-wireless-witnessing-to-detect-attacks-on-ads-b-based-air-traffic-surveillance/) — sensor trust research; high confidence.
- [EUROCONTROL ADS-B](https://www.eurocontrol.int/service/automatic-dependent-surveillance-broadcast) and [EASA/IATA GNSS statement](https://www.easa.europa.eu/en/newsroom-and-events/press-releases/easa-partners-iata-counter-aviation-safety-threat-gnss-spoofing) — safety boundary; high confidence.
- [ADS-B Exchange data products](https://www.adsbexchange.com/data-products/), [FlightAware AeroAPI](https://flightaware.com/commercial/aeroapi/), [FR24 API tiers](https://fr24api.flightradar24.com/docs/credit-overview), [OpenSky terms](https://opensky-network.org/about/terms-of-use) — monetization and licensing; high confidence.
- [Wingbits funding](https://wingbits.com/blog/wingbits-raises-5.6m-to-revolutionize-flight-tracking) and [hardware program](https://docs.wingbits.com/project/wingbits-approved-hardware-program.md) — adjacent crypto-native competitor; high confidence.
- [NIST calibration pricing](https://shop.nist.gov/ccrz__ProductDetails?sku=76216C) — qualification-price analog; medium confidence.
- Repository evidence: `PILOT_READINESS.md`, `EVIDENCE.md`, `CONTEXT.md`, `docs/mlat/data-source-evaluation.md`, `docs/mlat/locards-suitability-audit.md` — local claim boundaries; high confidence.
