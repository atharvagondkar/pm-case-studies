---
title: Uber completed trips fell 12% in one city
group: PM Cases
order: 12
---
# Uber completed trips fell 12% in one city

> All figures below are hypothetical teaching numbers, not internal data.

## Prompt, objective, constraints

Completed Uber trips fell 12% in one city. Diagnose and act. Objective: determine whether demand, supply, matching, pricing, or an external shock caused the fall, then intervene on the binding constraint only. Constraints: marketplace metrics move together (fewer drivers → longer ETAs → fewer requests), competitors and weather confound, and incentives burn money fast if misaimed. Success: completed trips recovered with unit economics intact, not trips bought at any price.

## Clarifying questions

- Timeframe and comparison: week-over-week, year-over-year, or versus forecast and peer cities?
- Which product lines: UberX, Premier, Moto, rentals? Airport versus city trips?
- Any regulatory change, strike, fuel price move, road closure, or major event?
- Did requests fall, or did requests stay while completions fell? That fork decides everything.
- Driver online hours and earnings per hour trend?

## Structure

Decompose completed trips into requests × match rate × completion rate, then examine supply (online hours, acceptance), demand (sessions, requests), price (surge, fare), and external factors, using peer cities as control.

## Model solution

**Decomposition (hypothetical).** Baseline 500,000 completed trips/week; −12% = 60,000 lost trips. Suppose requests fell only 3% (say 620k → 601k) but completion rate fell from 80.6% to 73.2%. Then this is supply/matching, not demand. Check driver online hours: if down 15%, ask why — earnings per hour fell, a competitor incentive launched, fuel costs rose, or a document-verification purge removed drivers. Check ETA and surge: longer ETAs and higher surge confirm supply shortage; rider cancellations after long waits confirm the mechanism.

**Supply diagnosis.** Slice drivers by tenure, vehicle type, and zone. A purge of expired documents hits specific cohorts; a competitor bonus hits multi-apping drivers first; an earnings drop from a fare change hits full-time drivers. Check acceptance rate: if drivers online but rejecting, trip offers are unattractive — long pickups, low fares, or destination blindness. Check pickup distance distribution; matching radius changes can silently degrade completion.

**Demand diagnosis.** If requests fell proportionally, slice by use case: airport (flight schedules), nightlife (events/weather), commute (holidays, work-from-home shifts), and price sensitivity (fare increase, surge frequency). Compare peer cities: if peers are flat, cause is local; if peers fell similarly, cause is macro or platform-wide. Check app funnel: sessions → fare quote → request conversion; a payment failure spike or app crash on a new version shows up there.

**Quantification and intervention.** Hypothetical economics: average fare ₹320, take rate 22%, contribution per trip ~₹70 before incentives. 60,000 lost trips/week ≈ ₹42L weekly contribution at risk. If cause is driver supply down 15% due to competitor incentives, targeted retention bonuses for at-risk driver segments costing ₹25/trip on 150,000 trips (₹37.5L/week) only make sense if they recover most lost trips and expire when supply normalises. Blanket rider discounts would be wrong: demand is not the constraint, and cheaper fares worsen driver earnings. Decision rule: spend on the binding constraint, measure recovery per rupee, sunset incentives on a date, and watch driver earnings/hour and ETA as leading indicators.

**Verification.** Difference-in-differences versus peer cities for any intervention; pre-register recovery target (e.g. completion rate back within 1 point of baseline in 2 weeks).

**First 48 hours.** Freeze non-essential marketplace changes in the city, stand up hourly monitoring of requests, online hours, ETA, surge, and completion by zone, and assign one owner for supply and one for demand analysis. Interview a sample of drivers who reduced hours and riders who cancelled — telemetry shows what moved, conversations show why. Communicate internally what is known, ruled out, and next to check, so incentive money is not committed on the first plausible story. If an external shock (strike, weather, road closure) explains the fall, say so early and protect driver earnings through it rather than chasing trips that cannot happen.

## Diagram

```text
[Completed trips -12%] = requests x match rate x completion rate
      |                    |              |
      v                    v              v
[Demand: sessions]  [Supply: online hrs, acceptance]  [ETA/surge by zone]
      |
      v
[Peer cities as control] -> isolate supply vs demand vs external cause
      |
      v
[Targeted fix only: e.g. driver retention] -> completion-rate alerting
```

## Alternate solutions

- **Rider discount campaign:** wins if diagnosis shows price-driven demand loss; loses — expensively — if supply is the constraint, since more requests chase fewer drivers and ETAs worsen.
- **Recruit new drivers at scale:** wins for structural supply shortage; loses for a temporary shock, because onboarding takes weeks and oversupply later crushes earnings.

## Scaling and deployment

Marketplace diagnosis needs near-real-time supply/demand heatmaps by zone and hour, driver cohort earnings tracking, and experiment infrastructure by city. Cloud: AWS (Kinesis streams, Redshift, SageMaker forecasting), Google Cloud (Pub/Sub, BigQuery, Vertex AI), Azure (Event Hubs, Synapse, Azure ML). Geo-indexed aggregation (H3 cells) keeps zone analysis fast at city scale. Alerting: completion rate and ETA anomalies by city versus peer baseline, so a 12% fall is caught at 3%.

## Traps

- Treating completed trips as demand; it is demand filtered through supply and matching.
- Blanket incentives before identifying the binding constraint.
- Ignoring peer-city control and crediting/blaming local actions for macro moves.
- Averaging the whole city when one zone (airport, IT corridor) explains the drop.
- Buying trips with discounts that destroy contribution and train price sensitivity.

## Interview follow-ups

**Q: Requests flat, driver hours flat, completions down?** Matching or acceptance problem: pickup distances, offer quality, app bugs in driver app, or payment failures at trip end.

