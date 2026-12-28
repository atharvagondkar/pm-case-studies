---
title: Grow Airbnb host supply in a new city
group: PM Cases
order: 22
---
# Grow Airbnb host supply in a new city

> All figures below are hypothetical teaching numbers, not internal data.

## Prompt, objective, constraints

Grow Airbnb host supply in a new city. Objective: reach liquidity — enough quality listings in the right neighbourhoods that guests find and book — without buying low-quality supply that destroys trust. Constraints: local regulation (registration, night caps), housing politics, competitor presence, and host acquisition cost. Success: booked nights and guest conversion in target zones, with host retention and listing quality thresholds met.

## Clarifying questions

- City profile: tourist, business, events-driven? Existing guest demand searching but not booking?
- Regulation: registration, caps, zoning, tax collection requirements?
- Supply target: entire homes, private rooms, or professional hosts?
- Budget and timeline: launch in a quarter or build over a year?
- Quality bar: minimum rating, response time, photo standards?

## Structure

Measure demand first (searches, failed searches, prices), pick launch neighbourhoods, segment host types, design acquisition and onboarding per segment, and gate growth on quality and regulatory compliance.

## Model solution

**Demand-led targeting.** Analyse searches for the city, conversion gaps versus comparable cities, hotel prices/occupancy, and event calendar. Hypothetical: 80,000 monthly searches, booking conversion 2% versus 4% in mature cities, average nightly price $110. Liquidity target: listings covering top 5 neighbourhoods with enough choice that search-to-book conversion reaches 3.5%. Working backwards: if each active listing yields 8 booked nights/month and target is 12,000 booked nights/month in year one, need ~1,500 active quality listings — not 10,000 dormant ones.

**Host segmentation.** (1) Occasional hosts (spare room/second home): motivated by income, need trust, insurance, and easy onboarding. (2) Professional operators (5–50 units): motivated by occupancy and tools, need API/channel management and pricing data. (3) Boutique hotels/aparthotels: need distribution, bring instant quality supply. Each gets a different pitch, onboarding, and success metric; one generic "become a host" campaign underperforms all three.

**Acquisition channels.** Referrals from existing hosts in nearby cities, partnerships with property managers and relocation firms, local events and host meetups, targeted outreach to short-term-rental licence holders where public, and search/social ads with earnings calculators using honest local data (median, not top-decile, earnings). Incentives: first-booking bonus or professional photography for quality listings, paid on completed stays, not signups — paying for signups buys dormant, low-quality supply.

**Onboarding and quality.** Guided listing creation with photo standards, pricing suggestions from comparable listings, calendar sync, and regulatory registration built into flow (permit number fields, night-cap tracking, tax collection). First-booking support: co-host marketplace for hosts who want hands-off, cleaning partners, and response-time coaching. Quality gates: listings below rating/response thresholds lose search prominence; repeat safety issues remove supply.

**Quantification (hypothetical).** Acquire 1,500 active listings at blended CAC $180 (referrals cheaper, ads dearer) = $270,000. Each listing: 8 nights/month × $110 × 15% take ≈ $132/month revenue; payback ≈ 1.4 months per listing if occupancy holds. Sensitivity: if occupancy is 4 nights, payback doubles and host churn rises — earnings honesty in acquisition prevents the churn spiral. Track cohort host retention at 6 months and booked nights per listing, not listings created.

**Regulatory and community.** Engage city authorities early, collect and remit taxes, enforce caps, share aggregated data, and position occasional hosts as the story — housing-affordability backlash targets professional conversion of long-term rentals. Supply growth that triggers a ban is negative growth.

**First-year operating rhythm.** Weekly: search-to-book conversion, booked nights per listing, host response and rating distribution by neighbourhood. Monthly: host cohort retention, earnings versus acquisition promises, regulatory compliance audit. Quarterly: neighbourhood expansion decisions based on failed-search demand, not host enthusiasm alone. A local host community manager who knows building societies, local events, and city officials is worth more than another acquisition channel. Supply quality compounds: early great stays produce reviews that make the next host easier to recruit.

## Diagram

```text
[Demand map: searches, sold-out nights, price] -> target neighbourhoods
      |
      v
[Host segments: occasional / professional / reluctant] -> tailored pitch
      |
      v
[Channels: referrals, local partners, events] -> onboarding + quality bar
      |
      v
[First bookings + host earnings proof] -> retention of supply
      |
      v
[Regulatory/community licence] -> payback ~1.4 months per listing
```

## Alternate solutions

- **Buy supply with large signup bonuses:** wins listing count fast; loses on quality, dormancy, and host expectations when bonuses end.
- **Partner exclusively with professional operators:** wins speed and consistency; loses community story, regulatory goodwill, and margin to operator leverage.

## Scaling and deployment

Host onboarding, pricing suggestions, regulatory rules engine per city, and trust/safety systems. Cloud: AWS (Step Functions onboarding, DynamoDB listings, SageMaker pricing), Google Cloud (Cloud Run, Firestore, Vertex AI), Azure (Container Apps, Cosmos DB, Azure ML). Photo quality checks via vision models with human review for edge cases. Multi-city rollout reuses the playbook but revalidates regulation and neighbourhood demand each time — copy-paste launches fail on local law.

## Traps

- Counting listings created instead of booked nights and host retention.
- Advertising top-decile earnings; median hosts feel deceived and churn.
- Ignoring regulation until enforcement arrives.
- Supply in wrong neighbourhoods: citywide count hides illiquidity where guests search.
- Professional supply crowding out occasional hosts and triggering housing backlash.

