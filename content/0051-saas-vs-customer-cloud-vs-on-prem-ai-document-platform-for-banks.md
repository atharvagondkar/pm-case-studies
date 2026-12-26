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

## Rubric

Mode economics exhibit 30 · SaaS+BYOC standard, on-prem exception 30 · one-codebase architecture 20 · alternates 20.

## Closing (60–90 seconds)

"SaaS-only addresses 40% of our bank pipeline. Customer-cloud — our containers in the bank's AWS, Azure or GCP account, data never leaving their boundary — unlocks the tier-1 segment at 1.5 times SaaS price and similar margin. On-prem we offer only at honest prices that cover field-engineer costs, which usually steers banks to customer-cloud anyway. One codebase, three deployment adapters, metadata-only telemetry. That takes expected ARR from $1.8M to about $6M at roughly 75% blended margin in year one, instead of protecting 75% margin on a third of the market."
