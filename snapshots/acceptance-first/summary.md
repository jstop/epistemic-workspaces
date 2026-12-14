# A voluntary digital jurisdiction's identity-assurance strength is determined by its acceptance, not by its liability or adjudication mechanisms: states get acceptance by legal mandate, while a voluntary jurisdiction must earn it. Acceptance must be bootstrapped first inside the jurisdiction, with members acting as each other's relying parties so acceptance comes from membership itself, and then earned from outside relying parties through a public track record of liability and fair dispute resolution built inside that closed loop. Because acceptance is the bottleneck, pooling acceptance across compatible networks is worth more than any single network improving its assurance.

**Thesis:** voluntary-digital-jurisdiction-identity-assurance is-determined-by relying-party-acceptance
**Confidence:** 62% | **ATMS:** defeated

## Supporting Arguments

### Acceptance-first account best explains voluntary jurisdiction assurance and strategy
*Pattern: abduction | Confidence: 58%*

- **Claim:** state-identity-credentials obtain-acceptance-via legal-mandate (85%)
  - States secure acceptance of their identity credentials largely by legal mandate (KYC rules, statutes requiring acceptance of national IDs), whereas a voluntary jurisdiction has no such lever and must earn acceptance.
- **Claim:** practical-assurance-value is-bounded-by relying-party-acceptance-not-liability-or-adjudication (60%)
  - A credential with strong liability and adjudication backing but no relying parties delivers no usable assurance; liability/adjudication matter only insofar as they induce acceptance.
- **Claim:** internal-mutual-reliance can-bootstrap initial-acceptance (60%)
  - Members acting as each other's relying parties create a closed loop where acceptance comes from membership itself, solving the cold-start problem.
- **Claim:** public-track-record-of-liability-and-fair-disputes earns external-relying-party-acceptance (55%)
  - Outside relying parties will accept credentials once a visible history of honored liability and fair dispute resolution, generated within the closed loop, demonstrates reliability.
- **Claim:** pooling-acceptance-across-compatible-networks yields-more-value-than single-network-assurance-improvement (55%)
  - If acceptance is the binding constraint, federating/mutual recognition across compatible networks increases usable assurance more than raising one network's technical or procedural assurance level.

- **Objection [ACTIVE]:** This conflates assurance strength (how confident one can be that an identity binding is correct) with assurance utility (how widely it can be used). A credential can be highly reliable but rarely accepted. Also, liability and adjudication are what the thesis says earns acceptance, so they are not separate from acceptance. They are part of what produces it, which undercuts the "not by liability" framing.

## Known Objections

### Unresolved
- [undermining] A closed-loop track record may not be credible to outsiders. Members have aligned incentives, low stakes and possible collusion, so outsiders may discount self-generated dispute records unless an independent party audits them. *(on: Closed-loop activity generates a public record that outsiders can rely on)*
- [undercutting] Pooling can cause a race to the bottom. Under mutual recognition, relying parties inherit the weakest member's assurance, and one network's failure can damage the reputation of the whole pool. Payment-network analogies hold only because there are strong central rule-setters and chargeback systems, and those are exactly the liability and adjudication mechanisms the thesis plays down. *(on: If acceptance is the bottleneck, pooling acceptance beats assurance upgrades)*
- [rebutting] This conflates assurance strength (how confident one can be that an identity binding is correct) with assurance utility (how widely it can be used). A credential can be highly reliable but rarely accepted. Also, liability and adjudication are what the thesis says earns acceptance, so they are not separate from acceptance. They are part of what produces it, which undercuts the "not by liability" framing. *(on: Acceptance-first account best explains voluntary jurisdiction assurance and strategy)*

## Assumptions

- relying-parties make-acceptance-decisions-based-on observable-track-record-and-recourse [explicit] — **UNSUPPORTED**
- compatible-voluntary-networks have-sufficiently-aligned assurance-standards-for-mutual-recognition [explicit] — **UNSUPPORTED**
- internal-membership is-large-and-diverse-enough-to generate-meaningful-track-record [explicit] — **UNSUPPORTED**

## Unresolved Issues

- **ERROR** (defeated_premise): Argument 'Acceptance-first account best explains voluntary jurisdiction assurance and strategy' relies on defeated premise f61b3c376312
- **ERROR** (defeated_premise): Argument 'Acceptance-first account best explains voluntary jurisdiction assurance and strategy' relies on defeated premise f787be77ba09

## What Would Change My Mind

- If a closed-loop track record may not be credible to outsiders. members have aligned incentives, low stakes and possible collusion, so outsiders may discount self-generated dispute records unless an independent party audits them.
- If pooling can cause a race to the bottom. under mutual recognition, relying parties inherit the weakest member's assurance, and one network's failure can damage the reputation of the whole pool. payment-network analogies hold only because there are strong central rule-setters and chargeback systems, and those are exactly the liability and adjudication mechanisms the thesis plays down.
- If this conflates assurance strength (how confident one can be that an identity binding is correct) with assurance utility (how widely it can be used). a credential can be highly reliable but rarely accepted. also, liability and adjudication are what the thesis says earns acceptance, so they are not separate from acceptance. they are part of what produces it, which undercuts the "not by liability" framing.

## ⚠ Conjunction Warning

The thesis rests on a **independent** argument over **5 all-required premises**. Their **product (premises only, before objections) = 0%** — gated by the two weakest links: 'public-track-record-of-liability-and-fair-disputes earns external-relying-party-acceptance' (12%) and 'pooling-acceptance-across-compatible-networks yields-more-value-than single-network-assurance-improvement' (12%) — not the average of 34%. (See the advisory derived estimate below for the figure after objections.)

## Confidence Assessment

- **Thesis confidence (of record):** 62%
- **Derived estimate (advisory, experimental):** 0% — propagated bottom-up (support × objections); a diagnostic, not authoritative
- **Average argument strength:** 61%
- **Claims with support:** 6/9
- **Active defeaters:** 3
- **Overall status:** defeated
- **Evidence provenance:** 0 recorded, 4 **asserted (unverified)**