## Interview follow-ups

**Q: Demand exists but hosts will not join — why?** Trust, regulation fear, or earnings uncertainty; interview non-joiners, offer co-hosting and guarantees, publish median earnings.

**Q: Competitor entrenched?** Differentiate on guest quality, host tools, and insurance; target underserved neighbourhoods/segments first.

**Q: Quality incident early?** Fast removal, guest rebooking, transparent communication; early trust defines the market.

**Q: When is the city "launched"?** Search-to-book conversion and booked nights per listing near mature-city benchmarks for two consecutive months.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: payback lives and dies on booked nights

The case's unit economics — 1,500 listings at \$180 blended CAC, each yielding $8 \times \$110 \times 15\% \approx \$132$/month, payback about 1.4 months — are unusually sensitive to occupancy because CAC is paid up front while revenue trickles. Halve occupancy to 4 booked nights and monthly revenue per listing falls to \$66, stretching payback to about 2.7 months. Drop nightly price to \$85 as well (supply growth itself pressures price) and revenue becomes $4 \times 85 \times 0.15 = \$51$/month, payback roughly 3.5 months. Now add host churn: if 25% of acquired listings go dormant within six months, effective CAC per surviving listing rises to $180 / 0.75 = \$240$, and at \$51/month payback extends to about 4.7 months — before support, photography, and incentive costs.

$$ \text{Payback (months)} = \frac{\text{CAC} / (1 - \text{dormancy})}{\text{nights} \times \text{price} \times \text{take rate}} $$

The liquidity target is equally sensitive. Needing 12,000 booked nights/month requires 1,500 listings at 8 nights each, but 3,000 at 4 nights — double the acquisition budget (\$540k rather than \$270k) and double the neighbourhood-coverage problem. The flip thresholds follow: if early cohorts show under 5 booked nights per listing per month after 90 days, or six-month host retention below about 70%, the paid-acquisition-heavy plan stops clearing a sensible payback bar and the recommendation flips to slower, referral- and partnership-led growth concentrated in fewer neighbourhoods until conversion (the 2% to 3.5% search-to-book goal) proves demand depth. Conversely, if professional operators deliver 14 nights/month at \$95, revenue per listing is about \$200/month and even a \$300 operator CAC pays back in six weeks — justifying a heavier professional mix despite the community-story cost, provided regulation allows it.

### Failure drills

First, incentive-paid supply goes dormant or low-quality: listings created for first-booking bonuses, then calendars close. Detection: share of acquired listings with zero booked nights after 60 days above 20%, or response rate below 80% in new cohorts. Rollback: shift all incentive spend to completed-stay milestones, claw back photography subsidies for listings that never host, and pause the worst-performing acquisition channel. Second, regulatory backlash: professional conversion of long-term rentals triggers housing-affordability coverage and the city proposes registration caps or a night limit mid-launch. Detection: permit-application rejection rates, council agenda monitoring by the local policy lead, and share of supply from multi-unit operators exceeding an agreed ceiling, say 35% of listings. Mitigation: cap professional share proactively, enforce registration and night-cap tracking in onboarding, share aggregated data with the city, and foreground occasional-host stories. Third, quality incidents in a thin market destroy trust disproportionately: a few safety or cleanliness failures dominate early reviews because volume is low. Detection: rating distribution of first stays — alert if sub-4-star reviews exceed 8% of early stays or safety reports exceed a near-zero threshold. Mitigation: rapid removal and guest rebooking, pre-launch listing verification in the first neighbourhoods, and slower expansion until rating distribution matches mature-city benchmarks.

### 30-60-90 day operating plan

Days 0–30 (PM owns demand map and neighbourhood selection; Legal/Policy owns registration, tax, and cap requirements; Data owns failed-search analysis): launch zones chosen from search demand and conversion gaps, host-segment pitches and honest median-earnings calculators ready. Gate: regulatory requirements built into onboarding flow, target listings per neighbourhood set from booked-night maths. Days 31–60 (Growth/Ops own referrals, partnerships, and host meetups; Design owns onboarding and photo standards): acquire first cohorts with incentives on completed stays, co-host and cleaning partners live. Gate: at least 60% of acquired listings take a first booking within 45 days; response rates above 85%; search-to-book conversion moving from 2% toward 3%. Days 61–90 (PM with Finance and Community lead): cohort retention and earnings-versus-promise audit, neighbourhood expansion decision, professional-share check against the ceiling. Gate: booked nights per listing at or above 6/month trending to 8, host retention and rating distribution within mature-city ranges, payback recomputed with actual dormancy before scaling spend.

### Sources

- [Airbnb Help Centre](https://www.airbnb.com/help)
- [Airbnb Newsroom](https://news.airbnb.com/)

## Scoring rubric

Strong answers start from demand and liquidity maths, segment hosts, pay incentives on completed stays, and handle regulation. Weak answers propose ads and signup bonuses.

## 60–90 second closing

"Supply growth starts with demand: where guests search, where conversion fails, and how many booked nights liquidity requires. Hypothetically, 12,000 booked nights a month at eight nights per listing means about 1,500 active quality listings in the right five neighbourhoods — not 10,000 dormant signups. I would segment occasional hosts, professional operators, and boutique properties, acquire through referrals and partnerships, pay incentives on completed stays, and build registration, tax, and night-cap compliance into onboarding. At $180 blended acquisition cost and roughly $132 monthly revenue per listing, payback is about six weeks if occupancy holds. Judge success by booked nights, guest conversion, and host retention."
