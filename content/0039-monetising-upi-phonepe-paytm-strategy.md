---
title: Monetising UPI: PhonePe/Paytm strategy
group: PM Cases
order: 39
---
# Monetising UPI: PhonePe/Paytm strategy

> All figures below are hypothetical teaching data, invented for this case.

## Prompt, objective, constraints

UPI payments are free for users and (for P2M) zero-MDR for merchants by policy. You run a leading UPI app with huge transaction volume and thin direct revenue. Build the monetisation strategy. Objective: revenue per monthly active user (MAU) from ₹8 to ₹25 in 3 years, without charging for UPI payments themselves. Constraints: NPCI market-share caps and interoperability mean users multi-home; trust is the brand; lending requires regulated partners.

## Clarifying questions — and assumed answers

What does a UPI transaction cost us fully loaded? Which adjacent products do our users already buy elsewhere? Where is merchant willingness to pay proven? Assumed: 100M MAU, 3B transactions/month (30 per MAU); fully-loaded cost ₹0.35/transaction (infra, support, fraud, compliance); merchants already pay for soundboxes, POS and credit.

## Exhibit 1: the cost base and today's revenue (hypothetical)

| Line | Monthly |
| --- | ---: |
| Transactions | 3.0B |
| Cost at ₹0.35/txn | −₹1.05B |
| Current revenue (recharges, bill pay commissions, ads) | +₹0.80B |
| **Net before fixed costs** | **−₹0.25B** |

Revenue/MAU today = ₹8. The payment rail is a customer-acquisition and data engine that loses ₹2.50/MAU/month; adjacent products must earn ₹25+ per MAU to make the model sing. Every lever below is sized per 100M MAU.

## Step-by-step levers, sized

**Lever 1 — merchant services (soundbox, POS, storefront SaaS).** 12M merchants accept via our QR. Soundbox rental ₹125/month net margin ₹70 after device amortisation and connectivity; penetration 25% → 3M × ₹70 = **₹210M/month**. POS for larger merchants: 400k devices × ₹450 net = **₹180M/month**. Merchant SaaS (billing, inventory, GST reports) ₹299/month, 800k takers, 70% margin = **₹167M/month**. Total ≈ ₹557M/month = **₹5.6/MAU**.

**Lever 2 — credit distribution.** Pre-approved personal loans and merchant loans via NBFC/bank partners; we earn 2.5% origination + servicing share. Funnel: 100M MAU → 18M credit-eligible (transaction history scored) → 1.2% monthly disbursal = 216k loans × avg ₹80,000 = ₹17.3B disbursed; revenue 2.5% = **₹432M/month** = ₹4.3/MAU. Merchant loans: 12M merchants, 0.8% monthly, avg ₹300k → ₹28.8B × 2% = **₹576M/month** = ₹5.8/MAU. Risk: mis-selling and collections conduct sit with partners legally, but reputationally with us — cap EMI-to-inflow ratios in eligibility, show total cost of credit in-app.

**Lever 3 — insurance and investments distribution.** Health/term insurance: 100M MAU, 0.15% monthly conversion = 150k policies × ₹12,000 premium × 18% commission = **₹324M/month** at maturity (renewals build). Mutual fund SIPs: 6M SIP users × ₹3,500 avg × 0.6%/yr trail ÷ 12 ≈ **₹105M/month**, growing with AUM. Combined ≈ ₹4.3/MAU, with renewal/trail compounding.

**Lever 4 — commerce and ads, carefully.** Bill pay, recharges, travel, gift cards at 1–3% commission on ₹60B monthly GMV ≈ ₹900M gross, ~₹350M net after incentives = ₹3.5/MAU. Ads: merchant offers targeted by transaction category, opt-in; 2B impressions × ₹180 CPM = ₹360M, but cap ad load — trust damage shows up as payment-share loss, which is existential. Budget **₹200M/month** = ₹2/MAU.

Sum of levers at maturity: 5.6 + 4.3 + 5.8 + 4.3 + 3.5 + 2.0 = **₹25.5/MAU/month** revenue, against payment cost ₹10.5/MAU. Even at 60% achievement, ₹15/MAU covers the rail and fixed costs. Sequence: merchant services and merchant credit first (willingness to pay proven, data advantage strongest), consumer credit second, insurance/investments third (trust compounding), ads last and capped.

