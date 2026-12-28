---
title: Swiggy checkout conversion dropped 6 points
group: PM Cases
order: 13
---
# Swiggy checkout conversion dropped 6 points

> All figures below are hypothetical teaching numbers, not internal data.

## Prompt, objective, constraints

Swiggy checkout conversion dropped 6 percentage points. Diagnose and fix. Objective: find which funnel step, segment, and trigger explain the drop, quantify lost orders, and restore conversion without masking the cause with discounts. Constraints: checkout touches payments, pricing display, address, and restaurant availability; releases and payment-gateway issues are frequent culprits. Success: conversion back within 0.5 points of baseline with payment success and refund rates healthy.

## Clarifying questions

- Definition: cart-to-order-placed, or session-to-order? Denominator changes can fake a drop.
- Time window and onset: cliff or slope? Any app release, fee change, or gateway incident?
- Segments: new versus repeat, prepaid versus COD, city tiers, platform/version?
- Did average order value, delivery fee display, or minimum-order rules change?
- Are restaurant closures or delivery-slot unavailability up?

## Structure

Verify measurement, walk the funnel step by step (cart → checkout view → payment → order placed), slice by segment and version, align onset with releases and external payment events, then quantify and fix the binding step.

## Model solution

**Funnel decomposition (hypothetical).** Baseline: 1M daily carts, checkout conversion 42% → 420,000 orders. A 6-point drop to 36% = 60,000 lost orders/day. At ₹450 average order value and 18% take, revenue at risk ≈ 60,000 × ₹450 × 0.18 = ₹48.6L/day. Now find the step: suppose cart→checkout-view is stable, checkout-view→payment-attempt fell 2 points, and payment-attempt→success fell 4 points. That points at payments, not pricing display. Slice payment success by method: UPI down 7 points, cards flat, COD flat → UPI gateway/bank issue or a broken UPI intent flow in the new app version. Check version mix: if the drop concentrates in Android vX.Y released two days ago, roll back or hotfix; if across versions, suspect gateway/bank.

**Alternative patterns.** If checkout-view→payment fell most after a delivery-fee display change, users are balking at total price — test fee transparency earlier in funnel (show estimated total on cart) rather than hiding fees, which trades conversion today for trust tomorrow. If drop is new-user only, suspect address entry or first-order coupon failure. If one city, suspect restaurant availability or delivery partner shortage causing slot unavailability at checkout.

**Diagnosis toolkit.** Error-code distribution from payment gateway, latency p95 on checkout APIs, crash rate on checkout screen, A/B test allocations accidentally overlapping, and feature-flag changes. Reproduce on real devices with real UPI apps; staging rarely catches intent-flow breakage. Compare with peer metrics: search-to-cart conversion stable means demand is fine.

**Fix and verification.** Payment issue: failover to secondary gateway, retry with alternate method prompt ("UPI seems down, try card/COD"), and proactive banner only if failure is widespread. Version bug: staged rollback, force-upgrade prompt for broken version. Pricing balk: experiment fee presentation, measure conversion and repeat rate, not just immediate orders. Verify recovery by segment, not just global average, for 48 hours.

**Customer recovery.** Users whose checkout failed during the incident window should not need to complain to be made whole: restore carts, honour coupons and prices from the failed attempt, and send a short apology with a working reorder link. Track how many failed-checkout users order within 24 hours; that recovery rate is the true customer-impact metric, more honest than conversion alone. Support teams get the incident timeline and refund authority in advance, so frontline answers match reality. Post-incident, publish internally the step-level funnel with the failure annotated — the next on-call engineer should recognise this pattern in minutes.

**Release discipline.** Checkout and payment code changes ship behind flags with conversion guardrails that auto-halt rollout on step-level regression. Festival and sale peaks get change freezes on payment paths. Every incident ends with an alert added for the exact failure signature, so the same break pages the team in minutes next time instead of surfacing through social media complaints.

## Diagram

```text
[1M carts/day] -> checkout 42% -> 36%  (= 60k lost orders/day)
      |
      v
[Funnel by step: address / payment / OTP / fees] x platform x version
      |
      +-- payment step --> gateway/bank failover first
      +-- UI step -------> rollback / hotfix, redesign last
      |
      v
[Verify conversion recovery] -> customer recovery for failed orders
```

## Alternate solutions

- **Blanket free-delivery offer to restore orders:** wins short-term volume; loses money, masks the root cause, and trains users to wait for offers.
- **Full checkout redesign:** wins if funnel data shows diffuse friction across steps; loses if one broken step explains the drop — redesign then delays the actual fix by weeks.

## Scaling and deployment

Checkout needs payment-gateway redundancy, idempotent order creation, and real-time funnel alerting by step/method/version. Cloud: AWS (API Gateway, Lambda/ECS checkout services, DynamoDB order state, CloudWatch alarms), Google Cloud (Cloud Run, Firestore, Cloud Monitoring), Azure (Container Apps, Cosmos DB, Azure Monitor). Multi-gateway routing with automatic failover on error-rate thresholds; chaos-test payment paths before peak festivals. Logging: every checkout step event with version, method, and error code, retained for incident forensics.

## Traps

- Calling it a demand problem and launching discounts before checking payments.
- Watching global conversion while one version or payment method bleeds.
- Hiding fees to recover conversion, creating refund and trust problems.
- Forgetting denominator changes from a new cart entry point.
- Declaring victory on one day's data with weekend/weekday mix differences.

## Interview follow-ups

