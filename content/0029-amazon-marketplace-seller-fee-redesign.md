---
title: Amazon marketplace seller fee redesign
group: PM Cases
order: 29
---
# Amazon marketplace seller fee redesign

> All figures below are hypothetical teaching data, invented for this case.

## Prompt, objective, constraints

Sellers say total fees — referral fee plus fulfilment (FBA), storage, returns and ads — now consume too much of a low-priced item's price, and long-tail selection is thinning. Redesign seller fees. Objective: grow selection and GMV over 24 months without reducing fee revenue per order in year one by more than 1%. Constraints: no category-wide price rise for buyers, fees must be explainable on one seller-central page, and any change needs 90 days' seller notice.

## Clarifying questions — and the answers I will assume

Which sellers are leaving: small, mid-sized, or large? Is the pain referral fee or FBA? Can we trade fee revenue for advertising revenue? Assumed answers: churn is concentrated in sellers under $100k annual GMV; low-priced items under $20 are where fees exceed 40% of price once FBA is added; ads are a separate P&L and cannot subsidise the redesign in year one.

## Exhibit 1: where the money and the churn sit (hypothetical)

| Segment | Sellers | GMV/yr | Avg referral | Annual seller churn | SKUs per seller |
| --- | ---: | ---: | ---: | ---: | ---: |
| Long-tail (<$100k GMV) | 70,000 | $1.5B | 15% | 28% | 40 |
| Mid ($100k–$2M) | 25,000 | $3.5B | 14% | 14% | 300 |
| Large (>$2M) | 5,000 | $5.0B | 12% | 5% | 2,500 |
| **Total** | **100,000** | **$10.0B** | **13.15% blended** | — | — |

Blended referral revenue: 0.15×1.5 + 0.14×3.5 + 0.12×5.0 = 0.225 + 0.49 + 0.60 = **$1.315B**. Low-priced items (under $20) are $2.0B of GMV at an average $12 price — about 167M units. On a $12 item: referral $1.80, FBA pick/pack/ship $3.40, inbound placement $0.35, returns provision $0.50. Total Amazon fees $6.05, or 50% of price before the seller's product cost. That is the actual complaint; referral alone is not.

## Step-by-step calculation of the redesign

**Change 1 — low-price referral cap.** Items under $20 pay the lesser of 15% or $1.32 (11% of the $12 average). Cost: $2.0B × (15% − 11%) = **$80M/yr** if volume is unchanged.

**Change 2 — inbound placement waiver for small, light items.** Waiving the $0.35 fee on the 60% of low-price units that are under 500g costs 167M × 0.6 × $0.35 ≈ **$35M**, but removes the fee sellers cite most in exit surveys because it is unpredictable.

**Change 3 — offset from high-value categories.** Raise referral by 0.5 points on items over $200 in consumer electronics and appliances, a $6.0B GMV slice where sellers have pricing power and return rates are low: 0.005 × $6.0B = **+$30M**.

**Change 4 — new-seller ramp.** 0% referral on the first $10k of GMV in the first 90 days. If 20,000 new sellers qualify and average $7k in that window, forgone fees = 20,000 × $7,000 × 14% ≈ **$20M**, treated as acquisition spend.

**Benefit side.** Long-tail churn 28% → 22% retains 6% × 70,000 = 4,200 sellers averaging $21k GMV = $88M GMV, worth ~$13M referral. The bigger prize is selection: if the cap makes 15% more low-price SKUs viable and low-price GMV grows 12%, that is +$240M GMV × 11% capped rate = **+$26M**. Mid sellers expanding assortment into low-price lines add an estimated $150M GMV × 14% = **+$21M**. FBA volume on retained units adds contribution of roughly $0.80/unit on 20M incremental units = **+$16M**.

Net year one: −80 − 35 − 20 + 30 + 13 + 26 + 21 + 16 = **−$29M**, about 2.2% of referral revenue — slightly outside the 1% guardrail. Trim: make the cap 12% not 11% (saves $20M) and phase the placement waiver to sellers under $500k GMV (saves $12M). Revised net ≈ **+$3M**, inside the guardrail, with GMV up roughly $478M (+4.8%).

## Recommendation

