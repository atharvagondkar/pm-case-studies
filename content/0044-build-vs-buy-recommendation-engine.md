---
title: Build vs buy: recommendation engine
group: PM Cases
order: 44
---
# Build vs buy: recommendation engine

> All figures below are hypothetical teaching data, invented for this case.

## Prompt, objective, constraints

Your e-commerce platform's recommendations are rule-based ("customers also bought"). A vendor offers an AI recommendation engine; engineering proposes building in-house. Decide. Objective: maximise incremental contribution over 3 years, live before peak season in 5 months. Constraints: catalogue 2M SKUs, 40M sessions/month; data science team is 6 people with other commitments; latency budget 80ms for recommendation calls.

## Clarifying questions — and assumed answers

What lift is realistic, and how will we measure incrementality? What does the vendor charge at our scale? What data must leave our walls? Assumed: recommendations touch 30% of GMV; vendor claims +6% conversion on touched sessions, references suggest +3–4% real; vendor fee 1.2% of attributed GMV.

## Exhibit 1: three-year economics (hypothetical)

GMV ₹52B/year growing 20%/year. Touched GMV = 30% ≈ ₹15.6B year 1. Contribution margin 18%.

| Line | Buy (vendor) | Build (in-house) |
| --- | ---: | ---: |
| Time to live | 6 weeks | 7 months (misses peak) |
| Conversion lift on touched sessions | +3.5% | +2.5% yr1, +4.5% by yr3 |
| Incremental GMV yr1 | ₹15.6B × 3.5% = ₹546M | ₹0 for 7 months, then ~₹160M |
| Incremental contribution yr1 (18%) | ₹98M | ₹29M |
| Vendor fee yr1 (1.2% of attributed GMV*) | −₹187M | — |
| Team cost yr1 | 1 engineer integration ≈ ₹4M | 5 engineers + 2 DS ≈ ₹28M |
| Infra yr1 | included | ₹9M |
| **Net yr1** | **−₹93M** | **−₹8M** |

*Attributed GMV = all GMV through recommendation slots, not incremental — the vendor's pricing model is the trap. Fee = 1.2% × ₹15.6B = ₹187M against ₹98M incremental contribution. Even at claimed +6% lift, contribution ₹168M < fee ₹187M. The vendor deal as priced cannot win; negotiate fee on incremental GMV (measured by holdout) or a flat SaaS fee.

Renegotiated buy: flat ₹45M/year + success fee 10% of incremental contribution. Net yr1 = 98 − 45 − 10 − 4 = **+₹39M**, live before peak.
Build 3-year view: lift matures to 4.5%, touched GMV grows with platform: yr3 touched ≈ ₹22.5B, incremental GMV ≈ ₹1.01B, contribution ₹182M, costs ~₹45M (team+infra) → net **+₹137M/yr** by yr3, plus the asset: models, data pipelines, team skill. Buy 3-year: contribution at 3.5% lift on ₹22.5B = ₹142M, fees ~₹60M → net +₹82M/yr, no asset, renewal leverage with vendor.

Crossover: build overtakes buy around month 20–24. Peak season timing argues buy-now; long-run economics argue build. 

## Recommendation: buy with an exit, build behind it

Sign vendor for 18 months on renegotiated terms (flat + incremental success fee, holdout-based measurement, data-processing terms keeping raw user data in our cloud, termination for convenience at month 12). Simultaneously staff a 3-person build team (not 7) to reach parity on the top 3 surfaces by month 15, using vendor period to learn which placements actually drive lift. Decision gate at month 12: if in-house shadow model reaches 80% of vendor lift in offline/holdout tests, migrate; else renew vendor and redeploy team.

Measurement discipline: permanent 5% holdout (rule-based) so lift claims are audited monthly. Without a holdout, attribution arguments will consume the relationship.

## Diagram

```text
[Vendor: fee 1.2% of attributed GMV = Rs187M vs Rs98M contribution]
      |
      +-- Pure buy at list price -> net -Rs93M yr1 (reject)
      +-- Pure build -> net -Rs8M yr1, misses peak
      +-- Buy renegotiated (flat Rs45M + 10% success) + build behind it
      |
      v
[Live before peak, net +Rs39M yr1] -> in-house net +Rs137M/yr by yr3
      |
      v
[Holdout-measured lift] -> exit vendor from strength
```

## Two alternates, and when each wins

| Option | Maths | Wins when |
| --- | --- | --- |
| Pure build, skip vendor | Yr1 net −₹8M, misses peak (peak month GMV 2.2x average — missing it costs ~₹30M contribution) | Peak is 9+ months away and DS team is uncommitted |
| Pure buy, no build team | Net +₹39M yr1 → +₹82M yr3, but renewal pricing power sits with vendor | Recommendations are not core differentiation and catalogue/data are commodity |

## Scaling

At 5x sessions, inference latency and cost dominate: precompute embeddings, cache head-SKU recommendations, real-time only for session context. Vendor fees scaling with GMV become punitive exactly when you succeed — cap fee escalation in contract. In-house, the scaling asset is experimentation velocity: 20 ranking tests/quarter vs vendor's roadmap queue.

## Traps

- Paying % of attributed (not incremental) GMV — the single most expensive line in the exhibit.
- Comparing vendor's claimed lift with build's conservative lift.
- Ignoring peak timing; a better engine after peak is worth less than a good engine before it.
- No holdout, so nobody can prove anything at renewal.

## Follow-ups, with answers

**Vendor refuses flat fee.** Walk-away test: fee must be < incremental contribution at independently measured lift. Offer 15% of incremental contribution with holdout measurement — if they believe +6%, they earn more. Refusal is information.

**Engineering says build is 3 months.** Their estimate excludes data pipeline hardening, experimentation framework and on-call. Reference-class: similar builds took 6–9 months. Plan on 7, celebrate 5.

**Data privacy: vendor wants clickstream.** Keep raw data in our VPC; vendor model runs via API on anonymised features or in our cloud tenant. Non-negotiable for a consumer platform.

**What if lift is zero?** Holdout shows it in 4 weeks; termination clause at month 3 for <1% lift. Cap downside contractually before signing.

## Rubric

Attribution-fee trap identified 25 · 3-year crossover maths 30 · buy-with-exit recommendation 25 · measurement/holdout 10 · alternates 10.

## Closing (60–90 seconds)

"The vendor's pricing is the case: 1.2% of attributed GMV is ₹187M against ₹98M of incremental contribution — it loses money even if their lift claims are true. Renegotiated to flat plus a share of measured incremental contribution, buying wins year one and makes peak season. Building wins from about month twenty and leaves us an asset. So buy for 18 months with a holdout auditing every claim, build behind it with a small team, and decide at month twelve on evidence. We rent speed; we do not rent the margin forever."

Finally, protect the negotiating position in writing: price caps on renewal, export of all interaction data and embeddings in open formats, and no vendor training on our clickstream for other retailers. A recommendation engine improves with data; the contract must ensure the improvement accrues to us, whether we ultimately build or keep buying.
