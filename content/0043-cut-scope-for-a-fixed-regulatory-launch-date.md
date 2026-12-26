---
title: Cut scope for a fixed regulatory launch date
group: PM Cases
order: 43
---
# Cut scope for a fixed regulatory launch date

> All figures below are hypothetical teaching data, invented for this case.

## Prompt, objective, constraints

A regulator mandates new consent, reporting and data-retention behaviour for your fintech app in 10 weeks. The full spec as written needs 16 weeks. The date cannot move. Cut scope and still launch compliantly. Objective: pass regulatory inspection on day one, keep core user journeys working, defer everything deferrable with a dated plan. Constraints: penalties for non-compliance include fines and onboarding freeze; 2 squads available; legacy reporting system is fragile.

## Clarifying questions — and assumed answers

What exactly does the regulation require vs what have we gold-plated? Is there a phased-compliance or waiver path? What breaks if reporting is manual for a month? Assumed: legal confirms 11 hard requirements; 6 of our 17 spec items are internal gold-plating; manual reporting is acceptable if accurate and auditable.

## Exhibit 1: scope inventory (hypothetical)

| Item | Type | Effort (eng-wks) | If cut |
| --- | --- | ---: | --- |
| Consent capture + audit trail | Hard requirement | 12 | Non-compliant |
| Consent revocation flow | Hard requirement | 8 | Non-compliant |
| Regulatory reporting API | Hard requirement | 20 | Non-compliant |
| Data retention/deletion jobs | Hard requirement | 10 | Non-compliant |
| Breach notification workflow | Hard requirement | 6 | Non-compliant |
| Admin console for compliance team | Gold-plated | 14 | Manual queries, slower audits |
| Real-time reporting dashboard | Gold-plated | 12 | Daily batch reports instead |
| User-facing privacy centre redesign | Gold-plated | 16 | Functional but plain consent screens |
| Historical data backfill (5 yrs) | Partially required* | 18 | Backfill 2 yrs now, rest later |
| Multi-language consent (6 languages) | Partially required* | 10 | Launch 2 languages, add 4 in month 2 |
| Partner API consent sync | Gold-plated | 12 | Partners use CSV exchange initially |

*Required eventually; regulation allows phased completion with filed plan (assumed legal advice). Capacity: 2 squads × 10 weeks × 5 engineers × 75% usable (BAU, reviews) = **75 eng-weeks**. Full spec = 138. Hard requirements alone = 56. Remaining 19 weeks for partials and buffer.

## Step-by-step cut plan

**Keep (56 wks):** all five hard requirements. No negotiation; these are the licence to operate.
**Partial (11 wks, plus the 4-week batch-reporting swap counted above):** backfill 2 years (7 wks instead of 18) with filed plan for remaining 3 years within 2 quarters; consent in 2 languages covering 82% of users (4 wks), remaining languages month 2 — with support scripts for other-language users and no onboarding block; reporting via daily batch file using existing pipeline (4 wks) instead of real-time API dashboard, after legal confirms batch satisfies "timely reporting" for the first quarter. Wait — reporting API is listed hard at 20 wks; the batch alternative must still meet the requirement's letter. Assumed: requirement is accurate daily reporting to regulator portal; API is our chosen mechanism. Batch file upload meets it. That single re-read saves 16 weeks. Total kept: 56 − 20 + 4 = 40, plus partials 11 = **51 eng-weeks**, leaving 24 weeks buffer — deliberately large, because regulatory work expands when inspectors ask questions.
**Cut/defer (dated):** admin console (manual SQL + audited scripts, compliance team accepts 2 hrs/day manual work for one quarter ≈ 0.25 FTE), dashboard, privacy-centre redesign, partner sync. Each gets a named owner and a post-launch date; deferred does not mean forgotten, or the next audit finds it.
**Protect:** 2 weeks of the buffer reserved for inspection dry-run, penetration test fixes, and evidence pack preparation. Compliance is proven with evidence, not intentions.

Risk maths: onboarding freeze penalty scenario — new users 40k/month × ₹450 LTV contribution = ₹18M/month at risk, plus fine exposure assumed ₹50M. Against that, gold-plating worth zero regulatory credit. The cut plan's residual risk is manual-process error: mitigate with dual-control checks on batch reports and reconciliation totals; assumed error rate with checks <0.1% of reports.

## Recommendation

Launch the compliant core: hard requirements, batch reporting, partial backfill and languages with filed plans, manual compliance operations for one quarter. Communicate deferrals to stakeholders as a dated phase-2, and to the regulator proactively — regulators reward filed plans and punish surprises.

## Diagram

```text
[Capacity 75 eng-weeks] vs [full spec 138]  deadline fixed by regulation
      |
      +-- Keep: hard requirements (56) with batch reporting swap (-16)
      +-- Partial: 2-yr backfill + 2 languages (11)
      +-- Cut/defer dated: console, dashboard, redesign, partner sync
      |
      v
[Total kept 51 eng-weeks] -> 24-week buffer for inspector questions
      |
      v
[Legal confirms batch = timely reporting] -> launch compliant, plain
```

## Two alternates, and when each wins

| Option | Maths | Wins when |
| --- | --- | --- |
| Ask for extension/waiver, build full spec | 16 wks vs 10; waiver odds assumed 30%, freeze risk if refused late | Regulation is new, industry-wide unreadiness is documented, peers also filing |
| Launch everything, cut quality/testing | Saves ~15 wks; defect in consent audit trail = non-compliance anyway | Never for audit-trail items; acceptable only for cosmetic scope |

## Scaling

Phase 2 must be staffed before launch euphoria reallocates squads — ring-fence 1 squad for the following quarter. Manual operations that survive a quarter become permanent; put expiry dates on every manual workaround with an owner. The consent/audit architecture built here becomes the platform for the next regulation; build it as a service, not app-specific screens.

## Traps

- Gold-plating dressed as compliance; re-read the regulation, not the internal spec.
- Cutting testing/evidence instead of features.
- No buffer for inspector questions; the dry-run always finds something.
- Deferring without dates and owners — deferred becomes non-compliant later.

## Follow-ups, with answers

**Legal and product disagree on "hard requirement".** Legal owns the interpretation, product owns the mechanism. Batch-vs-API was a mechanism choice; consent audit trail is not negotiable. Escalate disagreements in writing before building.

**Compliance team refuses manual operations.** Price the alternative: admin console 14 wks means cutting backfill/languages and filing a weaker plan. Show the trade; usually manual-for-a-quarter wins.

**Inspector asks for the dashboard you cut.** Show the filed phase-2 plan and accurate batch reports. Inspectors test outcomes and honesty, not UI polish.

**What if buffer is consumed by week 6?** Pre-agreed cut order: languages to 1 (with support workaround), backfill to 1 year. Decide now, not under pressure.

## Rubric

Hard vs gold-plated classification 30 · capacity maths and re-read saving 25 · manual-workaround costing 15 · buffer/evidence planning 20 · alternates 10.

## Closing (60–90 seconds)

"The spec needs 138 engineer-weeks and we have 75, so the question is what the regulation actually demands. Eleven items are hard requirements; six are our own gold-plating, and the reporting API turns out to be a mechanism choice — accurate daily batch files satisfy the rule and save 16 weeks. I would launch the compliant core with partial backfill and languages under a filed plan, run compliance operations manually for one quarter, and keep 24 weeks of buffer for the inspection dry-run. An onboarding freeze puts ₹18M a month at risk; a plain consent screen puts nothing at risk."
