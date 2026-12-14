# Identifiers can be authority-free (self-certifying keys prove continuity of control with no one vouching), but identity assurance — binding an identifier to real-world facts such as personhood, uniqueness or attributes — always requires a party who observed those facts and is believed. That assurance authority cannot be eliminated, only minimized and made accountable. So decentralized identity design should keep identifiers authority-free, minimize and fragment assurance authority, and make whatever concentration remains recorded, challengeable with real consequences, and cheap to exit.

**Thesis:** decentralized-identity-design should-adopt authority-free-identifiers-with-minimized-accountable-assurance
**Confidence:** 72% | **ATMS:** defeated

## Supporting Arguments

### Identifiers can be authority-free; assurance authority is ineliminable but can be fragmented and disciplined; therefore design should do exactly that
*Pattern: modus_ponens | Confidence: 70%*

- **Claim:** self-certifying-identifiers prove continuity-of-control-without-authority (88%)
  - An identifier derived from a public key (or key-event log inception) can be verified by anyone via signatures alone; no third party needs to vouch that the current controller is the same as the original controller.
- **Claim:** assurance-authority cannot-be-eliminated-only minimized-and-made-accountable (72%)
  - Since assurance needs a believed observer, the design space is over how much authority each observer holds, how it is distributed, and how it is held to account — not over whether it exists.
- **Claim:** fragmented-assurance-authority reduces capture-surveillance-and-single-point-failure-risk (70%)
  - Splitting assurance across many issuers, each attesting only narrow facts (selective disclosure), limits the damage any one compromised or coercive authority can do and limits correlation.
- **Claim:** recorded-challengeable-exitable-authority constrains abuse-of-residual-assurance-concentration (65%)
  - Transparency logs make misissuance detectable; challenge mechanisms with real consequences (distrust, slashing, liability) deter it; cheap exit (portable identifiers, issuer substitution) keeps authorities disciplined by competition.

## Known Objections

### Unresolved
- [rebutting] The web PKI analogy may not carry over. Browsers can distrust a CA cheaply because CAs are interchangeable for domain validation. Identity issuers such as governments, and holders of biometric uniqueness registries, are not interchangeable: no one can credibly 'distrust' a state passport authority, and exiting a uniqueness registry can mean losing one's personhood credential. So the cheap exit and real consequences the thesis calls for may be unavailable exactly where concentration is greatest. *(on: Web PKI transparency and CA distrust show recorded, challengeable authority can be disciplined)*
- [rebutting] Splitting assurance across many issuers can backfire. It adds many weak points (low-quality issuers that are easy to compromise). It can also let users shop for the most lenient issuer, and it makes uniqueness much harder to guarantee, because spotting duplicates across separate issuers needs some shared registry and so pulls back toward centralization. *(on: Concentration causes breach/creep harms, so fragmentation reduces them)*
- [undercutting] Some assurance may not need a single believed observer. Examples: aggregated social-graph vouching, costly signals that build up over time (stake, account age), and zero-knowledge proofs over physical documents. These spread "belief" so widely that no identifiable authority is left. That would make "ineliminable" too strong, and the authority would effectively dissolve rather than be minimized. *(on: If assurance requires a believed observer, the observer's authority is ineliminable; only its scope and accountability can vary)*

## Assumptions

- key-control is-adequate-proxy-for identifier-continuity [explicit] — **UNSUPPORTED**
- relying-parties will-accept fragmented-multi-issuer-assurance [explicit] — **UNSUPPORTED**
- accountability-mechanisms can-impose real-consequences-on-powerful-issuers [explicit] — **UNSUPPORTED**

## Unresolved Issues

- **ERROR** (defeated_premise): Argument 'Identifiers can be authority-free; assurance authority is ineliminable but can be fragmented and disciplined; therefore design should do exactly that' relies on defeated premise e88a387e6beb
- **ERROR** (defeated_premise): Argument 'Identifiers can be authority-free; assurance authority is ineliminable but can be fragmented and disciplined; therefore design should do exactly that' relies on defeated premise 5276c862c641
- **ERROR** (defeated_premise): Argument 'Identifiers can be authority-free; assurance authority is ineliminable but can be fragmented and disciplined; therefore design should do exactly that' relies on defeated premise 8dd8d056c59c
- **HIGH RISK:** HIGH RISK: 'assurance-authority cannot-be-eliminated-only minimized-and-made-accountable' at 72% confidence with 1 supporting arguments, 0 evidence, and 1 downstream dependents

## What Would Change My Mind

- If the web pki analogy may not carry over. browsers can distrust a ca cheaply because cas are interchangeable for domain validation. identity issuers such as governments, and holders of biometric uniqueness registries, are not interchangeable: no one can credibly 'distrust' a state passport authority, and exiting a uniqueness registry can mean losing one's personhood credential. so the cheap exit and real consequences the thesis calls for may be unavailable exactly where concentration is greatest.
- If splitting assurance across many issuers can backfire. it adds many weak points (low-quality issuers that are easy to compromise). it can also let users shop for the most lenient issuer, and it makes uniqueness much harder to guarantee, because spotting duplicates across separate issuers needs some shared registry and so pulls back toward centralization.
- If some assurance may not need a single believed observer. examples: aggregated social-graph vouching, costly signals that build up over time (stake, account age), and zero-knowledge proofs over physical documents. these spread "belief" so widely that no identifiable authority is left. that would make "ineliminable" too strong, and the authority would effectively dissolve rather than be minimized.

## ⚠ Conjunction Warning

The thesis rests on a **independent** argument over **4 all-required premises**. Their **product (premises only, before objections) = 0%** — gated by the two weakest links: 'assurance-authority cannot-be-eliminated-only minimized-and-made-accountable' (12%) and 'fragmented-assurance-authority reduces capture-surveillance-and-single-point-failure-risk' (15%) — not the average of 28%. (See the advisory derived estimate below for the figure after objections.)

## Confidence Assessment

- **Thesis confidence (of record):** 72%
- **Derived estimate (advisory, experimental):** 0% — propagated bottom-up (support × objections); a diagnostic, not authoritative
- **Average argument strength:** 72%
- **Claims with support:** 6/9
- **Active defeaters:** 3
- **Overall status:** defeated
- **Evidence provenance:** 0 recorded, 4 **asserted (unverified)**