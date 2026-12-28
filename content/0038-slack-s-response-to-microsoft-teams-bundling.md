---
title: Slack's response to Microsoft Teams bundling
group: PM Cases
order: 38
---
# Slack's response to Microsoft Teams bundling

> All figures below are hypothetical teaching data, invented for this case.

## Prompt, objective, constraints

Microsoft bundles Teams into Microsoft 365; for many IT departments Teams is "free". Slack charges per seat. Decide Slack's response. Objective: hold enterprise win rate and NRR above 115% in target segments over 2 years. Constraints: cannot out-bundle Microsoft; sales cycle is bottom-up (teams adopt, IT ratifies); Salesforce ownership gives CRM distribution but not an OS.

## Clarifying questions — and assumed answers

Where do we lose: price, IT standardisation, or product gaps? Which segments still pay gladly? What does churn look like when a customer adopts M365 E5? Assumed: losses concentrate in IT-led standardisation deals; product-led and engineering-heavy companies retain at 95%+ logo rate; "good enough + free" is the stated reason in 60% of losses.

## Exhibit 1: segment economics (hypothetical)

| Segment | Accounts | Seats/acct | Price/seat/mo | ARR | Logo churn/yr | Win rate vs Teams |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| SMB (<200 emp) | 60,000 | 25 | $8.75 | $158M | 18% | 55% |
| Mid-market | 8,000 | 220 | $12.50 | $264M | 9% | 45% |
| Enterprise eng/product-led | 900 | 2,500 | $15 | $405M | 4% | 62% |
| Enterprise IT-led | 600 | 3,000 | $15 | $324M | 11% | 28% |

Total ARR ≈ $1.15B. The exhibit reframes the problem: IT-led enterprise is 28% of ARR with the worst win rate and rising churn; eng/product-led enterprise is the fortress. A uniform price cut defends the wrong segment at the expense of the right one: cutting price 30% across the board costs ~$345M ARR to contest deals where the opponent's price is zero and the decision-maker is IT standardisation, not user love.

## Step-by-step strategy

**1. Segment the fight.** In eng/product-led accounts, sell depth: huddles, canvas, workflow automation, Slack Connect with external partners, and AI search over channel history. Assumed willingness-to-pay evidence: these accounts expand seats 18%/year. Invest roadmap here; target NRR 120%.

**2. Make Teams coexistence a feature, not a defeat.** Many enterprises will run both. Build first-class interoperability: calendar, files, and meeting links that work across both; Slack Connect channels that include Teams-only partners via email bridge. If IT standardises on Teams for company-wide comms but engineering keeps Slack, that is a retained $405M segment, not a loss. Modelled: if ~$117M of IT-led ARR is genuinely at risk in a year and coexistence positioning saves 30% of it, that is 0.3 × $117M ≈ **$35M ARR/year** defended.

**3. Price where price is the issue: SMB.** SMB churn 18% with Teams free in M365 Business. Introduce a $5.99 "Slack Essentials" tier (90-day history, no Connect) to hold the funnel: if it retains 8,000 SMB accounts that would churn, retained ARR = 8,000 × 25 × $5.99 × 12 ≈ **$14.4M**, and those accounts are tomorrow's mid-market. Cannibalisation: 10% of SMB downgrades from $8.75 → cost 6,000 × 25 × $2.76 × 12 ≈ $5M. Net positive, funnel protected.

**4. Salesforce distribution.** Bundle Slack into Salesforce enterprise agreements as the collaboration layer for CRM workflows (deal rooms, service swarms). Attach rate target 15% of top-2,000 Salesforce accounts: 300 accounts × 800 seats × $13 × 12 ≈ **$37M ARR** incremental, sold on workflow value Teams cannot replicate inside CRM.

**5. AI differentiation with receipts.** AI search/summaries priced as add-on $10/seat for enterprise: if 20% of enterprise seats attach, 0.2 × (900×2,500 + 600×3,000) × $10 × 12 ≈ **$97M ARR**. Cost: inference ~$2.50/seat/mo at assumed usage — margin-accretive and, crucially, a line item IT compares on capability, not bundle inclusion.