Ship the trimmed package: 12% low-price cap, placement waiver for sub-$500k sellers, +0.5pt over $200 in two categories, 90-day new-seller ramp. Announce with a per-SKU fee simulator so a seller can see old vs new fees before the 90-day clock starts. Success metrics: long-tail churn ≤23% within two quarters, low-price SKU count +10%, fee revenue per order within −1%, and buyer prices on capped items monitored weekly — if sellers pocket the cap without adding selection or cutting price, the cap sunsets at month 12.

## Diagram

```text
[Seller segments: long-tail / mid / large]  blended referral 13.15%
      |
      v
[Problem: 50% fee stack on a $12 item] -> long-tail churn 28%
      |
      +-- cap low-price referral at 12%
      +-- waive inbound placement for sub-$500k sellers
      +-- +0.5 pt on >$200 electronics/appliances (offset)
      +-- new-seller ramp: 0% on first $10k / 90 days
      |
      v
[Net ~+$3M yr1, GMV +~$478M] -> sunset cap if selection does not grow
```

## Two alternates, and when each wins

| Option | Year-1 fee impact | Selection effect | Wins when |
| --- | --- | --- | --- |
| Flat cut: all referral to 12% | −$115M (3pts × $1.5B + 2pts × $3.5B) | Broad but unfocused; large sellers bank most of it | A rival marketplace is poaching large sellers and share defence matters more than margin |
| Raise fees +2pts, fund buyer discounts | +$200M gross, minus churn | Long-tail churn plausibly 28% → 38%; ~7,000 sellers and their 280k SKUs exit | Demand is supply-inelastic and selection is already deep in every category |

The flat cut spends $215M to give $100M of it to large sellers who churn at 5% anyway. The rise monetises today's GMV by shrinking tomorrow's catalogue. The targeted cap spends where churn elasticity is highest.

## Scaling

At 10x GMV the cap must be indexed: a fixed $20 threshold erodes with inflation, so tie it to a percentile of item prices, reviewed annually. Fee simulation and per-SKU profitability reporting become the bottleneck — precompute fee stacks nightly rather than at page load. Category-specific caps will proliferate; cap the number of distinct fee schedules (say 12) or seller trust in predictability collapses. Anti-gaming scales too: watch for bundle-splitting to duck under $20 and price bunching at $19.99.

## Traps

- Averaging: blended 13.15% hides the 50% fee stack on a $12 item.
- Crediting the redesign with GMV growth that is really category seasonality — use matched seller cohorts and a holdout category.
- Ignoring buyer-price pass-through: if capped sellers raise prices, conversion falls and the selection gain evaporates.
- Announcing without the simulator; unpredictable fees, not high fees, drive the angriest churn.

## Follow-ups, with answers

**What if large sellers demand the cap too?** They already get it on sub-$20 items; the cap is item-based, not seller-based, which is precisely why it is defensible. The placement waiver is the only seller-size-gated piece.

**How do you know churn is fee-driven, not demand-driven?** Exit surveys plus a gradient check: sellers whose fee stack exceeds 45% of price churn at 34%, vs 19% below 35%, controlling for category. If that gradient were flat, I would not cut fees.

**What kills this after launch?** Two quarters with low-price SKU growth under 4% or fee revenue per order down more than 2%. Either triggers the sunset clause.

**Why not cut FBA fees instead?** FBA fees track real pick/ship costs; cutting them below cost invites adverse selection of bulky low-value items. Referral is the margin lever.

## Deep dive — sensitivity, failure drills and operating plan

### The package stands on one growth assumption

