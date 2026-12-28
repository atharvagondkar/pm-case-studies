---
title: Food delivery fees and free-delivery thresholds
group: PM Cases
order: 33
---
# Food delivery fees and free-delivery thresholds

> All figures below are hypothetical teaching data, invented for this case.

## Prompt, objective, constraints

Your food-delivery platform charges ₹40 delivery fee, free above ₹499. Contribution per order is thin, competitors advertise "free delivery", and riders cost more at peak. Redesign fees and thresholds. Objective: contribution per order up ₹15 within two quarters, order volume down no more than 3%. Constraints: restaurant commission is fixed by contract this year; no surge pricing on food prices.

## Clarifying questions — and assumed answers

What is basket distribution around ₹499? How does conversion respond to delivery fee by distance? What share of orders are subscription members? Assumed: median basket ₹420; 38% of orders already exceed ₹499; members are 25% of orders and get free delivery above ₹199 today.

## Exhibit 1: per-order economics today (hypothetical)

| Line | Per order |
| --- | ---: |
| Average order value (AOV) | ₹420 |
| Restaurant commission (20%) | +₹84 |
| Delivery fee collected (avg, after free orders) | +₹22 |
| Rider payout | −₹65 |
| Payment, support, refunds | −₹18 |
| Discounts funded by platform | −₹25 |
| **Contribution** | **−₹2** |

10M orders/month at −₹2 = −₹20M/month. The business is a basket-size problem disguised as a fee problem: at AOV ₹550, commission is ₹110 and contribution ≈ +₹2 even with free delivery (110 − 65 rider − 18 payment/support − 25 discounts) — still thin, which is why basket size alone does not fix it.

## Step-by-step: three threshold scenarios

Basket distribution (hypothetical): <₹299: 30% of orders, ₹300–498: 32%, ₹499–699: 24%, ₹700+: 14%.

**Scenario A — lower threshold to ₹399.** Orders ₹399–498 (about 16% of total) stop paying ₹40: fee loss 1.6M × ₹40 = −₹64M/month. Basket uplift: users at ₹320–398 add items to cross ₹399; assume 8% of all orders add ₹70 average → GMV +₹56M, commission +₹11M, and those orders' delivery fee was already partly waived... net ≈ **−₹53M/month**. Volume +2% from "free delivery" perception adds 200k orders × ~₹0 contribution = ~0. Scenario A buys volume with contribution we do not have.

**Scenario B — raise threshold to ₹599.** Orders ₹499–598 (~13%) now pay ₹40 or top up. Assume 60% top up by ₹80 (commission +₹16 each), 40% pay the fee. Gain: 1.3M × (0.6×16 + 0.4×40) = 1.3M × ₹25.6 ≈ **+₹33M/month**. Volume loss: fee-sensitive users churn some orders; assume −1.5% orders = 150k × ₹10 average contribution on those larger baskets ≈ −₹1.5M. Net ≈ **+₹31.5M/month**, contribution/order +₹3.2. Not yet the ₹15 target.

**Scenario C — distance-tiered threshold + subscription push (recommended).** Rider cost is distance-driven: <2km ₹45, 2–5km ₹65, >5km ₹95. Set free-delivery threshold by distance: ₹349 / ₹499 / ₹699, fee ₹30/₹45/₹70 below threshold. Short-distance orders (45% of volume) get a lower threshold — cheap to serve, high conversion lift. Long-distance small baskets (the worst contribution: ₹300 basket, ₹95 rider) now pay ₹70 or top up to ₹699. Modelled: fee collected +₹9/order average, AOV +₹28 from top-ups (commission +₹5.6), volume −1% net. Contribution gain ≈ 10M × (9 + 5.6) − volume drag ≈ **+₹140M/month**, i.e. +₹14/order — essentially the target. Add subscription repricing: ₹149/month membership with free delivery above ₹299 within 5km; if members rise 25% → 32% of orders and member frequency is 1.6x, incremental orders ≈ 700k/month at +₹12 contribution = +₹8.4M, minus fee forgone on existing member orders ~₹6M. Net small positive, retention gain is the real return.

