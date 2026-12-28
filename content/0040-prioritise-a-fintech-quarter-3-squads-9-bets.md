---
title: Prioritise a fintech quarter: 3 squads, 9 bets
group: PM Cases
order: 40
---
# Prioritise a fintech quarter: 3 squads, 9 bets

> All figures below are hypothetical teaching data, invented for this case.

## Prompt, objective, constraints

You have 3 squads for one quarter (13 weeks) and 9 candidate bets. Pick the portfolio and defend it. Objective: maximise risk-adjusted revenue impact this year while keeping the platform compliant and reliable. Constraints: one squad must cover regulatory commitments; dependencies exist between bets; hiring is frozen.

## Clarifying questions — and assumed answers

What is squad capacity in engineer-weeks after BAU? Which bets are mandatory? What does revenue impact mean — recognised this year or run-rate? Assumed: each squad = 5 engineers × 13 weeks = 65 engineer-weeks, minus 20% BAU/on-call = **52 usable engineer-weeks per squad, 156 total**. Mandatory: KYC re-verification (regulator deadline). Impact = incremental annual contribution at run-rate, probability-weighted.

## Exhibit 1: the 9 bets (hypothetical)

| # | Bet | Effort (eng-wks) | Annual contribution if works | Success prob. | Expected value | EV per eng-wk |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| 1 | KYC re-verification (mandatory) | 30 | avoids ₹40M fine + licence risk | 100% | mandatory | — |
| 2 | Merchant credit v2 | 45 | ₹180M | 60% | ₹108M | ₹2.40M |
| 3 | Checkout success +2pts (retry logic) | 20 | ₹95M | 80% | ₹76M | ₹3.80M |
| 4 | New card product launch | 70 | ₹220M | 40% | ₹88M | ₹1.26M |
| 5 | Fraud model upgrade | 25 | ₹70M (losses avoided) | 75% | ₹52.5M | ₹2.10M |
| 6 | Referral programme | 15 | ₹45M | 50% | ₹22.5M | ₹1.50M |
| 7 | Bill-pay category expansion | 18 | ₹38M | 85% | ₹32.3M | ₹1.79M |
| 8 | App performance (p95 2.8s→1.6s) | 22 | ₹55M (conversion) | 70% | ₹38.5M | ₹1.75M |
| 9 | International remittance | 60 | ₹160M | 35% | ₹56M | ₹0.93M |

Dependencies: merchant credit v2 needs fraud model upgrade (bet 5) for underwriting signals; card launch needs KYC re-verification complete. Total demand = 305 eng-weeks vs 156 available. Something big must be cut — that is the case.

## Step-by-step portfolio construction

Step 1: mandatory KYC takes 30, leaving 126.
Step 2: rank by EV/eng-week, respecting dependencies: checkout retries (3.80), merchant credit (2.40, needs fraud first), fraud (2.10), bill-pay (1.79), performance (1.75), referral (1.50), card (1.26), remittance (0.93).
Step 3: greedy fill: checkout 20 (106 left), fraud 25 (81), merchant credit 45 (36), bill-pay 18 (18), referral 15 (3 left). Portfolio EV = 76 + 52.5 + 108 + 32.3 + 22.5 = **₹291.3M expected annual contribution**, using 153/156 eng-weeks.
Step 4: sanity-check alternatives. Swapping referral (15 wks, ₹22.5M) + bill-pay (18, ₹32.3M) for performance (22, ₹38.5M) + slack: EV 38.5 vs 54.8 — worse. Funding the card (70 wks) requires dropping merchant credit + checkout: EV 88 vs 184 — much worse, and card success prob. 40% is the shakiest estimate. Remittance is a next-year bet; its licence timeline alone eats the quarter.

Squad allocation (dependencies and skills): Squad A (platform): KYC 30 + fraud 25 = 55 ≈ capacity with BAU trimmed — tight, so move 3 weeks of KYC reporting automation to Squad C. Squad B (growth): checkout 20 + bill-pay 18 + referral 15 = 53. Squad C (lending): merchant credit 45 + KYC overflow 3 = 48, leaving buffer for credit-model validation, which is where lending projects actually slip.

