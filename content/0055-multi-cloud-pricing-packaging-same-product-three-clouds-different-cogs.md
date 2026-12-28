---
title: Multi-cloud pricing & packaging: same product, three clouds, different COGS
group: Enterprise & Cloud Deployment
order: 55
---
# Multi-cloud pricing & packaging: same product, three clouds, different COGS

> All figures below are hypothetical teaching data, invented for this case.

## Prompt, objective, constraints

Your product runs on AWS, Azure and GCP (customer-cloud and your SaaS cells). COGS differ by cloud: GPU availability/pricing, egress, managed-service costs, committed-use discounts. Customers expect one price list. Design pricing and packaging. Objective: blended gross margin ≥72%, no cloud segment below 60%, price list customers can understand. Constraints: enterprise contracts promise price parity clauses in some cases; marketplace listings on all three clouds; engineering cannot optimise for every cloud's quirks.

## Clarifying questions — and assumed answers

How large are COGS differences per workload? Which cost drivers dominate: compute, GPU inference, egress, storage? Where do we hold commitments? Assumed: GPU inference is ~43% of blended COGS at representative usage (weighted GPU $1,495 of $3,455); we hold AWS and Azure commitments, GCP is on-demand.

## Exhibit 1: COGS per customer per month by cloud (hypothetical)

Representative enterprise customer: $10,000/month list price, standard usage.

| Cost line | AWS | Azure | GCP |
| --- | ---: | ---: | ---: |
| Compute (committed discounts applied) | $950 | $1,050 | $1,250 |
| GPU inference | $1,450 | $1,700 | $1,300 |
| Storage + database | $320 | $340 | $300 |
| Egress / networking | $180 | $260 | $150 |
| Support allocation | $400 | $400 | $400 |
| **Total COGS** | **$3,300** | **$3,750** | **$3,400** |
| **Gross margin at $10k price** | **67%** | **62.5%** | **66%** |

Customer mix assumed: AWS 50%, Azure 30%, GCP 20% → blended COGS = 0.5×3,300 + 0.3×3,750 + 0.2×3,400 = 1,650 + 1,125 + 680 = **$3,455**, margin 65.5% — below the 72% objective. The gap is not only cloud choice; list price was set when inference was cheaper. Options: raise price, cut COGS, or differentiate packaging so heavy inference is metered.

Sensitivity: a heavy-inference customer uses 3x GPU: AWS COGS $6,200 (margin 38%), Azure $7,150 (28.5%), GCP $6,000 (40%). Flat pricing with uncapped inference is the real margin killer; cloud variance ($450 max–min across clouds) is second-order vs usage variance (+$2,900 COGS on AWS for the heavy customer). Packaging must meter the driver that varies most.

## Step-by-step pricing design

**1. One list price, usage-metered inference.** Platform fee $7,000/month (includes baseline usage: 100k inference units) + $0.045/unit overage. Representative customer uses 130k units → pays $7,000 + 30k×$0.045 = $8,350… that is below today's $10k; calibrate: platform $8,500 including 100k units, overage $0.05/unit → representative pays $10,000 (unchanged), heavy customer (300k units) pays $8,500 + 200k×$0.05 = **$18,500** vs COGS ~$6,200 → margin 66%. Light customer (60k units) pays $8,500 vs COGS ~$2,500 (non-GPU $1,850 + GPU scaled 60/130 × $1,450 ≈ $670) → ~71% margin. Margin by usage tier stabilises; cloud variance remains but bounded.

**2. Cloud-neutral list, cloud-aware discounts.** Keep one price list (parity clauses satisfied, marketplace listings consistent). Manage cloud COGS internally: shift our SaaS cells' inference to cheapest GPU cloud per region (GCP in this exhibit), negotiate Azure commitment to close its $450 gap (committed GPU reservations assumed −25% on inference → Azure COGS $3,325, margin 66.75%). For customer-cloud deployments, customer pays their own cloud bill — our price is licence/support, COGS is support plus deployment ops (assumed ~$400 + ~$400 = ~$800), margin ~90% at the licence price below; price customer-cloud licence at $8,000 to reflect customer-borne infra while keeping our margin.

**3. Egress guardrails.** Cap included egress; overage at cost-plus. Azure egress $260 vs GCP $150 is small per customer but scales with data-heavy tenants; metering prevents tail losses.

**4. Annual price/COGS review clause.** Contracts include annual adjustment tied to a published inference-cost index, capped at ±5%. Protects against GPU price spikes without surprise repricing.

