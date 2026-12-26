---
title: Enterprise asks vs SMB roadmap
group: PM Cases
order: 42
---
# Enterprise asks vs SMB roadmap

> All figures below are hypothetical teaching data, invented for this case.

## Prompt, objective, constraints

Your B2B SaaS serves 20,000 SMB customers and 120 enterprise accounts. Enterprise asks (custom SSO, audit logs, dedicated environments, bespoke integrations) consume the roadmap; SMB churn is creeping up from neglect. Decide the roadmap allocation. Objective: ARR growth with gross margin ≥78% and no segment's churn rising. Constraints: 4 squads; enterprise contracts include roadmap commitments already made; SMB acquisition is self-serve and cheap.

## Clarifying questions — and assumed answers

ARR and margin by segment? Which enterprise asks are deal-blockers vs nice-to-have? What drives SMB churn? Assumed: enterprise = 47% of ARR ($28M of $60M); SMB churn driven by onboarding failure and missing basics (bulk import, templates), not enterprise features.

## Exhibit 1: segment economics (hypothetical)

| Segment | Customers | ARR | ARR/customer | Gross margin | Logo churn/yr | Support cost/customer/yr |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| SMB | 20,000 | $18M | $900 | 82% | 24% | $60 |
| Mid-market | 1,500 | $14M | $9,300 | 80% | 12% | $700 |
| Enterprise | 120 | $28M | $233,000 | 68% | 6% | $18,000 |

Total ARR $60M. Enterprise margin is 14 points below SMB because of dedicated environments, custom work and support. Top-10 enterprise accounts = $9M ARR (15% of company) — concentration risk. SMB: 24% churn on 20,000 logos = 4,800 lost/year; acquiring replacements at assumed $180 CAC = $864k/year just to stand still. Cutting SMB churn 24% → 19% retains 1,000 logos ≈ $900k ARR and saves ~$180k CAC annually, compounding.

Enterprise ask backlog: 34 items, estimated 90 engineer-weeks. Classified: 8 are platform-grade (audit logs, granular roles, data residency, API rate-limit tiers) benefiting all segments; 26 are single-customer bespoke (custom integration, unique workflow) benefiting one account each. Bespoke items average 3 eng-weeks to build plus ~20% annual maintenance — 26 items ≈ 78 eng-weeks build, ~16 eng-weeks/year forever. That maintenance tail is the hidden roadmap tax.

## Step-by-step allocation

Capacity: 4 squads × 13 weeks × 5 engineers × 80% usable ≈ **208 eng-weeks/quarter**.

- **Platform squad (52 wks):** the 8 platform-grade enterprise asks. Audit logs and roles also unlock mid-market deals; residency unlocks EU SMB. Value: unblocks an assumed $4M enterprise pipeline and $1.5M mid-market.
- **SMB squad (52 wks):** onboarding revamp, templates, bulk import. Target churn 24% → 19% over 2 quarters: +$900k retained ARR/year, plus activation lift (trial-to-paid 18% → 23% on 8,000 trials/quarter = +400 customers/quarter ≈ +$360k ARR/quarter cohort).
- **Core product squad (52 wks):** shared workflow improvements both segments use; the anti-fork squad.
- **Enterprise squad (52 wks):** bespoke asks — but gated: customer pays professional-services fees covering build + 2 years maintenance, or commits to multi-year term with uplift. Price bespoke at $2,500/eng-week fully loaded: a 3-week ask = $7,500 fee or equivalent contract value. Assumed half the askers decline when priced — revealing which asks were real.

Expected outcome: enterprise ARR growth protected (pipeline unblocked, churn held 6%), SMB churn down 5 points, margin recovers as bespoke work is paid or refused. Roadmap share by segment: enterprise-specific ~25% (one squad, gated), platform/shared 50%, SMB 25% — against enterprise being 47% of ARR, justified because platform work serves enterprise too.

## Recommendation

Fund platform-grade enterprise needs generously, price bespoke work, and ring-fence one squad for SMB basics. Publish the classification criteria so sales can set expectations before signing commitments. Review concentration quarterly: no single account's asks may exceed 10% of quarterly capacity.

## Diagram

```text
[ARR: SMB $18M / mid $14M / enterprise $28M = $60M total]
      |
      +-- Platform squad: 8 platform-grade enterprise asks
      +-- SMB squad: onboarding + basics (churn 24% -> 19%)
      +-- Core squad: shared product
      +-- Enterprise squad: gated, bespoke priced at $2,500/eng-week
      |
      v
[Enterprise 47% of ARR, ~25% of roadmap] -> margin + churn both improve
```

## Two alternates, and when each wins

| Option | Maths | Wins when |
| --- | --- | --- |
| Enterprise-first (3 squads) | Protects $28M ARR short-term; SMB churn 24% → 28% modelled, margin → 74% | Enterprise pipeline is the only growth path and SMB CAC has exploded |
| SMB-only, freeze enterprise asks | Enterprise churn 6% → 15% modelled = −$2.5M ARR/yr, top-10 concentration detonates | Enterprise asks are truly bespoke with no platform value and contracts allow refusal |

## Scaling

At 500 enterprise accounts, bespoke gating must become productised tiers (Enterprise Plus with residency, dedicated tenancy as priced SKUs) rather than negotiated one-offs. SMB at 200k customers needs onboarding automation, not humans. The platform squad's output (roles, audit, APIs) is what lets both segments scale without forking the codebase — forking is the failure mode to refuse at every size.

## Traps

- Counting enterprise ARR without its margin and maintenance tail.
- Letting sales commit bespoke work free in contracts, then discovering it in the roadmap.
- Averaging churn across segments; SMB logo churn and enterprise revenue churn are different animals.
- Building enterprise features SMB users then trip over (complexity tax on onboarding).

## Follow-ups, with answers

**Top account threatens to churn without a bespoke integration.** Price it: build cost 4 eng-weeks ≈ $10k fee or 2-year term at +10%. If they refuse both, the ask was worth less than $10k to them — do not spend $10k of roadmap on it. Escalate with the maths, not adjectives.

**Sales says gating kills deals.** Gating kills unpriced commitments. Platform-grade asks (the real deal-blockers) are funded first; show win-rate data by ask type.

**SMB churn is 24% — is SMB even worth it?** LTV: $900 ARR × 82% margin ÷ 24% churn ≈ $3,075 gross-profit LTV vs $180 CAC. Extremely worth it; churn reduction is the cheapest growth available.

**When does enterprise deserve 2 squads?** When platform-grade backlog exceeds a quarter and pipeline at risk exceeds $8M — measured, not lobbied.

## Rubric

Segment exhibit with margin/concentration 25 · platform vs bespoke classification 25 · gated allocation maths 30 · alternates 10 · scaling/fork refusal 10.

## Closing (60–90 seconds)

"Enterprise is 47% of ARR at 68% margin; SMB is 20,000 customers at 82% margin churning 24% for want of basics. The mistake is treating all enterprise asks alike: eight are platform-grade and unlock every segment, twenty-six are bespoke with a maintenance tail. So one squad builds the platform asks, one fixes SMB onboarding, one serves the shared core, and bespoke work gets priced — half of it will evaporate when it costs money, which tells us what it was worth. That protects enterprise revenue, cuts SMB churn five points, and stops the roadmap being auctioned account by account."
