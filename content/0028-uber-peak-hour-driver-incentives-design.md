---
title: Uber peak-hour driver incentives design
group: PM Cases
order: 28
---
# Uber peak-hour driver incentives design

> All figures below are hypothetical teaching numbers, not internal data.

## Prompt, objective, constraints

Design Uber peak-hour driver incentives. Objective: ensure enough drivers online in the right zones during peak demand to keep ETAs and surge acceptable, at minimum incentive cost and without distorting driver behaviour. Constraints: drivers multi-app and chase earnings per hour; incentives can be gamed; rider prices (surge) already signal scarcity; regulation may cap surge or require earnings transparency. Success: peak completion rate and ETA targets met with incentive cost per incremental trip below contribution.

## Clarifying questions

- Peak definition: morning/evening commute, weekend nights, events, rain — which peaks fail today?
- Current gap: driver online hours shortfall by zone/hour, ETA and surge levels, cancellation rates?
- Driver earnings per hour at peak versus off-peak and versus competitors?
- Budget: incentive spend ceiling per trip/city?
- Regulatory constraints on surge, driver classification, and incentive transparency?

## Structure

Forecast demand/supply gap by zone-hour, segment drivers by responsiveness, design incentive types matched to behaviour needed (come online, stay online, relocate), and measure incrementality with holdouts.

## Model solution

**Gap analysis (hypothetical).** Evening peak 6–9 p.m.: demand 30,000 trip requests/hour across city, driver supply completes 24,000, completion rate 80%, ETA p50 9 minutes, surge averaging 1.6×. Target completion 92% requires roughly 3,600 more completed trips/hour, meaning about 3,000 additional driver-hours in the right zones (at 1.2 trips/driver-hour). Incentives must buy those hours where and when needed — citywide all-day bonuses waste most spend.

**Incentive design.** Layered, transparent, and time-boxed: (1) Quest: complete 12 trips in peak window for ₹600 bonus — rewards staying through peak, predictable for drivers. (2) Zone boost: +₹40/trip for pickups in undersupplied zones, shown on heatmap before going online — rewards relocation. (3) Streak/chain bonus for consecutive trips without going offline — reduces churn between trips. (4) Earnings guarantee for new/reactivated drivers' first peak shifts, capped, to rebuild supply. Show expected earnings clearly in driver app; opaque incentives breed distrust and gaming.

**Anti-gaming.** Minimum trip distance/duration for quest counting, no credit for cancelled or self-referred trips, GPS plausibility checks, caps per driver, and random audits. Watch for drivers going offline before peak to manufacture scarcity — quest windows and guarantees that reward early online time counter this.

**Quantification (hypothetical).** Buying 3,000 driver-hours via quests: if average blended incentive cost per incremental driver-hour (quests, zone boosts and guarantees, including payouts to drivers who would have driven anyway) is ₹220, cost = ₹6.6L/hour of peak. Incremental trips 3,600 at contribution ₹70/trip before incentives = ₹2.52L — that does not pay on trip contribution alone. Justification must include rider retention (failed peak experiences churn riders), surge moderation (lower surge lifts demand), and driver retention. Alternatively target narrower: top 10 zones where gap is worst, buying 1,200 hours for ₹2.64L to recover 1,440 trips and cut ETA where it matters. Sensitivity: if incentive elasticity is low (drivers would have come anyway), holdout measurement will show cost per incremental trip exploding — then fix base earnings/fare structure instead of bonuses. Experiment: zone-level randomised incentive levels, measure incremental online hours and completions per rupee.

**Rider side coordination.** Moderate surge as supply responds; communicate ETA honestly; offer scheduled rides and pooled options at peak to shape demand. Incentives and surge are two sides of one market-clearing system — design them together.

**Driver communication and fairness.** Publish incentive rules in plain language inside the driver app before the peak window, show progress toward quests in real time, and pay bonuses on a predictable schedule with itemised statements. Sudden rule changes mid-peak destroy trust faster than low pay. Consult driver representatives on incentive design where forums exist; drivers spot gaming loopholes and perverse effects earlier than analysts. Fairness audits check incentive earnings distribution by zone and driver tenure so the system does not quietly favour one group.

## Diagram

```text
[Peak gap: 30k requests/hr, 24k completed = 80%]
      |
      v
[Target 92% = +3,600 trips/hr = ~3,000 driver-hours in right zones]
      |
      +-- quest: 12 peak trips -> bonus (stay through peak)
      +-- zone boost +Rs40/trip (relocate to undersupplied zones)
      +-- capped guarantee for returning drivers
      |
      v
[Anti-gaming + transparent heatmap] -> cost vs contribution + ETA gain
```

## Alternate solutions

- **Higher surge only, no incentives:** wins market-clearing purity and zero incentive cost; loses rider trust, regulatory goodwill, and demand from price-sensitive riders.
- **Scheduled shifts with guaranteed pay:** wins supply predictability; loses driver flexibility that attracts supply, and edges toward employment classification risk.

## Scaling and deployment

Real-time supply/demand forecasting by zone-hour, incentive engine with caps and anti-fraud checks, driver app heatmaps and earnings transparency. Cloud: AWS (Kinesis streams, SageMaker forecasting, DynamoDB incentive state), Google Cloud (Pub/Sub, BigQuery, Vertex AI), Azure (Event Hubs, Azure ML, Cosmos DB). Geo-indexed aggregation (H3) for zone analytics; experiment platform randomising by zone/time. Earnings statements and tax reporting for incentive income built in.

## Traps

