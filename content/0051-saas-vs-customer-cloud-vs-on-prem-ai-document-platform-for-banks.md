---
title: SaaS vs customer-cloud vs on-prem: AI document platform for banks
group: Enterprise & Cloud Deployment
order: 51
---
# SaaS vs customer-cloud vs on-prem: AI document platform for banks

> All figures below are hypothetical teaching data, invented for this case.

## Prompt, objective, constraints

You sell an AI document-processing platform (KYC docs, loan files, statements) to banks. Prospects ask for three deployment modes: your SaaS, their cloud account (customer-cloud / BYOC), or on-premises. Decide what to offer and how to price it. Objective: win bank deals without fragmenting the product into three codebases; gross margin ≥70% blended. Constraints: bank regulators require data-residency, audit and exit plans; sales cycles already run 9–14 months; your team is 40 engineers.

## Clarifying questions — and assumed answers

Which banks demand which mode, and is it regulation or preference? Document volumes and sensitivity? Who operates the system in each mode? Assumed: tier-1 banks demand customer-cloud or on-prem for core documents; mid-tier banks accept SaaS with residency guarantees; volumes 2–20M documents/year per bank.

## Exhibit 1: deployment modes compared (hypothetical, per bank per year)

| Dimension | SaaS (our cloud) | Customer-cloud (their AWS/Azure/GCP) | On-prem |
| --- | ---: | ---: | ---: |
| Typical deal size | $600k ARR | $900k ARR | $1.2M licence + $300k support |
| Our COGS | $150k (infra+support) | $220k (support, remote ops) | $380k (field engineers, version sprawl) |
| Gross margin | 75% | 76% | ~75% yr1 (licence-flattered); support alone loses money |
| Sales cycle | 7 months | 11 months | 14 months |
| Release cadence | Weekly | Monthly (customer-approved windows) | Quarterly, 3 versions live |
| Data leaves bank | Yes (residency-pinned) | No | No |
| Our operational control | Full | Shared (their IAM/network) | Minimal |

Pipeline reality (assumed): 30 qualified bank prospects — 12 accept SaaS, 13 require customer-cloud, 5 insist on-prem. SaaS-only strategy addresses 40% of pipeline: expected wins at 25% close rate = 3 banks × $600k = $1.8M ARR. Adding customer-cloud: 13 × 25% ≈ 3.25 banks × $900k ≈ $2.9M additional ARR at similar margin. On-prem: 5 × 20% = 1 bank, $1.5M first-year revenue at ~75% margin only because the licence flatters year one — recurring support ($300k) does not cover COGS ($380k) — and it consumes ~6 engineers permanently (15% of team) for version support and on-site work.

Engineering cost of modes: one containerised codebase with deployment adapters. SaaS = our Kubernetes. Customer-cloud = same containers deployed via Terraform/Helm into bank account, control plane phones home for licensing/telemetry (metadata only, no document data). On-prem = same containers on bank Kubernetes/OpenShift, air-gapped update bundles. Build cost: customer-cloud adapter ~2 engineers × 2 quarters; on-prem air-gap tooling ~3 engineers × 3 quarters plus ongoing. The codebase stays one; the operational surface triples.

## Recommendation: step-by-step

**Offer SaaS + customer-cloud as standard; on-prem only as priced exception.**
- SaaS for mid-tier and non-core document types; residency-pinned regions, customer-managed encryption keys, audit log export to bank SIEM.
- Customer-cloud as the tier-1 wedge: data never leaves bank account; we operate via scoped cross-account roles with bank-approved change windows; price at 1.5x SaaS to reflect support load and longer cycle. Deployment parity across AWS (EKS), Azure (AKS), GCP (GKE) via Helm + Terraform modules; model serving inside bank account (Bedrock/Azure OpenAI/Vertex endpoints in their tenant where policy requires, or self-hosted models on their GPU nodes).
- On-prem: quote honestly — licence + support at margin-covering price ($1.2M + $450k support), quarterly releases, customer operates. If they balk, customer-cloud usually satisfies the underlying concern (data control) at lower cost to both. Expected on-prem takers after honest pricing: 1–2, which the team can absorb.
- Contractual: exit plan (data export formats, model-output logs), audit rights, sub-processor list, breach notification 24h. These clauses close bank deals as much as features do.

