# A voluntary digital jurisdiction can make its identity-assurance liability enforceable without relying on state sovereignty for routine cases: registrars post collateral that is forfeited automatically when a private dispute process finds a failed vouch, failures are recorded publicly and cost registrars their standing and membership, and the state serves only as a last-resort backstop for criminal fraud and losses exceeding posted collateral — so the jurisdiction's assurance strength scales with collateral and reputation, not with sovereign power.

**Thesis:** voluntary-digital-jurisdiction can-enforce-without-sovereignty identity-assurance-liability
**Confidence:** 60% | **ATMS:** defeated

## Supporting Arguments

### Automatic forfeiture + credible adjudication + reputational exclusion + narrow backstop yield sovereignty-light enforcement
*Pattern: causal | Confidence: 60%*

- **Claim:** pre-posted-collateral enables self-executing-compensation (75%)
  - Because collateral is held in escrow (or smart contract) before any failure, forfeiture on an adverse finding needs no court order or asset seizure — the jurisdiction already controls the funds.
- **Claim:** private-dispute-process can-reliably-adjudicate failed-vouch-claims (60%)
  - A private arbitration/dispute process can determine with acceptable accuracy and legitimacy whether a registrar's identity vouch failed, without being captured by registrars.
- **Claim:** public-failure-records impose-meaningful-cost-on registrars (65%)
  - Publicly recorded failures, loss of standing, and expulsion from membership impose a reputational and business cost that deters negligent vouching beyond the collateral loss itself.
- **Claim:** state-backstop is-needed-only-for criminal-fraud-and-excess-losses (60%)
  - The residual cases requiring state power (criminal fraud, losses exceeding collateral) are a small tail, so routine enforcement remains sovereignty-free.
- **Claim:** assurance-strength scales-with collateral-and-reputation (55%)
  - If routine enforcement is collateral-and-reputation based, the credible liability per vouch is bounded by posted collateral plus the present value of lost membership, rather than by sovereign coercive power.

- **Objection [CONCEDED]:** Identity fraud is adversarial and its losses are heavy-tailed. The most serious failures (synthetic identities used for large frauds) are exactly the criminal or over-collateral cases sent to the state. If the state handles the cases that matter most, assurance strength still depends on sovereign power at the margin. On top of that, a registrar that fails can exit and rebrand, which weakens the reputational sanction.
  - *Conceded:* Conceded on the heavy tail, which matches the prediction made before the test: the biggest identity frauds land in the criminal or over-collateral zone, so at the margin, assurance strength still depends on the state. The rebranding half is answerable by the design itself: registrars are high-assurance members verified in person by the jurisdiction, so a failed registrar can't cheaply reappear under a new name. The thesis narrows: voluntary jurisdictions can enforce liability on their own for routine and mid-sized failures; catastrophic fraud stays a state matter.

## Known Objections

### Conceded (acknowledged limitations)
- [rebutting] Identity fraud is adversarial and its losses are heavy-tailed. The most serious failures (synthetic identities used for large frauds) are exactly the criminal or over-collateral cases sent to the state. If the state handles the cases that matter most, assurance strength still depends on sovereign power at the margin. On top of that, a registrar that fails can exit and rebrand, which weakens the reputational sanction. *(on: Automatic forfeiture + credible adjudication + reputational exclusion + narrow backstop yield sovereignty-light enforcement)*
  - *Conceded:* Conceded on the heavy tail, which matches the prediction made before the test: the biggest identity frauds land in the criminal or over-collateral zone, so at the margin, assurance strength still depends on the state. The rebranding half is answerable by the design itself: registrars are high-assurance members verified in person by the jurisdiction, so a failed registrar can't cheaply reappear under a new name. The thesis narrows: voluntary jurisdictions can enforce liability on their own for routine and mid-sized failures; catastrophic fraud stays a state matter.
- [undercutting] The slashing analogy doesn't carry over. Double-signing can be proven from cryptographic evidence alone, but a failed identity vouch is a disputed real-world fact that needs human judgment. So forfeiture is only "automatic" after a contestable adjudication, and the escrow is only safe if states don't intervene. *(on: Slashing in staking systems shows escrowed collateral forfeits without courts)*
  - *Conceded:* Conceded. Staking slashing is automatic because double-signing proves itself cryptographically. A failed identity vouch is a disputed real-world fact, so forfeiture can only be automatic after a human judgment, and the escrow sits within reach of some state. The weight of the design moves from collateral to adjudication: who decides a vouch failed, and why their decision is trusted.

### Answered (rebutted)
- ~~Merchant private ordering worked in small, close-knit, repeat-play communities where members knew each other. A large open digital jurisdiction with pseudonymous registrars lacks that density. Its dispute process may also be captured by the registrars who fund it.~~ — The density that private ordering needs is among the parties being judged, not among all members. In this design registrars are not pseudonymous: they are named, bonded, verified in person, and few relative to members, so they do form a small repeat-play community even if the jurisdiction is large. That matches the merchant-court condition. The capture risk is real but structural, not fatal: fund adjudicators from member and relying-party fees rather than registrar dues, publish every ruling, and let relying parties compare jurisdictions by their dispute record, so a captured court shows up as a worse track record.

## Assumptions

- registrars value-continued jurisdiction-membership [explicit] — **UNSUPPORTED**
- vouch-failures are-determinable-by non-coercive-evidence-gathering [explicit] — **UNSUPPORTED**
- states tolerate-and-recognize private-collateral-forfeiture [explicit] — **UNSUPPORTED**

## Unresolved Issues

- **ERROR** (defeated_premise): Argument 'If sanctions are collateral plus membership loss, credible liability is bounded by those, not sovereign power' relies on defeated premise 6d48ff0ac087
- **ERROR** (defeated_premise): Argument 'Automatic forfeiture + credible adjudication + reputational exclusion + narrow backstop yield sovereignty-light enforcement' relies on defeated premise 6d48ff0ac087
- **ERROR** (defeated_premise): Argument 'Automatic forfeiture + credible adjudication + reputational exclusion + narrow backstop yield sovereignty-light enforcement' relies on defeated premise aff95a1c8fd5

## ⚠ Conjunction Warning

The thesis rests on a **independent** argument over **5 all-required premises**. Their **product (premises only, before objections) = 0%** — gated by the two weakest links: 'assurance-strength scales-with collateral-and-reputation' (0%) and 'pre-posted-collateral enables self-executing-compensation' (17%) — not the average of 31%. (See the advisory derived estimate below for the figure after objections.)

## Confidence Assessment

- **Thesis confidence (of record):** 60%
- **Derived estimate (advisory, experimental):** 0% — propagated bottom-up (support × objections); a diagnostic, not authoritative
- **Average argument strength:** 63%
- **Claims with support:** 6/9
- **Active defeaters:** 0
- **Conceded defeaters:** 2
- **Overall status:** defeated
- **Evidence provenance:** 0 recorded, 4 **asserted (unverified)**