Peak rider cost: add ₹15 peak delivery fee 7–10pm on orders below threshold only (members exempt). 30% of orders are peak, half below threshold: 1.5M × ₹15 = **+₹22.5M/month**, and it nudges flexible users off-peak, cutting rider surge payouts.

Combined C + peak fee: contribution/order from −₹2 to roughly **+₹14**, volume −1 to −2%. Objective met.

## Recommendation

Ship distance-tiered thresholds with the map shown at checkout ("Free above ₹349 — this restaurant is 1.4km away"), peak fee below threshold, and membership repriced as above. A/B test by city clusters, not users, because rider supply is shared. Guardrails: order volume, member churn, rider earnings/hour (must not fall), restaurant complaints.

## Diagram

```text
[Contribution -Rs2/order]  AOV Rs420, fee Rs40 free above Rs499
      |
      +-- A: lower threshold Rs399 -> -Rs53M/mo  (reject)
      +-- B: raise threshold Rs599 -> +Rs31.5M/mo (not enough)
      +-- C: distance-tiered Rs349/499/699 + fees Rs30/45/70 (ship)
      |
      v
[Peak fee below threshold + membership repricing]
      |
      v
[Contribution -> ~+Rs14/order, volume -1 to -2%]
```

## Two alternates, and when each wins

| Option | Maths | Wins when |
| --- | --- | --- |
| Free delivery for everyone, commission +3pts at renewal | Fee loss ₹22/order avg; commission gain ₹12.6/order at AOV 420 — still short, restaurants revolt | A competitor makes free delivery table stakes and restaurant contracts are up for renewal |
| Flat ₹25 fee, no threshold | Fee collected ₹25 vs ₹22 today (+₹3/order) but AOV top-up incentive dies; AOV −₹20 modelled, commission −₹4 | Simplicity/marketing clarity outweighs basket engineering, e.g. a new-city launch |

## Scaling

At 3x orders, thresholds should vary by city tier and restaurant density, computed from rider-cost curves rather than set by hand. Basket top-up recommendations ("add ₹61 for free delivery") become a ranking problem: suggest high-margin, fast-prep items or kitchen delays erase the gain. Watch gaming: restaurants inflating menu prices to help users cross thresholds.

## Traps

- Judging thresholds on fee revenue alone; commission on topped-up baskets is half the prize.
- One threshold for all distances when rider cost varies 2x.
- Counting member orders as incremental without subtracting fees members would have paid.
- A/B testing by user while riders serve both arms — supply contamination.

## Follow-ups, with answers

**Competitor launches free delivery above ₹199 — respond?** Match only within 2km where rider cost is ₹45 and our threshold is already ₹349; matching everywhere costs ~₹90M/month. Compete on delivery time in dense zones instead.

**Riders say peak fee cuts their orders.** Peak fee applies below threshold; members exempt. Modelled peak volume −4%, but rider payout per hour rises because off-peak shifting smooths supply. Share the data with rider partners before launch.

**What if AOV top-up does not materialise?** Scenario C still gains ~₹9/order from fees alone; threshold tiers can be raised one notch. The A/B test reads top-up rate in week one.

**Why not raise commission now?** Contractually fixed this year, and restaurants would pass it into menu prices, shrinking baskets — the opposite of the goal.

## Deep dive — sensitivity, failure drills and operating plan

### Scenario C wins on top-ups; check what happens without them

Distance-tiered thresholds (₹349/₹499/₹699 by distance, fees ₹30/₹45/₹70 below threshold) are modelled to add ₹9 per order in fees and ₹28 of AOV, worth $0.20 \times 28 = ₹5.6$ commission — together about ₹14.6 per order, or roughly ₹140M a month on 10M orders after volume drag, plus ₹22.5M from the peak fee. Stress the top-up: if AOV rises only ₹10 instead of ₹28, commission gain falls to ₹2 per order and total gain to about $10\text{M} \times (9 + 2) = ₹110\text{M}$, or ₹11 per order — short of the ₹15 target even with the peak fee adding about ₹2.25 per order averaged across all orders. Stress fee collection: if users instead abandon or shift to pickup and fee collected rises only ₹5, with AOV up ₹10, gain is $10\text{M} \times 7 = ₹70\text{M}$, or ₹7 per order — half the objective, and contribution only reaches about +₹5. Stress volume: at $-5\%$ orders rather than $-1$ to $-2\%$, the drag at roughly ₹14 contribution on lost orders is about $500{,}000 \times 14 = ₹7\text{M}$ — surprisingly small against ₹140M, which tells you volume loss within the $-3\%$ constraint is not the binding risk; basket behaviour is.

