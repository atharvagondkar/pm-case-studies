---
title: Migrate banking users to a new app
group: PM Cases
order: 49
---
# Migrate banking users to a new app

> All figures below are hypothetical teaching data, invented for this case.

## Prompt, objective, constraints

Your bank has built a new mobile app; the old app must shut down in 9 months (vendor contract ends). 12M registered users, 5M monthly active. Migrate users without losing them to competitors or flooding support. Objective: ≥92% of monthly active users migrated and transacting on the new app by month 9, support contacts per migrated user under 0.15. Constraints: many users are elderly or low-digital-confidence; login credentials and payees must carry over; regulatory requirement for uninterrupted access to banking.

## Clarifying questions — and assumed answers

What segments exist by digital confidence and activity? What breaks in migration: login, payees, standing instructions? What is support capacity? Assumed: 20% of MAU are low-confidence (1.0M of 5.0M) (branch-assisted onboarding originally); credentials carry over but device binding must be re-done; support can handle 250k contacts/month surge.

## Exhibit 1: segments and migration risk (hypothetical)

| Segment | MAU | Digital confidence | Migration failure risk | Value (deposits + fees) |
| --- | ---: | --- | --- | --- |
| Power users | 1.5M | High | Low (self-serve) | High |
| Mainstream | 2.0M | Medium | Medium | Medium |
| Low-confidence / elderly | 1.0M | Low | High (login, OTP, fear of fraud) | High deposits, low fees |
| Dormant-but-registered | 7M registered, 0.5M occasional | Mixed | N/A until active | Low |

Support maths: if all 5M MAU migrate in one month and 20% contact support, that is 1M contacts vs 250k capacity — queues collapse and failure compounds. Phasing is not caution; it is arithmetic. Low-confidence segment holds disproportionate deposits: losing 5% of them (50k customers × assumed ₹400k average deposits) = ₹20B deposits at risk. This segment decides whether migration is a product event or a balance-sheet event.

## Step-by-step phased migration

**Phase 0 (months 1–2): readiness.** Feature parity checklist signed off (top 20 journeys = 94% of transactions); payee/standing-instruction migration tested on 50k staff/pilot users; in-old-app education (what is changing, what is not: account number, money, payees stay). Fraud-safety messaging: "We will never call you to migrate" — migration is a phishing magnet.

**Phase 1 (months 2–4): power + mainstream volunteers.** In-app prompts, one-tap deep link to new app, credentials pre-filled, device binding guided. Target 2.5M migrated. Measure: migration completion rate (target ≥85% of starters), support contacts/user, transaction success in first week. Fix top failure reasons before scaling: assumed login OTP failures 6% of attempts — add voice-OTP and branch-assisted reset.

**Phase 2 (months 4–7): low-confidence segment, assisted.** Branch migration desks (assumed 800 branches × 25 migrations/day = 20k/day → 1M users in 50 working days), video-call assistance, family-member helper mode with consent, large-font guided flow. Old app shows persistent but non-blocking prompts. Target: 85% of segment migrated with assistance; support contacts/user budget 0.4 for this segment (planned, staffed).

**Phase 3 (months 7–9): enforcement with safety net.** Old app becomes view-only month 8, transactions redirect to new app; month 9 old app shuts down but branch/phone banking remain for stragglers, and new-app onboarding stays assisted indefinitely. No customer loses access to money at any point — regulatory and ethical floor.

Incentives: avoid cash bribes (attract fraud, teach waiting). Use convenience: migrated users get instant virtual debit card, cheque-deposit feature first. Assumed incentive cost ₹30M in feature operations vs ₹150M+ for cashback at ₹30/user — and cashback does not help an elderly user who fears the login screen.

Success metrics per phase gate: completion rate, 7-day transaction rate of migrated cohort vs their old baseline (target ≥95%), support contacts/user, deposit attrition in low-confidence segment (alarm at >0.5% monthly).

## Recommendation

Phase by confidence segment over 9 months, assisted migration for low-confidence users through branches and video, hard safety net so nobody loses access. Gate each phase on completion and transaction-recovery metrics, not calendar alone.

## Diagram

```text
[5M MAU: power 1.5M / mainstream 2M / low-confidence 1M / occasional 0.5M]
      |
      v
[Phase 0 readiness: parity, payee migration, education]
      |
      v
[Phase 1 power + mainstream volunteers] -> proof + support load data
      |
      v
[Phase 2 low-confidence assisted: branch desks, video, family helper]
      |
      v
[Phase 3 enforcement with safety net] gate: >=92% migrated by month 9
```

## Two alternates, and when each wins

| Option | Maths | Wins when |
| --- | --- | --- |
| Big-bang forced migration month 3 | Support demand ~1M contacts vs 250k capacity; failure cascade | Old app has a critical security flaw — safety overrides smoothness |
| Run both apps indefinitely | Vendor extension assumed ₹180M/year + dual maintenance; migration never completes | Contract allows and new app parity is genuinely not ready |

## Scaling

Migration machinery — cohort targeting, assisted flows, completion analytics — becomes the template for future platform changes. At larger scale, device fragmentation (old Android versions) is the long tail: assumed 8% of users on unsupported OS need a lightweight PWA or USSD/IVR fallback so shutdown does not exclude them.

## Traps

- Treating migration as an app-store update; device binding and fear are the real friction.
- One deadline for all segments; support capacity maths forbids it.
- Cash incentives that attract fraudsters to elderly users.
- Measuring downloads instead of transacting users recovered.

## Follow-ups, with answers

**Low-confidence segment migration stalls at 60%.** Extend assisted phase, add home-visit pilot via banking correspondents in top districts, delay view-only enforcement for this segment. Deposits at risk dwarf schedule pride.

**Phishing spike using migration as lure.** Pre-emptive messaging in old app and SMS from verified sender ID, branch posters, fraud team monitoring; migration only ever starts inside the old app or branch.

**New app rating tanks from forced users.** Expected; separate rating cohorts, fix top complaints weekly, respond to reviews with support paths. Rating recovers when transactions succeed.

**Vendor offers 6-month extension at ₹90M.** Buy it as insurance if Phase 2 gates are missed; cheaper than deposit attrition. Decide at month 6 gate, not month 8 panic.

## Rubric

Segment/support-capacity maths 30 · phased assisted plan 30 · safety-net and fraud handling 20 · alternates 20.

## Closing (60–90 seconds)

"Five million monthly users cannot migrate at once: at a 20% contact rate that is a million support calls against 250,000 capacity. And the million low-confidence users hold outsized deposits — losing 5% of them risks ₹20B. So we phase by confidence: volunteers first, then branch- and video-assisted migration for elderly users, view-only enforcement only in month eight, and nobody ever loses access to their money. Each phase gates on completion and transaction recovery, not just the calendar. The deadline is fixed; the path is segmented."
