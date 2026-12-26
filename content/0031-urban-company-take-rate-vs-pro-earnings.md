---
title: Urban Company take rate vs pro earnings
group: PM Cases
order: 31
---
# Urban Company take rate vs pro earnings

> All figures below are hypothetical teaching data, invented for this case.

## Prompt, objective, constraints

Urban Company takes a commission (take rate) from every home-service job. Finance wants take rate up 3 points; pros say earnings after travel, consumables and idle time are too thin, and churn is rising in repairs. Decide the take-rate policy. Objective: contribution per job up, without pro churn rising in scarce categories. Constraints: customer prices cannot rise more than 5% this year; pros are partners, not employees, so earnings floors must be framed as partner guarantees.

## Clarifying questions — and assumed answers

Which categories are supply-constrained vs demand-constrained? What do pros actually net per hour after costs? Where does churn bite — new pros or tenured? Assumed: cleaning is demand-constrained (plenty of pros), AC/appliance repair is supply-constrained in summer; churn is worst in months 2–4.

## Exhibit 1: unit economics per job (hypothetical)

| Category | Jobs/mo | Avg ticket | Take rate | UC revenue | Pro gross | Pro costs* | Pro net/job | Jobs/day/pro |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Cleaning | 400k | ₹700 | 25% | ₹175 | ₹525 | ₹140 | ₹385 | 4 |
| Salon at home | 250k | ₹1,100 | 28% | ₹308 | ₹792 | ₹220 | ₹572 | 4 |
| AC/appliance repair | 200k | ₹900 | 22% | ₹198 | ₹702 | ₹260 | ₹442 | 3 |
| Plumbing/electrical | 150k | ₹650 | 22% | ₹143 | ₹507 | ₹180 | ₹327 | 4 |

*Travel, consumables, tools amortisation. Blended take revenue = 400k×175 + 250k×308 + 200k×198 + 150k×143 = ₹70M + ₹77M + ₹39.6M + ₹21.5M ≈ **₹208M/month**. Support, refunds and payment costs run ₹55/job = ₹55M, leaving contribution ≈ ₹153M before fixed costs.

Pro monthly net: cleaning 4 jobs × 24 days × ₹385 ≈ **₹37k**; repair 3 × 24 × ₹442 ≈ **₹32k**, with summer peaks and winter troughs. A repair pro's outside option (own shop, local aggregator) is ~₹35k with no rating pressure. That gap is the churn story.

## Step-by-step: what a uniform +3 points does

Total GMV = 400k×700 + 250k×1,100 + 200k×900 + 150k×650 = ₹280M + ₹275M + ₹180M + ₹97.5M = ₹832.5M. A uniform +3 points gains 3% × ₹832.5M = **₹25M/month**. But pro net falls ₹21–₹33/job. Model the drag: repair pro churn 6% → 9%/month in peak; replacing a trained repair pro costs ~₹18k (recruiting, training, kit, early refunds). With 8,000 repair pros, +3 points of churn = 240 extra exits × ₹18k = **₹4.3M/month**. Unfilled peak demand at 4% of repair jobs: 8,000 jobs × (₹198 − ₹55) ≈ **₹1.1M** lost contribution. Rushed jobs push rework 3% → 5%; each rework costs ₹450, so 200k × 2% × ₹450 = **₹1.8M/month**. Total drag ≈ ₹7.2M against ₹25M gain — finance wins the spreadsheet while the marketplace loses its scarcest supply heading into summer, and repeat customers who got no pro do not come back.

## Recommendation: differentiated take with an earnings floor

- **Cleaning 25% → 27%** (demand-constrained; pro net ₹37k vs ~₹28k outside option): +2% × ₹280M = **+₹5.6M/month**.
- **Salon stays 28%**; sell consumable kits at cost-plus to cut pro costs ₹220 → ₹185, raising pro net without touching take.
- **Repair 22% → 18% in peak months (Mar–Jun)**, 22% off-peak, plus a minimum-earnings guarantee: pros available 6 days/week accepting 90% of assigned jobs are topped up to ₹40k/month. Cost: −4% × ₹180M for 4 months ≈ −₹2.4M/month averaged, plus top-ups ~₹1.5M/month. Benefit: churn held at 6%, peak fulfilment protected.
- **Plumbing/electrical 22% → 24%**, with take at 10% for a new pro's first 10 jobs (months 2–4 churn is an onboarding problem): net ≈ **+₹1.4M/month** after ramp cost.