Revised package: 12% low-price referral cap, placement waiver for sub-\$500k sellers, +0.5 points over \$200 in electronics/appliances, new-seller ramp — net about +\$3M in year one, inside the $-1\%$ fee-revenue guardrail, with roughly \$478M extra GMV. Decompose the fragility. The single largest benefit is low-price GMV growing $12\%$ on the \$2.0B base, worth $+\$240\text{M} \times 12\% \approx +\$26\text{M}$ at the capped rate (the case's figure). Vary that growth: at $6\%$, benefit halves to about +\$13M and package net falls to roughly $-\$10\text{M}$; at $20\%$, benefit rises to about +\$43M and net reaches roughly +\$20M. Vary the cost side instead: if low-price GMV is really \$2.6B not \$2.0B, the 3-point cap concession (15% to 12%) costs $0.03 \times 2.6\text{B} = \$78\text{M}$ rather than \$60M, an extra \$18M that alone pushes net to about $-\$15\text{M}$.

Break-even low-price GMV growth, holding everything else at case values, is:

$$g^{*} \approx 12\% \times \frac{26 - 3}{26} \approx 10.6\%$$

Below roughly $10.6\%$ low-price GMV growth, the package breaches the year-one guardrail and the recommendation flips: narrow the cap to items under \$15, or delay the placement waiver, until selection response is proven. Note what does *not* flip it: long-tail churn improving only to 25% instead of 22% costs roughly half the \$13M retention benefit (about \$6–7M) — material, but the growth assumption is still the swing factor, which is why the sunset clause keys on SKU/GMV response rather than churn alone.

### Failure drills

- **Price bunching and bundle-splitting under \$20.** Sellers split bundles or reprice \$22 items to \$19.99 to capture the cap, so fee revenue falls with no new selection. Detection: share of units priced \$19–20 rising more than 3 points, or average low-price item price falling while SKU count is flat. Mitigation: cap applies per unit with anti-splitting rules on multipacks, and the month-12 sunset triggers early if bunching, not selection, explains the GMV mix shift.
- **Sellers pocket the cap; buyer prices and selection do not move.** The concession becomes margin for incumbents, including large sellers' low-price lines. Detection: low-price SKU growth under 4% after two quarters (the case's own kill line) or buyer prices on capped items unchanged while seller margins rise. Rollback: sunset the cap as pre-announced, keeping only the placement waiver and new-seller ramp, which target the churn mechanism more directly.
- **The +0.5-point offset provokes the wrong exit.** Electronics/appliance sellers over \$200 shift hero SKUs to a rival or their own DTC channel, and the offset base shrinks. Detection: GMV in the taxed slice falling 5% versus matched untaxed categories, or listing deletions among top-100 sellers in those categories. Mitigation: cap the offset at one year with a published review, and exempt sellers who commit to assortment/price-parity terms.

### 30-60-90 (inside the 90-day notice window)

- **Days 0–30.** PM publishes the per-SKU fee simulator and segment impact statements; Data builds matched seller cohorts and a holdout category; Legal confirms 90-day notice language. Gate: simulator accuracy spot-checked against real fee statements for 500 SKUs with zero material errors.
- **Days 31–60.** Eng lead implements item-based cap, seller-size-gated placement waiver and new-seller ramp in shadow billing; Seller Ops briefs long-tail and electronics sellers separately. Gate: shadow invoices reconcile to current billing within 0.1% before any seller sees new rates.
- **Days 61–90.** PM reads early selection signals (new low-price listings, bunching share) and churn intent from exit surveys; Finance tracks fee revenue per order against the $-1\%$ guardrail. Gate: go-live only if bunching indicators are flat and projected net stays inside guardrail at $8\%$ growth, not just the $12\%$ case.

### Sources

- [Sell on Amazon — selling fees overview](https://sell.amazon.com/blog/ask/fees-selling-on-amazon) — Amazon's own explanation of referral and fulfilment fees.
- [Sell on Amazon — how to sell online](https://sell.amazon.com/sell-online) — official seller programme and cost guidance.

## Rubric

Exhibit segmentation and fee-stack maths 25 · quantified package with offsets inside the guardrail 30 · alternates with win conditions 15 · gaming/scaling risks 15 · metrics, sunset and communication 15.

## Closing (60–90 seconds)

"The problem is not the average referral rate; it is a 50% fee stack on a $12 item, and that is where 28% long-tail churn lives. I would cap low-price referral at 12%, waive inbound placement for smaller sellers, fund it with half a point on items over $200 and a new-seller ramp, and land within $3M of revenue-neutral while adding roughly $480M of GMV and 10% more low-price selection. A flat cut wastes money on sellers who were staying; a rise trades the catalogue for one year of fees. If selection does not move in two quarters, the cap sunsets — sellers get predictability, and we keep the option to reverse."
