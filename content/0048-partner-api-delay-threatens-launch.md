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

## Rubric

Options costed incl. delay cost 30 · shim design with honesty/compliance 30 · partner management 20 · alternates 20.

## Closing (60–90 seconds)

"Delaying costs about ₹48M in deferred revenue and the bank's confidence. The partner can still underwrite via secure files with a four-hour turnaround, so we launch on the announced date with honest 'quotes in hours' messaging, capture roughly ₹27M of the at-risk revenue, and staff a small ops team for exceptions. What we will not do is run their sandbox API in production and call it instant. The file shim stays as a permanent fallback, penalties become service credits with a hard API date, and we start dual-supplier work from live volume instead of desperation."