**Q: Surge up and trips down — good or bad?** Revenue per trip up but marketplace health down; check rider churn risk and driver earnings, not just gross bookings.

**Q: Competitor launched with big discounts?** Defend supply first (drivers multi-app), match rider offers selectively in contested zones, avoid citywide price war.

**Q: How fast must you act?** Leading indicators within 48 hours; incentive decisions within a week, with sunset clauses.

## Deep dive — sensitivity, failure drills and operating plan

### What the bonus arithmetic really assumes

The case's retention-bonus sketch is more fragile than its headline suggests, because it quietly assumes the bonus recovers trips rather than merely subsidising drivers who would have stayed. Restate it with a recovery fraction $r$ — the share of the 60,000 lost weekly trips actually restored — and contribution $c$ per trip. The bonus costs ₹25 on 150,000 trips, i.e. ₹37.5 lakh weekly regardless of outcome, while recovered contribution is $60{,}000 \times r \times c$.

$$ \text{Net weekly value} = 60{,}000 \times r \times c - 150{,}000 \times 25 $$

At the case's $c = ₹70$ and full recovery ($r = 1$), net value is $₹42.0\text{L} - ₹37.5\text{L} = +₹4.5$ lakh — positive, but thin. Drop recovery to $r = 0.7$, plausible if the competitor's incentive targets multi-apping drivers whom ₹25 only partly wins back, and recovered contribution falls to $60{,}000 \times 0.7 \times 70 = ₹29.4$ lakh, a net loss of ₹8.1 lakh per week. Alternatively hold recovery at 90% but suppose average fare is ₹280 rather than ₹320, so contribution at a 22% take is about ₹62: recovered value is $60{,}000 \times 0.9 \times 62 \approx ₹33.5$ lakh, still below the ₹37.5 lakh cost. The break-even recovery rate at ₹70 contribution is $r^{*} = 37.5 / 42.0 \approx 89\%$; at ₹62 contribution it exceeds 100%, meaning the bonus cannot pay for itself at any recovery rate and the recommendation flips to a smaller, zone-targeted bonus (airport and IT-corridor peak hours only) or to fixing earnings per hour structurally. Equally, if targeting narrows the subsidised base from 150,000 to 80,000 trips, cost falls to ₹20 lakh and break-even recovery drops to about 48% — targeting precision, not bonus size, is the lever that decides viability.

### Pre-mortem: three ways this intervention fails

First, the diagnosis is wrong and requests, not supply, are binding in the zones that matter: bonus money flows, online hours rise, but completion barely moves because airport demand fell with flight schedules. Detection: driver online hours up at least 8% week-on-week while requests per online hour fall below 90% of baseline for three consecutive days. Rollback: halt the bonus at the next weekly cycle, redirect spend to demand investigation, and do not renew without a zone-level request recovery. Second, drivers game the bonus by logging on in low-demand hours or rejecting short trips to chase qualifying trips, so hours recover but acceptance and ETA do not. Detection: acceptance rate below 75% or median pickup ETA still above 7 minutes in target zones despite hours recovering. Mitigation: rebase eligibility on completed trips in deficit zones and hours, with acceptance-rate floors, rather than trips anywhere. Third, the competitor matches within a fortnight and the bonus becomes a permanent earnings supplement; sunset then triggers a second supply cliff. Detection: competitor incentive tracking plus driver earnings-per-hour dependence — if more than 15% of driver earnings come from the bonus by week three, dependence is forming. Mitigation: pre-announce the taper (₹25 → ₹15 → ₹8) at launch so expectations anchor on the glide path, and convert part of the spend into non-cash retention such as priority dispatch for consistent drivers.

### 30-60-90 day operating plan

Days 0–30 (PM owns diagnosis, Data owns peer-city difference-in-differences): hourly zone heatmaps live within 48 hours; bonus, if justified, launches only in deficit zones with the taper published. Gate: completion rate back within 2 points of the 80.6% baseline in target zones, and recovered trips per lakh of incentive reported weekly. Days 31–60 (Ops and driver-experience lead own supply quality; Eng lead owns matching-radius and pickup-distance instrumentation): interview churned and returned drivers, fix document-verification purge friction if that cohort is implicated, and A/B test acceptance-floor eligibility. Gate: median ETA at or below baseline plus 30 seconds, driver earnings per hour within 5% of peer cities, bonus cost per recovered trip below ₹45. Days 61–90 (PM with Finance): taper incentives to zero or convert to a standing peak-zone scheme only if break-even recovery above 89% was demonstrated; institutionalise completion-rate alerting at a 3% deviation versus peer cities so the next fall is caught early. Gate: two consecutive weeks at baseline completion with zero blanket incentive, and a written post-mortem naming the binding constraint and the evidence that identified it.

### Sources

- [Uber driver information and earnings resources](https://www.uber.com/us/en/drive/)
- [Uber Help Centre](https://help.uber.com/)

## Scoring rubric

Strong answers decompose trips, use peer cities as control, identify the binding constraint, and price interventions against contribution. Weak answers propose discounts and marketing.

## 60–90 second closing

"Completed trips are demand filtered through supply and matching, so I first decompose: requests times match rate times completion. Hypothetically, if requests fell 3% but completion fell from about 81% to 73%, this is a supply problem — check driver online hours, earnings per hour, acceptance, ETA, and surge, sliced by zone and driver cohort, with peer cities as control. Sixty thousand lost weekly trips at roughly ₹70 contribution is about ₹42 lakh a week at risk, which justifies targeted driver retention if supply is binding — and makes rider discounts exactly wrong. Spend only on the constraint, sunset incentives, and verify recovery against peer cities."
