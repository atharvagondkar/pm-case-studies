---
title: Facebook DAU dropped 4% in a week — diagnose
group: PM Cases
order: 11
---
# Facebook DAU dropped 4% in a week — diagnose

> All figures below are hypothetical teaching numbers, not internal data.

## Prompt, objective, constraints

Facebook daily active users dropped 4% in one week. Diagnose the cause and recommend action. Objective: separate measurement artefact from real user loss, find the segment and trigger, and quantify impact before proposing fixes. Constraints: DAU is a lagging, aggregated metric; seasonality, holidays, and news cycles move it; engineering changes ship daily. Success: a ranked hypothesis list with evidence, an owner, and a decision — fix, roll back, or monitor.

## Clarifying questions

- Is the drop versus last week, forecast, or same week last year? Week-over-week alone misleads.
- Any known launches, outages, app version releases, or policy changes in the window?
- Is logging healthy — did DAU drop or did counting drop?
- Which surfaces: app, web, lite? Which geographies and age cohorts?
- Did sessions per user, time spent, and notifications move with DAU?

## Structure

Verify the metric, decompose DAU (new + retained + resurrected − churned), slice by geography/platform/version/cohort, align the drop's start hour with launches and external events, then test hypotheses against funnel data.

## Model solution

**Step 1 — Is it real?** Check instrumentation: logging pipeline delays, deduplication changes, bot-filter updates, timezone/DST shifts, and app version adoption. A 4% DAU drop with flat sessions-per-user and flat time-spent among counted users smells like measurement; a drop with falling sessions and notification opens is behavioural. Compare independent signals: ad impressions, push delivery, server request volume. If requests are flat while DAU falls, counting broke.

**Step 2 — Decompose.** Hypothetical baseline: 2.0B DAU, so 4% = 80M users — enormous, which itself suggests artefact or a huge market event. Decompose: retained users from yesterday, resurrected (inactive 7+ days), new signups. If resurrection fell 25% while retention is flat, suspect notification deliverability or email/push policy. If new signups fell, suspect acquisition channels or signup friction. If retained fell, core experience or outage.

**Step 3 — Slice.** By country, platform (Android/iOS/web), app version, age, and acquisition cohort. Patterns diagnose: one country → regulation, ban, outage, or competitor event; one app version → crash or login bug; Android only in low-end devices → performance regression or storage; all segments evenly → external event (holiday, major sports, natural disaster) or measurement. Align onset: a cliff at a specific hour points to a launch/outage; a slope over days points to behaviour or seasonality.

**Step 4 — Funnel and triggers.** DAU is driven by triggers: push notifications, email, direct opens. Check push send volume, delivery rate (FCM/APNs errors), open rate, and any notification policy or ranking change. Check login success rate, crash-free sessions, feed load latency p95, and empty-feed rate. A hypothetical finding pattern: DAU −4%, push opens −18%, delivery rate down in one region after a provider change — fix is deliverability, not product redesign.

**Quantification (hypothetical).** If real and sustained, 80M DAU at a hypothetical $0.15 revenue per DAU per day in affected markets (blended lower outside US/EU) is ~$12M/day at risk — escalate accordingly, but do not panic-roll-back unrelated launches. Estimate recovery: if cause is a bad app version at 30% adoption with login failure up 6 points, forced upgrade or server-side fix recovers most within 48 hours as version mix shifts. Decision rule: roll back if a launch correlates in time, segment, and mechanism; otherwise fix forward with a named owner and hourly monitoring until DAU returns within 0.5% of forecast.

**Communication.** One incident doc, updated hourly: what we know, what we ruled out, current best hypothesis, next check. Executives get impact and ETA ranges, not speculation.

## Diagram

```text
[DAU -4% alert] -> Step 1: is it real? (logging, timezone, dedupe, bots)
      |
      +-- artefact --> fix pipeline, restate, no product rollback
      |
      v real
[Step 2 decompose] -> [Step 3 slice: geo/platform/version/cohort]
      |
      v
[Step 4 funnel + triggers: push, login, sessions] -> targeted fix
      |
      v
[Communicate with magnitude] -> verify recovery vs peer segments
```

## Alternate solutions

- **Immediate rollback of all recent launches:** wins if a launch is guilty and harm is ongoing; loses by destroying unrelated improvements and masking the true cause.
- **Wait for seasonality to pass:** wins if the drop matches holiday patterns in prior years; loses badly if a bug compounds churn daily. Justify waiting with year-ago and forecast comparisons, not hope.

## Scaling and deployment

Diagnosis depends on pre-built slicing: DAU decomposition dashboards, version/cohort cuts, and launch markers on every metric graph. Cloud analytics: AWS (Kinesis ingestion, Redshift/Athena queries), Google Cloud (Pub/Sub, BigQuery), Azure (Event Hubs, Synapse/Fabric) — any works if event schemas are consistent and logging changes are versioned. Add automated anomaly alerts by segment so a one-country drop pages before the global number moves. Keep a launch calendar joined to metrics; correlation hunting without it wastes the first day.

## Traps

- Jumping to product explanations before verifying logging.
- Averaging globally and missing that one market or version explains everything.
- Comparing to last week during holidays, exams, or major events.
- Rolling back everything, then learning nothing.
- Confusing DAU drop with engagement drop; check depth metrics per remaining user.

## Interview follow-ups

**Q: DAU down but time spent per user up — interpretation?** Light users left or were not counted; core users fine. Look at resurrection and notification triggers, not feed quality.

