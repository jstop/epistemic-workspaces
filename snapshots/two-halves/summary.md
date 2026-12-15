# Trusted digital identity can usefully be analysed as two linked problems, and DIF and Osmio appear to have strengths that line up with them, though this mapping is still a hypothesis that needs testing. The first problem is the identifier: a key the person controls, which proves continuity ('same controller as last time'). It needs no central authority, and DIDs and KERI largely solve it, though recovery and rotation still depend on social or institutional support. The second problem is assurance: an accountable party checked that the person is real and stands behind that check. This always needs a voucher that relying parties believe in. It cannot be decentralised away, but it can be made plural, accountable and leavable. DIF's apparent strength is the open identifier layer and building acceptance between groups. Osmio's apparent strength is graded, accountable vouching (IDQA), designed to hold hidden bad actors to account. The tension between X.509 federation and decentralised identity is partly architectural: does vouching sit under the identifier as a certificate chain, or beside it as a credential on a DID? In both designs each relying community still decides which vouchers to accept, so the disagreement is not mainly about values. Some real differences remain, such as revocation, liability and who governs the trust roots. A joint approach is therefore worth exploring, not assumed: Osmio-style graded vouching expressed as verifiable credentials on DIDs, developed openly at DIF. That depends on two things not yet shown. IDQA's assurance grading and accountability must be separable from its X.509 chain, and both communities must commit to an open joint process. A small, low-stakes pilot such as the DIF membership card could test whether the approach works technically and whether the parties actually collaborate. Its results would not by themselves prove the model for high-stakes identity uses.

**Thesis:** trusted-digital-identity warrants-exploring joint-DIF-Osmio-graded-vouching-on-DIDs
**Confidence:** 60% | **ATMS:** defeated

## Supporting Arguments

### Complementary strengths + non-value-based tension + cheap test => joint approach worth exploring
*Pattern: modus_ponens | Confidence: 60%*

- **Claim:** DIF-and-Osmio-strengths map-onto identifier-and-assurance-problems-respectively (60%)
  - DIF's apparent strength: open identifier layer and cross-community acceptance. Osmio's apparent strength: graded, accountable vouching (IDQA) designed to hold hidden bad actors to account. Mapping is a hypothesis.
- **Claim:** X509-vs-decentralised-identity-tension is-mainly architectural-not-value-disagreement (60%)
  - Question is whether vouching sits under the identifier (cert chain) or beside it (VC on a DID); in both, each relying community chooses which vouchers to accept. Real residual differences: revocation, liability, trust-root governance.
- **Claim:** low-stakes-pilot-DIF-membership-card can-test technical-feasibility-and-collaboration (70%)
  - A small pilot could test whether the approach works technically and whether parties actually collaborate, but would not by itself validate high-stakes uses.

- **Objection [ACTIVE]:** A low-stakes membership-card pilot has weak adversarial pressure: IDQA's stated value is holding hidden bad actors to account, which a pilot with no incentive to cheat cannot exercise. Success may show interoperability and goodwill but say little about whether accountability survives separation from the X.509 chain, so the pilot's evidential link to the thesis is thin.

## Known Objections

### Unresolved
- [undercutting] A low-stakes membership-card pilot has weak adversarial pressure: IDQA's stated value is holding hidden bad actors to account, which a pilot with no incentive to cheat cannot exercise. Success may show interoperability and goodwill but say little about whether accountability survives separation from the X.509 chain, so the pilot's evidential link to the thesis is thin. *(on: Complementary strengths + non-value-based tension + cheap test => joint approach worth exploring)*
- [rebutting] Architecture embeds values: putting vouching under the identifier (cert chain) makes the voucher a precondition of having an identifier at all, whereas a credential beside a DID lets the person exist and leave vouchers independently. Differences in revocation, liability and trust-root governance are therefore the value disagreement (autonomy vs. institutional control), not a residue of it. *(on: Both architectures let relying communities choose vouchers, so tension is mostly architectural)*
- [undermining] The strength characterisations rest largely on the organisations' self-descriptions; DIF also hosts assurance/credential work and Osmio's grading may be tightly coupled to its PKI, so the clean one-to-one mapping may be an artefact of framing. *(on: Organisational focus aligns with the two problems)*

## Assumptions

- IDQA-grading-and-accountability is-separable-from X509-certificate-chain [explicit] — **UNSUPPORTED**
- DIF-and-Osmio-communities will-commit-to open-joint-development-process [explicit] — **UNSUPPORTED**
- two-problem-decomposition captures essential-structure-of-trusted-identity [explicit] — **UNSUPPORTED**
- low-stakes-pilot-DIF-membership-card can-test technical-feasibility-and-collaboration [implicit] — **UNSUPPORTED**

## Unresolved Issues

- **ERROR** (defeated_premise): Argument 'Complementary strengths + non-value-based tension + cheap test => joint approach worth exploring' relies on defeated premise 588b188b538b
- **ERROR** (defeated_premise): Argument 'Complementary strengths + non-value-based tension + cheap test => joint approach worth exploring' relies on defeated premise 8ad9366293c3
- **HIGH RISK:** HIGH RISK: 'DIF-and-Osmio hold-complementary-strengths-in identifier-and-assurance-halves' at 70% confidence with 1 supporting arguments, 0 evidence, and 1 downstream dependents
- **HIGH RISK:** HIGH RISK: 'low-stakes-pilot-DIF-membership-card can-test technical-feasibility-and-collaboration' at 70% confidence with 0 supporting arguments, 0 evidence, and 1 downstream dependents

## What Would Change My Mind

- If a low-stakes membership-card pilot has weak adversarial pressure: idqa's stated value is holding hidden bad actors to account, which a pilot with no incentive to cheat cannot exercise. success may show interoperability and goodwill but say little about whether accountability survives separation from the x.509 chain, so the pilot's evidential link to the thesis is thin.
- If architecture embeds values: putting vouching under the identifier (cert chain) makes the voucher a precondition of having an identifier at all, whereas a credential beside a did lets the person exist and leave vouchers independently. differences in revocation, liability and trust-root governance are therefore the value disagreement (autonomy vs. institutional control), not a residue of it.
- If the strength characterisations rest largely on the organisations' self-descriptions; dif also hosts assurance/credential work and osmio's grading may be tightly coupled to its pki, so the clean one-to-one mapping may be an artefact of framing.

## ⚠ Conjunction Warning

The thesis rests on a **independent** argument over **3 all-required premises**. Their **product (premises only, before objections) = 2%** — gated by the two weakest links: 'DIF-and-Osmio-strengths map-onto identifier-and-assurance-problems-respectively' (15%) and 'X509-vs-decentralised-identity-tension is-mainly architectural-not-value-disagreement' (16%) — not the average of 34%. (See the advisory derived estimate below for the figure after objections.)

## Confidence Assessment

- **Thesis confidence (of record):** 60%
- **Derived estimate (advisory, experimental):** 0% — propagated bottom-up (support × objections); a diagnostic, not authoritative
- **Average argument strength:** 64%
- **Claims with support:** 5/9
- **Active defeaters:** 3
- **Overall status:** defeated
- **Evidence provenance:** 0 recorded, 8 **asserted (unverified)**