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

## Rubric

Per-order exhibit 20 · scenario maths incl. top-up commission 35 · distance logic and peak pricing 20 · alternates 10 · test design and guardrails 15.

## Closing (60–90 seconds)

"We lose ₹2 an order because a ₹300 basket five kilometres away costs ₹95 to deliver and pays the same fee as a ₹600 basket next door. I would tier the free-delivery threshold by distance — ₹349, ₹499, ₹699 — add a peak fee below threshold, and reprice membership around short-distance frequency. That is roughly ₹16 a order of swing, taking contribution to about +₹14 with volume down at most 2%. Lowering the threshold for everyone feels generous and costs ₹53M a month we do not have."
