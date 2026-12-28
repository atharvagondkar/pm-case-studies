---
title: Amazon payment success fell 3 points at peak
group: PM Cases
order: 15
---
# Amazon payment success fell 3 points at peak

> All figures below are hypothetical teaching numbers, not internal data.

## Prompt, objective, constraints

Amazon payment success rate fell 3 percentage points during peak (sale event). Diagnose, mitigate, and prevent recurrence. Objective: restore payment success without double-charging customers or creating reconciliation chaos. Constraints: peak traffic multiplies any defect; banks and gateways have their own limits; retries can duplicate charges; customer trust during a sale is fragile. Success: success rate back to baseline, zero duplicate-charge incidents, and a capacity plan for the next peak.

## Clarifying questions

- Definition: success per attempt or per order eventually paid? Retries distort per-attempt rates.
- Which methods: cards, UPI, netbanking, wallets, EMI? Which banks/gateways?
- Onset aligned with traffic peak, a deployment, or a bank/gateway event?
- Are failures timeouts, declines, or authentication (3DS/OTP) abandonment?
- Customer impact: orders lost, or recovered via retry/COD?

## Structure

Segment failures by method/bank/gateway/error code, correlate with traffic and deployments, separate capacity failures from logic failures, mitigate with routing and retries, then fix capacity and observability.

## Model solution

**Sizing (hypothetical).** Peak: 2M payment attempts/hour. A 3-point fall, say 92% → 89%, is 60,000 extra failures/hour. If 40% of those customers eventually pay via retry, net lost orders ≈ 36,000/hour; at ₹1,800 average order value, GMV at risk ≈ ₹6.5 crore/hour. That justifies immediate incident posture, gateway failover, and executive communication — and also caution: reckless retries causing duplicate charges would cost more trust than lost sales.

**Diagnosis.** Slice by payment method, issuing bank, gateway, device, and error code. Patterns: timeouts rising with traffic across gateways → capacity (connection pools, thread limits, downstream fraud-check latency). One bank's declines spiking → issuer issue or BIN-range problem. 3DS/OTP abandonment up → authentication page latency or SMS delays. Failures concentrated after a deployment → config change (timeout values, retry policy, certificate). Check p95/p99 latency of payment APIs, queue depths, and third-party status pages; correlate minute-by-minute with traffic curve.

**Mitigation.** Route traffic away from degraded gateway/bank paths using success-rate-based routing; shed non-essential synchronous checks (move fraud scoring async where risk allows, with post-payment review); extend timeouts carefully where issuer latency rose, while capping total checkout wait with a clear customer message. Offer alternate method prompts intelligently: if UPI is failing, surface cards/COD; preserve cart and sale price for customers whose payment failed during the window — honouring the deal price removes the anger multiplier. Idempotency keys on every attempt prevent duplicate charges during retries; reconciliation jobs flag any duplicates for automatic refund within hours, proactively communicated.

**Communication.** Status updates to customer support with scripts, in-app banner only if failure is broad, and seller communication if order flow dips. Internally: incident commander, single timeline, decisions logged.

**Prevention.** Load-test payment paths at 2× expected peak including bank/gateway sandboxes where possible; capacity contracts with gateways for sale events; circuit breakers per bank/gateway; pre-peak freeze on payment config changes; game days simulating gateway loss. Alert on success rate by method/bank with 5-minute windows during peak, not hourly averages that hide the fire.

**Customer recovery and seller impact.** Customers who lost sale items due to payment failure get price-and-stock honouring where feasible, or priority access to restock; sellers see order-flow impact reporting so they do not misread demand. Support scripts distinguish bank declines, gateway timeouts, and authentication abandonment, because each needs a different customer action. After the peak, reconcile every failed attempt against orders and charges, refund duplicates proactively, and publish an internal timeline with capacity numbers: attempts per second, saturation point, and headroom required next sale. The goal is a payment system whose limits are known before customers discover them.

## Diagram

```text
[Peak attempts 2M/hr] -> payment success 92% -> 89% (60k failures/hr)
      |
      v
[Slice: bank x gateway x method x error code] -> circuit breaker
      |
      +-- failover to healthy gateway/bank routes
      +-- safe retries (idempotency keys, no duplicates)
      |
      v
[Comms + price/stock honouring] -> reconcile -> 2x load test, game days
```

## Alternate solutions

- **Push everyone to COD/wallets during the incident:** wins immediate order completion; loses on COD refusal rates, cash handling, and wallet balance limits, and may not suit high-value orders.
- **Pause the sale until fixed:** wins on trust protection if failures are severe and duplicates occur; loses enormous GMV and seller goodwill — reserve for integrity failures, not mere success-rate dips.

## Scaling and deployment

Payment orchestration with multi-gateway routing, idempotent APIs, and per-bank circuit breakers. Cloud: AWS (API Gateway, ECS/Lambda payment services, DynamoDB idempotency store, CloudWatch alarms), Google Cloud (Cloud Run/GKE, Firestore/Spanner, Cloud Monitoring), Azure (Container Apps/AKS, Cosmos DB, Azure Monitor). Autoscale checkout tier ahead of sale start (scheduled scaling), pre-warm connection pools, and isolate payment services from browse traffic so a sale stampede cannot starve payments. PCI scope minimised via tokenisation; keys and certificates monitored for expiry — a classic peak-day own goal.

## Traps

- Retrying aggressively and double-charging customers.
- Averaging success rate across methods while one bank burns.
- Blaming traffic generically instead of finding the saturating component.
- Letting customers lose sale pricing due to platform payment failure.
- Declaring recovery on per-attempt rate while per-order completion still lags.

