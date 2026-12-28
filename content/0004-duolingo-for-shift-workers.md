---
title: Duolingo for shift workers
group: PM Cases
order: 4
---
# Duolingo for shift workers

> All figures below are hypothetical teaching numbers, not internal data.

## Prompt, objective, constraints

Design Duolingo for shift workers — nurses, factory staff, drivers, retail and hospitality workers on rotating rosters. Objective: sustain a learning habit when "daily" is meaningless because sleep and work rotate. Constraints: sessions happen in break rooms and commutes, often offline and one-handed; streak mechanics currently punish exactly this user; no employer integration assumed in v1. Success is weekly learning consistency and D30/D90 retention, not an unbroken calendar streak.

## Clarifying questions

- Which shift pattern dominates: fixed nights, rotating 12-hour shifts, or gig/variable hours? Design for rotating first.
- Goal: retention of existing users who churn after streak loss, or acquisition of a new segment?
- Session length available: 3-minute micro-breaks or 15-minute commutes?
- Can notifications use roster/sleep windows the user sets, without calendar access?
- Is speaking practice viable in shared break rooms, or must listening/typing lead?

## Structure

Identify why the habit loop breaks (streak loss → shame → churn; reminders firing during sleep; lessons too long for breaks), then redesign the unit of consistency from calendar day to wake cycle, and the session from fixed lesson to resumable micro-unit.

## Model solution

**Wake-cycle streaks.** Replace the midnight deadline with a personal day anchored to the user's wake time: a "day" runs wake-to-wake, set once and adjustable, or inferred from first app open after 4+ hours inactive. Streak freezes become "rest days" earned by completing a weekly goal, framed as planned recovery — language shift workers already respect from fitness. Weekly goal (e.g. 5 sessions of any length) replaces daily perfection; the home screen shows a week ring, not a flame about to die.

**Roster-aware reminders.** Onboarding asks shift pattern in plain terms ("I work nights", "My hours rotate") and sleep window; notifications fire only in the two hours after waking and before a shift, never during declared sleep. If the user opens the app at 3 a.m. on break, that becomes a learned practice window. One notification maximum per wake cycle; nagging a nurse post-night-shift is a churn and reputation event.

**Micro-sessions.** Break lessons into 90-second units that save mid-exercise and resume exactly; a "break mode" queue pre-downloads the next three units for offline, low-data use, with listening and tapping exercises first and speaking exercises deferred to a "later, somewhere private" list. Progress counts by XP and units, so a 90-second session still advances the week ring.

**Quantification (hypothetical).** Suppose 4M monthly users self-identify irregular schedules and their D30 retention is 18% versus 27% for regular-schedule users. If wake-cycle streaks plus roster reminders lift D30 by 4 points for the 50% who enable them, that retains 4M × 0.5 × 0.04 = 80,000 extra users at D30 per cohort month. At a hypothetical 6% Super conversion and $7/month, that is roughly 4,800 subscribers and ~$400k annual revenue per monthly cohort, compounding as cohorts stack. Sensitivity: if lift is only 1.5 points, still 30,000 retained — the feature is cheap (scheduling logic, not content), so even small lifts clear the bar. Experiment: randomise among irregular-schedule users; primary metric D30 retention; guardrails notification opt-out rate and sleep-window violations (target zero).

**Motivation design.** Leagues currently reward daily grinders; add opt-in "shift leagues" ranked by weekly XP with rest days neutral, and celebrate "4 weeks consistent" milestones. Copy acknowledges reality: "Night shift done. Two minutes before sleep?" beats "Don't break your streak!"

## Diagram

```text
[Shift roster / wake time] -> wake-cycle day boundary (not midnight)
      |
      v
[Roster-aware reminder] -> 2-5 min micro-session at break / commute
      |
      v
[Streak counts wake cycles] -> freeze for roster flips, no guilt copy
      |
      v
[Measure D30 by schedule type] -> employer cohorts only if habit holds
```

## Alternate solutions

- **Employer-sponsored cohorts (hospital/factory teams):** wins on distribution and social accountability; loses on sales cycles, privacy concerns about employer visibility, and excludes gig workers.
- **Simply more streak freezes for everyone:** wins on build cost; loses because reminders still fire during sleep and lessons still exceed break length — it treats one symptom.

## Scaling and deployment

Wake-cycle logic is a per-user timezone-like offset in the streak service; reminder scheduling moves from fixed local times to per-user windows, a modest backend change. Offline packs reuse existing download infrastructure. Cloud-agnostic: AWS (EventBridge Scheduler, DynamoDB user prefs), Google Cloud (Cloud Scheduler, Firestore), Azure (Functions timer triggers, Cosmos DB) all suffice; the risk is notification correctness, so add a pre-send check that suppresses any push inside a declared sleep window and logs violations. Localise shift vocabulary carefully — "rotating roster" and "swing shift" do not translate literally everywhere.

## Traps

- Assuming a 9-to-5 day and midnight deadlines; that assumption is the bug.
- Sending motivational pushes during daytime sleep after night shifts.
- Requiring speaking exercises in shared, quiet break rooms.
- Framing rest days as failure or selling freezes to people whose roster, not motivation, broke the streak.
- Measuring daily active users for a cohort whose healthy pattern is five days a week.

## Interview follow-ups

**Q: How do you detect shift workers without asking?** Ask once at onboarding with a non-judgmental option, plus infer from erratic session times and offer the mode; never silently change streak rules.

**Q: Won't wake-cycle streaks be gamed?** Anchor changes limited to once per week; XP caps per wake cycle already limit farming, and gaming a language streak harms only the gamer.

