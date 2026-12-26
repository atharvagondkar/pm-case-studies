---
title: Cloud marketplace GTM: listing, private offers and co-sell across AWS, Azure, GCP
group: Enterprise & Cloud Deployment
order: 52
---
# Cloud marketplace GTM: listing, private offers and co-sell across AWS, Azure, GCP

> All figures below are hypothetical teaching data, invented for this case.

## Prompt, objective, constraints

Your B2B SaaS ($18M ARR, enterprise-leaning) is not listed on cloud marketplaces. Customers ask to buy through AWS/Azure/GCP marketplaces to burn down cloud commitments. Decide the marketplace GTM: which clouds, public listing vs private offers, co-sell investment. Objective: marketplace-sourced or marketplace-transacted revenue ≥25% of new ARR in 18 months without margin collapse. Constraints: marketplace fees 3–5% (assumed range); small partnerships team (2 people); product deploys on all three clouds already.

## Clarifying questions — and assumed answers

Where do customers hold commitments? Are deals marketplace-sourced (discovery) or marketplace-transacted (procurement route for deals we sourced)? What do cloud sellers need to co-sell? Assumed: 55% of enterprise customers on AWS, 30% Azure, 15% GCP; most value is transacted (commit burn-down), discovery is minor for our category.

## Exhibit 1: marketplace economics (hypothetical)

New ARR target next 12 months: $7M, of which enterprise (>$100k) = $4.5M across ~30 deals.

| Line | Direct sale | Via marketplace private offer |
| --- | ---: | ---: |
| Average enterprise deal | $150k | $150k |
| Marketplace fee (3% assumed) | — | −$4.5k |
| Sales cycle | 6.5 months | 5.0 months (procurement pre-approved) |
| Discount given | 18% avg | 12% avg (commit burn-down value) |
| Win rate | 24% | 31% (budget already committed) |
| Net revenue per deal | $123k | $150k×0.88×0.97 = $128k |

Private-offer maths: despite the 3% fee, lower discounting makes net revenue per deal higher, and win rate +7pts on 30-deal pipeline ≈ +2 deals ≈ **+$256k net ARR**, plus cycle shortening pulls revenue forward a quarter. Public listing (self-serve) assumed to generate small deals: 200 trials → 25 subs × $12k = $300k ARR at 5% fee — useful funnel, not the main event.

Co-sell: cloud sellers register deals (ACE/partner portals) and bring account access. Assumed: 10 co-sell-sourced enterprise opportunities/year at 20% win rate × $150k = **$300k ARR**, cost = 1 partnerships FTE (~$180k loaded) plus seller enablement. Net positive year one, compounding as relationships mature. Requirement: listings live, competency/certification badges, and a product that actually runs on that cloud — sellers check.

Sequencing by customer commitment gravity: AWS first (55%), Azure second (30%, plus Microsoft co-sell machinery is strong), GCP third (15%). Listing effort each: ~6 weeks engineering/compliance (billing integration, metering, security review) + ongoing. Doing all three at once with 2 partnerships staff dilutes co-sell quality; sequence quarterly.

## Step-by-step plan

**Quarter 1 — AWS:** public listing (SaaS subscription + private offers), integrate metering/billing, train AEs: every enterprise deal gets a "buy via AWS?" check at procurement stage. Target: 40% of AWS-committed customers transact via marketplace.
**Quarter 2 — Azure:** listing + co-sell registration discipline; align with Microsoft sellers on 15 target accounts.
**Quarter 3 — GCP:** listing; lighter co-sell.
**Ongoing:** private-offer playbook (custom pricing, EULA, multi-year with commit drawdown schedule); marketplace fee treated as cost of sales, never passed visibly to customer; comp-neutral for AEs (same commission direct or marketplace) or AEs will steer deals away.

Metrics: % enterprise ARR transacted via marketplace, win rate and discount by route, co-sell sourced pipeline, fee % of revenue (guardrail <1.2% blended).

## Recommendation

List on all three sequentially, lead with private offers for enterprise commit burn-down, invest one FTE in co-sell, keep AE comp neutral. Marketplace is a procurement and distribution channel, not a pricing discount.

## Diagram

```text
[Enterprise deals: direct net $123k] vs [private offer net ~$128k]
      |
      v
[Q1 AWS listing + private offers + ACE co-sell]      (55% of customers)
      |
      v
[Q2 Azure + MPO + co-sell]                          (30%)
      |
      v
[Q3 GCP + private offers + Partner Advantage]       (15%)
      |
      v
[Commit burn-down is the value; public listing is the funnel]
      |
      v
[Target: >=25% of new ARR marketplace-transacted in 18 months]
```

## Two alternates, and when each wins

| Option | Maths | Wins when |
| --- | --- | --- |
| AWS only, skip Azure/GCP | Saves ~12 weeks effort; abandons 45% of committed customers' preferred route | Customer base is >80% one cloud |
| Public-listing-led, self-serve focus | $300k ARR funnel; enterprise commit value unaddressed | Product is PLG with small ACV and no enterprise sales motion |

## Scaling

At $100M ARR, marketplace operations (private-offer approvals, metering disputes, multi-currency) need dedicated ops. Co-sell scales via cloud-seller incentives: our deals must help sellers hit their cloud-consumption targets — position product usage as driving their cloud spend. Watch fee changes and listing-policy shifts per cloud; keep direct contracting as fallback always.

## Deployment — AWS / Google Cloud / Azure

| Motion | AWS | Google Cloud | Azure |
| --- | --- | --- | --- |
| Listing | AWS Marketplace SaaS | Google Cloud Marketplace | Microsoft commercial marketplace |
| Private deals | Private offers | Private offers | Private offers / MPO |
| Co-sell | ACE pipeline | Partner Advantage | Co-sell / IP co-sell |
| Commit burn-down | EDP drawdown | Commit drawdown | MACC drawdown |

## Traps

- AE comp penalising marketplace deals; reps quietly kill the channel.
- Passing marketplace fee to customers as line item; kills the commit value story.
- Listing without co-sell registration discipline; sellers cannot help deals they cannot see.
- Launching all three clouds simultaneously with a 2-person team.

## Follow-ups, with answers

**Customer wants marketplace purchase but demands direct-sale discount too.** Trade: commit-burn-down value is worth points of discount; hold discount at 12% and show procurement the total economics. If they insist, fee comes out of discount, not margin.

**Cloud seller asks what is in it for them.** Our workload drives consumption on their cloud; registered co-sell deals count toward their targets. Bring account intelligence, not just asks.

**Marketplace fee rises to 5%.** Private-offer maths still holds while discount saving is 6pts; renegotiate via volume tiers, shift mix to the cheaper cloud where customer commits allow.

**Security review for listing stalls.** Start reviews quarter-ahead; reuse SOC 2 evidence across clouds. Sequence listing work before co-sell promises.

## Rubric

Private-offer economics vs direct 35 · sequencing by commitment gravity 20 · co-sell and comp neutrality 25 · alternates 20.

## Closing (60–90 seconds)

"Enterprise customers hold cloud commitments they must burn down; buying through marketplace turns our deal into pre-approved spend. At a 3% fee, private offers still net more per deal than direct because discounting falls from 18 to 12%, win rate rises seven points, and cycles shorten by six weeks. So list AWS first, Azure second, GCP third, lead with private offers, fund one co-sell FTE, and keep AE commission identical by route. The target is a quarter of new ARR transacted through marketplaces within eighteen months — as a procurement advantage, not a discount channel."
