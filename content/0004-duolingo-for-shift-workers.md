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

## Scoring rubric

Strong answers redefine "day", fix notifications around sleep, shrink session units, and quantify retention lift. Weak answers add a night-mode theme and more freezes.

## 60–90 second closing

"Shift workers do not lack motivation; Duolingo's calendar does. A streak that dies at midnight and a reminder that fires during post-night-shift sleep punish exactly the users with the least predictable days. I would anchor the streak to the wake cycle, replace daily perfection with a weekly goal and earned rest days, send at most one reminder per wake cycle outside declared sleep, and break lessons into 90-second resumable offline units. Hypothetically, lifting D30 retention four points for half of a 4M irregular-schedule cohort retains 80,000 extra learners per monthly cohort. Measure weekly consistency and D90 retention, and accept that healthy rest days may soften DAU while the habit survives."
