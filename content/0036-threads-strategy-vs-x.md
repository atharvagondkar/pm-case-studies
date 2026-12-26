---
title: Threads strategy vs X
group: PM Cases
order: 36
---
# Threads strategy vs X

> All figures below are hypothetical teaching data, invented for this case.

## Prompt, objective, constraints

Threads launched off Instagram's graph and grew fast, but daily engagement trails X, which owns real-time news, sports and politics conversation. Decide Threads' strategy: chase X's use case or differentiate? Objective: DAU/MAU ratio and creator retention up within 18 months, ad revenue started without wrecking the product. Constraints: brand safety for advertisers is non-negotiable; moderation at scale is expensive; Instagram cross-promotion cannot be the only growth engine forever.

## Clarifying questions — and assumed answers

What do retained Threads users actually do — follow friends, creators, or topics? Where does session time go? Which creators earn money on X but not Threads? Assumed: retained users follow creators/interests, not news; news/politics is 8% of Threads time vs 35% on X; creators cite no revenue share and weak discovery as top complaints.

## Exhibit 1: the two products in numbers (hypothetical)

| Metric | Threads | X |
| --- | ---: | ---: |
| MAU | 300M | 550M |
| DAU/MAU | 28% | 42% |
| Sessions/day per DAU | 3.1 | 5.4 |
| Time: creators/interests | 62% | 40% |
| Time: news/politics/sport live | 8% | 35% |
| Ad CPM (brand-safe inventory) | $14 (test) | $6 |
| Moderation cost per 1k posts | $0.90 | $0.45 |

The exhibit says Threads is not a smaller X; it is a different product with weaker habit. Chasing live news means competing where X's network of journalists, teams and officials already lives, with higher moderation cost per post and lower advertiser CPMs. The CPM line is the tell: brand-safe, interest-based inventory monetises at more than double.

## Step-by-step strategy and maths

**Bet 1 — interest graph, not follower graph.** Default feed ranked by topic affinity with explicit topic follows and "not interested" training. Modelled effect from similar ranking shifts: DAU/MAU 28% → 34% over 12 months = DAU 84M → 102M at flat MAU. Ad inventory at 8 impressions/DAU/day, 60% fill, $14 CPM: 102M × 8 × 0.6 × $14/1000 ≈ **$6.9M/day ≈ $2.5B/year** run-rate. Every DAU/MAU point is worth roughly $74M/year at these assumptions (3M DAU × 8 × 0.6 × $14/1000 × 365) — habit, not MAU, is the revenue lever.

**Bet 2 — creator economics.** Revenue share: 55% of ad revenue on a creator's posts to creators with 10k+ followers, plus subscription tools. Cost at full run-rate: if creator posts carry 40% of impressions, payout = 0.55 × 0.4 × $2.5B = **$550M/year**. Return: creator churn is the supply constraint; assume top-10k creator weekly posting rate 61% → 78%, which feeds Bet 1's feed quality. X pays creators from subscriptions; Threads paying from ads aligns creator income with brand-safe content — deliberately.

**Bet 3 — live moments, selectively.** Do not build a newsroom product. Do build live scores, watch-party threads and event pages for sports/entertainment, where conversation is brand-safe and Instagram's audience already cares. Cost: data licensing ~$40M/year assumed; return: session frequency on event days, the weakest DAU/MAU driver.

**Explicitly not doing:** politics-first ranking, anonymous accounts, paying for viral outrage. Each raises moderation cost per 1k posts toward X levels and cuts CPM toward $6 — at $6 CPM the Bet 1 revenue line falls from $2.5B to $1.07B. Differentiation is worth ~$1.4B/year in this model; that is the strategy in one number.

## Recommendation

Position Threads as "the interest conversation app": topic graph, creator revenue share, entertainment/sport live moments, brand-safe by design. Success metrics: DAU/MAU ≥34%, top-creator weekly posting ≥75%, CPM held ≥$12 as ad load rises, moderation cost per 1k posts flat. Report MAU last; it is the vanity metric that got us here.

## Diagram

```text
[Threads: interest conversation, $14 CPM] vs [X: news/live, $6 CPM]
      |
      +-- Bet 1: interest graph ranking -> DAU/MAU 28% -> 34%
      +-- Bet 2: creator revenue share 55% on creator-post ads
      +-- Bet 3: live moments selectively (licensed, brand-safe)
      |
      v
[Explicitly not cloning news/politics ranking]
      |
      v
[Guardrails: CPM >=$12, moderation cost flat, creator posting >=75%]
```

## Two alternates, and when each wins

| Option | Maths | Wins when |
| --- | --- | --- |
| Clone X: news, politics, real-time ranking | DAU/MAU maybe 38%, CPM → $6–8, moderation cost doubles; revenue ≈ 114M DAU × 8 × 0.6 × $7/1000 ≈ $1.4B/yr | X collapses or is banned in major markets and its graph is suddenly contestable |
| Fold Threads into Instagram as a tab | Saves ~$600M/yr standalone costs; loses text-native creators to rivals | DAU/MAU stalls under 25% despite ranking work — the habit is not forming |

## Scaling

At 1B MAU, moderation and recommendation quality in 40+ languages decide retention; topic graph models must be local, not translated US interests. Fediverse interoperability is a scaling hedge: creators can take their audience, which paradoxically makes them invest more. Ad load scaling must be gradual — each extra impression/DAU/day at $14 CPM is ~$310M/year, tempting enough to wreck the feed; cap load increases to one per quarter with DAU/MAU guardrail.

## Traps

- Optimising MAU via Instagram prompts while DAU/MAU rots.
- Importing X's conflict dynamics for engagement, then wondering why CPMs fell.
- Paying creators for raw impressions, incentivising clickbait over retention.
- Launching ads at full load before habit forms.

## Follow-ups, with answers

**Users demand a chronological following feed.** Ship it as a tab; default stays ranked. Assumed 15% use it daily and retain better — choice is cheap, default is strategy.

**Breaking news happens and Threads looks slow.** Accept it. Link out, show verified sources in topic pages, win the reaction conversation an hour later. Being second on news and first on interests is the position.

**Advertisers ask for X-style reach.** Sell incremental reach over Instagram plus brand safety; price on CPM premium, not volume.

**What kills the creator share?** If payout concentrates in the top 100 creators (>50% of pool), broaden eligibility and weight by retained viewers, not impressions.

## Rubric

Exhibit contrasting habit/CPM/moderation 25 · DAU/MAU revenue maths 30 · creator economics 20 · explicit non-goals 15 · alternates 10.

## Closing (60–90 seconds)

"Threads will not out-X X: news and politics are 35% of their time and 8% of ours, and their graph already owns that habit. Our asset is brand-safe interest conversation monetising at $14 CPM against their $6. So I would build the topic graph, pay creators 55% of ad revenue on their posts, add live sport and entertainment moments, and refuse the outrage economy on purpose. Moving DAU/MAU from 28 to 34% is worth roughly $440M a year in ad run-rate. MAU got us the headline; habit is the business."
