---
title: Define success metrics for Instagram Reels
group: PM Cases
order: 14
---
# Define success metrics for Instagram Reels

> All figures below are hypothetical teaching numbers, not internal data.

## Prompt, objective, constraints

Define success metrics for Instagram Reels. Objective: a metric system that tells the team whether Reels is winning — for viewers, creators, and the business — without incentivising addictive or low-quality content. Constraints: Reels competes with TikTok/YouTube Shorts for attention and creator supply; watch time alone rewards outrage and loops; metrics must be actionable by ranking, creation, and distribution teams. Success: a north-star plus input and guardrail metrics, each with definition, segment, and decision it informs.

## Clarifying questions

- Stage: growth, maturity, or monetisation emphasis? Metric weights shift by stage.
- Primary stakeholder: viewer satisfaction, creator earnings, or advertiser value?
- Surfaces: Reels tab, feed, explore, Facebook cross-posting — counted together?
- Time horizon: daily engagement or long-term retention of viewers and creators?
- Any regulatory/wellbeing constraints on teen usage metrics?

## Structure

Start from the value exchange: viewers get entertainment/discovery, creators get audience and income, Instagram gets retention and ads. Build a tree: north-star, viewer inputs, creator inputs, business outputs, and guardrails that veto growth.

## Model solution

**North-star.** Weekly satisfied viewers: users who watched Reels on 3+ days in a week and reported satisfaction (survey-sampled) or showed strong positive signals (shares, saves, follows from Reels) without heavy negative signals (hides, "not interested", rapid skips). It beats raw watch time because it requires return behaviour plus quality, and beats DAU because it is Reels-specific. Hypothetical illustration: 800M weekly Reels viewers, 55% meeting the satisfied definition = 440M north-star users; target growth via quality, not session lengthening.

**Viewer input metrics.** Reach (% of Instagram WAU watching Reels), sessions per viewer per week, completion rate by video length band, share/save rate per 1,000 views (intent signals stronger than likes), follow-from-Reel rate, and discovery diversity (share of views from accounts not followed). Funnel: impression → 3-second view → completion → interaction → follow. Each maps to a team lever: ranking (completion, shares), creation tools (supply quality), distribution (reach).

**Creator input metrics.** Weekly active creators posting Reels, median views per Reel for mid-tier creators (not just mean, which stars dominate), creator retention at 90 days, earnings per creator where monetised, and time-to-first-1,000-views for new creators. A healthy ecosystem needs the median creator to feel progress; if only the top 0.1% grow, supply churns to competitors.

**Business metrics.** Ad impressions and revenue per 1,000 Reels views, advertiser repeat rate, and incremental Instagram retention attributable to Reels (holdout-measured). Monetisation must not cannibalise feed/story revenue without net gain; report incremental, not gross.

**Guardrails.** Negative feedback rate (hides/reports per 1,000 views), misinformation and borderline content prevalence in recommendations (sampled human review), teen session length distribution and late-night usage, creator concentration (share of views to top 1% creators), and originality rate (reposted/watermarked content share). Guardrail breach blocks launch even if north-star rises.

**Quantification and decisions (hypothetical).** Ranking change A lifts watch time 3% but share rate falls 5% and hides rise 8%: reject — it bought time with lower satisfaction. Change B lifts completion 2%, shares 4%, median creator views 6%, hides flat: ship. Experiment readouts report the full tree, with pre-registered guardrail thresholds. Segment everything by new versus established viewers, teen versus adult, and region, because global averages hide harm.

**Metric hygiene.** Definitions versioned and frozen per quarter; survey satisfaction sampled continuously with non-response bias checks; holdouts for long-term retention effects that A/B tests under-measure.

**Reporting cadence.** Daily: guardrails and quality signals (hides, prevalence sampling, join-style technical health). Weekly: north-star, viewer and creator inputs, with segment cuts. Monthly: business incrementality and creator-ecosystem health, including median creator earnings and concentration. Quarterly: definition review, survey methodology audit, and long-term holdout readouts. Every ranking launch review uses the same one-page tree, so teams cannot shop for the metric that flatters their change. When metrics conflict, the pre-agreed hierarchy decides: safety and guardrails first, satisfied viewers second, creator median third, revenue fourth.

## Diagram

```text
[North-star: weekly satisfied Reels viewers]
      ^                ^                 ^
      |                |                 |
[Viewer inputs:   [Creator inputs:  [Business: ads,
 completion,       median views,     retention]
 shares]           earnings spread]
      |
      v
[Guardrails: hides, reports, teen safety, originality]
      |
      v
[Ship rule: watch time up + satisfaction down = reject]
```

## Alternate solutions

- **Watch time as north-star:** wins on simplicity and ad inventory alignment; loses by rewarding loops, outrage, and passive consumption that erode trust and creator diversity.
- **Creator earnings as north-star:** wins on supply loyalty; loses because earnings concentrate at the top and can rise while viewer experience rots.

## Scaling and deployment

Metric pipelines need event-level view/interaction logging with privacy controls, sampled human review for prevalence, and experiment platforms reporting guardrails by default. Cloud: AWS (Kinesis, Redshift, SageMaker for ranking evaluation), Google Cloud (Pub/Sub, BigQuery, Vertex AI), Azure (Event Hubs, Fabric/Synapse, Azure ML). At Reels scale, approximate counting and pre-aggregation keep dashboards timely; definition changes require backfill plans. Teen data handling follows stricter retention and access rules.

## Traps

- Vanity totals (views) with no per-user or per-creator distribution.
- Mean creator views hiding a collapsing median.
- Optimising completion by making videos shorter and emptier.
- Ignoring cannibalisation of feed/stories and calling shifted time growth.
- Guardrails listed but never allowed to block a launch.