Risk balance: portfolio mixes one mandatory, two high-certainty (checkout, bill-pay), one big swing (merchant credit), one defensive (fraud), one cheap option (referral). If merchant credit fails, EV still ≈ ₹183M from the rest. If checkout underdelivers, we learn in 3 weeks from success-rate dashboards and can reallocate Squad B to performance.

## Recommendation

Fund bets 1, 2, 3, 5, 6, 7. Explicitly defer card and remittance with revisit dates and the evidence that would revive them (card: partner bank term sheet improving success prob. above 60%; remittance: licence clarity). Publish the EV table internally so "why not my bet" has an answer that is arithmetic, not politics.

## Diagram

```text
[156 usable eng-weeks] vs [305 eng-weeks demanded by 9 bets]
      |
      v
[Mandatory first: KYC re-verification (30 wks)]
      |
      v
[Rank rest by EV/eng-week] -> checkout, merchant credit,
      fraud, bill-pay, referral  (= 153 wks, EV ~Rs291M)
      |
      v
[Defer card + remittance: biggest headlines, worst EV/week]
      |
      v
[3-week buffer held for incidents]
```

## Two alternates, and when each wins

| Option | Maths | Wins when |
| --- | --- | --- |
| Big-bet portfolio: card + remittance + KYC | EV = 88 + 56 = ₹144M, uses 160 wks (over capacity) | Board demands a new revenue line for valuation narrative and accepts lower EV |
| All small bets, skip merchant credit | EV ≈ ₹222M, lower variance | Credit environment deteriorates; merchant default rates rising would cut bet 2's prob. below 35% |

## Scaling

The portfolio method scales to annual planning if EV estimates are tracked against outcomes — calibration review each quarter (did 80% bets land 80% of the time?). Without calibration, EV tables become advocacy documents. Cap any single bet at 40% of capacity so one failure cannot sink the quarter.

## Traps

- Ranking by revenue without probability or effort — card and remittance look biggest and rank last.
- Ignoring dependencies: merchant credit without fraud upgrade underwrites blind.
- Filling 100% of capacity; the 3-week buffer is where incidents live.
- Treating mandatory work as free; KYC's 30 weeks are real capacity gone.

## Follow-ups, with answers

**CEO insists on the card launch.** Show the trade explicitly: card in means merchant credit and checkout out (70 wks replacing 65, so 5 more weeks must also be trimmed to stay within 156), and EV falls ₹96M. Offer a 6-week discovery spike (partner terms, unit economics) inside Squad C's buffer to raise success probability before committing 70 weeks.

**Merchant credit success prob. challenged — 60% from where?** Pilot: 2,000 merchants, approval-to-disbursal and 90-day delinquency within target. If pilot delinquency doubles, prob. drops to 35%, EV/week to ₹1.40M, and performance + referral replace part of it.

**A regulator adds a new mandatory item mid-quarter.** Buffer is 3 weeks; beyond that, referral (15 wks, lowest EV/week among funded) is the pre-agreed cut. Deciding the cut order now prevents mid-quarter chaos.

**How do you stop EV inflation next quarter?** Publish last quarter's estimates vs actuals; teams with inflated estimates get a haircut factor. Calibration is a culture, enforced by memory.

## Deep dive — sensitivity, failure drills and operating plan

An EV table is only as honest as its probabilities, so find the values at which the ranking breaks. Merchant credit is the portfolio's big swing: ₹180M at 60% over 45 engineer-weeks, EV per week ₹2.40M. If pilot delinquency doubles and success probability falls to 35%, EV drops to $180 \times 0.35 = 63$ million and EV per week to ₹1.40M — below bill-pay (₹1.79M), performance (₹1.75M) and even referral (₹1.50M). Portfolio EV falls by ₹45M to about ₹246M, and the correct response is not to cancel lending outright but to shrink it to a validation tranche and fund performance with the freed weeks. The precise flip point against the performance bet: merchant credit matches ₹1.75M per week when $180p / 45 = 1.75$, i.e. $p \approx 44\%$. Below roughly 44% confidence, performance work outranks expanding credit.

