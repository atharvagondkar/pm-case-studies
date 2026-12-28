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

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: contact rate and deposit attrition run this programme

Phasing exists because support capacity is 250k contacts a month. The maximum safe monthly migration cohort is capacity divided by contact rate. At a $10\%$ contact rate, $250{,}000 / 0.10 = 2.5\text{M}$ users a month could move; at the assumed $20\%$, only 1.25M; and if the low-confidence segment contacts at $35\%$ — plausible for device-binding failures among elderly users — the ceiling drops to about 714k a month, so their 1.0M segment alone needs roughly six weeks of the entire support budget. That is the arithmetic behind branch desks: 800 branches at 25 migrations a day absorb 20k users daily without touching phone queues. Deposit attrition is the second sensitivity. Losing $2\%$ of the 1.0M low-confidence users at ₹400k average deposits is $20{,}000 \times ₹400\text{k} = ₹8\text{B}$; losing $10\%$ is ₹40B. Price the vendor's six-month extension (₹90M) against that: at a hypothetical $1.5\%$ annual margin on deposits, the extension pays for itself if it prevents deposit loss of

$$D^{*} = \frac{₹90\text{M}}{0.015} = ₹6\text{B} \;\approx\; 15{,}000 \text{ low-confidence customers} \;\approx\; 1.5\% \text{ of the segment}$$

**Break-even: buy the ₹90M extension if missing the Phase 2 gate plausibly costs more than about 1.5% of low-confidence customers; otherwise enforce on schedule.** Symmetrically, big-bang migration only becomes supportable if the overall contact rate falls below $250{,}000 / 5{,}000{,}000 = 5\%$, far under anything observed for device re-binding.

### Failure drills

Drill one: payees and standing instructions migrate silently wrong for a subset — a duplicated standing instruction or a missing payee discovered at rent day. Detection: standing-instruction execution failures above $0.2\%$ in the migrated cohort, or payee-count mismatch in post-migration validation. Mitigation: pause the next cohort, run a full payee reconciliation, and notify affected users before their next scheduled payment, not after. Drill two: phishing exploits migration messaging and elderly users share OTPs with callers. Detection: fraud reports mentioning migration above 50 a week, or OTP-failure spikes in the low-confidence segment. Response: freeze outbound migration SMS, push the "we will never call you" message inside the old app and at branches, and require branch or in-app initiation only. Drill three: branch desks become the bottleneck because 25 migrations a day assumed ten minutes each and reality is twenty-five. Detection: branch queue times above 45 minutes or daily assisted migrations below 12k. Mitigation: extend Phase 2, add video-call capacity, and delay view-only enforcement for this segment rather than forcing the calendar.

### 30-60-90 (first quarter of the nine-month programme)

**Days 0–30 (PM, Eng lead, Ops):** feature-parity sign-off on the top 20 journeys, payee and standing-instruction migration tested on 50k pilot users, fraud-safety messaging live. Gate: pilot completion at or above $85\%$ and zero standing-instruction mismatches. **Days 31–60 (Design, Data, Support lead):** power-user volunteers, voice-OTP for login failures, cohort dashboard tracking completion, contacts per user and seven-day transaction recovery. Gate: contacts per migrated user under $0.15$ outside the assisted segment. **Days 61–90 (Ops, PM, Legal):** mainstream ramp, branch-desk staffing and training for Phase 2, regulatory update on uninterrupted access. Gate: migrated cohort transacting at $\geq 95\%$ of its old baseline and low-confidence deposit attrition under $0.5\%$ monthly.

Device fragmentation adds a final sensitivity: the assumed $8\%$ of users on unsupported operating systems is about 400k monthly actives, concentrated plausibly in the low-confidence segment. If that share is really $15\%$, some 750k users cannot install the new app at all, and branch desks cannot fix a handset. The lightweight PWA or USSD/IVR fallback then moves from scaling nicety to a Phase 1 requirement, and the month-9 shutdown gate must count fallback-channel transacting users, not only new-app installs, or the 92% target is unreachable by construction.

### Sources

- [Reserve Bank of India — official site of India's banking regulator](https://www.rbi.org.in/)
- [National Payments Corporation of India — official site for UPI and retail payment systems](https://www.npci.org.in/)

## Rubric

Segment/support-capacity maths 30 · phased assisted plan 30 · safety-net and fraud handling 20 · alternates 20.

## Closing (60–90 seconds)

"Five million monthly users cannot migrate at once: at a 20% contact rate that is a million support calls against 250,000 capacity. And the million low-confidence users hold outsized deposits — losing 5% of them risks ₹20B. So we phase by confidence: volunteers first, then branch- and video-assisted migration for elderly users, view-only enforcement only in month eight, and nobody ever loses access to their money. Each phase gates on completion and transaction recovery, not just the calendar. The deadline is fixed; the path is segmented."
