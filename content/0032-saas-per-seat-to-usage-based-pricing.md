---
title: SaaS: per-seat to usage-based pricing
group: PM Cases
order: 32
---
# SaaS: per-seat to usage-based pricing

> All figures below are hypothetical teaching data, invented for this case.

## Prompt, objective, constraints

Your B2B SaaS (document-automation workflow tool) charges $50/seat/month. AI features now do work that used to need seats, customers are cutting seat counts at renewal, and AI inference costs scale with usage, not seats. Move to usage-based pricing. Objective: net revenue retention (NRR) back above 110% within 4 quarters, gross margin ≥75%. Constraints: no customer bill may rise more than 20% in year one without an opt-in; enterprise contracts renew annually.

## Clarifying questions — and assumed answers

What is the usage unit customers understand? How skewed is usage across accounts? What does inference cost per unit? Assumed: unit = "documents processed"; top 10% of accounts drive 55% of volume; fully-loaded AI cost $0.08/document at current model mix.

## Exhibit 1: three archetypes today (hypothetical)

| Archetype | Accounts | Seats/acct | Docs/mo/acct | Seat revenue/mo | AI cost/mo | Gross margin |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Light SMB | 600 | 8 | 2,000 | $400 | $160 | 60% |
| Core mid-market | 300 | 40 | 25,000 | $2,000 | $2,000 | 0% |
| Heavy enterprise | 100 | 150 | 120,000 | $7,500 | $9,600 | −28% |

Total ARR: (600×400 + 300×2,000 + 100×7,500) × 12 = (240k + 600k + 750k) × 12 = **$19.1M**. The exhibit exposes the disease: heavy accounts are margin-negative because price tracks seats while cost tracks documents. Seat cuts at renewal (assumed −15% seats/year as AI automates roles) shrink revenue exactly where usage grows.

## Step-by-step pricing design

Price per document must cover $0.08 cost at 75% margin → $0.32. But a pure per-document price makes light SMBs pay 2,000 × $0.32 = $640 vs $400 today (+60%, violates the 20% cap and churns them), while heavy accounts pay 120,000 × $0.32 = $38,400 vs $7,500 — a 5x bill shock no enterprise signs.

So: **hybrid**. Platform fee (includes seats, SSO, support, a document allowance) + overage per document, tiered by volume commitment.

| Plan | Platform/mo | Included docs | Overage/doc | Light pays | Core pays | Heavy pays |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Starter | $299 | 3,000 | $0.20 | $299 | — | — |
| Growth | $1,499 | 20,000 | $0.14 | — | $1,499+5,000×0.14=$2,199 | — |
| Enterprise | $5,999 | 80,000 | $0.10 | — | — | $5,999+40,000×0.10=$9,999 |

Check margins: Light revenue $299, cost $160 → 46% margin (thin; acceptable, they grow into Growth). Core $2,199 vs cost $2,000 → 9% — still bad. The overage price is too low relative to cost because I anchored on today's bills. Fix by cutting cost, not just repricing: route 70% of documents to a small model at $0.03, 30% to large at $0.15 → blended $0.066. Core cost falls to $1,650, margin 25%. Still short of 75% — that target is unreachable at current willingness-to-pay; renegotiate the objective to 60% blended by year two via cost curve plus annual 8% overage escalator. Honesty about this trade-off is the point of the case.

Revenue effect at migration: Light 600×$299 = $179k (was $240k, −$61k); Core 300×$2,199 = $660k (was $600k, +$60k); Heavy 100×$9,999 = $1,000k (was $750k, +$250k, but +33% per account breaches the 20% cap — phase: year-one cap at $9,000, full rate year two). Net monthly revenue at full rate ≈ $1.84M vs $1.59M today (+15.7%); with the year-one heavy-account cap at $9,000 it is ≈ $1.74M (+9.4%), and revenue now grows with document volume (assumed +25%/year) instead of shrinking with seats (−15%). NRR path: usage growth 25% × ~70% of revenue usage-linked ≈ +17 points, minus logo churn 6% → **NRR ≈ 111%**. Objective met on retention; margin reaches ~55–60% blended, not 75%, and I would say so.

