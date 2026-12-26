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

## Scoring rubric

Strong answers expand occasions, cut reorder friction, use subscription carefully, and guard contribution per order. Weak answers list offers and notification blasts.

## 60–90 second closing

"Frequency without discounts comes from serving more occasions reliably, not from bribing the same order. I would expand from top-up groceries into daily fresh, monthly restock, and emergency occasions; make reordering usuals one tap with consumption-cycle reminders; offer a carefully priced delivery subscription; and fix in-stock and on-time reliability per dark store, because one cancelled dinner item kills trust. Hypothetically, lifting 5M users from 3.2 to 3.8 orders a month adds 3M orders and about ₹10.5 crore monthly contribution. Guard basket quality so frequency does not arrive as tiny loss-making orders."
