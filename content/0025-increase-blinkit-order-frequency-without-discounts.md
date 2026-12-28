---
title: Increase Blinkit order frequency without discounts
group: PM Cases
order: 25
---
# Increase Blinkit order frequency without discounts

> All figures below are hypothetical teaching numbers, not internal data.

## Prompt, objective, constraints

Increase Blinkit order frequency without discounts. Objective: move users from, say, 3 orders/month to 5 by expanding use cases and reducing friction, while protecting contribution margin. Constraints: quick-commerce economics are thin; delivery cost per order is real; assortment is dark-store limited; competitors discount heavily. Success: orders per active user per month and contribution per user, not GMV bought with offers.

## Clarifying questions

- Current frequency distribution: median user versus power users? Which cohorts to move?
- Basket composition: top-up groceries, snacks, household, personal care, electronics?
- Reasons for not ordering: delivery fee, minimum order, assortment gaps, habit (kirana/supermarket), quality concerns?
- Dark-store capacity and delivery promise in target zones?
- Margin guardrails: contribution per order floor?

## Structure

Segment users by frequency and use case, find occasions Blinkit does not yet serve, reduce friction (reorder, planning, fees transparency), and expand assortment where frequency naturally follows.

## Model solution

**Occasion expansion.** Map weekly household occasions: daily fresh (milk, bread, vegetables), weekly staples, monthly household/personal care, emergency (medicine-adjacent, batteries, chargers), and indulgence (snacks, ice cream, beverages). Most users use one occasion; frequency grows by adding a second. Category entry points, occasion-based home sections ("Morning essentials by 7 a.m.", "Monthly home restock"), and assortment depth in fresh quality — the trust category — drive this. Fresh quality failures kill frequency faster than price.

**Friction reduction.** One-tap reorder of usuals with price-change transparency, smart lists that learn household consumption cycles ("You usually reorder atta every 18 days"), scheduled orders for morning essentials, and basket completion suggestions that are genuinely useful (missing ingredient for items in cart), not margin-pushing clutter. Delivery-fee honesty: show fee and free-delivery threshold early; surprise fees at checkout suppress repeat behaviour. Subscription for delivery (flat monthly, free delivery above a threshold) converts fee pain into habit without per-order discounting — price it to protect contribution.

**Reliability as frequency driver.** On-time delivery, in-stock accuracy (no post-order cancellations), and quality consistency. A cancelled item in a dinner order teaches users not to rely on Blinkit for time-critical occasions. Publish reliability internally per dark store; fix worst stores before marketing frequency.

**Quantification (hypothetical).** 5M monthly active users, average 3.2 orders/month, average order value ₹520, contribution per order ₹35 after delivery and picking. Lifting frequency to 3.8 orders (+0.6) adds 3M orders/month and ~₹10.5 crore monthly contribution, with no discount cost. Levers sized: reorder/usuals adoption by 30% of users adding 0.4 orders each ≈ +0.12 average; occasion expansion (fresh) adding 0.3; subscription members ordering 1.5× more, at 15% penetration ≈ +0.24 average. The levers sum to +0.66 before overlap, so +0.6 net allows for double-counting. Sensitivity: if added orders are tiny baskets (₹180) with negative contribution, frequency growth destroys value — set basket/contribution guardrails and minimums that nudge consolidation without angering users. Experiment by dark-store clusters to avoid contamination, primary metric orders/user/month, guardrails contribution/order and cancellation rate.

**Habit loops.** Morning-essentials subscription, weekly restock reminder timed to household patterns (not generic blasts), and post-delivery "add to usuals" prompts. Notifications capped and useful; spam trains uninstalls.

**Dark-store execution.** Frequency promises are kept or broken store by store: in-stock accuracy, fresh quality, picking speed, and rider availability at peak. Rank stores on cancellation rate and fresh-quality complaints, fix the worst decile before launching frequency features there, and tie store incentives to reliability, not just order count. Assortment localisation matters: regional brands and pack sizes that households actually reorder. A frequency feature launched into an unreliable store teaches users the opposite lesson, faster.

**Basket-building without manipulation.** Suggestions should complete missions — ingredients for a meal, refills running low, household staples due this week — with prices visible and one-tap removal. Track suggestion acceptance and subsequent repeat of suggested categories; if users accept once and never reorder, the suggestion was margin extraction, not value. Protect the feeling that Blinkit saves time and mental load. Frequency built on usefulness survives competitor discounts; frequency built on tricks does not.

## Diagram

```text
[5M MAU x 3.2 orders] -> frequency levers, no discounts:
      |
      +-- usuals/reorder (30% adopt, +0.4 each) ---> +0.12 avg
      +-- occasion expansion (fresh, breakfast) ----> +0.30 avg
      +-- subscription (15% penetration, 1.5x) -----> +0.24 avg
      |        (overlap allowed; target +0.6 net)
      v
[Reliability + dark-store execution] -> basket/contribution guardrails
```

## Alternate solutions

- **Discounts and free-delivery offers:** wins frequency quickly; loses margin and trains waiting-for-offers behaviour — explicitly excluded here, and for good reason.
- **Assortment explosion (everything store):** wins basket size; loses dark-store picking efficiency, in-stock accuracy, and working capital.

## Scaling and deployment

Demand forecasting per dark store, consumption-cycle models for usuals, inventory accuracy systems, and delivery routing. Cloud: AWS (SageMaker forecasting, DynamoDB cart/usuals, Kinesis order telemetry), Google Cloud (Vertex AI, Firestore, Pub/Sub), Azure (Azure ML, Cosmos DB). Fresh supply chain (cold chain, wastage) scales with quality control, not just software. Experimentation by store cluster with contribution guardrails in the readout.