Checkout retries are more robust. Halve the assumed gain — success rate up 1 point instead of 2, contribution ₹47.5M at 80% — and EV is ₹38M, still ₹1.90M per week, ahead of everything except merchant credit at base case. The card bet is the mirror image: it enters the portfolio only if a partner term sheet lifts success probability from 40% toward 60%, making EV $220 \times 0.6 = 132$ million and EV per week about ₹1.89M. Even then its 70 weeks displace roughly three funded bets, so the comparison is portfolio against portfolio, not rank against rank. Capacity itself is a sensitivity: if BAU and on-call consume 30% rather than 20%, usable capacity falls from 156 to about 137 engineer-weeks, and the funded set (153 weeks) no longer fits — referral and part of bill-pay are the pre-agreed cuts, in that order, before touching KYC or the fraud dependency.

$$ \text{EV per eng-week} = \frac{\text{contribution if it works} \times p(\text{success})}{\text{eng-weeks}}, \qquad p^{*}_{\text{merchant credit}} = \frac{1.75 \times 45}{180} \approx 44\% $$

**Pre-mortem.** (1) *Fraud dependency slips:* the fraud model upgrade misses its underwriting-signal milestone by week 6, leaving merchant credit building on stale features; detection is signal-quality metrics on pilot merchants, mitigation is descoping credit v2 to existing-score segments rather than launching blind. (2) *KYC scope expands:* the regulator adds reporting fields mid-quarter, eating the 3-week buffer and then referral's 15 weeks; the cut order is decided now precisely so this is an execution step, not a negotiation. (3) *Checkout retry double-charges:* retry logic creates duplicate debits, success rate rises while complaints and refunds spike; trigger is duplicate-transaction rate above 0.05% of retries, response is immediate flag-off of aggressive retries and idempotency-key audit before re-enable.

**30-60-90.** Days 0–30 (PM + Squad leads): publish the EV table with probability sources, start KYC and fraud in Squad A, checkout retries in Squad B; gate is retry success-rate movement visible by week 3. Days 31–60 (Data + Lending PM): merchant-credit pilot readout on 2,000 merchants — approval-to-disbursal and 90-day delinquency against the 44% flip threshold; bill-pay expansion ships. Days 61–90 (PM + Compliance + Finance): KYC evidence pack for the regulator, referral launch, calibration review comparing estimates with outcomes; gates are KYC deadline met with buffer intact, portfolio EV re-forecast published, and card/remittance discovery spikes reporting the evidence that would revive them next quarter.

The small bets deserve the same scrutiny as the headline ones. Referral at 50% success is the portfolio's designated cut, yet if referral mechanics prove stronger — say 70% probability — its EV per week rises to about ₹2.10M, matching the fraud upgrade, and it should be protected ahead of bill-pay instead. Publishing the cut order alongside the probabilities makes that revision a data update rather than a political reversal, which is the cultural point of the whole exercise.

### Sources

- [Reserve Bank of India — official site](https://www.rbi.org.in/)
- [SEBI — Securities and Exchange Board of India](https://www.sebi.gov.in/)

## Rubric

Capacity maths 15 · EV ranking with dependencies 35 · portfolio construction and squad allocation 25 · alternates and deferral logic 15 · calibration/risks 10.

## Closing (60–90 seconds)

"Three squads give us 156 engineer-weeks; the nine bets want 305, so the job is choosing what to refuse. After mandatory KYC, I rank by expected value per engineer-week: checkout retries, fraud upgrade, merchant credit, bill-pay and referral. That portfolio is worth about ₹291M in expected annual contribution and still delivers ₹183M if the big lending bet fails. The card and remittance are the largest headlines and the worst economics — 40% and 35% success odds at 70 and 60 weeks. They get discovery spikes and revisit dates, not squads."
