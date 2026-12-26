---
title: Google Maps for wheelchair users
group: PM Cases
order: 3
---
# Google Maps for wheelchair users

> All figures below are hypothetical teaching numbers, not internal data.

## Prompt, objective, constraints

Improve Google Maps for wheelchair users. Objective: a route and a destination the user can trust end-to-end — not merely a "wheelchair accessible" badge that fails at one kerb. Constraints: accessibility data is incomplete and goes stale (lifts break, ramps get blocked), crowdsourcing must not expose users to harm, and routing must stay fast. Success is completed journeys without a forced detour or abandonment, measured per trip, not per click.

## Clarifying questions

- Scope: transit, walking/rolling directions, place accessibility, or all three? I will prioritise rolling directions plus place entrances.
- Which geographies first, given data quality varies hugely by city?
- Can we use Street View imagery and municipal open data, or only user reports?
- What is the cost of a wrong answer? A false "accessible" can strand someone; false "inaccessible" merely detours. Design must reflect that asymmetry.
- Manual vs powered wheelchair, and companions pushing — gradient and surface tolerance differ.

## Structure

Decompose a journey into links: leave building, footpath, crossings, transit boarding, alighting, destination entrance, interior. Accessibility is a chain whose strength is its weakest link, so model confidence per link, then design routing, data collection, and honest uncertainty display around that.

## Model solution

**Data model.** Replace the single accessible flag with structured attributes: step-free entrance (yes/no/unknown), door width, lift availability with last-verified timestamp, ramp gradient, footpath surface and width, kerb cuts at crossings, accessible toilet, and parking. Each attribute carries source and freshness; a lift verified yesterday outranks one verified in 2019. Confidence decays over time, faster for lifts and construction-prone segments.

**Routing.** Add a "step-free" routing profile with user-set tolerances: maximum gradient (e.g. 1:12 default), avoid cobblestones/gravel, minimum footpath width, and whether stairs with a handrail are ever acceptable (default no). The router optimises for reliability, not just distance: a 900m route with all links verified beats a 700m route with two unknowns, and the UI says why — "12 min longer, but every crossing verified this month." Unknown segments are shown hatched with a prompt: "No data for this crossing — view Street View" rather than silently assumed fine.

**Quantification (hypothetical).** Suppose a pilot city has 60,000 monthly wheelchair-using Maps users taking 8 routed trips each = 480,000 trips. If 9% currently hit an impassable barrier, that is 43,200 failed trips monthly. Cutting failures to 4% through verified routing saves 24,000 trips. Data cost: verifying the top 5,000 places and 20,000 crossings covering 80% of trips, at a hypothetical $2 per verified attribute bundle via local guides and municipal feeds, is roughly $50k per city — trivial against the trust value, but freshness is the recurring cost: re-verify lifts weekly via transit agency feeds, places quarterly. Sensitivity: if coverage reaches only 40% of trips, failures fall to about 7.0% (0.40 × 4% + 0.60 × 9%), still worthwhile, which argues for corridor-based rollout (hospital, university, transit hubs) over thin citywide coverage.

**Contribution loop.** After a trip, one-tap prompts: "Was the entrance step-free?" with photo option. Reward Local Guides points, but weight reports by reporter history and corroboration; a single report flips "unknown" to "reported", two independent reports or a photo make it "verified". Business owners can claim and update attributes, flagged as owner-reported. Partner with disability organisations for audit walks on priority corridors — paid, not extractive volunteering.

**Safety.** Never route through isolated unlit segments by default at night when a lit alternative exists; show gradient profile before departure; one-tap "report barrier" that reroutes immediately and warns others within the hour.

## Diagram

```text
[Wheelchair user] -> route request + chair profile (width, slope limit)
      |
      v
[Accessibility graph: kerbs, lifts, gradients, surfaces, entrances]
      |        ^ verified places/crossings + transit lift feeds
      v        |
[Barrier-free routing] -> step-free route + failure fallback / report
      |
      v
[User reports barrier] -> re-verify -> graph freshness (corridors first)
```

## Alternate solutions

- **Partner/integrate specialist accessibility datasets:** wins on existing community data and credibility; loses on data licensing, inconsistent schemas, and routing integration depth.
- **Accessibility layer only on places, no routing change:** wins on speed to ship; loses because the journey still breaks between places, which is where most failures occur.

## Scaling and deployment

Routing graphs gain per-edge accessibility attributes; precompute step-free subgraphs per city for latency. Imagery-based detection (kerb cuts, ramps from Street View) needs human review queues for low-confidence cases. Cloud shape: AWS (custom routing on EC2, Rekognition for imagery triage), Google Cloud (native Maps/Street View stack, Vertex AI vision), Azure (Azure Maps, AI Vision). Realistically this ships inside Google's stack; the transferable lesson is confidence-decayed attributes plus review queues, portable across clouds. Privacy: accessibility preferences are sensitive health-adjacent data — store on-device where possible, never use for ads.

## Traps

- A single green wheelchair icon hiding unknown data; false confidence strands people.
- Assuming "accessible entrance" means it is open, unlocked, and not through a service yard.
- Designing only for powered chairs on flat, well-paved cities; gradients and surfaces dominate elsewhere.
- Extracting free labour from disabled users to fix data the platform profits from.
- Optimising shortest path when reliability and energy cost matter more.

## Interview follow-ups

**Q: How do you handle a lift outage in real time?** Transit agency realtime accessibility feeds plus user reports; reroute proactively and notify users with saved trips through that station.

**Q: Cold start in a new city?** Seed from municipal open data and Street View detection, launch on priority corridors, recruit paid local auditors, show coverage honestly on the map.

**Q: Metric for success?** Barrier-encounter rate per completed trip and trip completion rate, segmented by confidence level; guardrail: added journey time versus standard routing.

**Q: Indoor navigation?** Start with entrance-to-reception step-free confirmation and toilet location; full indoor routing only where venue maps exist.

## Scoring rubric

Strong answers model the journey as a chain, handle uncertainty explicitly, price data verification, and respect the false-positive asymmetry. Weak answers add a filter and an icon.

## 60–90 second closing

"For a wheelchair user, accessibility is a chain: one missing kerb cut breaks the whole journey, and a wrong 'accessible' label can strand someone. So I would replace the single badge with per-link attributes — entrance, lift, gradient, surface, crossings — each with source and freshness, and a step-free routing profile that optimises reliability over distance and shows unknowns honestly. Hypothetically, in a pilot city with 480,000 monthly trips and a 9% barrier rate, verified routing cutting failures to 4% saves 24,000 trips a month, and verifying priority corridors costs tens of thousands, not millions. Roll out corridor by corridor, pay local auditors, and measure barrier encounters per completed trip."
