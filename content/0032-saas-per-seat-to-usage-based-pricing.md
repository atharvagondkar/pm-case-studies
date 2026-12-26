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

## Rubric

Archetype exhibit exposing seat/cost mismatch 25 · hybrid design with margin maths 30 · migration caps and guardrails 20 · alternates 10 · honest margin-target renegotiation 15.

## Closing (60–90 seconds)

"Per-seat pricing now charges for the thing AI eliminates and gives away the thing that costs us money: heavy accounts pay $7,500 and cost $9,600. I would move to a platform fee plus tiered per-document overage, migrate at renewal with a 20% first-year cap, and cut inference cost by routing most documents to a small model. Revenue rises about 9% at migration and then grows with usage instead of shrinking with seats, taking NRR to roughly 111%. I will not promise 75% gross margin — 60% by year two is what the numbers support, and pretending otherwise sets the plan up to fail."