Resulting blended margin: usage-metered pricing lifts heavy-customer margin from ~35% (mix-weighted) to ~66%; the Azure commitment cuts representative blended SaaS COGS to ~$3,328 (0.5×$3,300 + 0.3×$3,325 + 0.2×$3,400), a 66.7% margin at $10,000 — metering alone does not reach 72%. The 72% objective needs the customer-cloud mix: at an assumed 70% SaaS / 30% customer-cloud mix, average revenue is 0.7×$10,000 + 0.3×$8,000 = $9,400 and average COGS is 0.7×$3,328 + 0.3×$800 ≈ $2,570, for a ~72.7% blended margin. No cloud segment falls below 62.5% at representative usage even before the Azure commitment.

## Recommendation

One cloud-neutral price list; meter inference (the variance driver); fix Azure COGS via commitments rather than surcharging Azure customers; price customer-cloud as licence since customers carry infra. Review COGS by cloud quarterly; adjust overage unit price annually within contract caps.

## Diagram

```text
Hypothetical representative customer, $/month at $10,000 list price
  COGS:  AWS $3,300 (67%)   Azure $3,750 (62.5%)   GCP $3,400 (66%)
         cloud spread = $450  <<  heavy-usage uplift = +$2,900 (AWS)
                                  |
                                  v
              One cloud-neutral price list (parity-safe)
              Platform $8,500 incl. 100k inference units
              + $0.05/unit overage + capped included egress
                    /             |              \
                   v              v               v
             Light 60k units  Standard 130k   Heavy 300k units
             pays $8,500      pays $10,000    pays $18,500
             COGS ~$2,500     COGS ~$3,300    COGS ~$6,200 (AWS)
             margin ~71%      margin ~67%     margin ~66%
                                  |
        Internal COGS fixes, no cloud surcharge: Azure GPU commitment
        (-25% inference -> COGS $3,325); route SaaS inference to
        cheapest GPU cloud where residency allows
                                  |
        Customer-cloud branch: $8,000 licence, customer pays infra,
        our COGS ~$800 -> ~90% margin; 30% mix lifts blend to ~73%
```

## Two alternates, and when each wins

| Option | Maths | Wins when |
| --- | --- | --- |
| Cloud-specific price lists (Azure +4.5%) | Recovers $450/customer on Azure (4.5% of $10,000); parity clauses breached, marketplace confusion, sales friction | COGS gap exceeds 15% and contracts allow differentiation |
| Flat price, absorb variance | Margin 65.5% blended, heavy users at 30% — adverse selection as heavy users self-select in | Usage variance is small and inference cost is falling fast |

## Scaling

At 10x customers, commitment management per cloud becomes a treasury function: reserved GPU capacity, spot/preemptible for batch inference, model distillation to cut unit cost. Pricing telemetry (margin by customer × cloud × usage tier) must be automated; quarterly manual COGS reviews will miss tail customers. Marketplace fees differ by cloud too — fold into segment margin reporting.

## Deployment — AWS / Google Cloud / Azure

| Lever | AWS | Google Cloud | Azure |
| --- | --- | --- | --- |
| GPU inference | Bedrock / EC2 GPU, Savings Plans | Vertex AI / GKE GPU, committed use | Azure OpenAI / ND-series, reservations |
| Egress control | CloudFront / AWS PrivateLink | Cloud CDN / PSC | Front Door / Private Link |
| Cost visibility | Cost Explorer / CUR | Billing export BigQuery | Cost Management exports |

## Traps

- Surcharging one cloud's customers for our commitment gaps.
- Flat pricing with uncapped inference; heavy users find you.
- Price parity promises made by sales without COGS review.
- Optimising cloud COGS while ignoring usage-tier margin, the bigger variance.

## Follow-ups, with answers

**Enterprise customer demands flat price, uncapped usage.** Price the risk: flat at $16k (heavy-usage expected value + risk premium) or capped fair-use with overage. Uncapped at $10k is a margin option written for free; decline politely with maths.

**GPU prices spike 40% on one cloud.** Shift SaaS inference routing to other clouds where residency allows; annual index clause passes through capped adjustment at renewal; customer-cloud customers bear their own cloud bill by design.

**Why not steer all customers to cheapest cloud?** Customers choose cloud for their own commitments and residency; steering against that loses deals worth far more than $450/month COGS variance.

**Marketplace fees differ by cloud — pass through?** No: treat as channel cost in segment margin; customer sees one price. Revisit if fee gap exceeds 2 points sustained.

## Deep dive — sensitivity, failure drills and operating plan

The blended $72\%$ margin target depends less on cloud choice than on two mixes: usage tiers and the customer-cloud share. Start with the latter. With SaaS revenue of \$10,000 and COGS of \$3,328 after the Azure commitment, and customer-cloud licence revenue of \$8,000 against roughly \$800 COGS, let $m$ be the customer-cloud share. Margin reaches $72\%$ when COGS equals $28\%$ of revenue:

