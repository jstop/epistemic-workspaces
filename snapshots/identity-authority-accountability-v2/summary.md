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

### Conceded (acknowledged limitations)
- [rebutting] The web PKI analogy may not carry over. Browsers can distrust a CA cheaply because CAs are interchangeable for domain validation. Identity issuers such as governments, and holders of biometric uniqueness registries, are not interchangeable: no one can credibly 'distrust' a state passport authority, and exiting a uniqueness registry can mean losing one's personhood credential. So the cheap exit and real consequences the thesis calls for may be unavailable exactly where concentration is greatest. *(on: Web PKI transparency and CA distrust show recorded, challengeable authority can be disciplined)*
  - *Conceded:* Conceded, and it is the most important finding. Accountability tools work on interchangeable issuers, but the largest concentrations of assurance authority are states and uniqueness registries, which are not interchangeable. A relying party can discount or reject a state's credentials, but a holder cannot exit their state, and leaving a personhood registry can mean losing personhood. So "cheap exit and real consequences" holds for private and voluntary issuers, and fails exactly where concentration is greatest. The thesis must say so. For sovereign issuers, the remaining levers are minimization (selective disclosure, so the state sees less) and relying-party discounting, not exit.

### Answered (rebutted)
- ~~Some assurance may not need a single believed observer. Examples: aggregated social-graph vouching, costly signals that build up over time (stake, account age), and zero-knowledge proofs over physical documents. These spread "belief" so widely that no identifiable authority is left. That would make "ineliminable" too strong, and the authority would effectively dissolve rather than be minimized.~~ — None of the three examples removes the observer. (1) Social-graph vouching: each voucher is an observer who is believed, so this is fragmentation, the thesis's own prescription, not dissolution. (2) Costly signals such as stake or account age prove that something was spent or that time passed. They don't bind a key to any fact about a person, so they aren't assurance in this sense. They resist Sybils economically without saying who anyone is. (3) Zero-knowledge proofs over physical documents (e.g., proving facts from a passport chip) still rest on the state's signature on that document. The authority stays fully present; it just goes offline and private. ZK improves privacy, not the trust structure.
- ~~Splitting assurance across many issuers can backfire. It adds many weak points (low-quality issuers that are easy to compromise). It can also let users shop for the most lenient issuer, and it makes uniqueness much harder to guarantee, because spotting duplicates across separate issuers needs some shared registry and so pulls back toward centralization.~~ — Each failure mode has a known counter that keeps fragmentation net-positive. Weak issuers: a compromised narrow issuer can only forge the narrow facts it attests, which bounds the damage, whereas a compromised central registry exposes everyone. Shopping for lenient issuers: relying parties set floors (minimum assurance level plus curated issuer lists), so lenient issuers simply don't count where it matters. Uniqueness: a cross-issuer dedup registry is needed, but it can be threshold-operated and hold only per-context nullifiers that no single party can read (CanDID, threshold-vOPRF designs). That is a bounded, accountable concentration, which is exactly what the thesis permits.

## Assumptions

- key-control is-adequate-proxy-for identifier-continuity [explicit] — **UNSUPPORTED**
- relying-parties will-accept fragmented-multi-issuer-assurance [explicit] — **UNSUPPORTED**
- accountability-mechanisms can-impose real-consequences-on-powerful-issuers [explicit] — **UNSUPPORTED**

## Unresolved Issues

- **ERROR** (defeated_premise): Argument 'Identifiers can be authority-free; assurance authority is ineliminable but can be fragmented and disciplined; therefore design should do exactly that' relies on defeated premise 8dd8d056c59c
- **HIGH RISK:** HIGH RISK: 'assurance-authority cannot-be-eliminated-only minimized-and-made-accountable' at 72% confidence with 1 supporting arguments, 0 evidence, and 1 downstream dependents

## ⚠ Conjunction Warning

The thesis rests on a **independent** argument over **4 all-required premises**. Their **product (premises only, before objections) = 2%** — gated by the two weakest links: 'recorded-challengeable-exitable-authority constrains abuse-of-residual-assurance-concentration' (15%) and 'assurance-authority cannot-be-eliminated-only minimized-and-made-accountable' (40%) — not the average of 44%. (See the advisory derived estimate below for the figure after objections.)

## Confidence Assessment

- **Thesis confidence (of record):** 72%
- **Derived estimate (advisory, experimental):** 0% — propagated bottom-up (support × objections); a diagnostic, not authoritative
- **Average argument strength:** 72%
- **Claims with support:** 6/9
- **Active defeaters:** 0
- **Conceded defeaters:** 1
- **Overall status:** defeated
- **Evidence provenance:** 0 recorded, 4 **asserted (unverified)**