Net: +5.6 + 1.4 − 2.4 − 1.5 ≈ **+₹3.1M/month** durable contribution. Present it to finance as trading ₹25M of fragile gain for ₹3M plus a supply moat; if more is needed, cleaning to 28% (+₹2.8M) before touching repair.

## Diagram

```text
[Categories are not one market]
  Cleaning Rs37k net vs Rs28k outside  -> take 25% -> 27%
  Salon Rs572/job, supply OK           -> hold 28%, cut pro costs
  Repair Rs32k net vs Rs35k outside    -> take 22% -> 18% in peak
  Plumbing/electrical                  -> 22% -> 24%, new-pro ramp
      |
      v
[Earnings floor Rs40k for available pros] -> net +~Rs3.1M/mo durable
      |
      v
[Auto-revert if churn/fulfilment guardrails breach]
```

## Two alternates, and when each wins

| Option | Maths | Wins when |
| --- | --- | --- |
| Uniform +3 points | +₹25M/mo gross, ~₹7M drag, churn concentrated in repair | Supply is abundant everywhere and outside options are weak |
| Flat pro subscription ₹2,999/mo, take 10% | A 96-job cleaning pro pays ₹3k vs ₹16.8k commission today; UC loses ~₹13.8k/pro unless volume explodes | Pros value predictability above all and UC wants to be a tools/SaaS business, not a marketplace |

## Scaling

At 5x jobs, take rates need category-by-city granularity: repair scarcity in Delhi summer differs from Bengaluru. Run take-rate experiments per category-city cell with the bottom decile of pro earnings as guardrail — that decile churns first, averages hide it. Earnings guarantees need anti-gaming rules: online-but-rejecting-far-jobs behaviour must reduce top-up eligibility.

## Traps

- Quoting pro gross instead of net after travel and consumables.
- Averaging across categories when the binding constraint is peak-season repair supply.
- Raising take and customer price together — demand and supply shrink simultaneously.
- Ignoring rework and refund costs when pros rush to protect hourly earnings.

## Follow-ups, with answers

**Pros demand take capped at 15% — response?** Show the stack: at 15% on cleaning, UC revenue ₹105 vs ₹55 variable cost leaves ₹50 for training, insurance and demand generation. Offer the earnings floor and kit subsidies — worth more to a pro than two points of take.

**How do you test without angering pros?** Randomise by city-category cell for new pros; existing pros keep terms for 6 months. Measure churn, rework, fulfilment — not just revenue.

**What if cleaning pros churn at 27%?** Pre-committed revert: churn above 7%/month or fulfilment below 96% automatically rolls the increase back.

**Customer price +5% instead?** Cleaning +₹35; at elasticity −0.8 volume falls 4% (16k jobs, ~₹1.9M contribution lost) while UC's 25% share of the rise on the remaining 384k jobs ≈ +₹3.4M, for a net of roughly +₹1.4M after the volume loss. Viable — but spend it on repair pro earnings, not margin.

## Rubric

Per-category unit economics incl. pro net 30 · churn/replacement costing 20 · differentiated recommendation with floor 25 · alternates 10 · guardrails and test design 15.

## Closing (60–90 seconds)

"A uniform three-point rise earns ₹25M a month on paper and spends it back on repair-pro churn, unfilled peak jobs and rework. These categories are not one market: cleaning pros net ₹37k against a ₹28k outside option, repair pros net ₹32k against ₹35k. So raise take where supply is plentiful, cut it in peak-season repair, and guarantee a ₹40k floor for available pros. That nets about ₹3M a month of durable contribution and protects the scarcest supply we have — which is what take rate is ultimately buying."
