---
title: Convert Spotify free users to Premium
group: PM Cases
order: 30
---
# Convert Spotify free users to Premium

> All figures below are hypothetical teaching data, invented for this case.

## Prompt, objective, constraints

Free users number roughly twice Premium subscribers, yet monthly free-to-Premium conversion has stalled. Grow conversion without raising the headline Premium price. Objective: +2M net incremental Premium subscribers in 12 months, contribution-positive after royalties and lost ad revenue. Constraints: label deals fix royalty rates near 70% of Premium revenue; the free tier must stay good enough to remain the top acquisition funnel.

## Clarifying questions — and assumed answers

Which free users never convert: light listeners, heavy listeners, or price-blocked? What does a free user earn in ads? Is churn among new converts higher? Assumed: heavy free listeners (15+ hrs/month) are 15% of free users; ad revenue averages $0.76 per free MAU per month; trial converts churn at 4%/month vs 2.5% for direct paid.

## Exhibit 1: the funnel in numbers (hypothetical)

| Segment (free MAU) | Users | Hrs/month | Convert/month | Ad rev/user/mo |
| --- | ---: | ---: | ---: | ---: |
| Light (<5 hrs) | 55M | 2.5 | 0.4% | $0.35 |
| Core (5–15 hrs) | 30M | 9 | 1.4% | $0.95 |
| Heavy (15+ hrs) | 15M | 24 | 2.5% | $1.90 |
| **Total free** | **100M** | — | **1.02M/mo blended** | **$0.76 blended** |

Premium economics: $11/month price, royalties and payment fees ≈ $7.90, contribution ≈ **$3.10/sub/month**. A converted heavy user forfeits $1.90 ad revenue, so net gain is $3.10 − $1.90 = **$1.20/month**. At 3% monthly churn, expected life is ~33 months, so LTV of a heavy convert ≈ $1.20 × 33 ≈ **$40**. A core convert: $3.10 − $0.95 = $2.15/month, LTV ≈ **$71**. Counter-intuitively, core users are worth more per conversion than heavy users because they surrender less ad revenue — but heavy users convert far more readily.

## Step-by-step calculation of three levers

**Lever 1 — friction moments for heavy users.** Cap free on-demand skips and prompt "your top artist, ad-free" after the third ad break in a session. Assume heavy conversion 2.5% → 3.1%/month: +0.6% × 15M = **90k extra converts/month**, 1.08M over a year before churn. Net contribution at $1.20/mo with ~6 months average tenure inside year one ≈ 1.08M × $1.20 × 6 ≈ **$7.8M in year one**, growing as the cohort seasons. Risk: a 1% heavy-MAU loss (150k × $1.90 × 12 = $3.4M ad revenue) still leaves the lever positive; a 3% loss wipes it out. Guardrail: heavy free MAU.

**Lever 2 — a $5.99 Lite tier** (ad-free music, no audiobooks, mobile-only, 128kbps). Assume 1.5M takers in year one: 70% genuinely new converts, 30% downgraders from full Premium. Lite contribution ≈ $5.99 × 0.28 ≈ $1.68. New converts net $1.68 − $0.95 lost ads = $0.73/mo; downgraders net $1.68 − $3.10 = −$1.42/mo. Monthly run-rate at full uptake: 1.05M×0.73 − 450k×1.42 = $767k − $639k = **+$128k/month** — barely positive, and it trains users to wait for cheaper tiers. Breakeven downgrade share is about 34%. Verdict: pilot in one price-sensitive market only, downgrade share as kill metric.

**Lever 3 — student clean-up and telco bundles.** Student price $5.99; assume 12% of 4M student subs are no longer students. Annual re-verification: if half of those move to full price, recovery = 240k × $5.01 ≈ **$1.2M/month**. Telco bundle: partner pays $4/sub/month wholesale; 800k subs × ($4.00 − $3.30 royalty/fees) = **$560k/month** contribution at near-zero acquisition cost, but churn spikes when the telco promo ends.

