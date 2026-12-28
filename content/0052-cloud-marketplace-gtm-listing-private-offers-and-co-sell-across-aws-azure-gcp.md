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

## Deep dive — sensitivity, failure drills and operating plan

Private offers win on two numbers: the marketplace fee and the discount saving. The base case nets $\$150\text{k} \times 0.88 \times 0.97 \approx \$128\text{k}$ per enterprise deal against \$123k direct. Vary the fee first. At $5\%$, net is $\$150\text{k} \times 0.88 \times 0.95 = \$125.4\text{k}$, still ahead. At $8\%$, net falls to $\$121.4\text{k}$, behind direct. The fee at which the channel stops paying, holding the 12% discount, is:

$$\$150\text{k} \times 0.88 \times (1-f) = \$123\text{k} \;\Rightarrow\; f \approx 6.8\%$$

**Break-even: if marketplace fees rise above about 6.8% without a matching discount saving, private offers destroy value per deal and should be used only where commit burn-down is the customer's hard requirement.** Now vary the discount saving at the $3\%$ fee. If customers extract a 15% discount through marketplace instead of 12% — only three points saved versus direct's 18% — net is $\$150\text{k} \times 0.85 \times 0.97 \approx \$123.7\text{k}$, barely ahead. At a 16% discount, net is about \$122.2k and the route loses. Solving, the discount must stay below roughly $15.5\%$, i.e. at least 2.5 points of saving must survive negotiation. Win rate is the third lever: the assumed $+7$ points on 30 deals adds about two deals and \$256k net ARR; if win rate only improves by two points, that falls to roughly \$73k, and the co-sell FTE at \$180k loaded needs the sourced-pipeline term (\$300k ARR at ten opportunities and $20\%$ win rate) to carry the case.

### Failure drills

Failure one: AEs steer deals direct despite comp neutrality, because private offers add procurement steps they do not control. Detection: marketplace share of enterprise deals below $20\%$ in AWS-committed accounts after two quarters, or offer-creation cycle time above ten business days. Mitigation: partnerships team creates offers on the AE's behalf and cycle time becomes a tracked SLA. Failure two: a customer demands both commit burn-down and the full 18% direct discount, collapsing the discount saving below the 2.5-point floor. Detection: average private-offer discount drifting above $15\%$. Response: trade multi-year term or expansion commitments for discount, and walk the deal back to direct contracting if the floor breaks. Failure three: co-sell registrations are filed but cloud sellers never engage because the product does not drive consumption on their cloud. Detection: registered opportunities with no seller touch within 30 days above $50\%$. Mitigation: reposition around consumption attach, bring account intelligence to fewer, better-chosen accounts, and cut the target list.

### 30-60-90

**Days 0–30 (Partnerships lead, PM, Legal):** AWS listing and private-offer playbook, AE comp neutrality confirmed in writing, "buy via AWS?" check added to procurement stage. Gate: first private offer issued end-to-end in under ten business days. **Days 31–60 (Partnerships, Sales lead, Data):** ACE co-sell registration discipline, discount and win-rate reporting by route. Gate: average private-offer discount at or below $13\%$ and fee drag under $1.2\%$ of revenue. **Days 61–90 (Eng lead, Partnerships, PM):** Azure listing preparation and security review started a quarter ahead, fifteen target accounts aligned with Microsoft sellers. Gate: at least $25\%$ of enterprise ARR in AWS-committed accounts transacted via marketplace, on the path to $25\%$ of new ARR in 18 months.

Cycle shortening deserves a number too, because it is easy to hand-wave. Pulling a \$128k net deal forward by 1.5 months at a hypothetical $12\%$ annual cost of capital is worth only about \$1.9k in present value — trivial beside the discount and win-rate effects. Its real value is forecast reliability and quarter-end attainment, not economics. That ordering matters in the room: defend private offers on discount saved and deals won, and treat faster procurement as a supporting benefit rather than the headline justification.

### Sources

- [AWS Marketplace — official marketplace for buying and selling software on AWS](https://aws.amazon.com/marketplace/)
- [Google Cloud Marketplace — official marketplace for Google Cloud solutions](https://cloud.google.com/marketplace)

## Rubric

Private-offer economics vs direct 35 · sequencing by commitment gravity 20 · co-sell and comp neutrality 25 · alternates 20.

## Closing (60–90 seconds)

"Enterprise customers hold cloud commitments they must burn down; buying through marketplace turns our deal into pre-approved spend. At a 3% fee, private offers still net more per deal than direct because discounting falls from 18 to 12%, win rate rises seven points, and cycles shorten by six weeks. So list AWS first, Azure second, GCP third, lead with private offers, fund one co-sell FTE, and keep AE commission identical by route. The target is a quarter of new ARR transacted through marketplaces within eighteen months — as a procurement advantage, not a discount channel."
