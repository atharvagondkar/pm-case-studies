---
title: Retain Hotstar users after IPL season
group: PM Cases
order: 23
---
# Retain Hotstar users after IPL season

> All figures below are hypothetical teaching numbers, not internal data.

## Prompt, objective, constraints

Retain Hotstar users after the IPL season ends. Objective: convert seasonal cricket viewers into year-round subscribers by bridging them to other content and habits before the final, not after churn. Constraints: IPL drives huge acquisition with weak intent beyond cricket; content rights are expensive and fragmented; many users are on low-priced mobile plans with high price sensitivity. Success: post-IPL 90-day retained subscribers and non-cricket viewing hours, at sustainable content cost.

## Clarifying questions

- Cohort: new IPL-acquired subscribers, returning cricket-only users, or existing subscribers?
- Plan mix: mobile-only low-price versus premium; annual versus monthly/quarterly?
- Content available post-IPL: other sports, movies, series, regional content — rights secured?
- Churn timing: immediately after final, at renewal, or gradual disengagement?
- Competitor moves: rival platforms' cricket/other sports rights and offers?

## Structure

Segment IPL cohorts by intent, map what they watch besides cricket during season, design bridge content and habit loops before the final, and align pricing/renewal moments to retained value.

## Model solution

**Cohort segmentation.** (1) Cricket-only fans: watch matches, nothing else; retain via other cricket (international, domestic), sports documentaries, and next-season early-bird lock-in. (2) Cricket-plus-entertainment: sampled movies/series during season; bridge with personalised recommendations and premieres scheduled post-final. (3) Family accounts: different members watch different content; retain via profiles, kids/regional content, and household value framing. One retention offer for all three wastes money on the already-retained and under-serves the at-risk.

**Bridge before the final.** During IPL, surface non-cricket content in cricket contexts: between innings, post-match, and in notifications that respect match focus. Launch a flagship series/movie premiere in the week after the final, promoted during playoffs when attention peaks. Personalised watchlists: "Because you watched CSK matches and Tamil movies…" Regional language depth matters: dubbing/subtitles and regional originals retain beyond Hindi/English metros.

**Habit and pricing.** Weekly live moments post-IPL (other sports, reality shows, premieres) replace the match cadence. Pricing: annual plan nudges during IPL with post-IPL value explicit; pause option instead of cancel for cricket-only users (keep profile, watchlist, early-bird pricing) — a paused user is cheaper to reactivate than a churned one. Win-back timed to next cricket property, not random discounts.

**Quantification (hypothetical).** IPL acquires 20M subscribers; historical post-season 90-day retention 35% = 7M retained. Lifting to 45% retains 2M extra subscribers. At a hypothetical ₹149/month average revenue, that is ~₹29.8 crore/month recurring revenue preserved. Content bridge cost: flagship premiere plus marketing, say ₹40 crore — payback under two months if retention lift is real. Sensitivity: if lift is only 3 points (600,000 subscribers, ~₹8.9 crore/month), still pays back within a season; if content appeals only to already-retained users, lift is zero and money is wasted — hence cohort-level measurement with holdouts on bridge promotions. Guardrails: content cost per retained subscriber, downgrade rate to free/ad tier, and next-IPL reactivation of paused users.

**Measurement.** Cohort retention curves by acquisition week and segment, non-cricket hours per retained user, and renewal rates — not total subscribers, which new acquisition can mask. Survey churned users on reason: no cricket, price, content, or competitor.

**Content and calendar discipline.** Map the twelve months after IPL before the season starts: other cricket, flagship premieres, regional releases, and weekly live moments, each assigned to the cohort it retains. Gaps longer than three weeks without a reason to open the app are churn invitations for seasonal users. Coordinate marketing spend to bridge moments rather than spreading it evenly. Review cohort retention after each bridge release and kill formats that retain only the already-loyal. The calendar, not any single show, is the retention product.

**Pricing experiments.** Test pause-versus-discount and annual-lock-in offers on matched IPL cohorts, reading 90-day retained revenue rather than immediate save rate. A discount that retains users who watch nothing merely delays churn to the next renewal. Segment price sensitivity by plan and city tier; mobile-plan users may need content value, premium users may need household value. Every retention rupee should be compared against reacquiring the same user next IPL, which is often the honest alternative.

## Diagram

```text
[IPL cohort: 20M subs] -> segment: cricket-only / general / price-led
      |
      v
[Bridge before the final: premiere, next-season hook, habit content]
      |
      v
[Post-IPL calendar + pricing ladder] -> 90-day retention 35% -> 45%
      |
      v
[Holdout-measured bridge promotion] -> no blanket deep discount
```

## Alternate solutions

- **Deep discounting post-IPL:** wins short-term retention numbers; loses margin, trains users to wait for offers, and retains users who still watch nothing.
- **Buy more sports rights at any price:** wins cricket-adjacent retention; loses if rights costs exceed subscriber lifetime value — auction discipline matters.

## Scaling and deployment

Recommendation systems bridging sports to entertainment, cohort analytics, pause/resume billing, and regional content pipelines. Cloud: AWS (Personalize-style recommendations, Kinesis telemetry, MediaConvert-style transcoding), Google Cloud (Vertex AI recommendations, Pub/Sub, Transcoder), Azure (AI personalisation, Event Hubs, Media Services). Peak IPL concurrency engineering (CDN, adaptive bitrate) is separate from retention systems but shares telemetry. Ad-tier fallback keeps churned subscribers in the ecosystem for next-season conversion.

## Traps

- Starting retention work after the final, when attention has left.
- Discounting everyone, including users who would have stayed.
- Measuring total subscribers while IPL cohort churns underneath.
- Assuming cricket fans automatically love generic entertainment; bridge must be personalised and regional.
- Overpaying for rights to plug a retention hole.

## Interview follow-ups

**Q: Cricket-only users refuse everything else?** Pause option plus next-season lock-in; retaining the relationship beats forcing content.

**Q: Competitor wins next IPL rights?** Retention becomes existential; entertainment/regional library and annual plans must carry the year — plan before rights auctions.

**Q: Free ad tier cannibalising paid?** Segment by price sensitivity; ad tier as churn fallback, with upgrade prompts tied to live sports.

**Q: One leading indicator during IPL?** Non-cricket viewing among IPL cohort by playoff week predicts post-season retention.

## Scoring rubric

Strong answers segment cohorts, bridge before the final, use pause/pricing intelligently, and quantify retained-subscriber value versus content cost. Weak answers propose post-season discounts.

## 60–90 second closing

"IPL retention is won during the season, not after the final. I would segment cricket-only fans, cricket-plus-entertainment viewers, and family accounts, then bridge each group before attention leaves: other cricket and documentaries, a flagship premiere the week after the final promoted during playoffs, regional content, and personalised watchlists. Cricket-only users get a pause option with next-season lock-in instead of a hard cancel. Hypothetically, lifting 90-day retention from 35% to 45% on 20M IPL subscribers preserves 2M subscribers and about ₹30 crore monthly revenue. Measure cohort retention and non-cricket hours, and never let total subscriber counts hide cohort churn."
