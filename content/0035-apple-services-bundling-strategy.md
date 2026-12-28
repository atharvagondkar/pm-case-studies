---
title: Apple services bundling strategy
group: PM Cases
order: 35
---
# Apple services bundling strategy

> All figures below are hypothetical teaching data, invented for this case.

## Prompt, objective, constraints

Apple sells Music, TV+, Arcade, News+, Fitness+ and iCloud+ separately and as bundles. Decide the bundling strategy: push bundles harder, add tiers, or unbundle? Objective: services revenue per active device up 10% in 2 years, churn down. Constraints: content costs are largely fixed (originals) or per-stream (music); regulators scrutinise tying; hardware margins must not subsidise services invisibly.

## Clarifying questions — and assumed answers

Who holds multiple standalone subs today? What is churn by bundle vs standalone? Which service is the anchor and which is filler? Assumed: 1B active devices in scope; 220M paid service subscriptions across 150M paying accounts; iCloud+ is the anchor (storage pain is monthly), News+/Arcade are filler.

## Exhibit 1: services today (hypothetical)

| Service | Subs | Price/mo | Revenue/mo | Monthly churn | Variable cost ratio |
| --- | ---: | ---: | ---: | ---: | ---: |
| iCloud+ | 90M | $2.99 | $269M | 1.2% | 25% |
| Music | 70M | $10.99 | $769M | 2.8% | 70% |
| TV+ | 40M | $9.99 | $400M | 4.5% | 85%* |
| Arcade | 12M | $6.99 | $84M | 5.0% | 60% |
| News+ | 8M | $12.99 | $104M | 4.0% | 70% |
| **Total** | **220M** | — | **$1.63B/mo** | — | — |

*TV+ content is mostly fixed cost; ratio shown at current scale. Bundle (all five + Fitness+) at $37.95 vs $43.95 for the five priced parts alone (Fitness+ excluded from that sum) is held by 18M accounts inside these numbers, churning at 1.6%/month.

Key insight: a Music-only account churns 2.8%/month → expected life 36 months, LTV revenue ≈ $396. A bundle account at $37.95 churns 1.6% → life 63 months, LTV ≈ $2,391. Even after discount, bundle LTV per account dwarfs standalone — if the account genuinely values 3+ services. The danger is discounting accounts who would have paid full price for 3 services anyway.

## Step-by-step: three moves, costed

**Move 1 — "Pick-3" bundle at $24.95** (any three of Music/TV+/Arcade/News+/Fitness+, iCloud+ 200GB included). Target: 30M accounts currently holding exactly 2 standalone subs averaging $18.40/mo combined. If 40% (12M) upgrade to Pick-3: revenue +12M × ($24.95 − $18.40) = **+$79M/month**. Cannibalisation: 3M existing 3-service full-price payers ($32 avg) downgrade: −3M × $7 = −$21M. Net **+$58M/month**, churn on upgraded cohort assumed 2.8% → 1.9%, extending life ~17 months. Content cost: extra TV+/Arcade usage is mostly fixed-cost, so incremental margin ~80%.

**Move 2 — iCloud+ storage ladder as the funnel.** "Storage full" prompts convert at high intent. Raise free tier messaging, offer 200GB included in any bundle. 90M iCloud+ subs, 55M on 50GB $0.99 tier (inside the $2.99 average). Moving 10M of them into bundles via storage need: even at Pick-3 economics above, each converted account is worth ~$6.55/mo more. Storage cost per GB falls yearly; price holds. This is the highest-margin lever because storage variable cost is 25%.

**Move 3 — family sharing expansion.** Bundle accounts with 3+ family members churn at 1.1% vs 1.9% solo (assumed). Prompting family setup at bundle signup: if 5M solo bundle accounts add members, churn 1.9% → 1.1% implies expected life ~53 → ~91 months; initially that is ~40k fewer cancellations/month (5M × 0.8pts), retaining ~$1.5M/month of revenue in the first month and compounding thereafter. Cost: support and shared-storage consumption, minor.

