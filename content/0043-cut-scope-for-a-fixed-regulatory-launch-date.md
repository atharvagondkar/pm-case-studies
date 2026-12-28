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

## Deep dive — sensitivity, failure drills and operating plan

Capacity is the first sensitivity, because 75 engineer-weeks assumes 75% usable time from two squads over ten weeks. If BAU, reviews and incident load push usable time to 65%, capacity is $2 \times 10 \times 5 \times 0.65 = 65$ engineer-weeks — still above the 51-week kept scope, but the buffer shrinks from 24 to 14 weeks. At 55% usable, capacity is 55 weeks and buffer is 4 weeks, which is no buffer at all once inspectors start asking questions. Break-even usable fraction is $51 / 100 = 51\%$: below that, even the cut plan does not fit and the pre-agreed cuts (one language, one-year backfill) must fire immediately rather than in week 6.

The second sensitivity is legal interpretation, and it is binary rather than gradual. The plan's largest saving is re-reading reporting as accurate daily batch files (4 weeks) instead of a real-time API (20 weeks). If legal or the regulator rejects that reading, kept scope rises by 16 weeks to 67 — feasible within 75, but buffer falls to 8 weeks and the partials become the shock absorber. If batch is rejected *and* phased backfill or languages are refused, scope climbs toward $67 + 11 + 6 = 84$ weeks against 75 available, and the recommendation flips: filing for a waiver or phased-compliance extension becomes rational despite assumed 30% odds, because the alternative is certain non-compliance on a hard requirement. Note the asymmetry in penalty maths: an onboarding freeze risks $40{,}000 \times 450 = 18$ million rupees of contribution a month plus fine exposure around ₹50M, while every gold-plated item deferred costs only manual effort — about 0.25 FTE for the admin console's absence. When the downside ratio is that skewed, buffer is not slack; it is insurance bought cheaply.

$$ \text{Kept scope} = 56 - 16_{\text{batch swap}} + 11_{\text{partials}} = 51 \text{ eng-weeks}, \qquad \text{break-even usable fraction} = \frac{51}{2 \times 10 \times 5} = 51\% $$

**Failure drills.** (1) *Batch report silently wrong:* a daily file passes format checks but under-reports consent revocations; detection is reconciliation totals against the consent audit trail with dual-control sign-off, trigger is any mismatch above 0.1% of records, response is same-day corrected resubmission with a proactive note to the regulator — discovered-by-us beats discovered-by-inspector. (2) *Manual compliance queue drowns:* compliance team's manual queries exceed 4 hours a day sustained, double the assumed 2, and audit evidence starts lagging; mitigation is pulling the admin console's read-only subset forward from phase 2 using buffer weeks, explicitly trading against backfill pace. (3) *Consent screens break a core journey:* revocation flow defects lock users out of payments or onboarding conversion drops more than 2 points after launch; feature-flag the new screens by cohort, keep the plain functional fallback ready, and treat journey metrics as compliance-adjacent, since a broken revocation path is itself a violation.

**30-60-90.** Days 0–30 (PM + Legal + Eng lead): written hard-versus-gold-plated classification signed by Legal, batch-reporting interpretation confirmed in writing, consent capture and audit trail building; gate is no item entering the plan without a named regulatory clause or an explicit deferral date. Days 31–60 (Both squads + Compliance Ops): revocation flow, retention/deletion jobs, breach-notification workflow, two-language consent, manual operations runbook with dual controls; gates are end-to-end evidence pack drafted and manual error rate in rehearsal under 0.1%. Days 61–90 (PM + Legal + Security): inspection dry-run, penetration test fixes, filed phase-2 plan for backfill, languages, console and partner sync with ring-fenced squad for the following quarter; gate is a dry-run with zero hard-requirement findings, or buffer weeks spent fixing findings before the fixed date arrives.

### Sources

- [Ministry of Electronics and Information Technology, Government of India](https://www.meity.gov.in/)
- [Reserve Bank of India — official site](https://www.rbi.org.in/)

## Rubric

Hard vs gold-plated classification 30 · capacity maths and re-read saving 25 · manual-workaround costing 15 · buffer/evidence planning 20 · alternates 10.

## Closing (60–90 seconds)

"The spec needs 138 engineer-weeks and we have 75, so the question is what the regulation actually demands. Eleven items are hard requirements; six are our own gold-plating, and the reporting API turns out to be a mechanism choice — accurate daily batch files satisfy the rule and save 16 weeks. I would launch the compliant core with partial backfill and languages under a filed plan, run compliance operations manually for one quarter, and keep 24 weeks of buffer for the inspection dry-run. An onboarding freeze puts ₹18M a month at risk; a plain consent screen puts nothing at risk."
