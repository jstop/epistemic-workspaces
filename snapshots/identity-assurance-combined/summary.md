# Identifiers can be free of authority; identity assurance cannot. (1) Self-certifying identifiers prove continuity of control with no one vouching, so DIDs need no identity assurance. (2) Assurance — binding an identifier to real-world facts — always requires a believed observer; social vouching, ZK proofs, stake and account age spread or hide that authority but never remove it. (3) Assurance should be globally legible (shared levels, formats, vetting disclosure) but never globally issued (no global issuer or uniqueness registry). (4) Remaining authority is fragmented and disciplined: many narrow issuers; k-of-n independent curators who govern membership by vote, log every decision, and can be forked; per-context uniqueness via threshold-operated registries no single party can read; residual concentration recorded, challengeable with real consequences, and cheap to exit. (5) Gap: those tools fail against states and personhood registries, which cannot be replaced or exited. (6) Voluntary jurisdictions fill the gap: the identifier stays the person's own so exit costs one credential; state documents are an enrollment input only; many jurisdictions are judged by public record. (7) Enforcement without sovereignty: named, bonded, in-person-verified registrars; collateral forfeited after rulings by a private dispute process funded by members and relying parties with published rulings; the state is backstop only for catastrophic and criminal fraud. (8) Acceptance is the binding constraint: liability earns acceptance and acceptance gives liability value; acceptance is bootstrapped internally through real member transactions, then earned externally through a track record audited by other jurisdictions. (9) Pooling acceptance across networks is the highest-value move, but only atop a shared minimum assurance standard, a shared dispute and recourse process, and mutual audit with expulsion.

**Thesis:** identity-assurance requires-fragmented-disciplined authority-not-authority-free
**Confidence:** 65% | **ATMS:** defeated

## Supporting Arguments

### Identifier/assurance split plus fragmented, exitable, liability-backed, pooled assurance yields the thesis program
*Pattern: abduction | Confidence: 62%*

- **Claim:** self-certifying-identifiers prove-without-authority continuity-of-control (90%)
  - (1) Self-certifying identifiers (key-derived DIDs, KERI AIDs) prove continuity of key control cryptographically with no vouching party, so the identifier layer needs no identity assurance.
- **Claim:** identity-assurance always-requires believed-observer (82%)
  - (2) Binding an identifier to real-world facts requires someone who observed those facts and is believed; social vouching, ZK proofs, stake, and account age redistribute or conceal that authority but do not eliminate it.
- **Claim:** assurance-architecture should-be globally-legible-not-globally-issued-and-fragmented (68%)
  - (3)+(4) Shared levels, formats and vetting disclosure but no global issuer or uniqueness registry; residual authority fragmented across many narrow issuers, forkable k-of-n curators with logged votes, threshold-operated per-context uniqueness registries, and recorded, challengeable, cheap-to-exit concentration.
- **Claim:** voluntary-jurisdictions fill-gap-left-by non-exitable-states-and-personhood-registries (55%)
  - (5)+(6)+(7) Fragmentation tools fail against states and personhood registries that cannot be replaced or exited. Voluntary jurisdictions — person-owned identifiers (exit costs one credential), state docs as enrollment input only, judged by public record — enforced by named, bonded, in-person-verified registrars whose collateral is forfeited after published private dispute rulings; state as backstop only for catastrophic/criminal fraud.
- **Claim:** acceptance-by-relying-parties is-binding-constraint-and-best-pooled-under shared-standard-dispute-and-mutual-audit (62%)
  - (8)+(9) Liability earns acceptance and acceptance gives liability value; bootstrap internally via real member transactions, then externally via track record audited by peers. Pooling acceptance across networks is highest-value but only atop shared minimum assurance standard, shared dispute/recourse, and mutual audit with expulsion.

## Known Objections

### Conceded (acknowledged limitations)
- [undercutting] Voluntary jurisdictions use state documents as their enrollment input, so their assurance is still downstream of the state. A state that revokes or forges documents, or bans non-state identity providers, can undermine them. "Exit" moves only the credential layer, not the root observer. The gap in (5) is reduced, not filled. *(on: Exit-based discipline fails against non-exitable authorities; person-owned identifiers make jurisdictions exitable, and bonded registrars supply enforcement)*
  - *Conceded:* Conceded in part, which narrows claim (6). A registrar's in-person enrollment is itself an observation of personhood and uniqueness, so the jurisdiction can be the root observer for those, independent of the state. After enrollment its attestation stands even if a state later revokes or forges documents. But state-defined attributes such as legal name, citizenship and legal age stay downstream of the state, and a hostile state can ban non-state identity providers inside its borders. So voluntary jurisdictions fill the gap for personhood and uniqueness, narrow it for state-defined attributes, and can't fill it at all against a state that prohibits them.