**Q: What about content relevance?** Later, occupational vocabulary packs (healthcare, hospitality) — but habit mechanics first, since content cannot help churned users.

**Q: Success metric if DAU falls?** Weekly active learners and D90 retention; DAU can dip as rest days legitimise days off while retention rises — agree this with leadership before launch.

## Deep dive — sensitivity, failure drills and operating plan

### How small can the retention lift be?

The case's arithmetic is forgiving, but only up to a point worth naming. Base: 4M irregular-schedule monthly users, 50% enable wake-cycle streaks and roster reminders, D30 retention lifts 4 points, so extra retained learners per cohort month are $4\text{M} \times 0.5 \times 0.04 = 80{,}000$. At 6% Super conversion and \$7/month, that cohort is worth $80{,}000 \times 0.06 \times 84 \approx \$403{,}000$ annualised. Alternative one: enablement is the weak link — only 25% of nurses, drivers, and retail staff bother setting a sleep window — so retained learners halve to $4\text{M} \times 0.25 \times 0.04 = 40{,}000$, about \$202,000 annualised. Alternative two: enablement holds at 50% but the lift is 1.5 points rather than 4, because roster chaos also kills motivation, not just streak accounting: $4\text{M} \times 0.5 \times 0.015 = 30{,}000$ retained, roughly \$151,000. A third sensitivity cuts conversion to 3% — shift workers may be price-sensitive — halving every revenue figure above while leaving the retention story intact.

Suppose the full build (wake-cycle streak service, reminder windows, micro-session splitting, shift leagues) costs a hypothetical \$250,000 a year to run and maintain. Annualised cohort value per retained learner is $0.06 \times 84 = \$5.04$, so break-even needs $250{,}000 / 5.04 \approx 49{,}600$ extra retained learners per cohort month:

$$\text{enable rate} \times \text{lift} \geq \frac{49{,}600}{4{,}000{,}000} \approx 1.24\%$$

At 50% enablement, the lift must be at least about 2.5 points; at a 4-point lift, enablement must reach about 31%. Below that frontier the recommendation flips in scope, not in direction: ship only the cheap, unambiguously humane pieces — never notify inside a declared sleep window, and rest-day framing — and defer leagues and micro-session re-architecture until enablement is proven. Note the asymmetry: sleep-window suppression is worth doing even at zero measured lift, because waking a post-night-shift nurse is a trust event, not a metric event.

### Failure drills

Reminder fires during sleep anyway. Causes: roster flips from days to nights, the inferred wake anchor drifts, or a timezone change on a driving route. Detection: sleep-window violations logged by the pre-send check — target zero, page the team above 0.1% of sends — plus notification opt-out rate among enabled users rising more than 2 points in a week. Mitigation: a hard pre-send suppression check independent of the scheduler, one notification maximum per wake cycle, and immediate rollback to "reminders off unless re-confirmed" for any user whose anchor changed twice in a week.

Wake-cycle gaming and streak inflation: users shift their anchor to rescue streaks, leagues fill with implausible XP, and regular-schedule users call it unfair. Detection: anchor changes clustering just before streak expiry, or shift-league XP distributions diverging from XP caps. Mitigation: anchor changes limited to once weekly (already in the design), XP caps per wake cycle enforced server-side, and leagues ranked on weekly consistency rather than raw XP.

Micro-sessions fragment learning: 90-second units keep the ring moving but listening and speaking skills stall because speaking is always deferred. Detection: deferred-speaking backlog growing beyond, say, 20 exercises per active user, or unit-completion up while checkpoint pass rates fall. Mitigation: a weekly "private moment" prompt timed to days off, and rebalancing unit mix so deferred types cannot accumulate indefinitely.

### 30-60-90 days

Days 1–30 (PM and Data): identify irregular-schedule users by self-report at onboarding plus erratic session-time inference; baseline their D30 at the assumed 18% versus 27% and measure current sleep-window notification violations. Gate: cohort definition validated against a 500-user survey before any streak logic changes.

Days 31–60 (Eng lead, Design): ship wake-cycle anchoring, sleep-window suppression with pre-send checks, and the week ring to a randomised half of the cohort. Gate: zero-tolerance violation rate under 0.1%, enablement at least 31% of those offered, notification opt-outs not worse than control.

Days 61–90 (PM, Data, Lifecycle Marketing): read D30 lift against the 2.5-point break-even at observed enablement; add 90-second resumable units and offline break-mode packs only if the frontier is cleared. Report weekly active learners and D90 alongside DAU so leadership sees rest days as retention, not decline. If lift is real but enablement is low, invest in onboarding prompts at the 3 a.m. break moment rather than more mechanics.

### Sources

- [Duolingo Help Center — What is a streak?](https://www.duolingo.com/help/what-is-a-streak)
- [Occupational Safety and Health Administration — worker safety and health](https://www.osha.gov/)

## Scoring rubric

Strong answers redefine "day", fix notifications around sleep, shrink session units, and quantify retention lift. Weak answers add a night-mode theme and more freezes.

## 60–90 second closing

"Shift workers do not lack motivation; Duolingo's calendar does. A streak that dies at midnight and a reminder that fires during post-night-shift sleep punish exactly the users with the least predictable days. I would anchor the streak to the wake cycle, replace daily perfection with a weekly goal and earned rest days, send at most one reminder per wake cycle outside declared sleep, and break lessons into 90-second resumable offline units. Hypothetically, lifting D30 retention four points for half of a 4M irregular-schedule cohort retains 80,000 extra learners per monthly cohort. Measure weekly consistency and D90 retention, and accept that healthy rest days may soften DAU while the habit survives."
