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

## Deep dive — sensitivity, failure drills and operating plan

Everything hinges on measured lift, so solve for the lift at which each option stops working. Under renegotiated terms — flat ₹45M, success fee 10% of incremental contribution, ₹4M integration — net year-one value is $0.9 \times 15.6\text{B} \times L \times 0.18 - 49\text{M}$, where $L$ is lift on touched sessions. Setting that to zero gives $L \approx 49 / 2{,}527 \approx 1.9\%$. At the reference-checked 3.5% lift, net is about +₹39M as modelled; at 2% lift it is roughly +₹2M, essentially break-even; at 5% it rises to about +₹77M. The vendor's list pricing is far less forgiving: a 1.2%-of-attributed-GMV fee of ₹187M plus integration needs incremental contribution above ₹191M, requiring lift of $191 / (15.6\text{B} \times 0.18) \approx 6.8\%$ — above even the vendor's claimed 6%. That single inequality is the negotiation: any fee structure whose break-even lift exceeds the vendor's own claim is a transfer, not a partnership.

Build-side sensitivity runs the other way. Year-three in-house value assumes 4.5% lift on ₹22.5B touched GMV: contribution about ₹182M, net ₹137M after team and infra. If the in-house model plateaus at 3% lift, contribution is $22.5\text{B} \times 0.03 \times 0.18 \approx 121$ million rupees and net about ₹76M — below the buy option's roughly ₹82M at 3.5% vendor lift. So the month-12 gate is quantitative, not tribal: migrate only if the shadow model demonstrably reaches at least 80% of vendor lift in holdout tests, because at parity-minus the asset value must compensate for the contribution gap. Timing sensitivity compounds this: missing peak costs an assumed ₹30M of contribution, which is why a six-week vendor integration beats a seven-month build even before the crossover maths, and why contract length (18 months, exit at 12) is matched to the month 20–24 crossover rather than to the vendor's preferred three-year term.

$$ L^{*}_{\text{renegotiated}} \approx \frac{45 + 4}{0.9 \times 15.6\text{B} \times 0.18} \approx 1.9\%, \qquad L^{*}_{\text{list price}} \approx \frac{187 + 4}{15.6\text{B} \times 0.18} \approx 6.8\% > 6\% \text{ claimed} $$

**Failure drills.** (1) *Attribution creep:* vendor reports lift on attributed GMV while the 5% holdout shows under 1% incremental lift after four weeks; trigger the contractual termination-for-low-lift clause at month 3 rather than debating dashboards for a year. (2) *Latency breach at peak:* recommendation calls exceed the 80ms budget at 2.2x peak traffic, degrading the very sessions they monetise; mitigation is cached head-SKU recommendations, precomputed embeddings, and a circuit breaker that falls back to rule-based slots instead of queueing. (3) *Data leakage into vendor training:* clickstream shared for model training appears in the vendor's cross-retailer improvements; detection is contract audit rights plus canary catalogue items, response is suspending data feeds and invoking the no-training clause with data-export demands.

**30-60-90.** Days 0–30 (PM + Legal + Data): negotiate flat-plus-success-fee terms with holdout measurement, data-residency and export clauses, baseline rule-based performance on the permanent 5% holdout; gate is a signed break-even lift under 2% on paper. Days 31–60 (Eng lead + Vendor team): integrate top three surfaces, latency testing at peak-shaped load, shadow in-house model training on the same interaction data; gates are p95 latency inside 80ms and holdout lift measurable weekly. Days 61–90 (Data Science + PM): first lift readout against the 1.9% break-even, placement-level analysis of where lift actually comes from, build-team staffing decision; gates are measured lift at or above 2.5% to continue, shadow model trajectory toward 80% of vendor lift, and peak-season freeze respected.

Session growth cuts both ways in the vendor comparison. At 40M sessions a month growing with GMV, a percentage-of-GMV fee scales automatically with success, while the flat fee becomes relatively cheaper every quarter — another reason to cap fee escalation contractually. For the build option, growth raises inference cost but also training data volume, which is the asset that lets lift climb from 2.5% toward 4.5% instead of plateauing at vendor parity.

### Sources

- [Google Cloud — Recommendations AI](https://cloud.google.com/recommendations)
- [AWS — Amazon Personalize documentation](https://docs.aws.amazon.com/personalize/)

## Rubric

Attribution-fee trap identified 25 · 3-year crossover maths 30 · buy-with-exit recommendation 25 · measurement/holdout 10 · alternates 10.

## Closing (60–90 seconds)

"The vendor's pricing is the case: 1.2% of attributed GMV is ₹187M against ₹98M of incremental contribution — it loses money even if their lift claims are true. Renegotiated to flat plus a share of measured incremental contribution, buying wins year one and makes peak season. Building wins from about month twenty and leaves us an asset. So buy for 18 months with a holdout auditing every claim, build behind it with a small team, and decide at month twelve on evidence. We rent speed; we do not rent the margin forever."

Finally, protect the negotiating position in writing: price caps on renewal, export of all interaction data and embeddings in open formats, and no vendor training on our clickstream for other retailers. A recommendation engine improves with data; the contract must ensure the improvement accrues to us, whether we ultimately build or keep buying.
