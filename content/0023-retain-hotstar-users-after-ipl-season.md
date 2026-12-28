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

## Deep dive — sensitivity, failure drills and operating plan

### What the bridge has to earn

The headline case — 20M IPL subscribers, 90-day retention rising from $35\%$ to $45\%$, ₹149 monthly ARPU, a ₹40 crore bridge package — hides how much slack actually exists. Extra retained subscribers are $20\text{M} \times \Delta r$, so each retention point is worth $200{,}000 \times 149 \approx$ ₹2.98 crore per month. Test the two inputs an interviewer should distrust. First, the lift: at only $+3$ points (38% retention) the bridge preserves 600,000 subscribers and ₹8.94 crore a month, repaying ₹40 crore in about 4.5 months; at $+7$ points it preserves 1.4M and ₹20.86 crore monthly, repaying in under two months. Second, ARPU: if the retained mix skews to low-priced mobile plans at ₹99 rather than ₹149, the full $+10$-point lift yields $2\text{M} \times 99 =$ ₹19.8 crore a month, while a ₹199 family-heavy mix yields ₹39.8 crore. Combining the pessimistic pair — $+3$ points at ₹99 — gives just ₹5.94 crore monthly and a 6.7-month payback, still inside one IPL-to-IPL cycle but no longer obviously better than reacquiring those users next season.

The flip condition, on a six-month payback rule, is:

$$\Delta r^{*} = \frac{40\ \text{crore}}{20\text{M} \times 149 \times 6} \approx 2.24\ \text{retention points}$$

Below roughly $+2.2$ points of *incremental* retention (38% would clear it; 36.5% would not), or below about $+3.4$ points if ARPU is really ₹99, the flagship-premiere spend loses to pause-plus-early-bird lock-in and next-season reacquisition. That is why the holdout on bridge promotion matters more than the premiere itself: without it, a 45% observed retention could be 43% who would have stayed anyway.

### Pre-mortem: three ways this quietly fails

1. **The bridge preaches to the converted.** Cricket-plus-entertainment users binge the premiere; cricket-only fans never open it. Detection: non-cricket hours among the cricket-only segment by playoff week, and holdout-vs-exposed retention gap under 1 point at day 30 post-final. Rollback: stop paid promotion of the flagship to that segment, redirect spend to other-cricket rights clips, documentaries and the pause offer, and renegotiate the next premiere as a smaller regional slate.
2. **Pause becomes a waiting room nobody exits.** Users pause, forget, and next IPL they join whichever platform holds rights cheapest. Detection: paused-user reactivation below 25% in the fortnight before the next season, or pause take-up above 40% of cricket-only churners with near-zero interim opens. Mitigation: quarterly free live moments for paused accounts, early-bird price expiry reminders, and a hard cap — if reactivation misses, drop pause and push annual lock-in instead.
3. **Regional bridge, metro execution.** Tamil/Telugu/Bengali dubbing ships late or badly, so Tier-2 retention collapses while metro numbers look fine. Detection: 90-day retention gap between Hindi/English and regional-language cohorts widening beyond 6 points. Mitigation: delay that language's premiere marketing until dub quality passes review, and commission regional originals rather than dubbed leftovers.

### 30-60-90, anchored to the final

- **Days 0–30 (playoffs to final).** PM owns cohort definitions and the promotion holdout; Data ships segment-level non-cricket-hours dashboards; Content locks the post-final premiere and regional dub QC. Gate: at least 20% of the IPL cohort has a non-cricket title in its watchlist before the final.
- **Days 31–60.** Eng lead ships pause/resume billing and watchlist notifications; Design tests pause-vs-discount save flows; Marketing runs premiere promotion only to exposed cells. Gate: day-30 retention gap between exposed and holdout of at least 1.5 points, with downgrade-to-free under 8%.
- **Days 61–90.** PM and Finance read 90-day retained revenue per segment against the $+2.2$-point break-even; Ops staffs win-back timed to the next cricket property. Gate: cost per incrementally retained subscriber below six months of ARPU (₹894 at ₹149), else the next bridge budget is halved and moved to rights/pause.

### Sources

- [Indian Premier League official site](https://www.iplt20.com/) — the tournament whose season creates the retention cliff.
- [Board of Control for Cricket in India](https://www.bcci.tv/) — governing body for the domestic/international cricket that could anchor the off-season bridge.

## Scoring rubric

Strong answers segment cohorts, bridge before the final, use pause/pricing intelligently, and quantify retained-subscriber value versus content cost. Weak answers propose post-season discounts.

## 60–90 second closing

"IPL retention is won during the season, not after the final. I would segment cricket-only fans, cricket-plus-entertainment viewers, and family accounts, then bridge each group before attention leaves: other cricket and documentaries, a flagship premiere the week after the final promoted during playoffs, regional content, and personalised watchlists. Cricket-only users get a pause option with next-season lock-in instead of a hard cancel. Hypothetically, lifting 90-day retention from 35% to 45% on 20M IPL subscribers preserves 2M subscribers and about ₹30 crore monthly revenue. Measure cohort retention and non-cricket hours, and never let total subscriber counts hide cohort churn."
