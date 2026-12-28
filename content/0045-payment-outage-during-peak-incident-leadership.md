---
title: Payment outage during peak: incident leadership
group: PM Cases
order: 45
---
# Payment outage during peak: incident leadership

> All figures below are hypothetical teaching data, invented for this case.

## Prompt, objective, constraints

Peak sale day, 8:12pm. Payment success rate has fallen from 92% to 61% in 15 minutes. You are the product lead on incident duty. Lead the response: decisions, communications, trade-offs, and the follow-up. Objective: restore success rate, protect customers from double charges, preserve trust. Constraints: root cause unknown; a release went out at 6pm; the sale ends at midnight; support queues are exploding.

## Clarifying questions — asked in the first five minutes

Is it all payment methods or one? All regions/banks? Did the 6pm release touch payments? Are retries creating duplicate debits? Assumed answers arriving by 8:20pm: cards and netbanking affected, UPI mostly fine (88%); all regions; 6pm release changed retry logic; duplicate-debit reports: 340 and rising.

## Exhibit 1: impact sizing, live (hypothetical)

| Metric | Normal peak | Now |
| --- | ---: | ---: |
| Checkout attempts/minute | 9,000 | 9,400 (retries inflating) |
| Payment success rate | 92% | 61% |
| Successful orders/minute | 8,280 | 5,734 |
| Avg order value | ₹1,450 | ₹1,450 |
| GMV/minute | ₹12.0M | ₹8.3M |

GMV bleeding ≈ **₹3.7M/minute**, contribution at 18% ≈ ₹0.67M/minute. Every 15 minutes of indecision ≈ ₹10M contribution. That number is why rollback decisions cannot wait for perfect root-cause certainty. Duplicate debits: if retry logic double-charges 0.5% of attempts, that is ~47 customers/minute accumulating a trust and refund problem.

## Recommendation: leadership, minute by minute

**8:15 — Declare and structure.** Sev-1 declared. Roles: incident commander (engineering lead), product lead (me: customer decisions, comms, business trade-offs), comms owner, support liaison. One channel, updates every 15 minutes, decisions logged with timestamps.

**8:20 — Rollback decision.** Evidence: failure onset correlates with 6pm release + traffic ramp; UPI path (untouched by release) is healthy. Decision: roll back retry-logic release immediately. Rollback risk (schema change?) checked: release was config + code, no schema. Rollback ETA 12 minutes. Alternative — feature-flag off new retry path — is faster (2 minutes) if flag exists; assumed yes. **Flag off first, rollback second.** Expected recovery if hypothesis right: success back to ~90% by 8:35.

**8:22 — Stop the bleeding for customers.** Disable automatic retries on card payments (manual retry with clear messaging) to stop duplicate debits. Extend sale prices until 2am and honour prices for carts created before midnight — announced now, costed later: price-extension cost estimated ₹25M margin, versus churn/complaint cost of "sale ended while your payment failed" which support data says is worse.

**8:25 — Communicate.** Status page + in-app banner: "Card and netbanking payments are failing for many customers. UPI is working. If money was debited without an order confirmation, it will be auto-refunded within 24 hours — you do not need to contact us." Specific, honest, actionable. No "some users may experience issues" when 39% are failing. Support gets the same script plus authority to issue ₹200 goodwill credit for duplicate-debit cases without escalation.

**8:40 — Verify.** Success rate 89% and climbing after flag-off. Keep incident open; monitor duplicate-debit queue; reconcile debited-but-no-order transactions proactively from payment gateway logs rather than waiting for complaints. Assumed affected: ~1,200 transactions (47/minute over ~25 minutes), ~₹1.7M to refund, auto-refund batch by midnight, SMS confirmation to each customer.

**9:30 — Stand down to Sev-2.** Success 91.5% sustained 45 minutes. Sale extension communicated. War-room stays staffed till midnight peak passes.