Guardrails against bill shock: monthly spend alerts at 80%/100% of allowance, hard cap option at 120% of committed spend (queue non-urgent docs), and a true-up credit if usage falls below 70% of commitment two quarters running.

## Recommendation

Migrate at renewal, archetype by archetype, heavy accounts first with a named CSM and a 12-month price-protection cap. Grandfather light SMBs on Starter for 12 months. Publish a usage calculator; surprise bills are the top churn driver in usage pricing, ahead of price level.

## Diagram

```text
[Per-seat $50] -> heavy accounts pay $7,500, cost $9,600 (margin -28%)
      |
      v
[Hybrid: platform fee + included docs + overage/doc]
  Starter $299/3k   Growth $1,499/20k   Enterprise $5,999/80k
      |
      v
[Model routing cuts cost $0.08 -> $0.066/doc] -> margin path to ~60%
      |
      v
[Bill-shock guardrails: alerts, caps, true-up] -> NRR ~111%
```

## Two alternates, and when each wins

| Option | Maths | Wins when |
| --- | --- | --- |
| Stay per-seat, add AI add-on $20/seat | Heavy: 150×$70=$10.5k vs cost $9.6k, margin 9%; seat shrinkage still erodes base | AI is a feature, not the product, and seat counts are stable |
| Pure usage, $0.25/doc, no platform fee | Light $500, Core $6,250, Heavy $30,000 — revenue explodes, churn explodes faster | Usage is the value metric customers already budget by (e.g., API calls) and competitors price the same way |

## Scaling

Metering becomes critical infrastructure: idempotent usage events, near-real-time dashboards, dispute tooling. At 10x volume, model routing and caching decide margin more than price does — a 1-cent cost reduction on 500M docs/year is $5M. Enterprise procurement will demand committed-use discounts (20–30% for annual commits); build that into list price from day one.

## Traps

- Pricing usage below inference cost to win the migration, then being unable to raise.
- Averaging margin across archetypes; heavy accounts subsidised by light ones is the current failure.
- No bill-shock guardrails — one $40k surprise invoice churns an enterprise logo.
- Migrating everyone on one date instead of at renewal with caps.

## Follow-ups, with answers

**Heavy account threatens to churn over +33%.** Offer the 20% cap year one ($9,000), committed-volume discount year two, and show their cost-per-document vs two FTEs doing the work manually (~$0.90/doc). If they still leave, they were margin-negative; losing them raises blended margin.

**Usage drops 40% in a recession — revenue?** Platform fees are ~67% of revenue at full rate, so total falls ~13% (the usage-linked third drops 40%), vs per-seat where seat cuts lag then cliff at renewal. Hybrid is more cyclical monthly, less cliff-prone annually.

**Why not charge per outcome (approved document)?** Attractive but attribution disputes ("your AI flagged it, our human approved") delay invoicing. Pilot outcome pricing with 5 design partners; keep documents as the meter meanwhile.

**Sales comp?** Pay on committed platform + 50% of first-year overage, else reps stuff allowances to close.

## Deep dive — sensitivity, failure drills and operating plan

### The margin target is a cost-curve claim, not a pricing claim

Hybrid pricing — Starter \$299/3,000 docs, Growth \$1,499 plus \$0.14 overage, Enterprise \$5,999 plus \$0.10 — makes a core account pay \$2,199 for 25,000 documents and a heavy account \$9,999 for 120,000. Margin then depends entirely on blended inference cost per document. At today's \$0.08, core margin is $(2199 - 2000)/2199 \approx 9\%$ and heavy about $4\%$. At the routed cost of \$0.066 (70% small model at \$0.03, 30% large at \$0.15), core margin rises to about $25\%$ and heavy to about $21\%$. At \$0.05 — better routing, caching, smaller models — core reaches about $43\%$ and heavy about $40\%$; at \$0.10 (model prices rise, or quality forces more large-model traffic) both go negative, core about $-14\%$ and heavy about $-20\%$. Light SMBs are the mirror image: \$299 against 2,000 documents is a healthy $56\%$ margin at \$0.066, so the archetype that looks subsidised on price is actually funding the others.

For $60\%$ gross margin on core, cost per document must satisfy:

