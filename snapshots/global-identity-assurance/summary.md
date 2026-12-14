# Identity assurance for DID-based systems should be globally legible but not globally issued: there should be shared global standards for expressing and verifying assurance claims (levels, credential formats, issuer vetting disclosure), but no single global issuing authority or global one-person-one-identity registry; instead many independent issuers vouch for identities and each relying party chooses which issuers it trusts for which purposes.

**Thesis:** did-identity-assurance should-be globally-legible-not-globally-issued
**Confidence:** 72% | **ATMS:** defeated

## Supporting Arguments

### Legible-not-issued best balances interoperability against centralization and privacy risks
*Pattern: abduction | Confidence: 70%*

- **Claim:** shared-assurance-standards enable cross-issuer-interoperability (82%)
  - Common vocabularies for assurance levels, credential formats, and issuer-vetting disclosures let relying parties interpret and verify credentials from issuers they have never directly integrated with.
- **Claim:** global-issuing-authority creates single-point-of-failure-and-capture (80%)
  - A single global issuer or registry concentrates breach risk, political capture risk, exclusion risk (denial of identity), and censorship leverage.
- **Claim:** global-one-person-one-identity-registry threatens privacy-and-unlinkability (75%)
  - A global uniqueness registry requires a global correlatable identifier or biometric index, enabling cross-context tracking and undermining the pairwise/selective-disclosure privacy goals of DID systems.
- **Claim:** relying-party-trust-selection better-matches context-specific-risk-needs (73%)
  - Different purposes (banking KYC, forum moderation, age checks, voting) need different assurance; letting each relying party choose trusted issuers per purpose fits risk better than one-size-fits-all global issuance.
- **Claim:** plural-issuer-ecosystem is-feasible-and-sufficient-for most-assurance-needs (62%)
  - Many independent issuers (governments, banks, employers, universities, communities) can collectively provide adequate assurance without central coordination of issuance.

- **Objection [ACTIVE]:** Without global uniqueness, a person can collect credentials from many independent issuers and present as multiple people. This Sybil attack breaks use cases like one-person-one-vote governance, fair airdrops, or global aid distribution. Plural issuance may also drift into de facto centralization, with a few dominant issuers (big platforms or a handful of states) trusted by everyone and no real accountability.

## Known Objections

### Unresolved
- [rebutting] Without global uniqueness, a person can collect credentials from many independent issuers and present as multiple people. This Sybil attack breaks use cases like one-person-one-vote governance, fair airdrops, or global aid distribution. Plural issuance may also drift into de facto centralization, with a few dominant issuers (big platforms or a handful of states) trusted by everyone and no real accountability. *(on: Legible-not-issued best balances interoperability against centralization and privacy risks)*
- [undercutting] The Web PKI analogy is weak. CAs vouch for domain control, not persons, and the system has had repeated CA compromises and mis-issuance. Its trust decisions are really made by a few browser vendors, not by each relying party. That suggests plural-issuer models end up with oligopolistic trust curation rather than real relying-party choice. *(on: Web PKI and eIDAS analogies show plural issuance can work at scale)*

## Assumptions

- relying-parties have-capacity-to evaluate-issuer-trustworthiness [explicit] — **UNSUPPORTED**
- sybil-resistance-needs can-be-met-without global-uniqueness-registry [explicit] — **UNSUPPORTED**
- global-standards-bodies remain neutral-and-not-de-facto-issuers [explicit] — **UNSUPPORTED**

## Unresolved Issues

- **ERROR** (defeated_premise): Argument 'Legible-not-issued best balances interoperability against centralization and privacy risks' relies on defeated premise 860841f40daa

## What Would Change My Mind

- If without global uniqueness, a person can collect credentials from many independent issuers and present as multiple people. this sybil attack breaks use cases like one-person-one-vote governance, fair airdrops, or global aid distribution. plural issuance may also drift into de facto centralization, with a few dominant issuers (big platforms or a handful of states) trusted by everyone and no real accountability.
- If the web pki analogy is weak. cas vouch for domain control, not persons, and the system has had repeated ca compromises and mis-issuance. its trust decisions are really made by a few browser vendors, not by each relying party. that suggests plural-issuer models end up with oligopolistic trust curation rather than real relying-party choice.

## ⚠ Conjunction Warning

The thesis rests on a **independent** argument over **5 all-required premises**. Their **product (premises only, before objections) = 2%** — gated by the two weakest links: 'plural-issuer-ecosystem is-feasible-and-sufficient-for most-assurance-needs' (17%) and 'global-issuing-authority creates single-point-of-failure-and-capture' (50%) — not the average of 52%. (See the advisory derived estimate below for the figure after objections.)

## Confidence Assessment

- **Thesis confidence (of record):** 72%
- **Derived estimate (advisory, experimental):** 0% — propagated bottom-up (support × objections); a diagnostic, not authoritative
- **Average argument strength:** 68%
- **Claims with support:** 6/9
- **Active defeaters:** 2
- **Overall status:** defeated
- **Evidence provenance:** 0 recorded, 4 **asserted (unverified)**