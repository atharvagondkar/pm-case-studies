---
title: Migrate legacy on-prem customers to your cloud product without churn
group: Enterprise & Cloud Deployment
order: 53
---
# Migrate legacy on-prem customers to your cloud product without churn

> All figures below are hypothetical teaching data, invented for this case.

## Prompt, objective, constraints

You have 400 on-premises enterprise customers on a legacy product; the cloud version is where investment goes. Legacy maintenance ends in 30 months. Migrate customers without churn. Objective: ≥85% of legacy ARR migrated by month 30, logo churn during migration ≤5%/year. Constraints: customers have customisations and integrations; some are regulated and cannot use multi-tenant SaaS; migration effort competes with new-feature work.

## Clarifying questions — and assumed answers

How customised is each customer, really? What blocks cloud: regulation, features, or inertia? What does dual-running cost us? Assumed: 60% are lightly customised, 25% heavily, 15% regulated (need customer-cloud single-tenant); legacy support costs $4.2M/year and rising 12%/year as skills scarce.

## Exhibit 1: customer cohorts (hypothetical)

| Cohort | Customers | ARR | Avg ARR | Migration effort/customer | Churn risk if forced |
| --- | ---: | ---: | ---: | ---: | --- |
| Light customisation | 240 | $21.6M | $90k | 2 weeks | 4% |
| Heavy customisation | 100 | $16.0M | $160k | 10 weeks | 12% |
| Regulated / single-tenant | 60 | $12.0M | $200k | 6 weeks (customer-cloud) | 8% |
| **Total** | **400** | **$49.6M** | — | — | — |

Forced-migration maths: churn at stated risks = 240×4% + 100×12% + 60×8% ≈ 26 logos, ARR lost ≈ 9.6×90k + 12×160k + 4.8×200k ≈ **$3.7M ARR** — plus reference damage. Incentivised phased migration targeting half those churn rates saves ~$1.9M ARR, justifying migration subsidies up to that level.

Migration capacity: services team 20 consultants; light cohort 240 × 2 wks = 480 consultant-weeks; heavy 100 × 10 = 1,000; regulated 60 × 6 = 360. Total 1,840 weeks ≈ 35 consultant-years — impossible in 30 months with 20 consultants (50 consultant-years gross, minus BAU). Automation is mandatory: config-migration tooling, data-migration pipelines, integration re-pointing. Target: light cohort self-serve with tooling (effort → 0.5 wk/customer = 120 wks), heavy cohort tooling-assisted (10 → 6 wks = 600 wks), regulated (6 → 4 wks = 240 wks). Total ~960 wks ≈ 18.5 consultant-years over 2.5 years ≈ 7–8 consultants dedicated. Feasible.

## Step-by-step migration programme

**Phase 1 (months 0–9): light cohort + tooling.** Build migration toolkit first (data, config, user/role mapping, validation reports). Offer: free migration, price lock 2 years at current ARR +5%, cloud-only features as carrot. Target 180 of 240 migrated. Early wins become references.
**Phase 2 (months 6–20): heavy cohort.** Customisation audit per customer: assumed 40% of customisations are obsolete or now standard features — retire them with customer sign-off. Remaining customisations rebuilt as extensions on cloud APIs, not core forks. Migration credits: up to 20% of first-year cloud ARR as services credit for customers signing by month 15. Dual-run period 60 days with parallel validation; cutover on customer's quiet weekend.
**Phase 3 (months 12–30): regulated cohort to customer-cloud** (single-tenant in their AWS/Azure/GCP account). Longer security reviews; start paperwork month 6. Price at 1.4x legacy ARR reflecting single-tenant costs; most regulated customers accept when data-control story is clear.
**Legacy sunset discipline:** maintenance price rises 15%/year from month 18 for non-migrated (announced month 0 — no surprises); security patches continue to month 30; after that, extended support at 2x price, which funds the tail honestly instead of pretending it is free.

ARR bridge: migrate 85% of $49.6M = $42.2M retained, plus cloud expansion (assumed +12% from new modules) ≈ $47.2M; of the remaining ~$7.4M base ARR, churn/loss ~$3.0M and ~$4.4M stays on extended support (base ARR, before the 2x premium pricing). Compare do-nothing: legacy ARR decays as competitors pick off customers, support cost rises 12%/year, product investment splits across two codebases indefinitely.