## Interview follow-ups

**Q: How do you attribute retention to Reels?** Long-term holdouts and geo experiments; short A/B tests understate habit effects.

**Q: Shares versus likes — why weight shares?** Sharing costs social capital and predicts satisfaction and reach quality better than a tap.

**Q: What if north-star rises but teen late-night use spikes?** Guardrail breach: investigate ranking/notification causes, ship mitigations before further growth pushes.

**Q: One metric for the CEO, one for ranking team?** CEO: weekly satisfied viewers. Ranking: share/save rate per 1,000 views with hide-rate guardrail.

## Deep dive — sensitivity, failure drills and operating plan

### How sensitive is the north-star to its own definition?

Weekly satisfied viewers sounds robust until you vary the two knobs inside it: the 3+-days threshold and the satisfaction signal. The case's illustration gives $800\text{M} \times 55\% = 440\text{M}$ north-star users. Tighten the activity bar to 4+ days and suppose only 42% of weekly viewers qualify on activity, with satisfaction unchanged: the north-star falls to about 336M without any real-world change — a 24% definitional swing that would swamp a quarter of genuine ranking gains. Loosen the satisfaction proxy instead, counting a like as sufficient positive signal, and suppose the satisfied share rises from 55% to 68%: the metric inflates to 544M, again with no behaviour change. The lesson is that definition governance matters as much as the definition: freeze the formula quarterly, version it, and backfill history whenever it changes.

$$ \text{North-star} = \text{weekly viewers} \times P(\text{active} \geq 3 \text{ days}) \times P(\text{satisfied} \mid \text{active}) $$

A second sensitivity governs ship decisions. Change A in the case lifts watch time 3% while shares fall 5% and hides rise 8%. Whether that is truly bad depends on how predictive shares are of retention. Suppose each 1% share-rate decline predicts a 0.1% decline in 90-day retention, while each 1% watch-time gain predicts a 0.05% retention gain through habit: net retention effect is $-0.5\% + 0.15\% = -0.35\%$, still a reject. But if share elasticity were only 0.02, the net flips to roughly $+0.05\%$ and shipping becomes defensible. The break-even is where share elasticity equals about 0.03 given those watch-time assumptions — so the team should estimate that elasticity from holdout data rather than arguing from intuition, and pre-register the resulting trade-off weights before the next ranking launch review. The same logic applies to creator concentration: if the top 1% share of views rises from, say, 38% to 45% while median creator views fall, ecosystem supply risk should veto even a north-star-positive launch.

### Failure drills

First failure mode: survey satisfaction drifts because response propensity changes — unhappy users answer more after a controversial ranking change — and the team chases a phantom decline. Detection: survey response rate moving more than 20% relative week-on-week, or divergence between survey satisfaction and behavioural proxies (share/save rate, hide rate) beyond their historical correlation band. Mitigation: weight responses by viewer segment, triangulate with hides and follows, and never gate a launch on survey movement alone. Second: creators game the satisfaction proxy by baiting shares and saves ("send this to someone who…"), inflating the north-star while genuine satisfaction stagnates. Detection: share rate rising while completion and follow-from-Reel fall, plus sampled human review flagging engagement-bait prevalence above an agreed ceiling, say 2% of recommended views. Mitigation: down-rank bait patterns, cap the contribution of any single signal in the satisfied definition, and rotate audit samples. Third: teen guardrails breach quietly inside a rising global average — late-night teen sessions climb while adult metrics improve. Detection: teen-segment dashboards with hard thresholds, for example late-night session share up 1 point quarter-on-quarter. Mitigation: ranking and notification mitigations for teen accounts ship before further growth experiments, regardless of north-star cost.

### 30-60-90 day operating plan

Days 0–30 (PM owns metric definitions; Data owns pipelines): publish the versioned metric tree with exact formulas, segment cuts (new/established, teen/adult, region), and the one-page launch-review template. Gate: every ranking experiment readout reports north-star, shares/saves per 1,000 views, hide rate, and median creator views by default. Days 31–60 (Ranking lead and Creator team): estimate share-to-retention elasticity from existing holdouts, set pre-registered guardrail thresholds, and launch sampled human review for borderline and bait prevalence. Gate: elasticity estimate with confidence interval presented at launch review; guardrail veto exercised or explicitly waived in writing at least once, proving it is real. Days 61–90 (PM with Policy and Monetisation): first quarterly definition review, long-term holdout readout on retention and incremental ad revenue, and creator-concentration report. Gate: holdout shows whether satisfied-viewer growth predicts 90-day retention better than watch time; if not, revise the north-star openly rather than defending it.

### Sources

- [Instagram official blog and product updates](https://about.instagram.com/)
- [Meta Transparency Center](https://transparency.meta.com/)

## Scoring rubric

Strong answers build a tree across viewers/creators/business, use distributions not just means, and give guardrails veto power. Weak answers list views, likes, and watch time.

## 60–90 second closing

"Reels succeeds when viewers return satisfied, median creators grow, and advertisers pay for incremental attention — without harming teens or content quality. My north-star is weekly satisfied viewers: watching on three-plus days with strong positive signals like shares and saves, not just minutes watched. Under it, viewer inputs like completion and follow-from-Reel, creator inputs like median views and 90-day creator retention, and business metrics measured incrementally. Guardrails — hides, borderline prevalence, teen late-night use, creator concentration — can veto a launch. Hypothetically, a ranking change that lifts watch time 3% while shares fall and hides rise gets rejected. That discipline is the metric system's whole point."