## Recommendation

Do not match free. Defend eng/product-led enterprise with depth and AI, coexist where IT standardises, hold SMB with an essentials tier, and use Salesforce CRM workflows as the distribution wedge Microsoft cannot copy. Metrics: win rate by segment (not blended), NRR in fortress segment, coexistence seat retention, AI attach rate.

## Diagram

```text
[Segment the fight: SMB / mid / enterprise product-led / IT-led]
      |
      +-- fortress (eng/product): deepen workflow + AI add-on
      +-- IT-led: Teams coexistence, sell the carve-out
      +-- SMB: $5.99 Essentials where price binds
      +-- Salesforce distribution: CRM workflow attach
      |
      v
[No uniform price war vs a $0 bundle] -> defend $405M core + ~$134M new
```

## Two alternates, and when each wins

| Option | Maths | Wins when |
| --- | --- | --- |
| Price war: $5/seat enterprise | ARR −$480M at current seats; Teams still $0 marginal | Never against a bundle; only if Microsoft unbundles Teams under regulatory pressure and price becomes the axis |
| Consumer/prosumer pivot (communities) | Huge top-of-funnel, monetisation ~$2/user/yr assumed | Enterprise fortress falls — a fallback, not a strategy |

Note the regulatory wildcard: if EU/US action forces Teams unbundling with a real standalone price, the calculus flips and aggressive enterprise pricing becomes right. Keep a priced-and-ready playbook for that scenario; do not bet the company on it.

## Scaling

At 10x seats, search and AI inference over channel history dominate COGS; tier AI by usage. Slack Connect external channels scale network effects but also abuse/spam surface — trust tooling must scale ahead of growth. Enterprise compliance (retention, e-discovery, data residency) is table stakes that SMB tiers must not dilute.

## Traps

- Blended win rate hiding segment collapse.
- Discounting to IT-led accounts whose decision is standardisation, not price.
- Feature-matching Teams (video, telephony) instead of deepening workflow differentiation.
- Treating coexistence as failure and forcing all-or-nothing deals that end as nothing.

## Follow-ups, with answers

**CIO says "we already pay for Teams" — your pitch?** "Keep Teams for company-wide comms. Your engineering and product orgs live in Slack and expand 18% a year; forcing migration costs you their velocity and Connect network. Price the migration honestly — retraining, lost history, partner channels — against $15/seat." Sell the carve-out.

**Why not free tier expansion to match?** Free already exists as the funnel; expanding limits raises COGS without changing IT standardisation decisions. Essentials at $5.99 monetises the segment price actually binds.

**Microsoft copies AI features.** They will. Differentiation is AI over your workflow graph (channels, Connect, CRM objects), not generic summarisation. Ship where the data is unique.

**What metric triggers a strategy rethink?** Fortress-segment logo churn above 7% or win rate below 50% for two quarters — that means product depth stopped mattering.

## Deep dive — sensitivity, failure drills and operating plan

Each lever in the response should be stress-tested on its own adoption assumption, because they fail independently. The AI add-on is the largest: enterprise seats total $900 \times 2{,}500 + 600 \times 3{,}000 = 4.05$ million, so 20% attach at USD 10 a seat yields about USD 97M ARR. At 10% attach that halves to roughly USD 49M; at 30% it reaches about USD 146M. Inference cost is the paired risk — at USD 2.50 per seat the add-on is margin-accretive, but if heavy summarisation users push cost toward USD 6, the 20%-attach case still contributes, while a flat price with uncapped usage invites the heaviest users to self-select in. Usage-tiered pricing is therefore not a refinement; it protects the lever.

