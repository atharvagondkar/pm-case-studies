---
title: Post-launch metrics miss: stakeholder management
group: PM Cases
order: 50
---
# Post-launch metrics miss: stakeholder management

> All figures below are hypothetical teaching data, invented for this case.

## Prompt, objective, constraints

You launched a subscription tier for a consumer app. Forecast: 500k subscribers in 90 days. Actual at day 90: 210k. Leadership review is next week; the team is demoralised; a stakeholder wants the tier killed, another wants double marketing spend. Diagnose the miss and manage the room. Objective: honest decomposition, revised forecast, decision with criteria. Constraints: no hiding behind vanity metrics; marketing budget is finite; churn data is still young.

## Clarifying questions — and assumed answers

Which funnel stage missed: reach, conversion, or retention? Was forecast built on tested or assumed rates? What changed externally? Assumed: forecast assumed trial-start rate 6% of MAU and trial-to-paid 45%; actual 3.8% and 38%; a competitor launched a free tier in week 3.

## Exhibit 1: forecast vs actual decomposition (hypothetical)

MAU 10M. Funnel per month at steady state:

| Stage | Forecast | Actual | Ratio |
| --- | ---: | ---: | ---: |
| Trial starts/month | 600k (6.0% MAU) | 380k (3.8%) | 0.63 |
| Trial-to-paid | 45% | 38% | 0.84 |
| New subs/month | 270k | 144k | 0.53 |
| Monthly churn | 5% | 7.5% | 1.5x worse |
| Subs at day 90 | 500k | 210k | 0.42 |

Note the day-90 totals reflect the launch ramp (month-3 run-rates were not achieved in months 1–2; cumulative adds were ~560k forecast vs ~245k actual before churn). Decomposition: trial-start miss explains ~55% of the gap, conversion ~20%, churn ~25% (compounding). Root causes with evidence: (1) paywall placement — trial prompt shown after core action completion, but 40% of MAU never reach that screen weekly (instrumentation shows prompt seen by 5.2M, not assumed 8M); (2) price ₹299 vs competitor free tier anchoring willingness-to-pay; (3) churn concentrated in users who never used the flagship feature (68% of churners used it zero times) — onboarding failure, not value failure for engaged users: subscribers using flagship feature 3+ times/week churn at 3.1%.

Unit economics at actuals: price ₹299, gross margin 78% → ₹233/month contribution. CAC via marketing ₹650; organic CAC ~₹90 (prompt-driven). Blended CAC at current mix (70% organic) ≈ ₹258. LTV at 7.5% churn = ₹233/0.075 ≈ ₹3,107. LTV/CAC ≈ 12 — the business is healthy; the forecast was fantasy. At forecast churn 5%, LTV would be ₹4,660; the miss is scale and speed, not viability. That distinction drives the recommendation.

## Step-by-step plan

**Fix reach (weeks 1–3):** move trial prompt to two additional high-traffic surfaces; prompt-seen target 5.2M → 7.5M MAU. Expected trial starts +35% if rate holds: 380k → 513k/month.
**Fix activation (weeks 2–6):** onboarding checklist driving flagship-feature first use within 48 hours; target zero-use share of new subs 45% → 25%. Modelled churn 7.5% → 6.0%.
**Price test (weeks 4–8):** ₹249 vs ₹299 vs ₹299 with annual anchor; measure revenue per trial start at day 60, not conversion alone. Competitor-free anchoring may make ₹249 win on volume.
**Revised forecast:** trial starts 513k × conversion 40% (activation lift) = 205k new subs/month, churn 6% → steady state ≈ 3.4M subs long-run; day-180 subs (three more months at 205k adds and 6% churn) ≈ **750k**. Present forecast as range (650k–850k) with assumptions listed — the original sin was a point forecast on untested rates.
**Kill/pivot criteria, pre-agreed:** if by day 180 subs <600k or churn stays >7% despite activation fix, tier folds into main product as feature, team redeploys. Criteria agreed now, while heads are cool.

