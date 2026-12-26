---
title: Netflix pricing tiers for India
group: PM Cases
order: 27
---
# Netflix pricing tiers for India

> All figures below are hypothetical teaching numbers, not internal data.

## Prompt, objective, constraints

Design Netflix pricing tiers for India. Objective: grow subscribers and revenue in a price-sensitive market with strong local competitors, without destroying premium positioning or training users to wait for discounts. Constraints: willingness to pay varies hugely by city tier and household; mobile-first viewing; UPI payments; password sharing norms; content costs in dollars, revenue in rupees. Success: subscriber growth with ARPU and retention healthy by tier, not signups that churn in month two.

## Clarifying questions

- Goal: subscriber growth, revenue, or share versus Disney+ Hotstar/Prime Video/JioCinema?
- Current tier mix and price elasticity evidence from prior changes?
- Mobile-only versus TV viewing split; household size and sharing behaviour?
- Content strategy: Hindi/regional originals, international catalogue, sports absence?
- Payment methods: UPI autopay success rates, carrier billing, annual plans?

## Structure

Segment by willingness to pay and viewing device, design tier ladder with clear fences (resolution, devices, ads, downloads), price against local alternatives, and test elasticity by cohort.

## Model solution

**Tier ladder (illustrative, hypothetical prices).** Mobile (₹149/month): phone/tablet, 480p, 1 device, downloads — entry for price-sensitive, mobile-first users. Basic with ads (₹199): TV+mobile, 720p, ads — family trial tier. Standard (₹499): 1080p, 2 devices, no ads — core household. Premium (₹649): 4K, 4 devices, spatial audio — affluent families. Fences must be legible: each step up buys visible value (TV, quality, no ads, more screens), not artificial annoyance. Annual plans at ~15% discount for Standard/Premium to lock retention; monthly UPI autopay for entry tiers where annual upfront is a barrier.

**Segment logic.** Tier-2/3 mobile users compare against free YouTube and cheap local OTT; ₹149 mobile anchors against a movie ticket. Metro families compare against Prime Video bundle value; Netflix must win on content quality and kids/regional depth. Students/young professionals: mobile tier plus pause-friendly billing. Household sharing: paid extra-member slots priced below a separate subscription, converting sharing into revenue without punitive crackdowns that churn the payer.

**Quantification (hypothetical).** Suppose 8M subscribers, blended ARPU ₹380/month, monthly churn 3.5%. Mobile tier expansion adds 2M subscribers at ₹149 with 5% churn; ad tier adds 1M at ₹199 plus hypothetical ₹60/month ad revenue per user. Incremental monthly revenue ≈ 2M×149 + 1M×259 = ₹55.7 crore, but cannibalisation: if Standard is ~3.2M of the 8M base and 10% of them downgrade to the ad tier, lose 0.32M × (499−259) ≈ ₹7.7 crore — net still positive if downgrade fences hold. Sensitivity: if mobile churn is 8% monthly, acquisition cost payback fails; retention content (regional originals, weekly releases) matters more than entry price. Elasticity test: geo/cohort price experiments measuring 90-day retained revenue, not signup spikes.

**Payments and retention.** UPI autopay with retry logic and grace periods — involuntary churn from payment failure is silent and large in India. Pause option, win-back with content-led messaging (new season of a watched show), and annual-plan renewal reminders. Regional content investment tied to tier economics: Hindi and South-language originals drive acquisition beyond metros.

**Content-tier fit.** Each tier needs content reasons to stay: mobile users need Hindi/regional series with weekly drops and downloads for commutes; premium families need kids' profiles, 4K films, and simultaneous screens without conflict. Release cadence smooths churn better than one flagship a quarter. Track viewing hours and completion by tier; a cheap tier with low viewing is a churn queue, not a growth engine. Local originals should be judged on acquisition and retention in their language segment, not global viewing alone.

**Household and device reality.** Indian households share televisions and phones across generations; profiles, parental controls, and language preferences per profile determine whether one subscription serves the family or frustrates it. Download quality on low storage phones, data-saver modes, and casting reliability matter as much as headline resolution. Tier design that ignores device reality will misread churn as price sensitivity when the actual cause is a poor viewing experience on the family's only screen.

## Diagram

```text
[Mobile Rs149] -> [Basic+ads Rs199] -> [Standard Rs499] -> [Premium Rs649]
 phone, 480p       TV+mobile, ads       1080p, 2 screens    4K, 4 screens
      |                  |                    |                  |
      +---- fences: device / quality / ads / screens prevent downgrade --+
      |
      v
[Elasticity tests per tier] -> ARPU + churn, not subscriber count alone
```

## Alternate solutions

- **Single low price for everyone:** wins simplicity and growth; loses premium revenue from affluent households and content budget sustainability.
- **Free ad-supported tier:** wins reach against YouTube/JioCinema; loses brand positioning, cannibalises paid, and ad revenue per user in India may not cover content costs.

## Scaling and deployment

Pricing/billing systems with UPI autopay, ad insertion for ad tier, device/resolution enforcement, and household management. Cloud: AWS (billing orchestration, DynamoDB entitlements, CloudFront CDN), Google Cloud (Cloud Run, Firestore, Media CDN), Azure (Container Apps, Cosmos DB, Front Door). Netflix-scale streaming is custom, but transferable principles are entitlement fences, payment retry systems, and cohort elasticity analytics. Piracy and account-sharing detection balanced against false-positive churn.

## Traps

- Pricing against US tiers converted to rupees, ignoring local alternatives.
- Downgrade cannibalisation with weak fences between tiers.
- Signup spikes from discounts with month-two churn.
- Ignoring involuntary churn from UPI autopay failures.
- Punitive sharing crackdowns that churn the paying household.

## Interview follow-ups

**Q: Competitor bundles free with telecom plans?** Compete on content and experience for paying segments; partner selectively rather than matching free.

**Q: Ad tier brand damage?** Clear labelling, limited ad load, premium tiers ad-free; monitor premium churn among exposed users.

**Q: Price increase timing?** After content-value moments, grandfather existing users briefly, communicate with added value.

**Q: Measure tier health?** Retained revenue per cohort at 90/180 days by tier, downgrade/upgrade flows, payment-failure churn share.

## Scoring rubric

Strong answers build a fenced ladder by segment/device, model cannibalisation, fix payment churn, and test retained revenue. Weak answers pick prices by gut feel.

## 60–90 second closing

"India needs a ladder, not a price cut: a ₹149 mobile tier for phone-first users, an ad-supported basic tier for family trial, and Standard and Premium tiers fenced by TV access, quality, ads, and screens — illustrative numbers, tested for elasticity. Hypothetically, adding 2M mobile and 1M ad-tier subscribers could add about ₹56 crore monthly revenue, even after allowing for downgrade cannibalisation if fences hold. Fix UPI autopay involuntary churn, convert sharing into paid extra members, and judge every tier on 90-day retained revenue. Compete with local bundles on content quality and regional depth, not by becoming the cheapest."
