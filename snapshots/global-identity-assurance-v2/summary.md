# Identity assurance for DID-based systems should be globally legible but not globally issued: shared global standards for expressing and verifying assurance claims, no global issuing authority or global uniqueness registry. Uniqueness is enforced only per context, accepting that contexts relying on multiple issuers need cross-issuer deduplication within that context. Relying parties delegate issuer trust to curated trust lists, and the system must keep those curators plural, replaceable and auditable so issuance and curation cannot consolidate into a de facto global authority.

**Thesis:** did-identity-assurance should-be globally-legible-not-globally-issued
**Confidence:** 70% | **ATMS:** defeated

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

### Unresolved
- [undercutting] Nullifiers only deduplicate within a single issuer's credential space. Cross-issuer deduplication requires a shared matching basis (e.g., biometrics or a common identifier), which recreates a context-level uniqueness registry and the linkability risks the thesis seeks to avoid; across many contexts this may converge on a global registry in practice. *(on: If within-context cross-issuer dedup is feasible, per-context uniqueness meets sybil needs)*
- [rebutting] The Web PKI analogy cuts both ways: despite many CAs and transparency logs, trust curation consolidated into a few root programs due to network effects and defaults. "Must keep curators plural" states a goal with no enforcement mechanism; market dynamics likely produce a de facto dominant curator anyway. *(on: Web PKI shows curation concentrates unless actively kept plural and auditable)*

## Assumptions

- relying-parties will-actually-exercise choice-among-trust-list-curators [explicit] — **UNSUPPORTED**
- global-standards-bodies remain-neutral-and-not become-de-facto-gatekeepers [explicit] — **UNSUPPORTED**
- applications-needing-global-uniqueness are rare-or-addressable-by-context-federation [explicit] — **UNSUPPORTED**

## Unresolved Issues

- **ERROR** (defeated_premise): Argument 'Legible-not-issued design gets interoperability while avoiding central authority risks' relies on defeated premise 8a6d165d7a9a
- **ERROR** (defeated_premise): Argument 'Legible-not-issued design gets interoperability while avoiding central authority risks' relies on defeated premise 2157520b3892
- **HIGH RISK:** HIGH RISK: 'per-context-uniqueness suffices-for most-sybil-resistance-needs' at 65% confidence with 1 supporting arguments, 0 evidence, and 1 downstream dependents

## What Would Change My Mind

- If nullifiers only deduplicate within a single issuer's credential space. cross-issuer deduplication requires a shared matching basis (e.g., biometrics or a common identifier), which recreates a context-level uniqueness registry and the linkability risks the thesis seeks to avoid; across many contexts this may converge on a global registry in practice.
- If the web pki analogy cuts both ways: despite many cas and transparency logs, trust curation consolidated into a few root programs due to network effects and defaults. "must keep curators plural" states a goal with no enforcement mechanism; market dynamics likely produce a de facto dominant curator anyway.

## ⚠ Conjunction Warning

The thesis rests on a **independent** argument over **4 all-required premises**. Their **product (premises only, before objections) = 0%** — gated by the two weakest links: 'per-context-uniqueness suffices-for most-sybil-resistance-needs' (8%) and 'plural-replaceable-auditable-trust-list-curators prevent de-facto-global-authority' (13%) — not the average of 32%. (See the advisory derived estimate below for the figure after objections.)

## Confidence Assessment

- **Thesis confidence (of record):** 70%
- **Derived estimate (advisory, experimental):** 0% — propagated bottom-up (support × objections); a diagnostic, not authoritative
- **Average argument strength:** 64%
- **Claims with support:** 6/9
- **Active defeaters:** 2
- **Overall status:** defeated
- **Evidence provenance:** 0 recorded, 4 **asserted (unverified)**