Break-even for the ₹15-per-order objective (₹150M a month), crediting the peak fee's ₹22.5M, requires fee-plus-commission gains of:

$$\frac{150 - 22.5}{10\text{M}} = ₹12.75\ \text{per order}$$

With fee collection at +₹9, that needs commission of ₹3.75, i.e. AOV uplift of about ₹19. Below roughly ₹19 of top-up AOV, Scenario C misses the target and the recommendation flips to Scenario B-plus: raise the mid-distance threshold toward ₹599 and accept the volume risk, or reprice membership harder. Above ₹19, C is comfortably the right answer and B's blunter threshold is unnecessary.

### Failure drills

- **Top-up items clog kitchens.** "Add ₹61 for free delivery" suggestions push slow-prep or low-margin items; prep time rises, rider wait rises, and delivery times degrade exactly at peak. Detection: order-to-pickup time up 3 minutes in treated cities, or top-up item share concentrated in high-prep categories. Mitigation: restrict suggestions to fast-prep, high-margin items, cap suggestions when kitchen load is high, and judge top-ups on contribution after rider-wait cost.
- **Long-distance users feel punished and churn to a rival.** The ₹70 fee beyond 5km reads as a penalty on suburban households with fewer restaurant choices; order frequency there collapses beyond the modelled $-1\%$. Detection: order volume beyond 5km down more than 8% versus control cities, or member churn in outer zones up 3 points. Rollback: soften the outer tier (₹599 threshold, ₹55 fee) in low-density cities and protect members within 5km as designed, rather than abandoning distance tiering everywhere.
- **Restaurants game the threshold.** Menu prices inflate so baskets cross thresholds sooner, AOV rises on paper, conversion and repeat fall, and commission gain is borrowed from future demand. Detection: menu-price index for treated-city restaurants rising 4% faster than control, with items-per-order flat. Mitigation: price-parity monitoring, threshold based on post-discount basket excluding inflated staples, and restaurant-level warnings before delisting threats.

### 30-60-90 by city cluster

- **Days 0–30.** PM selects matched city clusters (rider supply is shared, so user-level A/B would contaminate); Data baselines fee collected, AOV, distance mix and rider earnings per hour. Gate: clusters matched within 5% on AOV and distance mix before launch.
- **Days 31–60.** Eng lead ships distance-tiered thresholds with checkout explanation ("free above ₹349 — 1.4km away"), peak fee below threshold, and top-up suggestions restricted to fast-prep items; Ops briefs rider partners with earnings modelling. Gate: week-one top-up rate and AOV uplift read against the ₹19 break-even line; rider earnings per hour not below baseline.
- **Days 61–90.** PM and Finance read contribution per order, volume and member churn by distance band; Marketing launches repriced membership (₹149, free above ₹299 within 5km). Gate: scale if contribution gain annualises to at least ₹12.75 per order before peak fee and volume loss stays within 3%; otherwise raise mid-distance threshold one notch and retest.

### Sources

- [Zomato official site](https://www.zomato.com/) — a major Indian food-delivery platform facing these fee/threshold trade-offs.
- [Food Safety and Standards Authority of India](https://www.fssai.gov.in/) — the Indian food regulator whose licensing rules govern restaurant partners.

## Rubric

Per-order exhibit 20 · scenario maths incl. top-up commission 35 · distance logic and peak pricing 20 · alternates 10 · test design and guardrails 15.

## Closing (60–90 seconds)

"We lose ₹2 an order because a ₹300 basket five kilometres away costs ₹95 to deliver and pays the same fee as a ₹600 basket next door. I would tier the free-delivery threshold by distance — ₹349, ₹499, ₹699 — add a peak fee below threshold, and reprice membership around short-distance frequency. That is roughly ₹16 a order of swing, taking contribution to about +₹14 with volume down at most 2%. Lowering the threshold for everyone feels generous and costs ₹53M a month we do not have."