$$3{,}328 - 2{,}528m = 0.28 \times (10{,}000 - 2{,}000m) \;\Rightarrow\; m \approx 26.8\%$$

**Break-even: at least about 27% of customers must be on customer-cloud licences for the blend to hit 72% at current prices; below that share, either list price rises or the target is missed.** The assumed $30\%$ mix clears it narrowly. Now stress cloud COGS. If Azure GPU prices rise $40\%$ before the commitment lands, Azure inference goes from \$1,700 to \$2,380, COGS reaches \$4,430, and margin at \$10,000 falls to $55.7\%$ — below the $60\%$ floor for any segment, which would force routing SaaS inference elsewhere or accelerating the reservation. In the other direction, a $20\%$ committed-use saving on GCP compute plus GPU ($\$1{,}250 + \$1{,}300 = \$2{,}550$) cuts GCP COGS to about \$2,890 and lifts its margin to $71.1\%$, making GCP the natural home for SaaS inference where residency allows. Heavy users remain the tail risk: at 300k units they pay \$18,500 against roughly \$6,200 AWS COGS, a $66\%$ margin; reaching $72\%$ on that tier alone would need revenue of $\$6{,}200 / 0.28 \approx \$22{,}143$, i.e. overage near \$0.068 per unit instead of \$0.05.

### Failure drills

Drill one: customers game the 100k included units by splitting workloads across tenants or batching inference into one account. Detection: tenants clustering just under 100k units with shared billing entities, or unit consumption per active user diverging by more than $30\%$ between similar customers. Mitigation: fair-use terms per legal entity and anomaly review before invoicing, not after. Drill two: metering disputes — customers' own counts differ from ours and enterprise invoices stall. Detection: metering-related invoice queries above $2\%$ of enterprise accounts in a month. Response: publish unit definitions, expose near-real-time usage dashboards, and credit disputed overage while the meter is audited; trust in the meter is the pricing model. Drill three: egress overage, capped in the design, becomes the new tail as data-heavy tenants export results at scale, especially on Azure at \$260 baseline. Detection: any customer egress cost above $10\%$ of their revenue. Mitigation: cost-plus egress overage enforced, private-connectivity options offered, and export batching defaults changed.

### 30-60-90

**Days 0–30 (PM, Finance, Data):** margin reporting by customer, cloud and usage tier automated; parity-clause inventory across enterprise contracts. Gate: every enterprise customer has a computed margin, no spreadsheet estimates. **Days 31–60 (PM, Sales lead, Legal):** metered pricing packaged with usage dashboard and annual index clause capped at $\pm 5\%$; Azure GPU commitment negotiated. Gate: Azure representative COGS at or below \$3,325 and no segment below $60\%$ margin. **Days 61–90 (Eng lead, PM, Finance):** inference routing to cheapest GPU cloud where residency allows, egress caps enforced, customer-cloud licence motion pushed toward the $27\%$ mix threshold. Gate: blended margin trending to $72\%$ on signed mix, with heavy-tier margin at or above $65\%$.

Marketplace fees, treated elsewhere as a channel cost, belong in this sensitivity set as well. If one cloud's marketplace fee is two points higher than another's, that is \$200 a month on a \$10,000 customer — nearly half the \$450 COGS spread between AWS and Azure. Segment margin reporting that ignores fees will misrank clouds and could steer SaaS inference routing or co-sell effort toward the apparently cheaper cloud that is actually dearer once the transaction route is priced in.

### Sources

- [AWS Cost Explorer — official AWS cost and usage analysis tool](https://aws.amazon.com/aws-cost-management/aws-cost-explorer)
- [Azure Cost Management — official Microsoft cost management product page](https://azure.microsoft.com/en-us/products/cost-management)

## Rubric

COGS exhibit by cloud 30 · usage-variance insight and metering design 35 · commitment/internal fixes vs surcharges 20 · alternates 15.

## Closing (60–90 seconds)

"Cloud COGS vary by about $450 a customer a month, but heavy usage adds $2,900 of COGS on AWS alone — flat pricing with uncapped inference is the real margin leak, taking heavy customers to 30% margin. So: one cloud-neutral price list, platform fee with metered inference overage, Azure's gap closed by GPU commitments rather than surcharging Azure customers, and customer-cloud priced as licence because the customer carries the infra bill. With an assumed 30% customer-cloud mix that restores blended margin to roughly 73% with no cloud segment below 62.5% at representative usage, and customers keep the single understandable price list they asked for."