- Paying all drivers for hours they would have worked anyway.
- Citywide bonuses when the gap is ten zones for three hours.
- Opaque, ever-changing incentives drivers cannot plan around.
- Gaming: short fake trips, offline-before-peak scarcity manufacture.
- Ignoring rider churn cost of failed peaks in the ROI maths — or using it to justify unlimited spend.

## Interview follow-ups

**Q: Drivers multi-app and cherry-pick incentives?** Design quests requiring sustained online time; accept multi-apping and win on earnings per hour clarity.

**Q: Rain peak versus commute peak?** Rain is forecastable hours ahead: pre-position incentives and communicate early; commute peaks are structural, needing base supply.

**Q: Measure incrementality honestly?** Zone/time holdouts and randomised incentive levels; report cost per incremental completed trip.

**Q: Regulation caps surge?** Incentives become the main supply lever; budget accordingly and document earnings transparency.

## Deep dive — sensitivity, failure drills and operating plan

### The incentive rupee has to buy more than the trip

Evening peak: 30,000 requests an hour, 24,000 completed, target $92\%$ completion needs about 3,600 extra trips or 3,000 driver-hours at $1.2$ trips per driver-hour. At a blended ₹220 per incremental driver-hour the cost is ₹6.6 lakh per peak hour; trip contribution recovered is $3{,}600 \times ₹70 =$ ₹2.52 lakh. Per incremental trip, incentive cost is $220 / 1.2 \approx ₹183$ against ₹70 contribution — a ₹113 shortfall that rider-retention and surge-moderation value must fill. Vary the blended cost: at ₹150 per driver-hour, cost per trip falls to ₹125 (shortfall ₹55); at ₹300 — what happens if most quest payouts go to drivers who would have driven anyway — it rises to ₹250 (shortfall ₹180). Vary productivity: in congested zones at $0.9$ trips per driver-hour, even ₹220 buys trips at ₹244 each.

Break-even on trip contribution alone requires incentive cost per driver-hour of at most $70 \times 1.2 = ₹84$, which no quest will achieve. The honest flip condition therefore includes the value $v$ of avoiding a failed peak request (rider churn, future trips, lower surge):

$$\text{incentive/hour}^{*} = (70 + v) \times 1.2$$

If a saved peak request is worth ₹80 in retention value, break-even is ₹180 per driver-hour — the ₹220 plan still loses, and the narrower top-10-zones version (1,200 hours, ₹2.64 lakh, 1,440 trips) or a cheaper quest design wins. If $v$ is ₹120, break-even rises to ₹228 and the full plan clears. So the decision hinges on measuring $v$ and true incrementality; if holdouts show cost per *incremental* driver-hour above roughly ₹230, stop scaling bonuses and fix base fares/earnings structure instead.

### Failure drills

- **Offline-before-peak scarcity manufacture.** Drivers learn that going offline at 5:30 p.m. raises surge and quest generosity, so supply dips before every peak. Detection: online driver-hours in the 30 minutes pre-peak falling more than 8% versus matched days, while peak payouts rise. Mitigation: reward early online time (streaks starting pre-peak), publish quest terms a day ahead so they cannot be gamed by withholding, and never raise offers mid-peak in response to a dip.
- **Quest-chasing degrades trip quality.** Drivers rush, decline long trips that threaten the 12-trip count, or accept then cancel. Detection: cancellation rate among quest-active drivers 2 points above non-quest drivers, or average trip distance for quest completions shrinking 15%. Rollback: count only trips above a distance/duration floor, weight long trips as 1.5 quest credits, and exclude driver-cancelled trips retroactively.
- **Zone boosts empty the neighbouring zone.** The +₹40 heatmap pulls drivers from adjacent areas, whose ETA then collapses — whack-a-mole supply. Detection: completion rate in donor zones falling 4 points while boosted zones gain less than 6. Mitigation: cap boost eligibility by origin zone, smooth boosts over larger zone clusters, and judge the programme on citywide completion, not boosted-zone completion.

### 30-60-90

- **Days 0–30.** PM and Data build zone-hour gap forecasts and randomise incentive levels across matched zones; Eng lead ships quest progress and heatmap transparency in the driver app. Gate: incrementality measurable — holdout zones running with cost per incremental trip reported weekly.
- **Days 31–60.** Ops runs quests/zone boosts in the worst ten zones for evening peak; Policy/Legal reviews surge-cap and earnings-transparency compliance; Design tests plain-language quest terms with driver panels. Gate: peak completion in treated zones up at least 6 points with cost per incremental driver-hour at or below ₹200.
- **Days 61–90.** PM and Finance estimate rider-retention value $v$ from failed-request cohorts and reprice quests; Eng adds anti-gaming audits (GPS plausibility, short-trip floors). Gate: scale citywide only if $(70+v) \times 1.2$ exceeds observed incentive cost per hour; otherwise keep the narrow-zone design and revisit base earnings.

### Sources

- [Uber official site](https://www.uber.com/) — the platform whose peak supply incentives are being designed.
- [Uber Help](https://help.uber.com/) — official driver/rider help and policy pages.

## Scoring rubric

Strong answers size the zone-hour gap, layer incentives by behaviour, anti-game the design, and measure cost per incremental trip with holdouts. Weak answers propose peak bonuses for everyone.

## 60–90 second closing

"Peak incentives should buy specific driver-hours in specific zones, not subsidise the whole city. I would forecast the gap by zone and hour — hypothetically 3,000 extra driver-hours to lift evening completion from 80% toward 92% — then layer transparent quests for staying through peak, zone boosts for relocating, and capped guarantees for returning drivers, all with anti-gaming rules. The maths must be honest: incentive cost per incremental trip can exceed trip contribution, so justify spend with rider retention and surge moderation, target the worst zones first, and prove incrementality with zone holdouts. Design surge and incentives as one market-clearing system."