## Recommendation

Monetise around the payment, never the payment: merchants pay for devices, software and credit; consumers pay (via partners) for credit, insurance and investments. Guardrails: payment success rate, complaint rate per 10k transactions, credit delinquency of sourced cohorts, ad opt-out rate. Report revenue/MAU and contribution/MAU, not GMV.

## Diagram

```text
[UPI rail: 3B txn/mo, cost Rs0.35/txn, loses Rs2.50/MAU]
      |
      +-- merchant services: soundbox/POS/SaaS ----> Rs5.6/MAU
      +-- credit distribution (consumer+merchant) -> Rs10.1/MAU
      +-- insurance + investments -----------------> Rs4.3/MAU
      +-- commerce + capped ads -------------------> Rs5.5/MAU
      |
      v
[Total ~Rs25.5/MAU vs Rs10.5 payment cost] -> never charge for UPI itself
```

## Two alternates, and when each wins

| Option | Maths | Wins when |
| --- | --- | --- |
| Lobby for MDR on large merchants (0.3%) | P2M volume assumed ₹4T/month industry; our share 45% × 0.3% = ₹5.4B/month — dwarfs everything | Policy changes; until then it is a hope, not a strategy — keep lobbying, build the rest |
| Subscription "premium UPI" ₹99/month | 2% of MAU pay = ₹198M/month; benefits (priority support, offers) cost ₹60/user → net ₹78M | A segment values status/support enough; small beside credit, risks "paying for free UPI" backlash |

## Scaling

At 2x volume, fraud and dispute operations scale super-linearly unless automated; cost/txn must fall from ₹0.35 toward ₹0.22 via infra and self-serve support. Credit scaling is bounded by partner balance sheets and regulator comfort with sourcing concentration — diversify partners early. Data advantage compounds: transaction graphs improve credit scoring, which improves approval rates, which attracts merchants — but consent and data-protection compliance must scale with it.

## Traps

- Charging users for UPI or degrading free payments to push paid tiers; share caps and multi-homing punish it instantly.
- Booking credit revenue without conduct risk; one mis-selling scandal costs the payment franchise.
- Ad load that makes the payment app feel like a billboard.
- GMV vanity metrics while contribution/MAU stays negative.

## Follow-ups, with answers

**NPCI share cap forces volume to rivals — impact?** Payment volume caps hurt cost absorption but merchant/credit relationships are ours, not the rail's. Accelerate off-UPI revenue (cards, netbanking, merchant SaaS) so the cap binds less.

**Why will merchants pay us vs their bank?** Soundbox + instant settlement visibility + credit scored on their QR inflows. Banks sell accounts; we sell daily cash-flow tools. Churn data (assumed 1.8%/month with soundbox vs 4.5% QR-only) is the proof.

**Credit losses spike in a downturn.** Partners bear credit risk; our revenue is origination-based, so volume falls but no balance-sheet hole. Tighten eligibility cutoffs proactively — partner trust is the asset.

**What if MDR returns?** Treat as windfall: reinvest half into merchant pricing to gain share, bank half. Do not build fixed costs on policy-dependent revenue.

## Deep dive — sensitivity, failure drills and operating plan

The ₹25.5 per MAU stack looks diversified until you notice credit is ₹10.1 of it — about 40% — and credit is the lever most exposed to partner appetite and the economic cycle. Halve consumer-loan disbursal from 1.2% of eligible users monthly to 0.6% and that lever falls from ₹4.3 to about ₹2.2 per MAU. Halve merchant-loan take-up similarly and ₹5.8 becomes ₹2.9. Together those two disappointments cut the stack to roughly ₹20.4 per MAU: still above the ₹10.5 payment cost, but the three-year target is missed and fixed costs must be covered from a thinner surplus. Soundbox penetration is the second swing factor. At 12.5% of 12M merchants instead of 25%, soundbox margin falls from ₹210M to ₹105M a month, about ₹1.05 per MAU, and — more importantly — the churn advantage assumed for soundbox merchants (1.8% versus 4.5% monthly) applies to half as many merchants, weakening merchant-credit scoring data too.

