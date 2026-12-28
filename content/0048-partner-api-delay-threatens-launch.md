---
title: Partner API delay threatens launch
group: PM Cases
order: 48
---
# Partner API delay threatens launch

> All figures below are hypothetical teaching data, invented for this case.

## Prompt, objective, constraints

Your launch — instant insurance quotes inside a banking app — depends on a partner insurer's API. Six weeks before launch, the partner says their API slips by 10 weeks. Marketing has announced the date; the bank partner expects launch. Decide the response. Objective: launch something real on the announced date without misleading users or breaching compliance. Constraints: insurance quotes must be accurate and auditable; no selling without partner underwriting; contract has delay penalties but they do not fix the launch.

## Clarifying questions — and assumed answers

What exactly slips: quote API, policy issuance, or both? Is there a sandbox/stable subset? Can we use batch files or manual ops behind the scenes? Assumed: real-time quote API slips; partner can accept applications via secure file transfer (SFTP) with 4-hour turnaround and issue policies; sandbox quote API works but is rate-limited and not production-supported.

## Exhibit 1: options costed (hypothetical)

Launch economics: bank app 8M MAU; expected quote starts 120k/month, conversion to policy 9% = 10.8k policies/month, commission ₹1,800/policy = **₹19.4M/month** revenue at full launch. Marketing spend committed ₹15M. Delay cost: 10 weeks ≈ 2.5 months × ₹19.4M ≈ **₹48M** revenue deferred, plus bank-partner credibility.

| Option | Launch date | Revenue capture | Cost/risk |
| --- | --- | --- | --- |
| A. Delay full launch 10 weeks | +10 wks | 0 until launch | ₹48M deferred; marketing wasted; bank trust hit |
| B. Launch with file-based fulfilment | On date | ~55% (4-hr quote turnaround cuts conversion 9% → 5%) | Ops team 6 FTE ≈ ₹0.9M/mo; error handling |
| C. Launch "quote" on sandbox API | On date | ~85% until it breaks | Unsupported in prod; rate limits; compliance audit fail risk |
| D. Switch to second insurer | +4 wks integration | ~70% (worse commission ₹1,400, narrower cover) | Dual integration cost; partner conflict |

Option B maths: policies = 120k × 5% = 6,000/month × ₹1,800 = **₹10.8M/month** during the 10-week gap vs ₹0 for delay — recovering ~₹27M of the ₹48M. User experience: "Your quote will arrive within 4 hours" — honest, set expectation, SMS/WhatsApp delivery of quote, in-app status tracker. Conversion hit is real but bounded; users who wait 4 hours are high-intent, assumed policy persistency actually better.

Option C is the trap: sandbox in production is how you get inaccurate quotes (rate tables stale), no SLA, and an audit finding. Reject explicitly, however tempting the demo looks.

## Step-by-step plan

1. **This week:** written confirmation from partner on file-transfer SLA (4-hour turnaround, error codes, reconciliation file daily). Contract amendment: delay penalties converted into service credits and a hard API date with weekly joint stand-ups and a named partner engineering lead.
2. **Build the shim (3 weeks):** application form in-app → encrypted file to partner → quote returned → presented in app with validity window. Idempotency keys per application; status states (submitted, quoted, expired, issued) visible to user and support. Manual ops console for exceptions; 6 FTE ops for the gap period, redeployed after API launch.
3. **Honest marketing adjustment:** launch messaging changes from "instant quotes" to "quotes in hours, inside your banking app". Bank partner briefed with the recovery maths before they hear it elsewhere.
4. **Parallel track:** evaluate second insurer as permanent dual-supplier (Option D as strategy, not rescue): integration after launch, commission negotiation from a position of live volume.
5. **API launch gate:** when partner API arrives, shadow-mode comparison (API quote vs file quote on same inputs) for 2 weeks; cut over only at ≥99.5% match. The shim becomes the fallback path permanently — partner outages will happen again.

## Recommendation

Launch on date with file-based fulfilment and honest messaging (Option B), convert penalties into credits and a hard date, and build the shim as a permanent fallback. Recover ~₹27M of ₹48M at risk and keep the bank's trust.

## Diagram

```text
[Partner API slips 10 weeks] launch date + bank trust at stake
      |
      +-- A delay: -Rs48M deferred (reject)
      +-- B file-based fulfilment: 4-hr quotes, ~55% capture (ship)
      +-- C sandbox in prod: compliance fail (reject)
      +-- D switch insurer: +4 wks, commission -22% (parallel track)
      |
      v
[Build secure file shim in 3 weeks] + honest 'quotes in hours' marketing
      |
      v
[API launch gate when partner ready] -> recover ~Rs27M of Rs48M
```

## Two alternates, and when each wins

| Option | Maths | Wins when |
| --- | --- | --- |
| Delay launch (A) | −₹48M deferred, zero ops complexity | Product is unusable without real-time (e.g. payments); here 4-hour quotes still serve the need |
| Switch insurer now (D) | +4 wks, commission −22% permanently | Partner delay signals deeper unreliability and second insurer terms are close |

## Scaling

Partner-dependency is a scaling risk class: every critical partner needs a fallback path (file, queue, second supplier) and contractual SLAs with teeth. The shim pattern — asynchronous fulfilment behind a synchronous-looking UI with honest status — generalises to any partner API. Track partner SLA adherence as a product metric, reviewed monthly.

## Traps

- Sandbox APIs in production.
- Announcing "instant" when fulfilment is hours; mis-selling risk in insurance is regulatory, not just reputational.
- Waiting silently hoping the partner recovers; weekly joint stand-ups with written dates.
- Building the shim as throwaway; it is the permanent fallback.

