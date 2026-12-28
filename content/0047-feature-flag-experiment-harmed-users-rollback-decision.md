---
title: Feature flag experiment harmed users: rollback decision
group: PM Cases
order: 47
---
# Feature flag experiment harmed users: rollback decision

> All figures below are hypothetical teaching data, invented for this case.

## Prompt, objective, constraints

An experiment behind a feature flag — new ranking for a marketplace feed — shows +4% clicks overall after 6 days. But a segment analysis shows new sellers' impressions down 31% and complaints rising; one region shows conversion down 9%. The team wants to ship; a stakeholder says the segment harm is noise. Decide: ship, roll back, or modify. Objective: capture genuine gains without silently harming a supply segment the marketplace needs. Constraints: flag allows instant rollback and segment-level targeting; peak season in 6 weeks.

## Clarifying questions — and assumed answers

Are segment results statistically sound or slicing noise? Is click lift translating to orders? How concentrated is harm? Assumed: experiment 10% of traffic, 2.1M users/arm; new-seller segment pre-registered as guardrail; orders +0.8% overall (not significant), clicks +4.1% (significant).

## Exhibit 1: results by segment (hypothetical)

| Segment | Share of traffic | Clicks | Orders | Impressions to new sellers |
| --- | ---: | ---: | ---: | ---: |
| Overall | 100% | +4.1% | +0.8% (n.s.) | −31% |
| Established sellers' listings | 78% of impressions | +5.6% | +1.9% | — |
| New sellers (<90 days) | 22% of impressions | −18% | −14% | −31% |
| Region: South | 18% of users | −2% | −9% (p<0.01) | −38% |

Mechanism hypothesis: new ranking weights historical click-through rate heavily; new sellers have no history, so they are buried — a cold-start feedback loop. South region has the highest share of new sellers, hence conversion down there. Clicks up overall because established listings are safer bets; orders barely move because variety and price competitiveness fall.

Sizing harm: new sellers = 40k active, assumed monthly GMV ₹900M through feed. Orders −14% on exposed traffic (new sellers are 22% of impressions but only ~3% of GMV, which is why overall orders can still print +0.8%); if shipped to 100%, new-seller GMV loss ≈ ₹126M/month, and new-seller churn (already 9%/month) rises — modelled +3pts → 1,200 extra seller exits/month, each worth ₹180k lifetime GMV. Supply diversity is next quarter's conversion. Gain side: orders +0.8% overall, not significant; even taken at face value on ₹30B monthly GMV = ₹240M GMV, ₹43M contribution — against new-seller losses and concentration risk. And the +0.8% may decay as assortment thins.

Statistical check: new-seller impression drop −31% with millions of impressions is not noise (standard error <0.5pt). The stakeholder's "noise" claim fails arithmetic. South conversion −9% at p<0.01 with 380k users/arm also stands.

## Recommendation: rollback decision, step by step

**Roll back the flag to 0% today.** Not because the idea is dead — ranking quality for established listings genuinely improved — but because the current model has a cold-start flaw that compounds. Shipping now and fixing later means 6 weeks of buried new sellers before peak, exactly when they should be building history.

**Fix and re-test (2–3 weeks):**
1. Exploration quota: reserve 10% of feed slots for new/low-history listings, ranked among themselves. Cost: modelled clicks −0.6pts of the +4.1; benefit: new-seller impressions restored to ~95% of baseline.
2. History features with decay and category-relative normalisation, so new sellers compete within category, not against platform-wide incumbents.
3. Guardrails pre-registered for re-test: new-seller impressions ≥ −5%, South conversion ≥ −2%, orders (not clicks) as primary metric, minimum 14 days to capture seller-side adaptation.
4. Ramp: 5% → 25% → 100% with guardrail checks at each step; auto-rollback if guardrail breaches for 2 consecutive days.

**Communicate:** tell the team the experiment succeeded at finding both a gain and a flaw — that is what flags are for. Tell affected new sellers nothing proactive (10% exposure, 6 days, no action needed), but do not repeat the exposure. Stakeholder gets the segment maths in writing.

## Diagram

```text
[Experiment: clicks +4.1%, orders +0.8% n.s.]
      |
      +-- new sellers: impressions -31%, orders -14%
      +-- South region: conversion -9% (p<0.01)
      |
      v
[Decision: roll flag back to 0% today]
      |
      v
[Fix cold-start: exploration quota for new sellers]
      |
      v
[Re-test 14+ days, orders primary, guardrails pre-registered]
      |
      v
[Ramp 5% -> 25% -> 100% with auto-rollback]
```

## Two alternates, and when each wins

| Option | Maths | Wins when |
| --- | --- | --- |
| Ship to 100%, fix cold-start next quarter | +₹43M/mo contribution if +0.8% real; −₹126M/mo new-seller GMV, churn spiral | Harm segment is small, replaceable, and gain is large and proven on orders |
| Ship excluding South region | Keeps most gain; new sellers elsewhere still buried −31% impressions | Harm is truly regional (localisation bug), not structural — here it is structural |

## Scaling

Feedback loops scale with the platform: ranking that rewards history concentrates impressions, which creates more history. Every ranking system needs an exploration budget and segment guardrails as permanent infrastructure, not experiment-by-experiment heroics. At 10x sellers, cold-start handling decides whether the marketplace stays open or becomes an incumbents' mall.

## Traps

