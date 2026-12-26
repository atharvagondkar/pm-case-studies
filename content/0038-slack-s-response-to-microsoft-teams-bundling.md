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

## Rubric

Segment exhibit 25 · refusal of price war with maths 20 · coexistence + Salesforce + AI levers quantified 30 · alternates incl. regulatory wildcard 15 · metrics 10.

## Closing (60–90 seconds)

"You cannot out-free a bundle. IT-led enterprise is where we lose, and discounting there burns $345M of ARR to fight a zero price. The fortress is engineering and product-led companies expanding 18% a year. So: deepen workflow and AI there, coexist gracefully where IT standardises on Teams, hold SMB with a $5.99 tier, and sell Slack inside Salesforce deal workflows Microsoft cannot replicate. That defends the $405M core, adds roughly $130M of AI and CRM-led ARR, and keeps a playbook ready if regulators ever unbundle Teams."