## Interview follow-ups

**Q: Success down but orders recovered via retry — still an incident?** Yes if customer effort and abandonment rose; measure per-order completion and time-to-pay.

**Q: One major bank failing — action?** Route its cards via alternate gateway if possible, prompt alternate methods for that BIN range, engage bank NOC, communicate precisely.

**Q: How do you test before next peak?** Load tests at 2×, gateway failover drills, certificate/config audits, and success-rate alerts rehearsed.

**Q: Duplicate charges found — response?** Auto-refund, proactive customer message, root-cause on idempotency, and pause the retry path that caused them.

## Deep dive — sensitivity, failure drills and operating plan

### Stress-testing the ₹6.5 crore-an-hour claim

The case's sizing — 2M attempts/hour, success 92% to 89%, 40% retry recovery, ₹1,800 average order — yields $60{,}000 \times 0.6 \times ₹1{,}800 \approx ₹6.5$ crore of GMV at risk hourly. Two assumptions do most of the work. First, retry recovery: during a sale, failed customers face stock-outs and expiring deals, so recovery may be far below 40%. At 15% recovery, lost orders rise to 51,000/hour and GMV at risk to about ₹9.2 crore/hour. At 70% recovery — plausible if alternate-method prompts work well — lost orders fall to 18,000 and GMV at risk to roughly ₹3.2 crore/hour. Second, order value among failing payments: EMI and high-value card orders fail authentication more often, so failing orders may average ₹2,600 rather than ₹1,800; combined with 40% recovery that gives $36{,}000 \times 2{,}600 \approx ₹9.4$ crore/hour. Conversely, if failures concentrate in low-value UPI orders at ₹900, GMV at risk halves to about ₹3.2 crore.

$$ \text{GMV at risk/hr} = \text{attempts} \times \Delta\text{success} \times (1 - \text{recovery}) \times \text{AOV}_{\text{failing}} $$

The decision these numbers govern is incident severity and whether pausing the sale could ever be right. Pausing forfeits essentially all GMV for the pause duration, so it only wins if continuing causes integrity damage — duplicate charges, orders paid but unrecorded — whose trust and refund costs exceed several crore per hour. The flip threshold is therefore not a success-rate number but an error-type number: if duplicate-charge rate exceeds roughly 0.1% of attempts (2,000 customers/hour at peak) or reconciliation cannot account for paid orders, pause the affected payment path even at peak. Below that, routing and prompts dominate. Note also the per-attempt versus per-order trap in sensitivity form: aggressive retries can make per-attempt success fall further while per-order completion improves, so leadership must watch $ \text{orders paid} / \text{orders attempted} $ as the headline, not the attempt rate.

### Failure drills

Drill one: timeouts are misread as declines, retries fire while the original charge later settles, and duplicate charges appear. Detection: duplicate-charge rate by idempotency-key audit, alerting above 0.02% of attempts in any 15-minute window, plus reconciliation lag. Rollback: disable automatic retry on timeout-class errors immediately, keep retries only for explicit declines, and auto-refund duplicates with proactive messaging. Drill two: success-rate routing stampedes the healthy gateway, saturating it and cascading the outage. Detection: per-gateway attempts per second versus contracted capacity, with circuit-breaker trips and p99 latency alerts at 80% of capacity. Mitigation: cap shifted traffic share per minute, shed non-essential synchronous fraud checks, and pre-negotiate burst capacity. Drill three: honouring sale price and stock for failed payments is exploited by bots creating failed attempts to reserve inventory. Detection: failed-attempt accounts with no successful payment history claiming price honouring at rates far above baseline, or reservation-to-purchase conversion below 20%. Mitigation: honour price only where a genuine gateway/bank error code exists, time-box reservations to a few hours, and require a successful payment method on file for stock holds.

### 30-60-90 day operating plan

Days 0–30 (incident commander and PM; Eng lead owns routing): complete reconciliation of every failed peak attempt, refund duplicates, publish the internal timeline with saturation points. Gate: zero unresolved duplicate charges older than 24 hours; per-order completion reported alongside per-attempt success. Days 31–60 (Payments Eng with bank/gateway partners; Data owns alerting): five-minute success alerts by method/bank, circuit breakers tuned, certificate and config audit, capacity contracts for the next sale. Gate: alert drill pages the right team within five minutes of an injected failure in staging. Days 61–90 (PM with Finance and Seller Ops): load-test at twice expected peak including gateway sandboxes, game-day simulating loss of the largest gateway, pre-peak config freeze policy signed off. Gate: sustained 2× load with success rate within 0.5 points of baseline and no connection-pool saturation; game-day failover with duplicate-charge rate at zero.

### Sources

- [Reserve Bank of India](https://www.rbi.org.in/)
- [National Payments Corporation of India](https://www.npci.org.in/)

## Scoring rubric

Strong answers segment by method/bank/error, size GMV at risk, mitigate with routing and idempotent retries, and protect customer pricing/trust. Weak answers say "scale servers" generically.

## 60–90 second closing

"Three points at peak is not a blip: hypothetically 60,000 extra failures an hour and crores of GMV at risk. I would segment failures by method, bank, gateway, and error code to separate capacity saturation from a bank outage or a bad deployment, then mitigate with success-rate routing, circuit breakers, alternate-method prompts, and honouring sale prices for failed payments. Every retry carries an idempotency key so we never double-charge, and reconciliation auto-refunds any duplicate. Afterwards: load-test at twice peak, contract gateway capacity for sale days, freeze payment config before peak, and alert on five-minute success rates by bank. Restore trust first, then the metric."