- Primary metric = clicks while orders (money) are flat.
- Averaging away segment harm; overall +4% hid −31% where it matters.
- Calling significant segment results "noise" without checking standard errors.
- Shipping before peak with a known supply-side flaw.

## Follow-ups, with answers

**Team morale: rollback feels like failure.** Reframe with numbers: the experiment bought information for 6 days at 10% traffic instead of a peak-season supply crisis. Reward the guardrail catch publicly.

**What if exploration quota kills the click gain?** Then the gain was borrowed from new sellers, not created. Orders decide: if orders hold +0.8% with quota, ship; if orders go negative, the ranking change is not ready.

**New sellers complain publicly.** Acknowledge ranking tests, state new-seller visibility is a measured guardrail, share the fix timeline. Do not disclose experiment mechanics beyond that.

**How long to re-test?** 14 days minimum, covering two weekly seller cycles; segment guardrails checked daily with auto-rollback.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: how good would orders have to be?

The rollback rests on two uncertain numbers: the true overall orders lift (measured $+0.8\%$, not significant) and the depth of new-seller harm (orders $-14\%$ on ₹900M monthly feed GMV for that segment). Vary the orders lift first. At $+0.3\%$ on ₹30B monthly GMV, the gain is $0.003 \times ₹30\text{B} = ₹90\text{M}$ GMV, about ₹16M contribution at $18\%$. At $+2.0\%$, it is ₹600M GMV and roughly ₹108M contribution. Now vary harm: if the exploration quota only halves the new-seller order drop to $-7\%$, segment GMV loss is $0.07 \times ₹900\text{M} = ₹63\text{M}$ a month; if it restores impressions fully and the drop goes to $-2\%$, loss is ₹18M. The churn term dominates the long run: 1,200 extra seller exits a month at ₹180k lifetime GMV each is ₹216M of lifetime GMV destroyed per month of exposure, dwarfing one month's click gains. A compact flip condition:

$$\text{Ship only if } \Delta\text{Orders}_{\text{overall}} \times ₹30\text{B} > \text{new-seller GMV loss} + \frac{₹216\text{M}}{12}$$

**Break-even: with the quota halving harm to ₹63M and churn amortised at ₹18M a month, overall orders must lift by more than $(63+18)/30{,}000 \approx 0.27\%$ with a confidence interval excluding zero, and new-seller impressions must stay within $-5\%$.** The current model fails the second clause at $-31\%$ regardless of the first, which is why rollback, not a smaller ramp, is right today. Note also the South region: $-9\%$ conversion on $18\%$ of users is not a regional quirk to exclude, because the mechanism — new-seller density — exists everywhere.

### Failure drills for the re-test

Drill one: the 10% exploration quota restores impressions but the promoted new listings are low quality, so orders fall. Detection: new-seller impressions within $-5\%$ yet overall orders below $-0.5\%$ for three consecutive days at 25% ramp. Mitigation: rank within the quota by category-relative quality signals and shrink quota to $6\%$ rather than abandoning it. Drill two: established sellers game category-relative normalisation by listing in thin categories. Detection: category-switching rate among top sellers up more than $20\%$ week on week, or quota slots captured by sellers older than 90 days above $10\%$. Rollback: freeze category assignment for ranking purposes and audit. Drill three: guardrail dashboards lag, so a breach runs a full weekend before anyone acts. Detection: guardrail data freshness older than two hours. Mitigation: auto-rollback on stale guardrails, not only on breached ones — no data, no ramp.

### Operating plan

**Days 0–30 (PM, Data, Eng lead):** flag at 0%, ship exploration quota and decayed history features behind the flag, pre-register guardrails. Gate: offline replay shows new-seller impressions at or above $95\%$ of baseline. **Days 31–60 (Data, PM):** 14-day re-test at 5% then 25%, orders as primary metric, daily guardrail review. Gate: orders lift confidence interval excludes zero and South conversion within $-2\%$, else iterate, do not ramp. **Days 61–90 (Eng lead, Ops, PM):** ramp to 100% ahead of peak with auto-rollback armed; seller-communications playbook ready. Gate: two full weekly seller cycles at 100% with new-seller churn no worse than the $9\%$ monthly baseline.

There is also a timing sensitivity the headline numbers hide. Peak season is six weeks away, and new sellers need those weeks to accumulate the very history the ranking rewards. A seller buried for the next month enters peak with thin click history, so the $-31\%$ impression drop compounds into peak rather than ending when the flag flips. Rolling back today preserves roughly five selling weeks of history-building; rolling back after a two-week 'wait and see' would preserve only three, and no exploration quota in peak week can retroactively create that history.

### Sources

- [LaunchDarkly documentation — getting started with feature flags and targeting](https://launchdarkly.com/docs/home/getting-started)
- [Unleash documentation — open-source feature flag platform](https://docs.getunleash.io/)

## Rubric

Segment exhibit and significance check 30 · harm vs gain sizing 25 · rollback + fix + re-test plan 30 · alternates 15.

## Closing (60–90 seconds)

"Overall clicks are up 4%, but orders are flat and new sellers lost 31% of impressions — with millions of observations, that is not noise, it is the model burying anyone without history. Shipping would trade maybe ₹43M a month of unproven contribution for ₹126M of new-seller GMV and a churn spiral right before peak. So the flag goes to zero today, we add a 10% exploration quota and category-relative features, and we re-test with orders as the primary metric and new-seller visibility as a hard guardrail. The experiment did its job; ignoring it would waste it."