## Recommendation

Cohort-phased migration with tooling investment first, price locks and credits as carrots, announced legacy price rises as the stick, customer-cloud for regulated customers. Gate phases on migrated ARR and churn, not customer count alone.

## Diagram

```text
Hypothetical cohorts (400 logos, $49.6M ARR) -> forced churn ~$3.7M ARR
  Light 240 / $21.6M --+
  Heavy 100 / $16.0M --+--> Migration toolkit first
  Regulated 60 / $12.0M-+    data + config + roles + validation
                                  |
        +-------------------------+-------------------------+
        v                         v                         v
 Phase 1 mo 0-9            Phase 2 mo 6-20           Phase 3 mo 12-30
 Light self-serve          Heavy: audit customs,     Regulated: single-
 0.5 wk/customer           rebuild as extensions     tenant customer-cloud
 price lock +5%, 2 yrs     6 wk/customer, credits    4 wk/customer, 1.4x ARR
        +-------------------------+-------------------------+
                                  v
        Effort 1,840 -> 960 consultant-weeks (~7-8 consultants)
        Target: >=85% ARR migrated, churn ~half forced rate
        Non-migrated: +15%/yr from mo 18, then 2x extended support
```

## Two alternates, and when each wins

| Option | Maths | Wins when |
| --- | --- | --- |
| Hard deadline: migrate in 12 months or lose support | Churn modelled 15%+ logos, ~$7.4M ARR lost (15% of $49.6M), legal exposure on contracts | Legacy platform has unfixable security risk |
| Support legacy indefinitely | $4.2M/yr support rising 12%/yr; roadmap split; cloud ARR growth starved | Legacy customers are majority of profit and cloud product is immature |

## Scaling

Migration tooling is the scaling asset: each cohort's automation cuts the next cohort's effort. Reference customers per industry vertical unlock regulated peers. At 2,000 customers, partner-led migration (SIs certified on toolkit) becomes necessary; build partner programme in phase 2.

## Deployment — AWS / Google Cloud / Azure

| Need | AWS | Google Cloud | Azure |
| --- | --- | --- | --- |
| Regulated single-tenant | Customer AWS account, VPC isolation | Customer GCP project | Customer Azure subscription |
| Data migration | DMS / DataSync | Database Migration Service | Azure Migrate / Data Factory |
| Identity federation | IAM Identity Center / SAML | Cloud Identity / SAML | Entra ID / SAML |

## Traps

- Forcing heavy-customisation customers first; they churn and poison references.
- Migrating data without validating business processes end-to-end.
- Price shock at migration; lock pricing before asking for effort.
- Announcing sunset without tooling or credits — a threat without a path.

## Follow-ups, with answers

**Customer refuses, demands legacy forever.** Extended support at 2x price with security patches only; no new features. Price the tail honestly and let economics decide; some will pay, funding their own support.

**Customisation cannot be replicated in cloud.** Audit whether it is used (telemetry often shows dead customisations). If truly needed, extension API or partner build; if impossible, customer stays on extended support — do not fork cloud core for one account.

**Migration project overruns for a flagship customer.** Dual-run extension at our cost if our tooling caused it; executive sponsor joint steering weekly. Flagship reference value exceeds overrun cost.

**Sales keeps selling legacy to new customers.** Stop: legacy closed to new logos from month 0, comp only on cloud. Every new legacy sale is tomorrow's migration problem.

## Deep dive — sensitivity, failure drills and operating plan

Two assumptions carry this programme: tooling actually cuts migration effort, and incentives actually halve churn. Stress effort first. The tooling target is 960 consultant-weeks (light 120, heavy 600, regulated 240). If light-cohort self-serve stalls and effort is one week per customer instead of half a week, that cohort costs 240 weeks and the total rises to 1,080. If heavy-cohort tooling only gets effort from ten weeks to eight, that cohort costs 800 weeks and the total reaches 1,280. Capacity is the constraint: 20 consultants over 30 months is roughly 2,600 consultant-weeks gross, and if business-as-usual support consumes half, about 1,300 weeks are available. So:

$$\text{Required FTE} = \frac{960 \text{ weeks}}{2.5 \text{ years} \times 46 \text{ weeks/year}} \approx 8.3 \text{ consultants}$$

**Break-even: the plan fits if total effort stays under about 1,300 consultant-weeks with half the services team on BAU; the heavy-cohort scenario at 1,280 weeks is right at that ceiling, so any further slippage flips the answer to hiring, partner-led migration, or extending the timeline.** Now churn: forced migration loses about \$3.7M ARR; halving churn rates saves roughly \$1.9M ARR recurring. Migration credits of $20\%$ of first-year cloud ARR, if offered to all 100 heavy customers at \$160k average, cost $100 \times \$160\text{k} \times 0.20 = \$3.2\text{M}$ one-off — payback of about $3.2 / 1.9 \approx 1.7$ years from saved ARR alone. But if credits leak to the whole migrated base (\$42.2M ARR), they cost \$8.4M and payback stretches past four years, which is why credits must stay targeted at heavy and regulated cohorts signing early.

### Failure drills

Drill one: data migrates cleanly but business processes break — approvals, integrations or reports behave differently in cloud and the customer demands rollback mid-dual-run. Detection: parallel-validation mismatch rate above $1\%$ of transactions, or integration error rate above baseline for three days. Mitigation: extend dual-run at our cost where tooling caused it, cut over only on a quiet weekend with a rehearsed revert. Drill two: the announced 15% annual legacy price rise from month 18 triggers competitive evaluations instead of migrations among heavy customers. Detection: heavy-cohort churn signals — executive sponsor disengagement, RFP mentions — or migration signings below plan for two consecutive quarters. Response: pull credits forward for that cohort and pause the next price step for customers with a signed migration date. Drill three: regulated customers' security reviews for customer-cloud take nine months, not six, compressing Phase 3 against the month-30 deadline. Detection: review cycle time above 120 days for the first five regulated customers. Mitigation: start paperwork at month 6 as planned, reuse evidence packs across banks, and price extended support as the honest tail.

### 30-60-90

**Days 0–30 (PM, Eng lead, Sales lead):** legacy closed to new logos, sunset and price-rise schedule announced, customisation telemetry audit started. Gate: every customer has a named cohort and migration window. **Days 31–60 (Eng lead, Services lead, Data):** migration toolkit v1 — data, config, role mapping, validation reports — piloted on five light customers. Gate: pilot effort at or below 0.5 weeks per customer and validation mismatches under $1\%$. **Days 61–90 (Services, PM, Finance):** light-cohort offers with two-year price lock, reference customers recruited per vertical, regulated paperwork started. Gate: at least 40 light customers signed or migrated, churn in the migrated cohort under $2\%$, and effort tracking inside the 960-week budget.

The do-nothing comparator also moves over time, which strengthens the case each quarter. Legacy support at \$4.2M a year rising $12\%$ annually reaches about \$5.9M by year three, while the engineers who know the legacy codebase become scarcer and dearer. Every year of delay therefore raises both the cost of the tail and the eventual migration difficulty, because customisations keep accreting. Announcing the sunset now is partly about stopping that accretion: no new legacy customisations without executive approval, effective immediately.

### Sources

- [Azure Migrate — official Microsoft migration tooling page](https://azure.microsoft.com/products/azure-migrate)
- [AWS Migration Hub — official AWS migration tracking and tooling](https://aws.amazon.com/migration-hub/)

## Rubric

Cohort exhibit and churn maths 30 · capacity/tooling feasibility 25 · phased carrots-and-stick plan 30 · alternates 15.

## Closing (60–90 seconds)

"Four hundred legacy customers hold $49.6M of ARR, and forcing them would churn about $3.7M of it. The migration workload is 1,840 consultant-weeks raw, so tooling comes first — that cuts it to a feasible 960. Light customers migrate self-serve with a price lock, heavy customers get customisation audits and credits, regulated customers land in single-tenant customer-cloud, and legacy prices rise on an announced schedule. Target: 85% of ARR migrated in 30 months with churn held near half the forced-migration rate. Carrots, a path, and a deadline — in that order."
