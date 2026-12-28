---
title: Growth design vs legal: consent and dark patterns
group: PM Cases
order: 46
---
# Growth design vs legal: consent and dark patterns

> All figures below are hypothetical teaching data, invented for this case.

## Prompt, objective, constraints

Growth team proposes consent and checkout designs that lift opt-ins and conversion: pre-ticked marketing consent, confirm-shaming ("No, I hate saving money"), subscription trial that converts silently, and a hard-to-find cancel flow. Legal objects. You are the PM: decide what ships. Objective: growth that survives regulatory scrutiny and does not torch trust. Constraints: data-protection law requires freely given, specific, informed consent; consumer-protection rules ban dark patterns; app-store policies also apply.

## Clarifying questions — and assumed answers

What lift does each pattern actually produce, measured how? What is complaint/refund rate on current trial flow? What enforcement exposure exists in our markets? Assumed: growth team's lifts are from short A/B tests measuring opt-in, not downstream value; trial refund requests already run 8% of conversions.

## Exhibit 1: pattern-by-pattern economics (hypothetical)

Monthly new users 2M; trial starts 300k/month; subscription ₹499/month.

| Pattern | Claimed lift | Hidden cost | Net assessment |
| --- | --- | --- | --- |
| Pre-ticked marketing consent | Opt-in 22% → 61% (+780k/mo) | Consent legally invalid; regulator fine exposure; email engagement of pre-ticked cohort 0.4% vs 3.1% genuine; spam complaints 6x | List grows, value does not; legal risk real |
| Confirm-shaming decline copy | Opt-in +3pts (+60k/mo) | Brand damage, screenshot virality; no legal ban in some markets, banned pattern in others | Small gain, reputational tail risk |
| Silent trial conversion (no reminder) | Trial-to-paid 48% → 57% (+27k subs/mo) | Refunds 8% → 19% of conversions; chargebacks; app-store policy breach | See maths below |
| Buried cancel flow (5 screens) | Saves 12% of cancellations | Support contacts +40k/mo; regulator dark-pattern lists name this explicitly | Short-term retention, long-term liability |

Silent-conversion maths: +27k subs × ₹499 = +₹13.5M/month gross. Refunds: conversions rise to 171k, refund rate 19% vs 8% → extra refunds ≈ (0.19×171k − 0.08×144k) ≈ 21k × ₹499 ≈ ₹10.5M/month returned, plus chargeback fees and support handling ~₹1.8M. Net ≈ **+₹1.2M/month** before regulatory fines and rating damage. App rating drop of 0.3 stars (assumed from review analysis) cuts organic installs ~6% = 120k users/month × ₹140 LTV contribution ≈ **₹16.8M/month** destroyed. The pattern is deeply negative once second-order effects are priced.

Pre-ticked consent maths: +780k emails/month at 0.4% engagement vs genuine 3.1% — incremental engaged users ≈ 3,100/month, worth perhaps ₹0.4M/month in campaign revenue, against fine exposure that in comparable enforcement runs to crores and, worse, a forced consent reset that deletes the entire list's legal basis.

## Step-by-step: the honest design that still grows

1. **Consent:** unticked box, plain-language value exchange ("Get price-drop alerts for items you viewed — about 2 emails a week"). Test value propositions, not tricks: assumed opt-in 22% → 31% with specific benefit copy = +180k genuine opt-ins/month at 3.1% engagement. Worth more than 780k pre-ticked.
2. **Trial:** reminder on day 5 of 7 ("Your trial ends in 2 days — ₹499/month after"), one-tap cancel from the reminder. Trial-to-paid may dip 48% → 45%, but refunds fall to ~4% and retained subs' month-3 survival improves (assumed 71% vs 58% for silent converts). LTV per trial start: honest = 0.45 × ₹499 × (1/0.29 monthly churn ≈ 3.4 months… using survival curve ≈ ₹760); silent = 0.57 × ₹499 × ~2.2 months − expected refunds (0.57 × 19% × ₹499 ≈ ₹54) ≈ ₹570. Honest wins on LTV per trial.
3. **Cancel flow:** 2 screens, save offer once, then confirm. Measure save-offer acceptance (assumed 18% of cancellers) — retention earned by value, not friction.
4. **Governance:** design review checklist against dark-pattern lists; legal sign-off for consent/subscription flows; growth metrics reported net of refunds, complaints and rating impact. A/B tests for these flows run minimum 28 days to capture refund/churn tails.

