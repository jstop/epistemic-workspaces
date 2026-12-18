# Identity assurance for DID-based systems should be globally legible but not globally issued: shared global standards for expressing and verifying assurance claims, no global issuing authority or global uniqueness registry. Uniqueness is enforced only per context, accepting that contexts relying on multiple issuers need cross-issuer deduplication within that context. Relying parties delegate issuer trust to curated trust lists, and the system must keep those curators plural, replaceable and auditable so issuance and curation cannot consolidate into a de facto global authority.

**Thesis:** did-identity-assurance should-be globally-legible-not-globally-issued
**Confidence:** 70% | **ATMS:** accepted

## Supporting Arguments

### Legible-not-issued design gets interoperability while avoiding central authority risks
*Pattern: abduction | Confidence: 65%*

- **Claim:** shared-assurance-standards enable cross-issuer-interoperable-verification (80%)
  - Common vocabularies for assurance levels, credential formats and verification procedures let any relying party interpret and verify claims from any conformant issuer without bilateral agreements.
- **Claim:** global-issuer-or-uniqueness-registry creates unacceptable-concentration-and-surveillance-risk (75%)
  - A single global issuer or uniqueness registry is a single point of failure, coercion, exclusion and cross-context correlation, undermining the self-sovereign goals of DIDs.
- **Claim:** per-context-uniqueness suffices-for most-sybil-resistance-needs (65%)
  - Most uniqueness requirements (one vote per election, one benefit claim per program) are context-scoped; enforcing uniqueness per context, with within-context cross-issuer deduplication, meets those needs while limiting cross-context linkability.
- **Claim:** plural-replaceable-auditable-trust-list-curators prevent de-facto-global-authority (55%)
  - If relying parties can choose among and switch between multiple trust list curators, and curator decisions are transparent and auditable, curation power stays contestable rather than consolidating.

## Known Objections

### Answered (rebutted)
- ~~Regress: whoever decides which curators count among the n becomes the real authority. In CT, Chrome itself decides which log operators are "recognized," so operator diversity is enforced, but membership in the set is centrally controlled by the software vendor. The k-of-n rule moves the concentration up one level; it doesn't remove it.~~ — Correct about CT, where the browser vendor both enforces the rule and keeps the operator list. The regress can be broken by separating those roles. (1) Self-governed membership: curators are admitted or removed only by a k-of-n vote of existing curators, recorded in the same append-only log, so no single party controls the set. (2) Forkability: the curator set is just a signed, published list, and issuers don't depend on it, so any verifier vendor or community can ship a different set without credentials becoming invalid. That makes exit cheap and capture contestable. Residual cost conceded: the initial curator set has to be chosen by someone, and whoever ships the default verifier software keeps soft power through defaults. This mechanism is an untested design, unlike CT, which is deployed.
- ~~Nullifiers only deduplicate within a single issuer's credential space. Cross-issuer deduplication requires a shared matching basis (e.g., biometrics or a common identifier), which recreates a context-level uniqueness registry and the linkability risks the thesis seeks to avoid; across many contexts this may converge on a global registry in practice.~~ — Partly right, but the harm it names doesn't follow. Cross-issuer dedup does need a shared matching basis: issuers must certify a common canonical attribute, and a dedup table must exist. That registry need not be readable or linkable, though. CanDID keeps the dedup attribute secret-shared across a committee. The 2026 Proof-of-Uniqueness design runs a threshold vOPRF over the issuer-certified identifier, so the registry holds only nullifiers no single operator can reverse. Deriving nullifiers per scope means even a registry spanning many contexts can't link one person's activity across them. Residual cost conceded: the committee or threshold operators are a concentration point, and the scheme needs issuers to agree on a canonical identifier.
- ~~The Web PKI analogy cuts both ways: despite many CAs and transparency logs, trust curation consolidated into a few root programs due to network effects and defaults. "Must keep curators plural" states a goal with no enforcement mechanism; market dynamics likely produce a de facto dominant curator anyway.~~ — The claim that there is no enforcement mechanism is false. eIDAS enforces curator plurality by law: each member state must run its own signed trusted list, and the Commission only aggregates them and disclaims their content. Even in the market-driven Web PKI, concentration stopped at about four independent root programs. Their decisions visibly diverge (Microsoft trusts government super-CAs the others reject), and Mozilla's process is public. That is an oligopoly, but a contestable one, not a single authority. Residual cost conceded: legal mandates need a sovereign to impose them. A non-state system has to build plurality into its protocol, for example by requiring that relying-party software accept several curators. Otherwise the market tends toward a few.

## Assumptions

- relying-parties will-actually-exercise choice-among-trust-list-curators [explicit] — **UNSUPPORTED**
- global-standards-bodies remain-neutral-and-not become-de-facto-gatekeepers [explicit] — **UNSUPPORTED**
- applications-needing-global-uniqueness are rare-or-addressable-by-context-federation [explicit] — **UNSUPPORTED**

## Unresolved Issues

- **HIGH RISK:** HIGH RISK: 'per-context-uniqueness suffices-for most-sybil-resistance-needs' at 65% confidence with 1 supporting arguments, 0 evidence, and 1 downstream dependents

## ⚠ Conjunction Warning

The thesis rests on a **independent** argument over **4 all-required premises**. Their **product (premises only, before objections) = 11%** — gated by the two weakest links: 'per-context-uniqueness suffices-for most-sybil-resistance-needs' (45%) and 'global-issuer-or-uniqueness-registry creates unacceptable-concentration-and-surveillance-risk' (49%) — not the average of 60%. (See the advisory derived estimate below for the figure after objections.)

## Confidence Assessment

- **Thesis confidence (of record):** 70%
- **Derived estimate (advisory, experimental):** 64% — propagated bottom-up (support × objections); a diagnostic, not authoritative
- **Average argument strength:** 70%
- **Claims with support:** 7/10
- **Active defeaters:** 0
- **Overall status:** accepted
- **Evidence provenance:** 6 recorded, 1 **asserted (unverified)**