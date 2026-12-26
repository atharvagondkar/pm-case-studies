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

## Scoring rubric

Strong answers decompose trips, use peer cities as control, identify the binding constraint, and price interventions against contribution. Weak answers propose discounts and marketing.

## 60–90 second closing

"Completed trips are demand filtered through supply and matching, so I first decompose: requests times match rate times completion. Hypothetically, if requests fell 3% but completion fell from about 81% to 73%, this is a supply problem — check driver online hours, earnings per hour, acceptance, ETA, and surge, sliced by zone and driver cohort, with peer cities as control. Sixty thousand lost weekly trips at roughly ₹70 contribution is about ₹42 lakh a week at risk, which justifies targeted driver retention if supply is binding — and makes rider discounts exactly wrong. Spend only on the constraint, sunset incentives, and verify recovery against peer cities."