**Next 48 hours:** blameless postmortem with timeline; root cause (assumed: retry storm — new logic retried failed bank calls aggressively, saturating connection pool, cascading). Actions with owners/dates: retry budgets and circuit breakers, load test at 2x peak with failure injection, payment-method-level automatic traffic shifting to healthy rails, duplicate-debit reconciliation as a standing hourly job, release freeze windows before peak events, game-day rehearsal. Customer remediation report published internally: refunds completed, credits issued, complaint volume.

Total incident cost estimate: GMV lost ~₹3.7M/min × 25 min ≈ ₹92M (partly recovered by sale extension, say net ₹55M), contribution ~₹10M, refunds are pass-through, goodwill credits ~₹0.24M (1,200 × ₹200), price extension ₹25M margin. Call it ~₹35M all-in — the number that justifies the prevention backlog.

## Diagram

```text
[8:15 declare Sev-1] success 92% -> 61%, GMV bleeding Rs3.7M/min
      |
      v
[8:20 rollback decision] -> flag off first, rollback second
      |
      v
[8:22 stop customer bleeding] duplicate-debit refunds, goodwill credit
      |
      v
[8:25 communicate] status page, support script, sale-price extension
      |
      v
[8:40 verify ~91.5%] -> [9:30 stand down] -> 48-hr prevention backlog
```

## Two alternates, and when each wins

| Option | Maths | Wins when |
| --- | --- | --- |
| Debug forward, no rollback | Preserves release features; each 15 min ≈ ₹10M contribution + duplicate debits | Failure clearly external (bank outage) and rollback itself is risky (schema migration) |
| Shut checkout entirely, queue users | Stops duplicates; GMV → 0, ₹12M/min loss | Data corruption risk — wrong amounts charged; integrity beats availability |

## Scaling

Incident process must scale to the organisation: pre-written comms templates, pre-authorised goodwill budgets, automatic rail-shifting so the next failure is a metric blip not a war-room. Peak readiness: load tests at 2x forecast, failure-injection game days quarterly, error budgets that freeze releases when burned. The 15-minute update cadence and single decision log prevent the second incident — confusion — that usually accompanies the first.

## Traps

- Waiting for root cause before mitigating; mitigation (flag off) precedes diagnosis.
- Vague comms that send everyone to support simultaneously.
- Retries that convert a failure into duplicate charges — the trust-killing version.
- Declaring victory at first recovery tick; sustain-and-monitor before stand-down.
- Postmortem that names a culprit instead of fixing retry budgets and release windows.

## Follow-ups, with answers

**Rollback might lose the 6pm feature (sale pricing fix).** Flag-off isolates retry logic; pricing fix stays. If inseparable, rollback wins: a pricing bug is recoverable, a payment outage at peak is not.

**Media picks it up.** Same facts as status page, one spokesperson, no speculation on cause until postmortem. Speed of honesty beats spin.

**Gateway blames banks; banks blame us.** Customer remediation does not wait for vendor attribution. Reconcile and refund first, settle liability later with logs.

**What do you change Monday morning?** Retry budgets, circuit breakers, hourly duplicate-debit reconciliation, peak release freeze — each with owner and date, reviewed in 2 weeks.

## Deep dive — sensitivity, failure drills and operating plan

### What the bleed rate really depends on

The exhibit's ₹3.7M/minute assumes 9,400 attempts, a fall from $92\%$ to $61\%$, and ₹1,450 average order value. Recompute at two other success rates, holding attempts and basket fixed. At $75\%$, lost orders are $9{,}400 \times 0.17 = 1{,}598$ per minute, so GMV loss is $1{,}598 \times ₹1{,}450 \approx ₹2.32\text{M}$ per minute and contribution loss at $18\%$ is about ₹0.42M per minute. At $45\%$ — plausible if the retry storm saturates the remaining bank connections — lost orders reach $9{,}400 \times 0.47 = 4{,}418$ per minute, GMV loss ₹6.41M per minute, contribution loss ₹1.15M per minute. The decision to flag off rather than debug forward for 15 minutes can be priced as an expected-value bet:

$$E[\text{wait}] \approx p \times 15 \times ₹0.67\text{M}, \qquad p^{*} = \frac{₹3\text{M}}{₹10\text{M}+₹3\text{M}} \approx 23\%$$

Here ₹3M is a hypothetical cost of flagging off wrongly (losing the retry recovery benefit and re-enabling later), and $p$ is the probability the 6pm release is the cause. **Break-even: if the release is more than about 23% likely to be the culprit, flag off immediately; below that, a short diagnostic pause wins.** Given UPI at 88% on the untouched path, $p$ was plainly far above 23%. The duplicate-debit side is more fragile: at a $0.5\%$ double-charge rate, 47 customers a minute are harmed; at $2\%$ it is 188 a minute, and 25 minutes creates roughly 4,700 refunds plus ₹0.94M in ₹200 credits — at that rate, disabling card retries entirely, not merely the new logic, becomes correct even at some conversion cost.

### Pre-mortem: three ways the recovery fails

First, flag-off does not restore success because the connection pool is already exhausted and drains slowly. Detection: card success still below $75\%$ five minutes after flag-off, or pool wait-queue depth not falling. Mitigation: shed load by capping checkout attempts, shift prominence to UPI, and restart the saturated service tier in rotation. Second, refunds miss a cohort because gateway logs and order records use different identifiers for netbanking. Detection: debited-but-no-order reconciliation finds more than 0.1% unmatched after the midnight batch, or support contacts mentioning debits exceed 200 in an hour. Rollback step: freeze the "all refunded" message, run a second reconciliation keyed on bank reference numbers, and proactively SMS that cohort. Third, the 2am sale extension creates a second peak that re-triggers failure. Detection: attempts above 11,000 per minute with success slipping below $88\%$. Mitigation: stagger extension messaging by region and pre-scale payment services before announcing.

### Operating plan

**Days 0–30 (Eng lead, PM):** retry budgets and circuit breakers per bank, hourly duplicate-debit reconciliation as a standing job, pre-authorised goodwill budget. Gate: game-day at 1.5x peak with injected bank latency keeps success above $88\%$ and duplicates at zero. **Days 31–60 (Data, Ops):** payment-method health dashboard with automatic rail-shifting recommendations, support scripts tied to live success by method. Gate: rail shift executed in under five minutes in rehearsal; refund SLA of 24 hours met for 99% of cases. **Days 61–90 (PM, Eng lead, Legal):** peak release-freeze policy, error-budget rules, vendor liability review with gateway logs. Gate: load test at 2x forecast peak passed, postmortem actions 100% closed or explicitly re-dated by owners, and a second game-day run without Sev-1 declaration.

One more sensitivity matters for the sale extension: it costs an estimated ₹25M of margin, which equals roughly 37 minutes of contribution bleed at ₹0.67M a minute. If recovery had instead taken until 9:30 with success stuck near $61\%$, the extension would have been cheap insurance; because success recovered by 8:40, its value is mostly goodwill and recovered carts. Track extension redemption separately — carts created before midnight completing by 2am — so next peak's extension decision uses observed recovery, not a guess made mid-incident.

### Sources

- [National Payments Corporation of India — official site for UPI and retail payment systems](https://www.npci.org.in/)
- [Reserve Bank of India — official site of India's central bank and payment-system regulator](https://www.rbi.org.in/)

## Rubric

Impact sizing under pressure 20 · mitigation-before-diagnosis decisions 30 · customer comms and remediation 25 · postmortem/prevention 15 · alternates 10.

## Closing (60–90 seconds)

"At ₹3.7M of GMV bleeding a minute, the first job is mitigation, not diagnosis. The release correlation and healthy UPI path pointed at the new retry logic, so: flag it off in two minutes, stop auto-retries to prevent duplicate debits, tell customers plainly what is broken and that refunds are automatic, and extend the sale. Success recovered to about 91% within the half hour. Then the real work: reconcile every debited-but-unordered transaction proactively, and fix retry budgets, circuit breakers and peak release freezes so the next failure is a blip, not a war-room."
