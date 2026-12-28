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

## Deep dive — sensitivity, failure drills and operating plan

### Cannibalisation is not the risk you think; churn is

Incremental revenue in the case is $2\text{M} \times ₹149 + 1\text{M} \times ₹259 = ₹55.7$ crore a month, against downgrade loss from the 3.2M Standard base. Vary downgrade share: at $5\%$ (160,000 households) the loss is $160{,}000 \times (499-259) \approx$ ₹3.84 crore; at $25\%$ (800,000) it is ₹19.2 crore — painful, yet still far below ₹55.7 crore. Break-even downgraders would be $55.7\ \text{crore} / ₹240 \approx 2.32\text{M}$, about $73\%$ of all Standard subscribers, which no plausible fence failure produces. So the ladder does not flip on cannibalisation; anyone killing it on that argument has not done the division.

It flips on mobile-tier churn versus acquisition cost. Gross revenue lifetime at ₹149 is $149 / c$ for monthly churn $c$: at $3\%$ churn about ₹4,967, at the assumed $5\%$ about ₹2,980, at $8\%$ about ₹1,863. If contribution margin after content and delivery is a hypothetical $40\%$, contribution lifetime falls to roughly ₹1,987 / ₹1,192 / ₹745 respectively. Against a hypothetical ₹900 blended acquisition cost (ads, telco commissions, trial subsidies), the mobile tier only pays back if:

$$c^{*} \leq \frac{149 \times 0.40}{900} \approx 6.6\%\ \text{monthly churn}$$

Above roughly $6.6\%$ monthly mobile churn, each new mobile subscriber destroys value and the recommendation reverses: stop pushing ₹149 acquisition, spend on regional weekly-release content and UPI-autopay failure recovery to cut churn first, and let the ad tier carry family trial. A second sensitivity worth stating aloud: if ad revenue per basic user is ₹30 not ₹60, incremental revenue drops by ₹3 crore a month — noticeable, not decisive; churn is the decisive variable.

### Pre-mortem

1. **UPI autopay silently bleeds the entry tiers.** Mandate failures and insufficient-balance retries fail, and "churn" is really payment plumbing. Detection: involuntary churn above 30% of all mobile/ad-tier cancellations, or first-retry success under 70%. Mitigation: retry timing around salary dates, grace periods with download-only access, and prepaid packs sold through recharge channels; pause acquisition spend in cohorts where payment failure dominates.
2. **Fences leak through casting and shared phones.** Mobile-tier users cast to TVs or share one phone across a household, so Standard households downgrade without feeling any loss. Detection: downgrade rate among Standard households with a smart TV above 15% in a quarter, or mobile accounts with TV-like viewing hours. Rollback: tighten casting/device fences, but grandfather existing downgraders for one cycle to avoid a churn spike.
3. **Ad tier trains premium users to expect ads, then resentment.** Basic-with-ads viewers churn to free YouTube/JioCinema after ad load creeps up to chase the ₹60 assumption. Detection: ad-tier 90-day retained revenue falling while ad impressions per hour rise, or ad-tier churn crossing $7\%$ monthly. Mitigation: cap ad load contractually in the tier definition and make up revenue with sponsorship formats rather than more interruptions.

### 30-60-90

- **Days 0–30.** PM defines tier fences and elasticity test cells by city tier; Data baselines downgrade/upgrade flows and involuntary-churn share; Payments Eng audits UPI autopay retry success. Gate: payment-failure churn measured separately before any price test reads out.
- **Days 31–60.** Eng lead ships mobile/ad tiers to test cohorts with casting fences; Design makes tier differences legible at upgrade/downgrade moments; Content schedules Hindi/regional weekly drops for entry tiers. Gate: mobile churn in test cohorts at or below $6\%$ monthly and Standard downgrade under 10%.
- **Days 61–90.** PM and Finance read 90-day retained revenue by tier (not signups); Marketing shifts spend to cohorts clearing the churn threshold; Legal reviews ad-tier labelling and sharing/extra-member terms. Gate: scale tiers whose retained revenue per acquired user exceeds acquisition cost within two quarters; freeze acquisition for any tier above the $6.6\%$ churn line.

### Sources

- [Netflix Help Center](https://help.netflix.com/) — official plan, billing and account guidance.
- [Netflix official site](https://www.netflix.com/) — the consumer service whose India tier ladder is being designed.

## Scoring rubric

Strong answers build a fenced ladder by segment/device, model cannibalisation, fix payment churn, and test retained revenue. Weak answers pick prices by gut feel.

## 60–90 second closing

"India needs a ladder, not a price cut: a ₹149 mobile tier for phone-first users, an ad-supported basic tier for family trial, and Standard and Premium tiers fenced by TV access, quality, ads, and screens — illustrative numbers, tested for elasticity. Hypothetically, adding 2M mobile and 1M ad-tier subscribers could add about ₹56 crore monthly revenue, even after allowing for downgrade cannibalisation if fences hold. Fix UPI autopay involuntary churn, convert sharing into paid extra members, and judge every tier on 90-day retained revenue. Compete with local bundles on content quality and regional depth, not by becoming the cheapest."