Stakeholder management: lead with decomposition, not excuses; own the forecast error explicitly ("we assumed prompt reach we had not instrumented"); separate what we learned (engaged-user churn 3.1% proves value) from what we got wrong; give the kill criteria to the sceptic and the revised plan to the spender, with marketing spend gated on activation fix landing first — pouring CAC into a leaky bucket at 7.5% churn is the one option maths forbids. Doubling marketing now: +₹20M spend buys ~31k subs at ₹650 CAC, worth LTV ₹3,107 each — actually positive, but same spend after churn fix buys subs worth ₹3,883. Sequence matters; spend after the fix.

## Recommendation

Do not kill; do not double spend yet. Fix reach and activation, test price, reforecast as a range, pre-agree kill criteria for day 180. Report weekly on funnel stages, not just subscriber count.

## Diagram

```text
[Forecast 500k subs day 90] vs [actual 210k]
      |
      v
[Decompose: reach 0.63x, conversion 0.84x, churn 1.5x worse]
      |
      +-- Fix reach (wks 1-3): prompt on high-traffic surfaces
      +-- Fix activation (wks 2-6): flagship first use in 48 hrs
      +-- Price test (wks 4-8): Rs249 vs Rs299 vs annual anchor
      |
      v
[Revised forecast as range + kill criteria agreed now]
      |
      v
[Marketing spend gated on activation fix]
```

## Two alternates, and when each wins

| Option | Maths | Wins when |
| --- | --- | --- |
| Kill tier now | Saves team cost ~₹8M/quarter; forfeits LTV/CAC 12 business | Engaged-user churn were also high — value itself absent |
| Double marketing immediately | Subs grow faster; CAC-heavy cohort churns 7.5%, payback still fine but wasteful vs sequenced spend | Competitor land-grab makes speed decisive and activation is already fixed |

## Scaling

Forecast discipline scales: every launch forecast must show funnel rates with sources (tested vs assumed) and ranges. Instrumentation of prompt reach before launch would have caught the biggest error for near-zero cost. As subs scale, churn composition (never-activated vs value-churned) remains the metric that tells you whether to fix onboarding or product.

## Traps

- Defending the forecast instead of decomposing it.
- Vanity metrics (trial starts) while churn compounds quietly.
- Spending marketing into un-fixed activation.
- Point forecasts on untested assumptions, presented as commitments.

## Follow-ups, with answers

**Leadership: "Why should we trust the new forecast?"** Because each rate now has 90 days of observed data or a named test to measure it, and it is a range with kill criteria. Trust the process, verify weekly.

**Team morale after a public miss.** Credit the engaged-churn finding — the team built something users who try it keep. The miss was reach and onboarding, both fixable, both now owned.

**Competitor free tier — match it?** No: our paid tier's engaged churn 3.1% shows differentiated value. Compete on flagship feature depth; use price test to find the point free-anchoring stops binding.

**What if activation fix does not move churn?** Then value communication or feature-market fit is the issue; day-180 criteria trigger the fold-in decision without another debate cycle.

## Deep dive — sensitivity, failure drills and operating plan

The revised forecast of roughly 750k subscribers by day 180 rests on trial starts recovering to 513k a month, conversion at $40\%$, and churn falling from $7.5\%$ to $6.0\%$. Push each input. If prompt expansion only lifts trial starts to 450k and conversion stays at $38\%$, adds are $450{,}000 \times 0.38 = 171\text{k}$ a month instead of 205k; over three months that is about 100k fewer gross adds, putting day-180 subscribers nearer 660k — still above the 600k kill line, but with no margin. If activation work fails and churn stays at $7.5\%$ while adds reach 205k, steady state is $205{,}000 / 0.075 \approx 2.73\text{M}$ rather than $205{,}000 / 0.06 \approx 3.42\text{M}$, and LTV per subscriber is $₹233 / 0.075 \approx ₹3{,}107$ instead of ₹3,883. The price test has its own threshold. At ₹249 with $78\%$ gross margin, contribution per subscriber-month falls to about ₹194, so volume must rise by