$$c^{*} \leq \frac{2199 \times 0.40}{25{,}000} \approx \$0.035$$

Heavy needs about \$0.033. So the $75\%$ objective was never reachable by repricing, and even $60\%$ requires halving routed cost again — the recommendation flips from "migrate and margin follows" to "migrate for revenue alignment, but treat margin as an engineering programme with its own milestones" the moment routed cost stalls above roughly \$0.05. The NRR side is similarly conditional: with about $70\%$ of revenue usage-linked and $6\%$ logo churn, $\text{NRR} \approx 100 + 0.7g - 6$ for usage growth $g$. At $g = 25\%$, NRR is about $111\%$; at $g = 10\%$, about $101\%$; at $g = 0$, about $94\%$. Break-even for the $110\%$ objective is $g \approx 23\%$ — if document growth slows below that, pricing reform alone misses the target and expansion products, not meters, must close the gap.

### Failure drills

- **Metering disputes poison enterprise renewals.** A heavy account's first overage invoice counts retried/failed documents, or documents their team never knowingly submitted via an integration loop. Detection: invoice-dispute rate above 2% of migrated accounts, or usage spikes 3x baseline in a single day. Mitigation: idempotent usage events, bill only successfully processed documents, real-time usage dashboard with anomaly alerts, and automatic credit for platform-caused retries — agreed in contract before migration.
- **Customers suppress usage to control bills.** Teams batch, delay or route documents around the tool, so usage growth $g$ collapses and the product's value story dies with it. Detection: documents per active user falling 15% post-migration while seat logins hold steady. Rollback: enlarge included allowances at renewal, move alerts earlier (50%/80%), and sell committed-use discounts so marginal documents feel cheap.
- **Sales stuffs allowances to close.** Reps discount platform fees or inflate included documents, recreating margin-negative heavy accounts inside the new model. Detection: realised overage price per document 20% below list in new enterprise deals, or included-allowance utilisation under 50% (over-sold allowance). Mitigation: comp on committed platform plus half of first-year overage, as the case proposes, plus deal-desk approval for allowance exceptions.

### 30-60-90

- **Days 0–30.** PM and Finance finalise archetype pricing and the 20% year-one cap; Eng lead ships metering (idempotent events, near-real-time dashboard) in shadow mode on current contracts. Gate: shadow usage reconciles with document logs within 0.5% for the top 100 accounts.
- **Days 31–60.** Data validates model-routing quality: small-model accuracy on routed document types within 1 point of large-model; CSMs brief heavy accounts with cost-per-document versus manual processing. Gate: routed cost at or below \$0.066 sustained for four weeks without quality regression.
- **Days 61–90.** PM migrates first renewal cohort (heavy accounts with named CSMs, light SMBs grandfathered on Starter); Legal finalises cap, true-up and dispute terms; Sales comp changes take effect. Gate: migrated-cohort NRR tracking toward $110\%$ annualised, dispute rate under 2%, and no account bill rising beyond the 20% cap without opt-in.

### Sources

- [Stripe Docs — Model usage-based pricing](https://docs.stripe.com/billing/subscriptions/usage-based-legacy/pricing-models?locale=en-GB) — how metered, tiered and flat-plus-usage pricing models are structured.
- [Stripe Docs — How usage-based billing works](https://docs.stripe.com/billing/subscriptions/usage-based/how-it-works?locale=en-GB) — metering, ingestion and invoicing lifecycle for usage billing.

## Rubric

Archetype exhibit exposing seat/cost mismatch 25 · hybrid design with margin maths 30 · migration caps and guardrails 20 · alternates 10 · honest margin-target renegotiation 15.

## Closing (60–90 seconds)

"Per-seat pricing now charges for the thing AI eliminates and gives away the thing that costs us money: heavy accounts pay $7,500 and cost $9,600. I would move to a platform fee plus tiered per-document overage, migrate at renewal with a 20% first-year cap, and cut inference cost by routing most documents to a small model. Revenue rises about 9% at migration and then grows with usage instead of shrinking with seats, taking NRR to roughly 111%. I will not promise 75% gross margin — 60% by year two is what the numbers support, and pretending otherwise sets the plan up to fail."
