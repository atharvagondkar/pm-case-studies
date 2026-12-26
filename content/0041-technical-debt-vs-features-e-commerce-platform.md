---
title: Technical debt vs features: e-commerce platform
group: PM Cases
order: 41
---
# Technical debt vs features: e-commerce platform

> All figures below are hypothetical teaching data, invented for this case.

## Prompt, objective, constraints

Your e-commerce platform ships features slowly, incidents are rising before peak season, and engineering wants a quarter of debt paydown. Product leadership wants growth features. Decide the split. Objective: protect peak-season revenue and restore delivery velocity within 2 quarters. Constraints: peak sale is in 5 months; no hiring; checkout is the revenue-critical path.

## Clarifying questions — and assumed answers

Which debt actually hurts: where do incidents and slow delivery concentrate? What does an hour of checkout downtime cost? What is feature velocity trend? Assumed: 70% of incidents trace to checkout and inventory services; feature lead time doubled in a year (3 → 6 weeks median).

## Exhibit 1: the cost of debt, quantified (hypothetical)

| Signal | Last year | Now |
| --- | ---: | ---: |
| GMV | ₹40B/yr | ₹52B/yr |
| Checkout uptime | 99.95% | 99.80% |
| Sev-1/2 incidents per quarter | 6 | 14 |
| Median feature lead time | 3 weeks | 6 weeks |
| Change failure rate | 12% | 24% |
| Engineer time on unplanned work | 15% | 32% |

Cost maths: checkout downtime 0.20% of hours. Peak-weighted, downtime hits high-traffic periods; assume effective GMV loss 0.35% × ₹52B = **₹182M/year**, at 18% contribution margin ≈ ₹33M contribution lost. Unplanned work: 60 engineers × 32% = 19 engineer-equivalents firefighting; recovering half of that (to 16%) returns ~10 engineers ≈ a full squad. Change failure 24% means a quarter of releases cause rollback/hotfix, each costing ~2 engineer-days: 40 releases/month × 24% × 2 = 19 engineer-days/month ≈ 1 engineer full-time, plus incident risk.

Feature side: the growth roadmap's top 3 features are valued at ₹140M annual contribution combined, probability-weighted ₹90M, needing 2 squads for a quarter. Debt programme (checkout rewrite of payment orchestration, inventory service split, test automation to 70% coverage on critical paths) needs 2 squads for a quarter and is valued at: downtime halved (+₹16M contribution), unplanned work recovered (~10 engineers ≈ ₹60M/year capacity value), lead time back to 3.5 weeks (features arrive a quarter earlier — pull-forward value ~₹25M). Total ≈ **₹101M/year recurring**, vs features ₹90M one-cohort. Debt wins narrowly on maths and decisively on peak risk: a checkout Sev-1 during the peak sale (assumed ₹1.2B GMV/day) at 4 hours costs ~₹200M GMV, ₹36M contribution, plus trust.

## Recommendation: step-by-step

Split, sequenced — not 50/50 everywhere:
- **Squad 1 + 2 (platform/checkout):** debt programme, 13 weeks, with weekly reliability milestones (error budget, p95 latency, change failure rate). Hard deadline: feature freeze on checkout 3 weeks before peak.
- **Squad 3 (growth):** top feature only (assumed ₹50M EV of the ₹90M), so growth narrative and learning continue.
- **All squads:** 20% capacity reserved for unplanned work — pretending it is zero is how plans die. As debt lands, unplanned share should fall; release the reserve to features in quarter 2.
- **Guardrails:** if change failure rate is not below 15% by week 8, extend debt work and cut Squad 3's feature scope; if checkout uptime hits 99.95% for 6 consecutive weeks early, pull growth work forward.

Quarter 2: flip to 2 squads growth, 1 squad platform, because debt interest has been paid down. The split is a sequence, not a permanent tax.

## Diagram

```text
[Debt signals: uptime 99.80%, lead time 6 wks, 32% unplanned work]
      |
      +-- Squads 1+2: checkout/inventory debt programme (one quarter)
      +-- Squad 3: top growth feature only (learning continues)
      |
      v
[Returns: downtime halved + capacity recovered + pull-forward
          = ~Rs101M/yr recurring vs Rs90M feature EV]
      |
      v
[Guardrails: change failure <15% by wk 8, else extend debt work]
```

## Two alternates, and when each wins

| Option | Maths | Wins when |
| --- | --- | --- |
| All features, debt later | +₹90M EV features; peak incident risk unmitigated, lead time → 8 weeks | A competitor launch forces a feature race and peak is 12+ months away |
| Full quarter, all squads on debt | Velocity restored fastest; growth stalls a quarter, team morale/market signal suffers | Uptime below 99.5% or a Sev-1 already cost a peak event — existential reliability |

## Scaling

Debt interest compounds with traffic: at 2x GMV, downtime cost doubles while feature value grows sub-linearly (market saturates). Institutionalise: error budgets that automatically shift capacity to reliability when burned, architecture decision records, and a debt register with interest rates (incident cost/month) reviewed like a loan book. New services get paved-road templates so debt is not re-created.

## Traps

- "Refactor everything" without tying each item to incident or velocity data.
- Measuring debt by code quality scores instead of downtime, lead time and change failure.
- Scheduling debt work right up to peak with no freeze buffer.
- Letting the growth squad's feature depend on the services being rewritten.

## Follow-ups, with answers

**Engineering wants 6 months, not a quarter.** Ask which incidents the extra quarter prevents, priced. Fund in tranches against reliability milestones; open-ended rewrites are where quarters go to die.

**Leadership says features fund the company.** Agree — and show lead time doubling means each feature costs twice the capacity. Debt paydown is feature throughput investment with a 2-quarter payback.

**How do you know the rewrite will not become the next legacy?** Strangler pattern, contract tests, feature flags, no big-bang cutover. Success metric is change failure rate, not lines rewritten.

**Peak sale arrives early (competitor moves).** Freeze checkout changes immediately, staff war-room, defer debt items not yet merged. Reliability posture over roadmap pride.

## Rubric

Debt costed in downtime/capacity/velocity 35 · sequenced split with milestones 25 · peak-risk reasoning 20 · alternates 10 · institutionalising error budgets 10.

## Closing (60–90 seconds)

"Debt here is not an aesthetic complaint: downtime costs about ₹33M a year in contribution, a third of engineering capacity is firefighting, and feature lead time has doubled. The debt programme returns roughly ₹101M a year recurring and de-risks a peak day worth ₹1.2B in GMV. So two squads pay down checkout and inventory debt this quarter with reliability milestones, one squad ships the top growth feature, and we flip the ratio next quarter. Features fund the company — and right now debt is taxing every feature we ship."

One more check before committing: interview the on-call engineers and read the last ten postmortems. If the same three failure modes recur — connection-pool exhaustion, inventory oversell races, and untested payment retries — the debt list is validated by evidence, not preference. If postmortems point elsewhere, re-rank the programme before the quarter starts, because paying down the wrong debt is just a slower way to ship nothing.
