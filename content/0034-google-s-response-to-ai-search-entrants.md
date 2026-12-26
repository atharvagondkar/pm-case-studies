---
title: Google's response to AI search entrants
group: PM Cases
order: 34
---
# Google's response to AI search entrants

> All figures below are hypothetical teaching data, invented for this case.

## Prompt, objective, constraints

AI answer engines are taking informational queries, especially from younger users. Search advertising funds the company. Decide the response: how aggressively to put AI answers on the results page. Objective: defend query share and user trust over 3 years without collapsing ad revenue per query. Constraints: answer quality must cite sources; latency budget for the results page is tight; publishers depend on referral traffic.

## Clarifying questions — and assumed answers

Which query classes are actually migrating? What does an AI answer cost to serve vs a classic results page? Where do ads attach in an AI answer? Assumed: informational queries are 45% of volume but 15% of ad revenue; commercial/transactional queries are 20% of volume and 70% of revenue; navigational 35%/15%.

## Exhibit 1: economics per 1,000 queries (hypothetical)

| Query class | Share | Ad revenue /1k | Serving cost /1k (classic) | Serving cost /1k (AI answer) | Click-through to web |
| --- | ---: | ---: | ---: | ---: | ---: |
| Navigational | 35% | $18 | $0.40 | $6.00 | 85% |
| Informational | 45% | $14 | $0.40 | $6.00 | 45% |
| Commercial | 20% | $150 | $0.40 | $6.00 | 60% |

Blended ad revenue per 1k queries = 0.35×18 + 0.45×14 + 0.20×150 = 6.3 + 6.3 + 30 = **$42.60**. AI answers cost 15x classic serving. If every query got an AI answer and ads inside answers monetise at 50% of classic rates, revenue per 1k falls toward ~$21 (50% of the $42.60 weighted classic rate) while cost rises $5.60 — a margin collapse. If AI answers go only on informational queries: cost +0.45 × $5.60 = +$2.52/1k, revenue at risk 0.45 × $14 × 50% = $3.15/1k. Manageable — if it stops share loss.

Share-loss maths: assume entrants take 10% of informational queries in year one, growing to 25% by year three, and 5% of commercial by year three (shopping research). Revenue at risk by year three per 1k original queries: informational 0.45×0.25×$14 = $1.58; commercial 0.20×0.05×$150 = $1.50. Total ~$3.08/1k, about 7% of search revenue — before the habit effect: users who start informational queries elsewhere eventually start commercial ones there too. That second-order effect is the real threat and justifies spending $2.52/1k on informational AI answers now.

## Recommendation: step-by-step

1. **AI answers on informational queries by default**, with citations and links prominent. Route by complexity: 70% of informational queries are simple facts — small model at $1.50/1k; 30% need synthesis — large model at $12/1k. Blended cost = 0.7×1.5 + 0.3×12 = **$4.65/1k** informational, saving $1.35 vs uniform large model.
2. **Commercial queries: classic results plus AI comparison module below ads.** Protect the $150/1k class; test ads inside the module only where intent is explicit ("best X under $500"). Target: module ads reach 70% of classic monetisation within a year.
3. **Navigational: no AI answer.** Users want the site; an answer adds cost and latency for zero benefit. This alone saves 0.35 × $5.60 ≈ $1.96/1k vs blanket deployment.
4. **Publisher deal:** citation links with measurable referral; share a slice of answer-ad revenue with cited publishers. If referral traffic falls 20%+, publishers block crawling and answer quality dies — supply side matters.
5. **Latency:** stream the answer, show classic results instantly beneath. p95 time-to-first-result must not regress; assumed abandonment rises 3% per extra 500ms.

Net year-one P&L per 1k queries: cost +0.45×(4.65−0.40) ≈ +$1.91; informational ad dilution −$2.50 (assuming answer ads recover 60%); share defence worth +$1.20 in retained queries. Net ≈ **−$3.2/1k (−7.5% of search revenue per query)** in year one, narrowing as model costs fall ~30%/year and answer ads improve. That is the price of keeping the habit; present it as such, with the alternative — losing the informational front door — costed above at 7% by year three and compounding.

## Diagram

```text
[Queries: navigational 35% / informational 45% / commercial 20%]
      |                  |                         |
      v                  v                         v
[No AI answer:    [AI answer by default:    [Classic + AI module
 speed + trust]    routed small/large        below ads: protect
                   model, $4.65/1k]          $150/1k class]
      |
      v
[Publisher deal + latency guardrail] -> net -~$3.2/1k yr1, share defended
```

## Two alternates, and when each wins

| Option | Maths | Wins when |
| --- | --- | --- |
| Full AI answers everywhere, ads inside | Revenue/1k → ~$21, cost +$5.60; margin collapse year one | Entrants are taking commercial queries fast and habit defence outweighs margin |
| Hold classic, add AI tab only | Cost ~zero, revenue protected near-term; informational share bleeds 10%/yr | AI answer quality is unreliable in your languages/markets, or regulators restrict answer ads |

## Scaling

At full query volume, inference capacity is a power and capex planning problem: caching answers for head queries (top 1% of informational queries = 30% of volume, cacheable for hours) cuts cost roughly 25%. Freshness tiers matter: news queries need retrieval every minutes, "how tall is Everest" monthly. Abuse scales too — prompt-injection via indexed pages trying to hijack answers needs the same adversarial investment as spam once did.

## Traps

- Treating all queries alike; navigational AI answers burn money and annoy users.
- Measuring answer engagement without measuring downstream commercial query share — the habit metric.
- Starving publishers of referral traffic until they block you.
- Reporting cost per query without routing/caching mix; the blended number hides the lever.

## Follow-ups, with answers

**What if answer ads never monetise above 50%?** Then informational search becomes a retention cost centre, justified only by commercial habit defence. Cap informational answer spend at the measured value of retained commercial queries; if that ratio breaks, shrink answers to simple-fact queries.

**Regulators ask about self-preferencing in answers.** Citations ranked by relevance signals auditable by third parties; keep shopping module ads labelled and separable. Prepare the audit trail before launch, not after inquiry.

**Entrant launches free, ad-free, better answers.** Match on quality for informational, differentiate on commercial trust, local, and real-time data. Do not match ad-free — the model funds the index.

**How do you know share defence is working?** Cohort tracking: users exposed to AI answers vs holdout regions; measure 90-day query retention and commercial query share, not clicks on answers.

## Rubric

Query-class exhibit 25 · cost/routing maths 25 · phased recommendation protecting commercial revenue 25 · publisher/latency risks 15 · alternates 10.

## Closing (60–90 seconds)

"Informational queries are 45% of volume and 15% of revenue; commercial queries are the reverse. So I would put AI answers where the entrants are winning — informational — route simple facts to a small model, keep navigational clean, and protect commercial results while testing ads in an AI module below them. That costs about 7% of revenue per query in year one and buys the habit that commercial revenue depends on. Blanket AI answers collapse margin; doing nothing loses the front door. The middle path is expensive, and it is still the cheapest option on the table."