## Traps

- Frequency from tiny, loss-making baskets.
- Notification spam masquerading as habit design.
- Fresh quality inconsistency while pushing daily-fresh occasions.
- Subscription priced so heavy users extract unlimited free delivery at a loss.
- Ignoring kirana habit: credit, relationships, and loose quantities still win some occasions.

## Interview follow-ups

**Q: Delivery fee is the top complaint — response?** Transparency early, subscription option, threshold design; do not hide fees until checkout.

**Q: Competitor discounting heavily?** Compete on reliability, fresh quality, and usuals convenience; match selectively only where churn data proves necessity.

**Q: Frequency up, contribution down?** Basket guardrails and occasion mix review; kill levers that buy unprofitable orders.

**Q: New user frequency versus power users?** Move median users from 2 to 4 orders; power users are near ceiling and subsidy there is waste.

## Deep dive — sensitivity, failure drills and operating plan

### Frequency is only worth what the extra basket contributes

Base case: 5M monthly actives moving from $3.2$ to $3.8$ orders a month adds $5\text{M} \times 0.6 = 3\text{M}$ orders; at ₹35 contribution each, that is ₹10.5 crore a month. Stress contribution per added order first, because occasion expansion changes basket mix. If fresh and morning-essentials orders contribute only ₹15 after picking, cold-chain wastage and rider time, the same frequency gain is worth $3\text{M} \times 15 =$ ₹4.5 crore. If added orders are ₹180 top-ups contributing $-₹10$ each, frequency "success" destroys ₹3 crore monthly. Stress the lift second: $+0.3$ orders (usuals work, fresh does not) adds 1.5M orders and ₹5.25 crore at base contribution; $+0.9$ adds 4.5M orders and ₹15.75 crore — but only if dark stores absorb peak picking without cancellations.

Now charge the programme its costs: suppose subscription subsidy, fresh wastage and feature upkeep run a hypothetical ₹2 crore a month. Break-even added orders are:

$$N^{*} = \frac{₹2\ \text{crore}}{₹35} \approx 571{,}000\ \text{orders} \approx +0.11\ \text{orders/user/month}$$

That looks easy, which is exactly the trap: at ₹15 contribution the threshold rises to about $+0.27$ orders per user, and at negative contribution no frequency lift clears it — the recommendation flips from "push occasions" to "raise minimums and consolidate baskets" the moment added-order contribution crosses below roughly ₹7 (where even the full $+0.6$ lift only just covers ₹2 crore of programme cost: $3\text{M} \times 7 \approx$ ₹2.1 crore). Contribution per *added* order, not orders per user, is the decision variable.

### Pre-mortem

1. **Subscription adverse selection.** The heaviest households subscribe, order small baskets daily, and free delivery turns contribution negative while headline frequency soars. Detection: subscriber contribution per order below ₹10, or subscriber basket value 20% under non-subscribers. Rollback: raise the free-delivery threshold for subscribers, cap free deliveries per month, or reprice the subscription at renewal with grandfathering for one cycle.
2. **Fresh quality breaks the new habit.** Morning-essentials users forgive a late snack order, not spoiled milk before work. Detection: fresh-quality complaints above 1.5% of fresh orders in a store cluster, or repeat rate on the fresh occasion under 30% at week four. Mitigation: pull the fresh push from the worst-decile stores, tighten expiry picking rules, and re-launch store by store only after complaint rates normalise.
3. **Usuals reminders become notification spam.** Consumption-cycle nudges mistime (festivals, travel, guests) and users mute or uninstall. Detection: notification opt-out up 2 points among exposed users, or reminder-to-order conversion under 3%. Rollback: halve reminder frequency, learn from dismissals, and restrict nudges to items with three or more past purchases.

### 30-60-90 by store cluster

- **Days 0–30.** PM picks matched dark-store clusters for experiment and control; Data baselines orders/user, added-basket contribution and cancellation rate per store; Ops fixes worst-decile in-stock accuracy. Gate: no frequency feature launches in stores with cancellation above 2%.
- **Days 31–60.** Eng lead ships one-tap usuals and consumption-cycle lists; Design makes delivery-fee/threshold messaging visible before checkout; Category team expands fresh in reliable stores only. Gate: treated clusters show at least $+0.2$ orders/user with added-order contribution at or above ₹20.
- **Days 61–90.** PM and Finance price the delivery subscription from observed subscriber baskets; Ops scales morning-essentials slots where rider capacity allows. Gate: subscription pilot members' contribution per order stays above ₹10 and overall frequency lift annualises toward $+0.6$; otherwise thresholds rise before any wider rollout.

### Sources

- [Blinkit official site](https://blinkit.com/) — the quick-commerce service whose order frequency is at issue.
- [Zomato official site](https://www.zomato.com/) — Blinkit's parent-company platform, for corporate context.

## Scoring rubric

Strong answers expand occasions, cut reorder friction, use subscription carefully, and guard contribution per order. Weak answers list offers and notification blasts.

## 60–90 second closing

"Frequency without discounts comes from serving more occasions reliably, not from bribing the same order. I would expand from top-up groceries into daily fresh, monthly restock, and emergency occasions; make reordering usuals one tap with consumption-cycle reminders; offer a carefully priced delivery subscription; and fix in-stock and on-time reliability per dark store, because one cancelled dinner item kills trust. Hypothetically, lifting 5M users from 3.2 to 3.8 orders a month adds 3M orders and about ₹10.5 crore monthly contribution. Guard basket quality so frequency does not arrive as tiny loss-making orders."