Summing safe levers: friction (~1.08M gross converts) plus telco (800k), net of 3%/month churn on new cohorts, gives roughly **1.6–1.9M** incremental subscribers at year-end — close to the 2M objective; Lite in two markets closes the gap if downgrade share stays under 30%.

## Recommendation

Lead with friction at proven intent moments, sign two telco bundles, tighten student verification, pilot Lite only where willingness-to-pay data says price is the blocker. Report conversion by segment weekly; the blended rate lies because mix shifts as heavy users convert.

## Diagram

```text
[Free segments: light 55M / core 30M / heavy 15M]
      |
      +-- Lever 1: friction moments for heavy -> +90k converts/mo
      +-- Lever 2: $5.99 Lite (test; downgrade risk capped)
      +-- Lever 3: student re-verification + telco bundles
      |
      v
[Net of lost ad revenue: heavy LTV ~$40, core ~$71]
      |
      v
[Kill rule: heavy free MAU down >2% = expulsion, stop]
```

## Two alternates, and when each wins

| Option | Effect | Wins when |
| --- | --- | --- |
| Degrade free hard (ads every 2 songs, no playlists) | Conversion +40% short-term, free MAU −15% modelled | A rival's free tier is weak and labels demand conversion; it sacrifices the funnel feeding future Premium |
| Raise Premium to $12.99, keep free generous | +$1.99 × existing subs dwarfs conversion gains; new conversion −8% | The objective is revenue, not subscriber growth, and churn elasticity is proven low |

## Scaling

At 10x, per-stream royalty minimums make the heaviest Premium listeners margin-negative: the top 1% by streams can cost more than $11/month. Track contribution by listening decile, not averages. Ad-load optimum also varies by market CPM — one global ad load is wrong at scale.

## Traps

- Counting converts without subtracting lost ad revenue; heavy converts are least incremental.
- Reporting trial starts as conversions; trial-to-paid rate is the real number.
- Discovering Lite cannibalisation after global launch instead of in a pilot.
- Prompting light users who will never pay, burning goodwill for nothing.

## Follow-ups, with answers

**Why not extend free trials to 6 months?** Trial-to-paid falls from ~55% (1 month) to ~38% (6 months) in assumed data, and royalty cost during trial is real: 6 × $7.90 = $47 per trialist against LTV $40–71. It only pencils for core users.

**What metric kills Lever 1?** Heavy free MAU down over 2% sustained, or session starts per heavy user down 5% — expulsion, not conversion.

**How do you attribute converts to the prompt?** Hold out 5% of heavy users; compare conversion and MAU. Without a holdout you over-credit the prompt by the organic 2.5% baseline.

**Labels push for less free music — response?** Free produces ~1M converts/month; shrinking it cuts their future royalty base. Offer friction moments, not catalogue removal.

## Deep dive — sensitivity, failure drills and operating plan

### Heavy converts are the easiest and the least valuable — check both edges

Premium contribution is \$3.10 a month; a heavy free user surrenders \$1.90 of ad revenue, netting \$1.20, worth about \$40 over a 33-month expected life at $3\%$ churn. A core convert nets \$2.15 and about \$71. Now stress the two inputs that can invert the lever ranking. Ad revenue first: if heavy-user ad revenue rises to \$2.60 (better targeting, higher CPMs), net gain per heavy convert falls to \$0.50 and LTV to about \$16.50 — friction prompts aimed at heavy users then mostly convert Spotify's best ad inventory into thin Premium margin. Churn second: if friction converts churn at $4.5\%$ monthly rather than $3\%$, expected life drops to about 22 months and heavy-convert LTV to $1.20 / 0.045 \approx \$26.70$; at $2\%$ churn it rises to \$60. Lever 1's volume is equally sensitive: conversion lift of $+0.3$ points on 15M heavy users adds 45,000 converts a month, half the case's 90,000; $+1.0$ point adds 150,000.