Combined: +$58M/mo from Pick-3, storage-led conversion feeding it, family churn reduction. Services revenue/device: $1.63B/mo over 1B devices = $1.63; adding ~$70M/mo run-rate by year two ≈ +4.3%, plus price rises on standalone Music/TV+ (+$1 each on 110M subs = +$110M/mo if churn response stays under 0.3pts) gets past the +10% objective. Sequence price rise after bundle value is established, so the bundle looks better by comparison — the classic decoy, used honestly.

## Recommendation

Launch Pick-3, make iCloud+ the included anchor in every bundle, push family setup, then raise standalone prices $1. Market the bundle on per-person family cost, not discount percentage. Guardrails: bundle downgrade rate, TV+ content cost per viewing hour, regulator complaints on tying (keep every service available standalone at a fair price — that is both legal cover and pricing architecture).

## Diagram

```text
[Standalone churn 2.8-5.0%/mo] vs [bundle churn 1.6%/mo]
      |
      +-- Move 1: Pick-3 bundle $24.95 (iCloud+ always included)
      +-- Move 2: iCloud+ storage ladder as the funnel
      +-- Move 3: family sharing setup at signup
      |
      v
[Net +$58M/mo after cannibalisation] -> then +$1 standalone price rises
      |
      v
[Every service stays honestly available standalone]
```

## Two alternates, and when each wins

| Option | Maths | Wins when |
| --- | --- | --- |
| One mega-bundle only, kill standalone | Forces $37.95; modelled account loss 25% of 150M, revenue falls despite higher ARPU | Content slate is so strong that must-have status holds — it is not, for News+/Arcade |
| Unbundle and cut prices to grow subs | Music $8.99: volume +15% assumed, revenue −3%, royalty cost up | Objective is subscriber count for hardware lock-in, not services profit |

## Scaling

At 2B devices, content fixed costs amortise beautifully but music royalties scale linearly — bundle mix shifting toward Music erodes margin. Regional pricing matters: $24.95 is trivial in the US, a month of discretionary income elsewhere; localised bundles with fewer services (Music + iCloud only) win in price-sensitive markets. Watch storage cost curves: if AI features make users store far more, iCloud+ margin compresses.

## Traps

- Discounting customers who would pay full price; measure downgrade cannibalisation explicitly.
- Counting bundle subs as growth when accounts are flat — report paying accounts and revenue/device.
- Filler services (Arcade/News+) hiding weak engagement until renewal shock.
- Tying so aggressively that regulators or users revolt; standalone must stay genuinely available.

## Follow-ups, with answers

**Why include iCloud+ in every bundle?** It is the anchor with 1.2% churn and 75% margin; including it converts a content bundle (easy to cancel) into infrastructure (painful to cancel). Storage need is also the top-of-funnel prompt.

**TV+ churn 4.5% — fix or fold into bundle?** Fold: TV+ standalone economics need a hit every quarter. Inside Pick-3 its fixed content cost spreads over retained accounts. Keep standalone for prestige/awards marketing.

**Competitor bundles music+video cheaper.** Compete on family per-person cost, privacy, and device integration, not headline price. Matching price cuts royalty-margin services first.

**How do you prove Pick-3 incrementality?** Geo-holdout launch; compare revenue/account and churn vs control regions for two quarters, including downgraders.

## Deep dive — sensitivity, failure drills and operating plan

Pick-3 lives or dies on two flows moving in opposite directions: two-service households upgrading, and three-service full-price households downgrading into the discount. The case nets USD 79M a month of upgrades against USD 21M of cannibalisation. Stress the upgrade rate first. At 20% uptake instead of 40%, only 6M of the 30M two-sub accounts move, contributing $6\text{M} \times (24.95 - 18.40) = 39.3$ USD million, so net gain falls to $39.3 - 21 = 18.3$ million a month — still positive, but no longer funding the rest of the plan. At 60% uptake, 18M accounts contribute USD 117.9M and net reaches about USD 96.9M. Now stress the other flow: if 6M existing three-service payers downgrade rather than 3M, cannibalisation doubles to $6\text{M} \times 7 = 42$ million and the base case nets USD 37M instead of 58M.