**Q: Conversion down, orders flat — possible?** Yes if carts grew (new entry point, marketing push) with lower intent; segment by source before panicking.

**Q: UPI success down across all apps that day?** External bank/NPCI issue; communicate, promote alternate methods, do not roll back your release.

**Q: How do you prioritise fixes?** Lost orders per day by step × fix time; payment failover first, redesign last.

**Q: Prevent recurrence?** Step-level anomaly alerts, gateway health dashboards, canary releases with checkout conversion as a release gate.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: the ₹48.6 lakh figure hides two elastic assumptions

Revenue at risk in the case is $60{,}000 \times ₹450 \times 0.18 = ₹48.6$ lakh per day, but both the lost-order count and the value per order deserve stress-testing before anyone approves an expensive remedy such as blanket free delivery. First, suppose many failed-checkout users retry and succeed later the same day — a recovery rate the case's customer-recovery section implicitly hopes for. If 35% of the 60,000 lost orders are recovered within 24 hours, true lost orders are $60{,}000 \times 0.65 = 39{,}000$, and daily revenue at risk falls to $39{,}000 \times ₹450 \times 0.18 \approx ₹31.6$ lakh. At a 60% same-day recovery rate, it falls further to about ₹19.4 lakh. Second, vary order value by segment: if the drop concentrates in new users whose average order value is ₹320 rather than ₹450, revenue at risk at full loss is $60{,}000 \times 320 \times 0.18 \approx ₹34.6$ lakh; conversely, if it concentrates in repeat users at ₹560, the figure rises to roughly ₹60.5 lakh.

$$ \text{Daily loss} = \text{carts} \times \Delta\text{conversion} \times (1 - \text{recovery}) \times \text{AOV} \times \text{take} $$

The decision this sensitivity governs is whether a costly mitigation — say free delivery at ₹35 per order across all 360,000 completed orders, costing ₹1.26 crore daily — could ever be rational. It cannot under any variant above: even the worst case (₹60.5 lakh) is half its cost. The flip threshold is instructive: free delivery only breaks even if it recovers orders worth more than its cost, requiring $\Delta\text{conversion}$ of roughly 15 points at baseline values, two and a half times the observed drop. By contrast, a targeted UPI-failure prompt costing almost nothing needs to recover barely 1% of lost orders to justify itself. So the recommendation is robust: fix the payment step, never mask with subsidy. What would flip it is evidence that checkout-view-to-payment abandonment (price balk) dominates payment failure — then fee-transparency experiments, not gateway failover, become the first move.

### Failure drills

Drill one: the team rolls back the Android release, but the true cause was a bank-side UPI outage, so conversion stays at 36% and a day is lost. Detection: payment success by method — if UPI success is depressed across app versions and iOS too, the release is exonerated; trigger threshold is UPI success more than 3 points below its 7-day median on versions that did not change. Rollback of the rollback: re-release, shift to gateway failover and alternate-method prompts, and engage the bank/NPCI status channel. Drill two: failover to the secondary gateway succeeds technically but its success rate is 4 points worse under load, quietly converting a visible incident into a chronic leak. Detection: gateway-level success and p95 latency dashboards with an alert if secondary-gateway success trails primary by over 2 points for 30 minutes. Mitigation: success-rate-based routing that continuously rebalances rather than a binary switch. Drill three: honouring coupons and prices for failed checkouts creates an abuse vector, with users deliberately failing payment to farm restored offers. Detection: repeat failed-checkout accounts claiming recovery benefits more than twice in a week, or recovery-claim rate above 5% of failed attempts. Mitigation: cap recovery benefits per account, tie them to a genuine gateway error code, and expire restored carts within 24 hours.

### 30-60-90 day operating plan

Days 0–30 (PM owns incident and funnel truth; Eng lead owns payment routing): step-level funnel alerting by method, version, and city live; failover and alternate-method prompts shipped behind flags. Gate: conversion within 0.5 points of the 42% baseline for 48 consecutive hours, verified per segment, and failed-checkout 24-hour recovery rate measured and reported. Days 31–60 (Data owns measurement; Design owns fee-transparency experiments): run the cart-level estimated-total test, publish gateway scorecards, and add checkout conversion as a release gate with automatic rollout halt. Gate: payment success by method within 1 point of baseline, experiment read on conversion and 28-day repeat rate. Days 61–90 (PM with Support and Finance): chaos-test payment paths before the next festival peak, renegotiate gateway SLAs using incident data, and close the loop on customer recovery costs. Gate: a simulated primary-gateway kill in staging with failover completing under five minutes and no conversion dip beyond 1 point in the drill.

### Sources

- [National Payments Corporation of India — UPI overview](https://www.npci.org.in/)
- [Swiggy official site](https://www.swiggy.com/)

## Scoring rubric

Strong answers define the funnel, decompose by step/method/version, quantify lost orders, and match fix to mechanism. Weak answers suggest coupons and UI tweaks.

## 60–90 second closing

"A six-point checkout drop on a hypothetical million daily carts is 60,000 lost orders and roughly ₹49 lakh daily revenue at risk, so I would move fast but diagnose before discounting. Walk the funnel: if cart-to-checkout is stable but payment success fell four points, concentrated in UPI on a new Android version, that is a broken payment flow, not a demand problem. Fail over gateways, prompt alternate payment methods, roll back or hotfix the version, and verify recovery by segment for 48 hours. If instead users balk at a newly displayed fee, fix price transparency earlier in the funnel. The fix must match the step that broke."