The Lite tier has the cleanest flip line. With new converts netting +\$0.73 a month and downgraders $-\$1.42$, break-even downgrade share $x$ solves:

$$(1-x) \times 0.73 - x \times 1.42 = 0 \;\Rightarrow\; x^{*} \approx 34\%$$

Above roughly $34\%$ downgraders, Lite destroys contribution however many subscribers it adds, and the recommendation flips from pilot to kill — subscriber count toward the +2M objective must not be bought at negative contribution. Symmetrically, Lever 1 flips if heavy free MAU falls more than about $2\%$ sustained: expulsion losses ($300{,}000 \times \$1.90 \times 12 \approx \$6.8\text{M}$ a year) approach the lever's entire first-year contribution of \$7.8M.

### Failure drills

- **Friction teaches ad-avoidance, not payment.** Heavy users learn to mute, switch apps during ad breaks, or migrate listening to a rival's free tier; prompts after the third ad break become the churn trigger. Detection: session starts per heavy user down 5% in test versus holdout, or heavy MAU down 2% sustained — the case's kill rule. Rollback: remove skip caps first (the most resented lever), keep only intent-moment prompts, and re-test at half ad-break frequency.
- **Lite cannibalisation is invisible until renewal.** Downgraders identify themselves slowly because annual Premium plans renew months later, so the pilot looks clean while the downgrade wave is still in flight. Detection: downgrade share among monthly-billed Premium users in the pilot market above 30% — the leading indicator, since annual users lag. Mitigation: judge the pilot on monthly-billed cohorts only, cap Lite marketing to free users (no in-app promotion to Premium), and pre-commit the $34\%$ kill line before launch.
- **Telco bundle churn cliff.** 800,000 bundle subscribers arrive cheaply, then cancel en masse when the telco promo ends, taking the +2M objective with them. Detection: bundle cohort month-6 retention 10 points below direct Premium, or payment-method absence (no card on file) above 60% of bundle subs. Mitigation: capture a backup payment method at activation, stagger promo end dates by cohort, and offer a step-up price rather than a cliff to full \$11.

### 30-60-90

- **Days 0–30.** PM segments free users by listening and ad value; Data sets the 5% heavy-user holdout and baselines session starts; Eng lead instruments prompt exposure so converts are attributable. Gate: holdout live before any friction ships — without it, the organic $2.5\%$ baseline will be claimed as lever impact.
- **Days 31–60.** Eng ships intent-moment prompts and skip caps to test cells; Partnerships signs two telco bundles with payment-capture terms; Ops begins student re-verification with grace messaging. Gate: heavy conversion lift at least $+0.4$ points with heavy MAU within 1% of holdout.
- **Days 61–90.** PM pilots Lite in one price-sensitive market, reading downgrade share on monthly-billed users; Finance reports net contribution per convert by segment, after lost ads. Gate: scale Lite only if downgrade share stays under 30%; kill friction variants breaching the MAU guardrail, whatever their conversion.

### Sources

- [Spotify Premium](https://www.spotify.com/us/premium/) — official Premium plan and pricing page.
- [Spotify official site](https://www.spotify.com/) — the service whose free-to-Premium funnel is being redesigned.

## Rubric

Segment economics incl. lost ad revenue 30 · lever maths with breakevens 25 · cannibalisation and guardrails 20 · alternates 10 · measurement/holdouts 15.

## Closing (60–90 seconds)

"Conversion is stalled because we prompt everyone equally. Heavy free users convert at 2.5% and are worth $40 LTV net of lost ads; core users are worth $71 but need a price reason. I would add friction only at proven intent moments for heavy users, add telco bundles and student-verification clean-up, and pilot Lite where downgrade share can be measured before it can hurt us. That is roughly 1.8M net subscribers in a year, contribution-positive, with heavy free MAU as the guardrail telling us whether friction is converting people or expelling them."