Blended outcome: addressable pipeline 100%, expected ARR year 2 ≈ $1.8M + $2.9M + ~$1.5M ≈ $6.2M at ~75% blended margin in year one, falling as on-prem support renews below cost unless repriced, vs SaaS-only $1.8M at 75%. Margin points traded for 3.4x revenue — correct trade at this stage.

## Diagram

```text
[One containerised codebase] -> three deployment adapters
      |                    |                       |
      v                    v                       v
[SaaS: our cloud     [Customer-cloud:        [On-prem: bank
 residency-pinned,    bank AWS/Azure/GCP,     Kubernetes,
 weekly releases]     data stays, monthly]    quarterly, exception]
      |
      v
[Control plane: licence/telemetry metadata only, no document data]
      |
      v
[Price on-prem honestly] -> most banks choose customer-cloud
```

## Two alternates, and when each wins

| Option | Maths | Wins when |
| --- | --- | --- |
| SaaS-only, refuse other modes | $1.8M ARR expected, 75% margin, fastest roadmap | Target segment is mid-tier/neobanks and tier-1 is a later phase |
| All modes equal priority | On-prem consumes 15% of engineering; release cadence fragments | On-prem demand is majority (e.g. defence/public sector) and priced accordingly |

## Scaling

At 50 banks, customer-cloud operations need automation: fleet management across accounts, staged rollouts with bank approval gates, drift detection. Version sprawl is the scaling tax — contractually cap supported versions (current + 1) and price extended support. Model updates in customer-cloud need validation packs banks can run against their own document sets before approving promotion.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | Google Cloud | Azure |
| --- | --- | --- | --- |
| Customer-cloud runtime | EKS in bank account | GKE in bank project | AKS in bank subscription |
| Model endpoint | Bedrock (bank account) | Vertex AI (bank project) | Azure OpenAI (bank tenant) |
| Keys | KMS customer-managed | Cloud KMS | Key Vault Managed HSM |
| Audit export | CloudTrail + S3 to bank SIEM | Cloud Audit Logs | Azure Monitor / Sentinel |

## Traps

- Three codebases by accident: adapters yes, forks no.
- Pricing on-prem like SaaS and eating field-engineer costs.
- Telemetry from customer-cloud that includes document content — metadata only, contractually.
- Promising weekly releases into change-controlled bank environments.

## Follow-ups, with answers

**Bank demands on-prem at SaaS price.** Show the COGS table; offer customer-cloud meeting the data-control need at 1.5x, or on-prem at honest price. Discounting on-prem to SaaS price destroys margin and sets precedent for every renewal.

**Regulator asks who can access documents in customer-cloud.** Bank IAM controls access; our operators use just-in-time scoped roles, all actions logged to bank SIEM. Data plane never leaves their account — that sentence closes audits.

**Model quality updates need bank validation each time.** Ship validation pack with golden document set and accuracy report; bank approves promotion in their window. Monthly cadence is the compromise.

**Exit plan if we are acquired/fail.** Source-code escrow for on-prem/customer-cloud, data export in open formats, 12-month run-off support clause. Banks ask; having the answer wins deals.

## Deep dive — sensitivity, failure drills and operating plan

Customer-cloud is the swing decision, so vary its close rate. The pipeline holds 13 banks requiring it at \$900k ARR. At the assumed $25\%$ close rate that is about 3.25 banks and \$2.9M ARR. At $15\%$ — if bank security reviews stall — it is $13 \times 0.15 \approx 1.95$ banks and roughly \$1.76M ARR, still above SaaS-only's \$1.8M total when combined with mid-tier wins. At $35\%$, it is 4.55 banks and about \$4.1M ARR. Against this, the adapter build is two engineers for two quarters; at a hypothetical \$150k loaded cost per engineer-quarter, that is \$600k. Contribution per customer-cloud bank is $\$900\text{k} - \$220\text{k} = \$680\text{k}$ a year, so the build pays back with under one bank-year of contribution. The flip condition is therefore about close rate, not build cost:

$$13 \times p \times \$680\text{k} = \$600\text{k} \;\Rightarrow\; p \approx 6.8\%$$

**Break-even: customer-cloud is worth building if the close rate on those 13 banks exceeds roughly 7%; below that, stay SaaS-only and revisit.** On-prem has the opposite profile. Support repriced to \$450k against \$380k COGS leaves only $15.6\%$ margin on support, and if field costs rise to \$550k — one extra dedicated engineer per two banks — support loses \$100k per bank per year even at the honest price. Year-one licence flatters this: $(\$1.2\text{M} + \$450\text{k} - \$380\text{k}) / \$1.65\text{M} \approx 77\%$ margin, which collapses at renewal. Any on-prem deal must therefore carry support-price indexation and a version cap, or the second year quietly eats the first.

### Failure drills

Drill one: a bank's change window slips repeatedly, leaving customer-cloud tenants two versions behind and a security patch unapplied. Detection: any tenant more than one version behind for over 45 days, or patch age above 30 days. Mitigation: contractual right to apply security patches outside windows, priced extended support beyond current-plus-one versions. Drill two: telemetry from customer-cloud accidentally includes document metadata that a bank auditor classifies as content. Detection: egress inspection or audit finding; treat any confirmed content in telemetry as Sev-1. Rollback: disable phone-home entirely for that tenant, disclose per contract within 24 hours, and ship a metadata allowlist with tests. Drill three: model updates degrade accuracy on a bank's specific document mix, and the bank blocks promotion, freezing them on an old model. Detection: validation-pack accuracy drop above one point on the bank's golden set. Mitigation: per-bank promotion gates with rollback to the prior model version, never a forced upgrade.

### 30-60-90

**Days 0–30 (PM, Eng lead, Legal):** deployment-mode decision documented, on-prem exception pricing and version cap approved, exit-plan and audit clauses templated. Gate: sales can quote all three modes from one price sheet with COGS-backed margins. **Days 31–60 (Eng lead, Security, PM):** customer-cloud adapter on one cloud first (EKS, Helm, Terraform), metadata-only telemetry with allowlist tests, validation pack for model promotion. Gate: a design-partner bank deploys in its account with data-plane egress verified at zero. **Days 61–90 (Ops, PM, Sales lead):** second cloud adapter, fleet drift detection, support runbooks per mode. Gate: blended gross margin on signed deals at or above $70\%$ and no on-prem deal signed below the \$450k support floor without executive sign-off.

Document volume is a further sensitivity inside each mode. At 20M documents a year, a SaaS bank's inference and storage COGS could double the \$150k assumed, cutting margin from $75\%$ toward $50\%$ unless pricing has a per-document tier; at 2M documents, the same fixed support allocation makes customer-cloud look expensive relative to deal size. Mode pricing therefore needs a volume band, not a single ARR number, and the \$600k/\$900k/\$1.2M ladder should be quoted at a stated document volume with overage beyond it.

### Sources

- [AWS Compliance Programs — official overview of AWS compliance and audit resources](https://aws.amazon.com/compliance/)
- [Microsoft Azure compliance documentation — official compliance offerings for Azure](https://learn.microsoft.com/en-us/azure/compliance/)

## Rubric

Mode economics exhibit 30 · SaaS+BYOC standard, on-prem exception 30 · one-codebase architecture 20 · alternates 20.

## Closing (60–90 seconds)

"SaaS-only addresses 40% of our bank pipeline. Customer-cloud — our containers in the bank's AWS, Azure or GCP account, data never leaving their boundary — unlocks the tier-1 segment at 1.5 times SaaS price and similar margin. On-prem we offer only at honest prices that cover field-engineer costs, which usually steers banks to customer-cloud anyway. One codebase, three deployment adapters, metadata-only telemetry. That takes expected ARR from $1.8M to about $6M at roughly 75% blended margin in year one, instead of protecting 75% margin on a third of the market."