**Q: Drop concentrated in India Android?** Check app size/storage, data costs, regional outage, competitor or regulatory news, and lite-app migration.

**Q: How long before escalating?** If unexplained after metric verification and slicing (hours, not days) at 4% scale, escalate with hypotheses ranked.

**Q: Prevent recurrence?** Segment anomaly alerts, launch markers, logging change reviews, and canary analysis by version before full rollout.

## Deep dive — sensitivity, failure drills and operating plan

### Decomposition arithmetic: what could even explain 4%?

Before slicing dashboards, check which components are arithmetically capable of causing the drop. Hypothetical baseline: 2.0B DAU, so 4% is 80M users. At a hypothetical \$0.15 revenue per DAU per day in affected markets, that is $80\text{M} \times 0.15 = \$12\text{M}$ a day at risk. Vary the inputs: if the true base is 1.5B DAU, the drop is 60M users and \$9M a day; if affected markets monetise at \$0.05 per DAU per day, the base-case drop risks \$4M a day, while at \$0.30 it risks \$24M. Escalation urgency should follow the segment's monetisation, not the global headline.

Now decompose. Suppose retained users are 80% of DAU, resurrected users (inactive 7+ days) 15%, and new signups 5% on a given day — illustrative shares to be replaced with real ones. For each component alone to explain a 4-point DAU fall, it must fall by $4\% / \text{share}$: retained by 5%, resurrected by about 26.7%, new signups by 80%. That immediately disciplines the search: a signup-channel problem cannot plausibly explain the whole drop unless signups nearly vanished, whereas a modest retained-user fall or a sharp resurrection fall can. The case's example pattern — push opens down 18% — also needs this test. If push-triggered opens drive, say, 35% of DAU, an 18% fall in push opens could remove up to $0.35 \times 0.18 = 6.3\%$ of DAU before overlap with users who would have opened anyway; with half overlapping, about 3.2 points, close to the observed 4. Plausible, but only after the overlap correction.

The rollback decision gets a threshold too. Suppose a suspect app version is at 30% adoption and its login failure rate rose 6 points. Affected DAU share is at most:

$$0.30 \times 0.06 = 1.8\% \text{ of DAU} \approx 36\text{M users}$$

That explains under half the 80M drop, so rolling back that version alone will not restore DAU; keep hunting for a second cause. For that version to explain everything, login failure would need to have risen by $4\% / 0.30 \approx 13.3$ points among its users. Flip rule: roll back immediately when a launch matches in time, segment, and mechanism *and* its arithmetic can explain at least half the drop; otherwise fix forward with hourly monitoring until DAU returns within 0.5% of forecast.

### Failure drills for the diagnosis itself

Measurement artefact misread as behaviour: a bot-filter or deduplication change removes counted users while server requests, ad impressions, and push delivery stay flat. Detection: divergence between DAU and independent signals beyond, say, 1 point. Mitigation: restate the metric, annotate every dashboard, and explicitly cancel any product rollback already queued — teams must hear "counting broke" as clearly as the original alarm.

Global average hides the segment: DAU falls evenly in aggregate reporting while one country or one low-end Android cohort accounts for nearly all of it. Detection: contribution analysis showing the top segment explaining more than 50% of the drop. Mitigation: segment-level anomaly alerts by country, platform, and version so the next one-country drop pages before the global number moves; assign the fix to that segment's owner, not a global task force.

Seasonality false comfort: the team attributes the drop to holidays or exams because last week was higher, while a login bug compounds churn daily. Detection: drop exceeding the year-ago same-week pattern and forecast interval by more than 1 point after metric verification. Mitigation: require forecast and year-ago comparisons in the incident doc before "wait" is an accepted decision, with a named owner and a re-check time.

### 30-60-90 days

Days 1–30 (Incident PM, Data, Eng on-call): in the first incident, verify logging against requests and impressions within hours, publish the decomposition with component shares, and maintain one hourly incident doc. Gate: ranked hypotheses with arithmetic plausibility, not a brainstorm list; escalation if unexplained after verification and slicing.

Days 31–60 (Data, Platform Eng): build DAU decomposition dashboards (retained, resurrected, new), launch markers on every metric graph, and segment anomaly alerts. Gate: a replayed historical drop is localised to its segment by alerts alone, without manual slicing.

Days 61–90 (PM, Release Eng, Notifications team): add canary analysis by app version before full rollout, push deliverability monitoring across FCM and APNs with provider-change alerts, and a rollback playbook encoding the half-the-drop rule. Gate: game-day exercise where a simulated 4% drop is diagnosed to segment and mechanism within one working day.

### Sources

- [Firebase documentation — Cloud Messaging](https://firebase.google.com/docs/cloud-messaging)
- [Apple Developer documentation — User Notifications](https://developer.apple.com/documentation/usernotifications)

## Scoring rubric

Strong answers verify measurement first, decompose DAU, slice to a segment, align onset with events, and quantify impact with a decision rule. Weak answers brainstorm feature ideas.

## 60–90 second closing

"A 4% DAU drop — hypothetically 80M users on a 2B base — is either a measurement break, a segment-specific failure, or a huge external event, and I would not guess which. First verify logging against independent signals like requests and ad impressions. Then decompose DAU into retained, resurrected, and new, and slice by country, platform, and app version, aligning the onset hour with launches and outages. Each pattern points to a different fix: push deliverability, a bad version's login bug, or seasonality. Roll back only when time, segment, and mechanism align; otherwise fix forward with hourly updates. The deliverable is a ranked, evidenced hypothesis — not a feature list."