Essentials is smaller and more fragile. Retaining 8,000 SMB accounts at $25 \times 5.99 \times 12 \approx 1{,}797$ USD each gives USD 14.4M against USD 5M of downgrade cannibalisation. If only 4,000 accounts are retained, retained ARR is USD 7.2M and net gain shrinks to about USD 2.2M. Break-even retention is $5{,}000{,}000 / 1{,}797 \approx 2{,}800$ accounts: below that, Essentials is simply a discount to SMBs who were staying anyway, and the tier should be withdrawn or repriced. Coexistence positioning has the widest range: saving 15% of the USD 117M at-risk IT-led ARR defends about USD 18M, saving 50% defends USD 59M, and the difference is sales execution in carve-out deals, not product. Salesforce attach at half the 15% target still adds roughly USD 19M. The strategy as a whole flips only on the fortress metric the case names — eng/product-led logo churn above 7% or win rate below 50% for two quarters — because every lever assumes that segment's 18% seat expansion continues.

$$ \text{AI ARR} = 4.05\text{M seats} \times \text{attach rate} \times 10 \times 12, \qquad \text{Essentials break-even} \approx \frac{5.0\text{M}}{25 \times 5.99 \times 12} \approx 2{,}800 \text{ accounts} $$

**Pre-mortem.** (1) *Coexistence becomes a waiting room:* IT-led accounts keep Slack for engineering but seat counts shrink 10% a year as new hires default to Teams; detection is seat retention inside coexistence accounts, mitigation is Slack Connect external channels and workflow automation that make the carve-out load-bearing, plus multi-year carve-out pricing. (2) *AI answers leak across channels:* summaries surface content from private channels to non-members, an enterprise trust-ending defect; trigger is any confirmed permission-boundary incident, response is immediate feature-flag rollback for affected workspaces and an audit before re-enable. (3) *Essentials trains downgrading:* mid-market accounts split workspaces to qualify for USD 5.99 pricing, cannibalisation exceeds the modelled USD 5M by half; gate Essentials by company size and history limits, and grandfather only existing SMBs if abuse appears.

**30-60-90.** Days 0–30 (PM + Data): segment-level win/loss and churn reporting replacing blended win rate, baseline seat expansion in fortress accounts; gate is a dashboard sales leadership actually reviews weekly. Days 31–60 (Eng lead + Design): AI search add-on beta with permission-boundary tests, Essentials tier behind size gates; gates are AI attach intent above 15% of beta seats and zero permission incidents. Days 61–90 (Sales + PM + Salesforce partnerships): coexistence carve-out playbook in fifty IT-led accounts and CRM deal-room attach pilot; gates are carve-out retention offers accepted in at least a third of targeted accounts and Essentials retention tracking above the 2,800-account break-even pace.

Mid-market is the segment this plan deliberately under-serves, and it should be watched as the canary. At 8,000 accounts, 220 seats and 9% churn, mid-market ARR of USD 264M is large enough that a two-point churn rise costs roughly USD 6M of ARR a year, yet small enough that neither Essentials pricing nor enterprise AI attach is designed for it. If mid-market win rate against Teams falls under 40%, a mid-tier bundle with Connect included is the next lever, funded from AI add-on margin rather than discounting the fortress.

### Sources

- [Slack — plans and pricing](https://slack.com/pricing)
- [Microsoft Teams — official product page](https://www.microsoft.com/en-ie/microsoft-teams/)

## Rubric

Segment exhibit 25 · refusal of price war with maths 20 · coexistence + Salesforce + AI levers quantified 30 · alternates incl. regulatory wildcard 15 · metrics 10.

## Closing (60–90 seconds)

"You cannot out-free a bundle. IT-led enterprise is where we lose, and discounting there burns $345M of ARR to fight a zero price. The fortress is engineering and product-led companies expanding 18% a year. So: deepen workflow and AI there, coexist gracefully where IT standardises on Teams, hold SMB with a $5.99 tier, and sell Slack inside Salesforce deal workflows Microsoft cannot replicate. That defends the $405M core, adds roughly $130M of AI and CRM-led ARR, and keeps a playbook ready if regulators ever unbundle Teams."
