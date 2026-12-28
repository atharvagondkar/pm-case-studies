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

## Deep dive — sensitivity, failure drills and operating plan

### Where the differentiated package breaks

The recommendation — cleaning $25\% \to 27\%$, salon held at $28\%$ with cheaper consumable kits, repair cut to $18\%$ in peak with a ₹40k earnings floor, plumbing/electrical to $24\%$ with a new-pro ramp — nets about +₹3.1M a month. Its largest single gain is cleaning: $+2\% \times ₹280\text{M} = +₹5.6\text{M}$. Stress cleaning volume: at a $27\%$ take, UC keeps $0.27 \times 700 = ₹189$ per job, or ₹134 after the ₹55 support/refund/payment cost. If higher take (passed partly into pro behaviour: fewer slots, less availability) loses cleaning jobs, break-even job loss is $5.6\text{M} / 134 \approx 41{,}800$ jobs, about $10.4\%$ of 400,000 monthly cleaning jobs. A $5\%$ volume loss (20,000 jobs) still leaves the cleaning move worth roughly $5.6 - 2.7 = +₹2.9\text{M}$; a $15\%$ loss makes it negative. Stress the repair side: the peak take cut costs $4\% \times ₹180\text{M} = ₹7.2\text{M}$ in each peak month (₹2.4M averaged over the year) plus about ₹1.5M top-ups. If repair churn nevertheless rises from $6\%$ to $7.5\%$ monthly among 8,000 pros, that is 120 extra exits at ₹18k replacement cost, or ₹2.16M a month of drag the package did not budget for.

The flip condition is therefore two-sided:

$$\text{keep package while cleaning volume loss} < 10\%\ \text{and repair peak churn} \leq 6.5\%$$

If cleaning volume falls beyond roughly $10\%$, revert cleaning to $25\%$ (the case's pre-committed guardrail uses churn above $7\%$ or fulfilment below $96\%$ — volume is the earlier signal). If repair churn stays above $7\%$ despite the $18\%$ peak take and floor, the problem is not take rate but job density/travel, and further take cuts just donate margin; spend instead on routing density and kit subsidies. Conversely, if cleaning holds volume at $27\%$, cleaning to $28\%$ (+₹2.8M) is the next lever — before touching repair, exactly as the case argues.

### Failure drills

- **Earnings-floor gaming.** Repair pros stay "available" six days, accept $90\%$ of jobs on paper, but reject far or low-value jobs through slow responses and rescheduling, collecting top-ups while fulfilment rots. Detection: top-up recipients' completed-jobs-per-available-day in the bottom quartile, or reschedule rate above 8%. Mitigation: eligibility keyed to completed jobs and response time, not acceptance alone; top-up paid only above a completed-jobs floor.
- **Salon kit subsidy becomes a resale channel.** Consumable kits at cost-plus are resold outside the platform, so pro costs do not fall from ₹220 toward ₹185 and salon net does not rise. Detection: kit purchase volume per salon pro exceeding job-implied usage by 30%, with pro-reported consumable costs flat. Rollback: tie kit quantity to completed jobs, brand/portion kits for platform use, and audit the top decile of buyers.
- **New-pro ramp attracts churn-and-return.** Plumbing/electrical pros quit after the 10-job $10\%$-take ramp and rejoin under a relative's account, harvesting the ramp repeatedly while months 2–4 churn never improves. Detection: new-pro accounts sharing device, bank account or address with exited pros; ramp-cohort month-3 retention no better than pre-ramp cohorts. Mitigation: identity deduplication at onboarding and ramp eligibility once per verified identity.

### 30-60-90, timed before summer peak

- **Days 0–30.** PM and Data build category-city cells with bottom-decile pro earnings (not averages) baselined; Ops verifies repair pro counts and outside-option wages city by city. Gate: no take change in any cell where bottom-decile net is already below the local outside option.
- **Days 31–60.** Eng lead implements differentiated take, peak repair rate and floor top-up calculation in shadow mode; Pro Ops communicates terms with worked earnings examples; Legal reviews partner-guarantee framing. Gate: shadow payouts reconcile to current payouts within 1% and pro comprehension checks pass in pilot cities.
- **Days 61–90.** PM pilots cleaning $27\%$ and plumbing $24\%$ in matched cities, holding existing pros' terms where promised; Finance tracks contribution per job and replacement costs. Gate: scale only if cleaning volume loss stays under 5% and fulfilment at or above 96%; repair peak terms lock before March, with the auto-revert triggers armed.

### Sources

- [Urban Company official site](https://www.urbancompany.com/) — the home-services platform whose take rate is being set.
- [Urban Company investor relations](https://investorrelations.urbancompany.com/) — official partner-earnings disclosures and company filings.

## Rubric

Per-category unit economics incl. pro net 30 · churn/replacement costing 20 · differentiated recommendation with floor 25 · alternates 10 · guardrails and test design 15.

## Closing (60–90 seconds)

"A uniform three-point rise earns ₹25M a month on paper and spends it back on repair-pro churn, unfilled peak jobs and rework. These categories are not one market: cleaning pros net ₹37k against a ₹28k outside option, repair pros net ₹32k against ₹35k. So raise take where supply is plentiful, cut it in peak-season repair, and guarantee a ₹40k floor for available pros. That nets about ₹3M a month of durable contribution and protects the scarcest supply we have — which is what take rate is ultimately buying."
