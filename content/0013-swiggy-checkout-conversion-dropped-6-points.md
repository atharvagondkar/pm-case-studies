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

## Scoring rubric

Strong answers define the funnel, decompose by step/method/version, quantify lost orders, and match fix to mechanism. Weak answers suggest coupons and UI tweaks.

## 60–90 second closing

"A six-point checkout drop on a hypothetical million daily carts is 60,000 lost orders and roughly ₹49 lakh daily revenue at risk, so I would move fast but diagnose before discounting. Walk the funnel: if cart-to-checkout is stable but payment success fell four points, concentrated in UPI on a new Android version, that is a broken payment flow, not a demand problem. Fail over gateways, prompt alternate payment methods, roll back or hotfix the version, and verify recovery by segment for 48 hours. If instead users balk at a newly displayed fee, fix price transparency earlier in the funnel. The fix must match the step that broke."
