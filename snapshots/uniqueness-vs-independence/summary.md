# Personhood credentials secure uniqueness (one person, one voice) but not independence (that the voice is not bought or coerced), so they are necessary but not sufficient for fair collective decisions. Because attribution and secrecy pull in opposite directions, a personhood-gated deliberation should attribute arguments and cruxes openly to verified persons while keeping allocation votes secret and receipt-free, so that no participant can prove to a buyer or coercer how they voted.

**Thesis:** personhood-gated-deliberation should-combine open-argument-attribution-with-secret-receipt-free-votes
**Confidence:** 72% | **ATMS:** defeated

## Supporting Arguments

### Split-channel design: attribute arguments openly, keep votes secret and receipt-free, to get both uniqueness and independence
*Pattern: abduction | Confidence: 68%*

- **Claim:** personhood-credentials are-necessary-but-not-sufficient-for fair-collective-decisions (70%)
  - Fairness requires both uniqueness and independence; credentials supply the first only. Necessity is the weaker half: other Sybil-resistance mechanisms might substitute.
- **Claim:** attribution-and-ballot-secrecy pull-in-opposite-directions within-a-single-decision-channel (78%)
  - Attribution creates accountability and lets others weigh arguments by source; secrecy removes the verifiable link a buyer or coercer needs. Any channel that is attributable is also verifiable by a buyer.
- **Claim:** receipt-free-secret-voting neutralizes enforceable-vote-buying-and-coercion (70%)
  - If a voter cannot prove how they voted, a buyer cannot verify delivery, so vote-buying contracts become unenforceable and coercion loses its verification step.
- **Claim:** open-attribution-of-arguments-and-cruxes improves deliberation-quality-and-accountability (65%)
  - Attributing arguments to verified unique persons prevents bot-amplified astroturfing, allows reputation and crux-tracking, and does little harm to independence because arguments, unlike votes, are not the thing a buyer pays for.

- **Objection [answered]:** Openly attributed arguments and cruxes act as a public signal of how someone will vote. A buyer can pay for, and check, a public argument for option X; in small groups, stated cruxes plus the vote totals can reveal individual votes. Coercion therefore moves into the open channel, and the split-channel design only partly protects independence.
  - *Response:* Valid against attribution by name, but attribution can be set at a different level. Arguments can be attributed to "a verified unique person" under a pseudonym that is unique to that deliberation and can't be linked to the person's other identities or across deliberations (the per-context nullifier design from the main thesis). That still blocks sockpuppets and supports crux tracking within the deliberation, but gives a buyer nothing to tie to a real voter. Buying a public argument also isn't buying a vote: the argument is judged on its merits, and the vote stays re-votable. Conceded residual: in very small groups, writing style and stated cruxes can still reveal people, so small deliberations should keep votes and argument summaries separate in time and publish tallies only above a minimum group size.

## Known Objections

### Conceded (acknowledged limitations)
- [undermining] The 'necessary' part is doubtful: other Sybil-resistance methods, such as sortition from registries, in-person assemblies or stake-weighted schemes, can also provide uniqueness. Personhood credentials are then one way to get uniqueness, not a strict requirement for fairness. *(on: Fairness needs uniqueness and independence; credentials give only uniqueness)*
  - *Conceded:* Conceded. Uniqueness is necessary for fair collective decisions; personhood credentials are one way to get it, not the only way. Sortition from registries and in-person assemblies also provide it. Consistent with the main thesis, these all rest on a believed observer: sortition borrows the state's registry, and assemblies observe people directly. A personhood credential is that observation made portable and reusable. Revised claim: fairness requires uniqueness and independence; personhood credentials are the portable way to deliver uniqueness and deliver nothing for independence.

### Answered (rebutted)
- ~~Openly attributed arguments and cruxes act as a public signal of how someone will vote. A buyer can pay for, and check, a public argument for option X; in small groups, stated cruxes plus the vote totals can reveal individual votes. Coercion therefore moves into the open channel, and the split-channel design only partly protects independence.~~ — Valid against attribution by name, but attribution can be set at a different level. Arguments can be attributed to "a verified unique person" under a pseudonym that is unique to that deliberation and can't be linked to the person's other identities or across deliberations (the per-context nullifier design from the main thesis). That still blocks sockpuppets and supports crux tracking within the deliberation, but gives a buyer nothing to tie to a real voter. Buying a public argument also isn't buying a vote: the argument is judged on its merits, and the vote stays re-votable. Conceded residual: in very small groups, writing style and stated cruxes can still reveal people, so small deliberations should keep votes and argument summaries separate in time and publish tallies only above a minimum group size.
- ~~Receipt-freeness only blocks buying that depends on checking how someone voted. Buyers can instead pay for turnout or abstention, rent the whole credential and vote themselves, or watch the voter vote remotely. The secret ballot's historical success relied on supervised polling booths, which online deliberation lacks, so that history may not carry over.~~ — Partly answered by re-voting, which is in production use. Estonia's i-voting lets a voter re-vote any number of times with only the last vote counted, and a paper vote overrides the online one, so a buyer or over-the-shoulder coercer can never confirm the final vote. The same answers credential rental: a renter can't know the owner didn't re-vote later. A pilot can copy this: unlimited re-voting until close, a final in-person override, and the number of votes cast kept secret. Conceded residual: paying for abstention still works, and remote voting stays weaker than a supervised booth. Recent research also found re-vote detection through metadata side-channels in Estonia's system, so keeping vote counts secret has to be engineered, not assumed.

## Assumptions

- argument-channel can-be-decoupled-from vote-channel-without-leaking-votes [explicit] — **UNSUPPORTED**
- receipt-freeness is-practically-achievable-in remote-online-personhood-gated-voting [explicit] — **UNSUPPORTED**
- openly-attributed-speech is-not-substantially-chilled-by social-or-coercive-pressure [explicit] — **UNSUPPORTED**
- attribution-and-ballot-secrecy pull-in-opposite-directions within-a-single-decision-channel [implicit] — **UNSUPPORTED**

## Unresolved Issues

- **ERROR** (defeated_premise): Argument 'Split-channel design: attribute arguments openly, keep votes secret and receipt-free, to get both uniqueness and independence' relies on defeated premise dda914957aab
- **HIGH RISK:** HIGH RISK: 'personhood-credentials are-necessary-but-not-sufficient-for fair-collective-decisions' at 70% confidence with 1 supporting arguments, 0 evidence, and 1 downstream dependents
- **HIGH RISK:** HIGH RISK: 'attribution-and-ballot-secrecy pull-in-opposite-directions within-a-single-decision-channel' at 78% confidence with 0 supporting arguments, 0 evidence, and 1 downstream dependents

## ⚠ Conjunction Warning

The thesis rests on a **independent** argument over **4 all-required premises**. Their **product (premises only, before objections) = 5%** — gated by the two weakest links: 'personhood-credentials are-necessary-but-not-sufficient-for fair-collective-decisions' (17%) and 'open-attribution-of-arguments-and-cruxes improves deliberation-quality-and-accountability' (53%) — not the average of 54%. (See the advisory derived estimate below for the figure after objections.)

## Confidence Assessment

- **Thesis confidence (of record):** 72%
- **Derived estimate (advisory, experimental):** 0% — propagated bottom-up (support × objections); a diagnostic, not authoritative
- **Average argument strength:** 70%
- **Claims with support:** 6/10
- **Active defeaters:** 0
- **Conceded defeaters:** 1
- **Overall status:** defeated
- **Evidence provenance:** 0 recorded, 4 **asserted (unverified)**