$$\frac{₹233}{₹194} - 1 \approx 20.1\%$$

**Break-even: ₹249 only beats ₹299 if it lifts trial-to-paid conversion (or retention equivalently) by more than about 20% in relative terms — from $38\%$ to roughly $45.6\%$.** A conversion lift to $42\%$ that looks like a win in a dashboard would actually destroy contribution. Similarly, doubling marketing at ₹650 CAC is only wasteful relative to sequencing: each subscriber bought now is worth ₹3,107 against ₹650, so the spend is positive, but the same rupee after the churn fix buys ₹3,883 of LTV — a $25\%$ efficiency gain for waiting one quarter, which flips only if the competitor's free tier is capturing users who will never return.

### Pre-mortem

Failure one: prompt expansion annoys the 40% of MAU who never reached the old paywall, and prompt dismissal becomes app abandonment. Detection: prompt-seen users' seven-day retention down more than one point versus holdout, or prompt dismiss rate above $85\%$. Rollback: cap prompt frequency and restrict to the highest-traffic surface. Failure two: onboarding drives flagship-feature first use, but as a checkbox — users tap once, churn unchanged. Detection: zero-use share falls to $25\%$ yet cohort churn stays above $7\%$, or flagship use in week two does not rise. Mitigation: redesign onboarding around a completed flagship outcome, not a first tap, and re-measure churn by week-two usage. Failure three: the stakeholder who wanted the tier killed relitigates at every weekly review because the range forecast lets them pick the low end. Detection is organisational, not metric: decision criteria being re-argued before day 180. Mitigation: the pre-agreed kill criteria, signed in the review, with weekly reporting against funnel stages only.

### Operating plan

**Days 0–30 (PM, Design, Data):** prompt on two additional surfaces with a holdout, funnel dashboard by stage, forecast restated as a 650k–850k range with assumptions. Gate: prompt-seen MAU at or above 7M with retention guardrail intact. **Days 31–60 (Eng lead, PM, Growth):** onboarding checklist targeting flagship use within 48 hours; marketing spend held flat. Gate: zero-use share of new subscribers at or below $30\%$ and cohort churn trending under $6.5\%$. **Days 61–90 (Data, PM, Finance):** price test read on revenue per trial start at day 60, sequenced marketing release if churn gate passes, day-180 kill/pivot review prepared. Gate: decision taken against the pre-agreed criteria — 600k subscribers and $7\%$ churn — without moving the goalposts.

Churn composition is worth one more cut before the leadership review. If the $68\%$ of churners who never used the flagship feature churn at, say, $11\%$ while engaged subscribers churn at $3.1\%$, then moving zero-use share from $45\%$ to $25\%$ mechanically cuts blended churn by roughly $0.20 \times (11\% - 3.1\%) \approx 1.6$ points, close to the modelled fall to $6.0\%$. Presenting that identity in the room converts the activation fix from a hope into arithmetic the sceptic can audit.

### Sources

- [Apple Developer — auto-renewable subscriptions, official documentation](https://developer.apple.com/app-store/subscriptions/)
- [Android Developers — Google Play subscriptions, official documentation](https://developer.android.com/google/play/billing/subscriptions)

## Rubric

Funnel decomposition 30 · unit economics at actuals 25 · sequenced fix plan 25 · stakeholder/kill-criteria handling 20.

## Closing (60–90 seconds)

"We forecast 500,000 subscribers and got 210,000, and the decomposition matters more than the headline: prompt reach was 5.2 million users, not the 8 million we assumed, and churn is concentrated in subscribers who never used the flagship feature — those who do churn at 3.1%. At actuals, LTV to CAC is still about twelve, so this is a scale miss, not a dead product. I would fix reach and activation, test price, reforecast as a range to roughly 750,000 by day 180, and agree kill criteria now. Killing it wastes a working business; doubling marketing before fixing churn wastes the money."