### Answered (rebutted)
- ~~Payment networks succeeded through consolidation into a few dominant schemes, not federated pooling. Network effects in acceptance tend to produce winner-take-most concentration. Pooling may recreate a de facto global issuer, which is what (3) forbids.~~ — The payment history supports the thesis's separation of layers. Visa and Mastercard concentrated rule-setting and acceptance, while issuance stayed spread across thousands of banks. Pooling acceptance would concentrate the same layer, the pool's rules, without creating a global issuer, so (3) isn't violated. The real risk is a dominant pool rulebook, which is open question 3 (network effects). Mitigation: the pool's rules and membership run through the same k-of-n, logged, forkable mechanism as curators, so a captured rulebook can be forked without invalidating anyone's credentials. Card networks have no such fork. Conceded: whether forkability holds up against network effects is untested.
- ~~Recovery power is takeover power. If a registrar can re-observe someone and attest that a new identifier continues the old one, a corrupt or coerced registrar can attest an impostor as the continuation, and relying parties may follow the new identifier. Last-resort recovery also ties the person back to the jurisdiction: someone who has left, then loses their keys, needs the old jurisdiction's cooperation to prove continuity, which weakens "exit costs one credential."~~ — Recovery power is takeover power only if recovery can seize the old identifier, and here it can't. (1) Impostors: last-resort recovery creates a new identifier and links it by attestation; it can never rotate the old identifier's keys or rewrite its history. The continuity attestation requires several registrars, not one, is published with a timelock challenge window, and can be cancelled by anyone who still controls the old keys. A corrupt registrar alone can't do it, and those who sign a false link forfeit their bonds. (2) Exit dependence: at exit, the person takes a signed, portable enrollment receipt. A new jurisdiction can re-observe them and link to the old identifier using that receipt, which needs the old jurisdiction's past signature but not its present cooperation. Conceded residual: someone who loses every key, has left, and has no receipt keeps their personhood (they can be re-observed anywhere) but loses the link to their old history.
- ~~Induction over existing systems cannot establish "always." Also, stake and account age are costly signals, not observations. They may give Sybil resistance with no believed observer, which would make claim (2) true only for binding to specific real-world attributes, not for uniqueness.~~ — "Always" rests on structure, not induction. Binding a key to a fact about a person requires someone who observed that fact, which covers designs not yet built. Stake and account age don't break this, because they don't deliver uniqueness of persons. They make each identity cost something, so someone with resources can still buy many. That's Sybil cost, not one-person-one-identity, and it says nothing about who anyone is. Conceded within this: where a context only needs Sybils to be expensive, not impossible, costly signals can replace an observer. Claim (2) applies to personhood, uniqueness and attributes, not to Sybil cost.

## Assumptions

- relying-parties will-accept non-state-bonded-assurance [explicit] — **UNSUPPORTED**
- bond-collateral is-large-enough-to-deter registrar-fraud [explicit] — **UNSUPPORTED**
- holders can-manage-safely own-keys-and-recovery [explicit] — supported

## Unresolved Issues

- **ERROR** (defeated_premise): Argument 'Like payment networks, assurance jurisdictions gain acceptance through liability and can pool only under common rules and expulsion' relies on defeated premise 53c90a8a390b
- **ERROR** (defeated_premise): Argument 'Identifier/assurance split plus fragmented, exitable, liability-backed, pooled assurance yields the thesis program' relies on defeated premise 53c90a8a390b
- **ERROR** (defeated_premise): Argument 'Identifier/assurance split plus fragmented, exitable, liability-backed, pooled assurance yields the thesis program' relies on defeated premise 089af071178a

## ⚠ Conjunction Warning

The thesis rests on a **independent** argument over **5 all-required premises**. Their **product (premises only, before objections) = 0%** — gated by the two weakest links: 'acceptance-by-relying-parties is-binding-constraint-and-best-pooled-under shared-standard-dispute-and-mutual-audit' (0%) and 'voluntary-jurisdictions fill-gap-left-by non-exitable-states-and-personhood-registries' (15%) — not the average of 41%. (See the advisory derived estimate below for the figure after objections.)

## Confidence Assessment

- **Thesis confidence (of record):** 65%
- **Derived estimate (advisory, experimental):** 0% — propagated bottom-up (support × objections); a diagnostic, not authoritative
- **Average argument strength:** 70%
- **Claims with support:** 8/10
- **Active defeaters:** 0
- **Conceded defeaters:** 1
- **Overall status:** defeated
- **Evidence provenance:** 0 recorded, 6 **asserted (unverified)**