## Recommendation

Reject pre-ticked consent, confirm-shaming and buried cancel outright. Ship honest consent with tested value copy, trial reminders, and a clean cancel with one save offer. Report growth net of refunds and complaints so the team optimises the real number.

## Diagram

```text
[Dark patterns priced honestly]
  pre-ticked consent / confirm-shaming / silent trial / buried cancel
      |
      v
[Net +Rs1.2M/mo before fines] vs [rating drop destroys ~Rs16.8M/mo]
      |
      +-- Consent: specific value copy, genuine opt-in 22% -> 31%
      +-- Trial: day-5 reminder, one-tap cancel, LTV/trial rises
      +-- Cancel: clean flow + one honest save offer
      |
      v
[Governance: legal + growth review patterns before ship]
```

## Two alternates, and when each wins

| Option | Maths | Wins when |
| --- | --- | --- |
| Ship patterns, accept legal risk | +₹1.2M/mo net before fines/ratings; tail risk crores | Never on these numbers; only if enforcement were zero and brand worthless — neither holds |
| Maximalist compliance (double opt-in, no save offer) | Opt-in −40% vs honest single opt-in; retention saves lost | Regulated sector (banking/health) where consent standard is higher |

## Scaling

Patterns scale harm: at 10x users, complaint volume and regulator attention scale faster than revenue. Honest design scales trust: genuine opt-ins compound into a reachable audience no platform algorithm can take away. Build consent records (who, when, what copy version) as infrastructure — audits ask for exactly that.

## Traps

- Measuring opt-in lift without engagement, refunds or churn tails.
- Treating legal as a blocker to route around rather than pricing enforcement risk.
- Short A/B tests on flows whose costs arrive at day 30.
- Copy that shames users — screenshots outlive campaigns.

## Follow-ups, with answers

**Growth lead: "Competitors do it."** Some do, and enforcement actions name them. Our numbers show the patterns barely pay even before fines. Compete on value copy and product, where the lift is durable.

**Legal wants double opt-in everywhere.** Show honest single opt-in meets the legal standard with records kept; reserve double opt-in for sensitive categories. Compliance beyond the standard has a real growth cost — price it jointly.

**Trial reminder will cut conversion — prove LTV claim.** Run 28-day test measuring revenue per trial start net of refunds at day 60. Pre-commit to the metric so the argument is settled by data.

**What if a pattern is legal in market A, banned in B?** Ship the honest design globally; maintaining two consent stacks costs more than the pattern earns and invites copy-paste violations.

## Deep dive — sensitivity, failure drills and operating plan

Silent trial conversion is the pattern whose verdict flips on measurable inputs, so stress that one first. The base case nets about ₹1.2M a month: ₹13.5M gross from 27k extra subscribers, minus roughly ₹10.5M of extra refunds and ₹1.8M of chargeback and support cost. Vary the refund rate on the 171k converted cohort. At $12\%$ instead of $19\%$, extra refunds are $0.12 \times 171\text{k} - 0.08 \times 144\text{k} = 9.0\text{k}$, costing $9{,}000 \times ₹499 \approx ₹4.5\text{M}$, and the pattern nets about ₹7.2M a month before reputational effects. At $25\%$, extra refunds are $42.75\text{k} - 11.52\text{k} = 31.2\text{k}$, costing about ₹15.6M, and the pattern loses roughly ₹3.9M a month outright. Solving for the refund rate $r$ that zeroes the gain:

$$(r \times 171{,}000 - 11{,}520) \times ₹499 = ₹11.7\text{M} \;\Rightarrow\; r \approx 20.9\%$$

**Break-even: silent conversion destroys cash directly once refunds exceed about 20.9% of conversions, before any fine or rating damage.** The rating channel is even more sensitive. A 0.3-star drop was assumed to cut organic installs by 120k a month, worth ₹16.8M at ₹140 LTV contribution — that is ₹5.6M per 0.1 star. Against a ₹1.2M monthly gain, a rating drop of barely $0.02$ stars flips the decision. Pre-ticked consent fails a similar test: even if engagement of the pre-ticked cohort doubled from $0.4\%$ to $0.8\%$, incremental engaged users only rise to about 6,200 a month, still trivial against a forced consent reset.

### Failure drills

Suppose the honest design ships but value copy lifts opt-in only to $24\%$, not $31\%$. Detection: opt-in below $26\%$ after two weeks with at least 500k impressions, while engagement holds near $3.1\%$. Mitigation is more copy testing on benefit framing, not reverting to pre-ticking; the rollback trigger is explicitly not "growth missed target." A second failure: the day-5 trial reminder is filtered as marketing mail and never seen, so refunds stay near $15\%$ despite honest intent. Detection: reminder open rate below $25\%$ or refund rate above $8\%$ in the reminder cohort. Fix by moving the reminder in-app and via push, with one-tap cancel there. Third, the single save offer in the cancel flow quietly becomes a dark pattern through copy drift. Detection: cancel completion below $90\%$ of starters, or complaints mentioning cancellation above 50 a month. Legal reviews the flow quarterly and can pull the save offer without a growth-team vote.

### 30-60-90

**First 30 days (PM, Design, Legal):** ship unticked consent with tested value copy, day-5 reminder, two-screen cancel; instrument refunds, complaints and rating impact per cohort. Gate: consent records capture copy version for 100% of opt-ins. **Days 31–60 (Growth, Data):** run the 28-day minimum trial test measuring revenue per trial start net of refunds at day 60; report growth net, never gross. Gate: honest cohort LTV per trial start at or above the modelled ₹760, or copy and reminder timing iterate. **Days 61–90 (Legal, PM):** audit every consent and subscription surface against dark-pattern lists, including partner and web flows; publish the design-review checklist. Gate: zero pre-ticked boxes anywhere, cancel completion above $92\%$, spam complaints back to genuine-cohort baseline.

Confirm-shaming deserves the same arithmetic rather than a shrug: three points of opt-in on 2M monthly users is 60k extra opt-ins, but at genuine-cohort engagement of $3.1\%$ that is only about 1,860 engaged users a month, worth perhaps ₹0.24M at the campaign values implied above. A single viral screenshot costing even 2,000 organic installs at ₹140 LTV contribution wipes out a month of that gain. Small, fragile upside against unbounded reputational downside is exactly the profile to reject without needing a legal ban in every market.

### Sources

- [Apple App Store Review Guidelines — official rules including subscription and consent requirements](https://developer.apple.com/app-store/review/guidelines/)
- [MeitY — Digital Personal Data Protection Act 2023, official Government of India page](https://www.meity.gov.in/content/digital-personal-data-protection-act-2023)

## Rubric

Pattern economics incl. second-order costs 35 · honest alternative with LTV maths 30 · governance/measurement 20 · alternates 15.

## Closing (60–90 seconds)

"Priced honestly, these patterns do not pay. Silent trial conversion nets about ₹1.2M a month before refunds fully land, and a 0.3-star rating drop destroys roughly ₹17M a month in organic installs. Pre-ticked consent adds 780,000 emails that engage at 0.4% and carry fine exposure. The honest versions grow better: specific value copy lifts genuine opt-in from 22 to 31%, trial reminders raise LTV per trial start from about ₹570 to ₹760, and a clean cancel with one save offer retains on value. Growth that survives an audit is the only growth we get to keep."