Cost side next. If fully-loaded cost per transaction rises from ₹0.35 to ₹0.50 — fraud operations and dispute handling scaling super-linearly, as the case warns — payment cost per MAU at 30 transactions becomes $30 \times 0.50 = 15$ rupees instead of ₹10.5. The stack must then achieve $15 / 25.5 \approx 59\%$ of plan merely to cover the rail, versus $10.5 / 25.5 \approx 41\%$ at base cost. That is the flip threshold in one line: below about 41% achievement of the lever stack at current costs, or below 59% if unit costs drift to ₹0.50, the app is subsidising payments without a path to contribution, and sequencing should change — merchant services and cost-per-transaction reduction first, consumer credit and ads deferred. Conversely, cost falling toward ₹0.22 lowers the bar to about 26% achievement, which is why infra efficiency is a monetisation lever, not an engineering nicety.

$$ \text{Required stack achievement} = \frac{30 \times \text{cost per transaction}}{25.5}, \qquad \text{at } ₹0.35 \Rightarrow 41\%, \quad \text{at } ₹0.50 \Rightarrow 59\% $$

**Failure drills.** (1) *Credit conduct event:* sourced-cohort 90-day delinquency exceeds partner-agreed bands by 150 basis points, or mis-selling complaints per 10,000 loans double in a quarter; tighten EMI-to-inflow caps, pause the worst-performing sourcing segment, and show total cost of credit more prominently before partners tighten for you. (2) *Ad-load trust erosion:* payment share or success-rate perception drops while ad opt-outs climb above the budgeted cap; detection is opt-out rate plus transaction share among exposed users versus holdout, mitigation is cutting impressions back toward the ₹200M budget line rather than the ₹360M gross temptation. (3) *Merchant device economics rot:* soundbox churn rises above 2.5% monthly or device failure rates push net margin under ₹40 a month; renegotiate device and connectivity costs, and bundle soundbox with SaaS so the relationship is software, not hardware rental.

**30-60-90.** Days 0–30 (PM + Data + Risk): per-MAU contribution dashboard separating rail cost from each lever, credit cohort delinquency baselines with partners; gate is reporting contribution per MAU, not GMV, in the weekly review. Days 31–60 (Ops + Partnerships): soundbox and POS push to the highest-inflow QR merchants, merchant SaaS pilot with GST-report value proof; gates are soundbox penetration trending toward 25% and merchant churn gap visible between device and QR-only cohorts. Days 61–90 (PM + Legal + Compliance): consumer-credit eligibility tightening tools, insurance and SIP journeys with consent-first design, capped ad pilot with holdout; gates are complaint rate per 10,000 transactions flat, delinquency inside partner bands, and stack achievement tracking above the 41% rail-coverage line.

Insurance and SIP trails are the only levers that compound without new selling: renewal commissions and a growing SIP book mean year-three revenue per MAU can rise even if monthly conversion stays flat. The sensitivity runs through persistency — if first-year insurance lapse rates are high, the ₹324M monthly figure at maturity never arrives because the renewal base keeps resetting. Persistency by cohort, not policies sold, is therefore the metric that decides whether this lever deserves more app surface.

### Sources

- [NPCI — UPI product overview](https://www.npci.org.in/product/upi/about-upi)
- [Reserve Bank of India — official site](https://www.rbi.org.in/)

## Rubric

Cost-base exhibit 20 · lever sizing per MAU 35 · sequencing and conduct guardrails 20 · alternates incl. MDR scenario 15 · scaling risks 10.

## Closing (60–90 seconds)

"UPI loses ₹2.50 per user a month at ₹0.35 a transaction, so the rail must be paid for by what surrounds it. Merchants will pay for soundboxes, POS, software and credit scored on their QR inflows — that is over ₹11 per MAU. Consumer credit, insurance and investments add roughly ₹9, commerce and capped ads the rest, reaching about ₹25 per MAU against ₹10.50 of payment cost. Charge for everything around the payment, never the payment itself, and guard trust like it is the balance sheet — because it is."
