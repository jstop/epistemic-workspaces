# Identity authority cannot be eliminated, only made accountable: every decentralized identity design relocates the power to vouch for identity (to issuers, curators, curator-set governance, or default software) rather than removing it, so the design goal for decentralized identity should be contestable, exit-able authority — decisions recorded, challengeable, and cheap to leave — not the absence of authority.

**Thesis:** decentralized-identity-design should-target contestable-exitable-authority
**Confidence:** 70% | **ATMS:** defeated

## Supporting Arguments

### If authority is ineliminable and accountability mechanisms work, aim for contestable, exit-able authority
*Pattern: modus_ponens | Confidence: 68%*

- **Claim:** identity-authority cannot-be eliminated (72%)
  - Intermediate conclusion: because vouching requires authority and every design relocates it, identity authority is ineliminable in practice and in principle.
- **Claim:** authority-free-identity-goal produces hidden-unaccountable-authority (65%)
  - When designers claim to have eliminated authority, the relocated authority (e.g., default software choices, foundation governance) is less visible and therefore less subject to scrutiny or challenge.
- **Claim:** recorded-challengeable-exitable-authority mitigates abuse-of-vouching-power (70%)
  - Transparency logs (recorded decisions), dispute/appeal processes (challengeable), and portability/low switching costs (exit) constrain authorities' ability to abuse vouching power, analogous to voice and exit mechanisms in institutions.

- **Objection [ACTIVE]:** Even if authority can't be eliminated, minimizing and fragmenting it (many small, competing vouchers, no single point of control) may protect users better than making a concentrated authority accountable. Contestability procedures can be captured or turned into rituals, and cheap exit can fail under network effects, so the right goal may be to minimize authority rather than make it accountable.

## Known Objections

### Unresolved
- [undercutting] Equivocation risk: 'authority' can be thinned to the point it differs in kind. Self-certifying identifiers (key = identity), pseudonymous reputations, and highly plural, user-weighted attestation graphs may need no one party with power to vouch. If the conclusion only holds for real-world-attribute binding, 'cannot be eliminated' is overstated for pseudonymous identity. *(on: Conceptual necessity plus empirical pattern imply ineliminability)*
- [rebutting] Even if authority can't be eliminated, minimizing and fragmenting it (many small, competing vouchers, no single point of control) may protect users better than making a concentrated authority accountable. Contestability procedures can be captured or turned into rituals, and cheap exit can fail under network effects, so the right goal may be to minimize authority rather than make it accountable. *(on: If authority is ineliminable and accountability mechanisms work, aim for contestable, exit-able authority)*
- [undermining] The sample is small and chosen to fit the thesis; induction from a few prominent designs cannot establish that 'every' design relocates authority, especially designs not yet built. *(on: Surveyed designs all relocate vouching power)*

## Assumptions

- exit-costs can-be-made low-in-practice [explicit] — **UNSUPPORTED**
- challenge-mechanisms are-usable-by ordinary-users [explicit] — **UNSUPPORTED**
- identity-design-goals should-prioritize accountability-over-minimization [explicit] — **UNSUPPORTED**
- identity-vouching requires some-trusted-authority [implicit] — **UNSUPPORTED**

## Unresolved Issues

- **ERROR** (defeated_premise): Argument 'Conceptual necessity plus empirical pattern imply ineliminability' relies on defeated premise c67eb3d87cb7
- **ERROR** (defeated_premise): Argument 'Denying authority hides it from scrutiny' relies on defeated premise c844536a9f32
- **ERROR** (defeated_premise): Argument 'If authority is ineliminable and accountability mechanisms work, aim for contestable, exit-able authority' relies on defeated premise c844536a9f32
- **ERROR** (defeated_premise): Argument 'If authority is ineliminable and accountability mechanisms work, aim for contestable, exit-able authority' relies on defeated premise d11865ee6976
- **HIGH RISK:** HIGH RISK: 'identity-authority cannot-be eliminated' at 72% confidence with 1 supporting arguments, 0 evidence, and 2 downstream dependents
- **HIGH RISK:** HIGH RISK: 'identity-vouching requires some-trusted-authority' at 80% confidence with 0 supporting arguments, 0 evidence, and 1 downstream dependents

## What Would Change My Mind

- If equivocation risk: 'authority' can be thinned to the point it differs in kind. self-certifying identifiers (key = identity), pseudonymous reputations, and highly plural, user-weighted attestation graphs may need no one party with power to vouch. if the conclusion only holds for real-world-attribute binding, 'cannot be eliminated' is overstated for pseudonymous identity.
- If even if authority can't be eliminated, minimizing and fragmenting it (many small, competing vouchers, no single point of control) may protect users better than making a concentrated authority accountable. contestability procedures can be captured or turned into rituals, and cheap exit can fail under network effects, so the right goal may be to minimize authority rather than make it accountable.
- If the sample is small and chosen to fit the thesis; induction from a few prominent designs cannot establish that 'every' design relocates authority, especially designs not yet built.

## ⚠ Conjunction Warning

The thesis rests on a **independent** argument over **3 all-required premises**. Their **product (premises only, before objections) = 0%** — gated by the two weakest links: 'identity-authority cannot-be eliminated' (0%) and 'authority-free-identity-goal produces hidden-unaccountable-authority' (0%) — not the average of 17%. (See the advisory derived estimate below for the figure after objections.)

## Confidence Assessment

- **Thesis confidence (of record):** 70%
- **Derived estimate (advisory, experimental):** 0% — propagated bottom-up (support × objections); a diagnostic, not authoritative
- **Average argument strength:** 67%
- **Claims with support:** 5/9
- **Active defeaters:** 3
- **Overall status:** defeated
- **Evidence provenance:** 0 recorded, 4 **asserted (unverified)**