The break-evens are worth stating plainly. Holding cannibalisation at USD 21M, upgrades must cover it at USD 6.55 per account, so break-even uptake is $21 / 6.55 \approx 3.2$ million accounts, roughly 11% of the two-sub base. Holding uptake at 40%, downgrades can rise to $79 / 7 \approx 11.3$ million accounts before Pick-3 destroys revenue. The recommendation flips only outside those bounds — for instance, uptake under 11% with downgrade behaviour unchanged, which would mean the bundle is a discount for the already-converted rather than a ladder for the two-sub majority. Churn is the quieter sensitivity: bundle life at 1.6% monthly churn is $1/0.016 \approx 63$ months and LTV about USD 2,391, but at 2.4% churn life shrinks to about 42 months and LTV to roughly $37.95 \times 41.7 \approx 1{,}581$ USD. The bundle still beats a Music-only account, yet the family-sharing push matters more than another dollar of discount.

$$ \Delta \text{Revenue} = U \times 6.55 - D \times 7.00 \quad \text{(USD millions/month, } U, D \text{ in millions of accounts)} $$

**Failure drills.** (1) *Filler resentment:* Arcade and News+ picks inside Pick-3 show under 10% monthly active use among choosers by month three, signalling renewal shock; mitigate by allowing one free swap per quarter and surfacing usage before renewal rather than at cancellation. (2) *Storage margin squeeze:* iCloud+ included at 200GB pushes average stored data up so storage variable cost rises from 25% toward 40% of the anchor's implied price; trigger is cost per bundled account rising two quarters running, answered by tiering included storage (200GB base, paid 2TB step) instead of raising bundle price. (3) *Tying complaint:* regulator or press framing that standalone services are being degraded; detection is standalone price/feature parity audits plus complaint volume, mitigation is keeping standalone tiers visibly maintained and publishing the parity commitment.

**30-60-90.** Days 0–30 (PM + Data): geo-holdout design, baseline downgrade propensity among three-service payers, and instrumentation for revenue per paying account rather than subscription counts. Days 31–60 (Design + Eng lead): Pick-3 picker with iCloud+ pre-included, family-setup prompt at checkout; gate is picker completion above 70% and family attach measured against solo baseline. Days 61–90 (PM + Finance + Legal): read holdout uptake and cannibalisation against the 11% and 11.3M break-evens, decide the standalone USD 1 price rise only if net monthly gain exceeds USD 30M in holdout regions, and confirm standalone parity for the regulatory file.

The standalone price rise carries its own threshold. Adding USD 1 to Music and TV+ across 110M subscriptions is worth USD 110M a month before churn response; if the rise lifts monthly churn by 0.3 points on those services, roughly 330,000 extra cancellations a month begin eroding the base, and within a year the lost subscribers' revenue rivals the price gain. Sequence therefore matters: establish Pick-3 as the obvious refuge first, so price-sensitive households downgrade into the bundle rather than leaving Apple services altogether.

### Sources

- [Apple — Apple One bundle plans](https://www.apple.com/apple-one/)
- [Apple — Services overview](https://www.apple.com/services/)

## Rubric

Exhibit with churn/LTV by service 25 · Pick-3 maths incl. cannibalisation 30 · anchor/family logic 20 · alternates 10 · regulatory and measurement guardrails 15.

## Closing (60–90 seconds)

"Standalone churn is 2.8 to 5% a month; bundle churn is 1.6%, and that difference is worth more than any discount. I would launch a Pick-3 bundle at $24.95 with iCloud+ always included, because storage is the anchor people cannot cancel, push family sharing, and only then raise standalone prices a dollar. Net of cannibalisation that is about $58M a month from Pick-3 alone, with revenue per device up double digits over two years — provided we keep every service honestly available on its own."