## Follow-ups, with answers

**Partner slips again at week 8.** Trigger dual-supplier integration immediately (Option D) and invoke penalty clauses; file-based launch means users are unaffected while we switch.

**Bank partner demands instant quotes as promised.** Show conversion maths: 4-hour honest quotes capture ₹10.8M/month vs delay zero; offer co-branded communication explaining the phased rollout. Credibility comes from early honesty.

**Ops errors in file handling misquote a customer.** Quotes carry validity and partner confirmation step before payment; no policy issues on an unconfirmed quote. Error budget: <0.5% applications needing manual fix, monitored daily.

**Why not build our own quote engine from partner rate tables?** Rate tables change and underwriting rules are the partner's liability; stale-table quotes create mis-selling exposure. Revisit only with contractual rate-table guarantees.

## Deep dive — sensitivity, failure drills and operating plan

Option B's case depends on one behavioural number: conversion when the quote takes four hours instead of arriving instantly. The plan assumes $5\%$ against $9\%$ instant, on 120k quote starts a month at ₹1,800 commission. Stress it both ways. If four hours feels like abandonment and conversion falls to $3\%$, policies are $120{,}000 \times 0.03 = 3{,}600$ a month and revenue is $3{,}600 \times ₹1{,}800 = ₹6.48\text{M}$ a month. If the bank's in-app tracker and WhatsApp delivery keep intent warm and conversion reaches $7\%$, policies are 8,400 and revenue is ₹15.12M a month, close to the ₹19.4M full-launch figure. The real contest is B against switching insurer (Option D): D starts four weeks late, then earns $10{,}800 \times ₹1{,}400 = ₹15.12\text{M}$ a month, so over the ten-week window it operates about 1.5 months and collects roughly ₹22.7M, while B collects for 2.5 months minus ₹0.9M monthly ops cost. Setting them equal, with $c$ as B's conversion rate:

$$2.5 \times (120{,}000 \times c \times ₹1{,}800 - ₹0.9\text{M}) = ₹22.7\text{M} \;\Rightarrow\; c \approx 4.6\%$$

**Break-even: if file-based conversion falls below about 4.6%, switching to the second insurer wins within the delay window; above it, launching on files wins.** The assumed $5\%$ sits uncomfortably close to that line, which argues for measuring conversion in the first two weeks and keeping D warm. Turnaround is the lever: if the partner's file SLA slips from four to eight hours and conversion drops to a hypothetical $3.5\%$, revenue falls to ₹7.56M a month and D should trigger immediately.

### Pre-mortem

Failure one: files arrive but error codes are ambiguous, so 8% of applications stall silently and users see "processing" for days. Detection: applications older than eight hours without a quote above $2\%$ of daily volume, or manual-fix rate above the $0.5\%$ error budget. Mitigation: daily reconciliation file becomes hourly, ops console escalates by age, and affected users get a proactive status message with a named callback. Failure two: quote validity expires before users act, because a four-hour quote plus a day of deliberation outlives the partner's rate window. Detection: expired-quote rate above $15\%$ of quotes issued. Fix: negotiate a 72-hour validity window in the contract amendment and add one-tap re-quote. Failure three: the bank's front-line staff, briefed on "instant," keep promising instant quotes. Detection: complaint tags mentioning "instant" above 100 a week, or mystery-shopping failures. Rollback step: joint communication reset with the bank, updated scripts, and launch messaging pulled from any channel still saying instant.

### 30-60-90

**Days 0–30 (PM, Eng lead, Legal):** signed file-transfer SLA with error-code dictionary, shim built with idempotency keys and status states, honest "quotes in hours" marketing approved by compliance. Gate: end-to-end test files reconcile at $100\%$ for five consecutive days. **Days 31–60 (Ops, Data, PM):** launch, six-FTE exception desk, daily conversion and turnaround reporting against the $4.6\%$ break-even. Gate: conversion at or above $5\%$ and 95th-percentile turnaround under four hours, else trigger insurer D. **Days 61–90 (Eng lead, PM):** partner API shadow-mode comparison on live inputs, cutover only at $\geq 99.5\%$ quote match; shim retained as fallback. Gate: two weeks of shadow parity and a rehearsed fallback drill.

Quote-start volume is the quieter sensitivity. The 120k monthly starts assume the bank promotes the launch inside its app as planned; if placement slips and starts fall to 80k, Option B at $5\%$ conversion yields $80{,}000 \times 0.05 \times ₹1{,}800 = ₹7.2\text{M}$ a month, and the break-even against switching rises because ops cost is fixed while revenue scales down. That makes bank placement — banner position, push permission, branch referral — a contractual deliverable to confirm this week, not a marketing detail to discover after launch.

### Sources

- [IRDAI — Insurance Regulatory and Development Authority of India, official regulator site](https://irdai.gov.in/)
- [Reserve Bank of India — official site of the banking regulator](https://www.rbi.org.in/)

## Rubric

Options costed incl. delay cost 30 · shim design with honesty/compliance 30 · partner management 20 · alternates 20.

## Closing (60–90 seconds)

"Delaying costs about ₹48M in deferred revenue and the bank's confidence. The partner can still underwrite via secure files with a four-hour turnaround, so we launch on the announced date with honest 'quotes in hours' messaging, capture roughly ₹27M of the at-risk revenue, and staff a small ops team for exceptions. What we will not do is run their sandbox API in production and call it instant. The file shim stays as a permanent fallback, penalties become service credits with a hard API date, and we start dual-supplier work from live volume instead of desperation."
