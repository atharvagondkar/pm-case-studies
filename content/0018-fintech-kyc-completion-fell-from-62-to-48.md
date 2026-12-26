---
title: Fintech KYC completion fell from 62% to 48%
group: PM Cases
order: 18
---
# Fintech KYC completion fell from 62% to 48%

> All figures below are hypothetical teaching numbers, not internal data.

## Prompt, objective, constraints

Fintech KYC completion fell from 62% to 48%. Diagnose and recover it. Objective: restore completion without weakening compliance — every point of completion is acquired users, but a compliance failure can end the company. Constraints: regulator-mandated checks (identity, liveness, address), vendor APIs (OCR, PAN/Aadhaar verification, video KYC), and users on low-end phones with poor cameras and connectivity. Success: completion back above 60% with fraud and audit pass rates unchanged.

## Clarifying questions

- Definition: completion among starters, or among all signups? Which step defines "complete"?
- Onset: sudden cliff or gradual slide? Any vendor, policy, or app release change?
- Which step lost users: document upload, selfie/liveness, OTP, video call, or address proof?
- Segments: device tier, geography, language, new versus returning, channel of acquisition?
- Did fraud attempts or rejection rates change alongside completion?

## Structure

Funnel-step decomposition first, then segment by device/vendor/step, align onset with changes, and separate user abandonment from system rejection — they need opposite fixes.

## Model solution

**Sizing (hypothetical).** 500,000 KYC starters/month; 62% → 48% is 70,000 fewer verified users monthly. At a hypothetical ₹900 customer acquisition cost already spent and ₹2,400 first-year gross profit per verified user, lost value ≈ 70,000 × ₹2,400 = ₹16.8 crore in future profit per monthly cohort. That justifies urgent, careful work — and forbids "just approve everyone" shortcuts.

**Step decomposition.** Hypothetical funnel: document upload completion 92% → 90%, OCR success 95% → 93%, liveness pass 85% → 71%, video-KYC connect 84% → 81% (step products ≈ 62% → 48%). The liveness step explains most of the drop. Slice liveness failures: error codes (face not detected, multiple faces, timeout), device tier, lighting, app version, vendor model version. A vendor model update tightening thresholds, or a new app version breaking camera permissions on specific Android OEMs, are prime suspects. Check vendor change logs and your own release calendar against onset hour.

**Abandonment versus rejection.** If users abandon at liveness instructions, fix UX: vernacular guidance, example animation, lighting tips, retry without restarting the whole flow, and save-and-resume with a deep link. If the system rejects genuine users, fix thresholds with the vendor, add fallback paths (video KYC, assisted KYC at partner outlets), and review false-reject samples manually with compliance present. Never tune thresholds on completion alone; track fraud catch rate on the same cohort.

**Recovery design.** Progressive KYC where regulation permits: basic account with limits on partial verification, upgrade later — converts dead-end abandonment into a relationship. Pre-fill from DigiLocker/consent-based sources to cut typing. Real-time document quality checks (blur/glare detection on-device) before upload, so users fix photos instantly instead of failing server-side minutes later. Queue management for video KYC: show wait time, offer callback slots, staff to peak hours.

**Quantification of fix (hypothetical).** Restoring liveness pass from 71% to 83% (near baseline) on 500,000 starters, holding other steps constant, recovers roughly 500,000 × 0.90 × 0.93 × 0.12 × 0.81 ≈ 41,000 verified users/month — well over half the loss; the rest needs upload/OCR and video-connect improvements. Experiment: A/B new liveness guidance, primary metric step pass rate, guardrails fraud rate and manual-review overturn rate.

**Compliance partnership.** Bring compliance into diagnosis early; every threshold or fallback change needs their sign-off and audit trail. Document decisions for the regulator: what changed, why, and how fraud monitoring responded.

**Vendor and release discipline.** Contractually require advance notice of model/threshold changes, version identifiers on every verification response, and shadow-mode evaluation of new models against live traffic before enforcement. Your own releases touching camera, permissions, or upload paths pass a KYC funnel gate on low-end devices before full rollout. Maintain a labelled sample of genuine-user failures reviewed weekly with compliance, so false-reject patterns (skin tone, age, disability, lighting) are caught as fairness issues, not just conversion issues. Completion recovery that discriminates is not recovery.

## Diagram

```text
[500k KYC starters] -> upload -> OCR -> liveness -> video-KYC -> verified
     62% -> 48%          |        |         | 85%->71%      |
                         +--------+---- slice by device/vendor/error
      |
      +-- abandonment --> vernacular guidance, save-and-resume
      +-- false reject -> threshold review + fallback (video/assisted)
      |
      v
[Guardrail: fraud catch rate] -> compliance sign-off before tuning
```

## Alternate solutions

- **Outsource entire KYC to a vendor SDK:** wins on speed and vendor-tuned models; loses on control, per-verification cost at scale, and debugging visibility when completion drops.
- **Assisted/offline KYC network:** wins for low-digital-confidence users and high-value segments; loses on cost per verification and geographic coverage.

## Scaling and deployment

Document OCR, liveness, and video KYC as orchestrated services with vendor failover, queueing for agent-led video, and strict PII handling. Cloud: AWS (Rekognition-style face checks, Textract OCR, Connect for video queues, KMS encryption), Google Cloud (Vision/Document AI, Vertex AI), Azure (AI Vision, Document Intelligence, Communication Services). Data residency in-region, encryption at rest/in transit, retention per regulation, and access logging for every PII view. Vendor abstraction layer so a model change can be A/B tested, not blindly accepted.

## Traps

- Loosening thresholds to hit completion targets and importing fraud.
- Blaming users ("bad photos") when a vendor model or app version changed.
- Restarting the whole flow after one step fails.
- Ignoring low-end device cameras and poor lighting in test labs.
- Measuring completion without fraud and audit guardrails.

## Interview follow-ups

**Q: Vendor denies changing anything?** Compare error-code distributions and pass rates by vendor model version; your telemetry outranks their assurance. Contract for change notification.

**Q: Completion up, fraud up — trade?** Quantify both in rupees per cohort with compliance; usually fraud and regulatory risk dominate.

**Q: Users abandoning at address proof?** Offer DigiLocker/utility-bill options, explain why it is needed, allow resume later.

**Q: Prevent recurrence?** Step-level alerts by device/vendor, canary vendor model updates, and release gates on KYC funnel.

## Scoring rubric

Strong answers decompose by step, separate abandonment from rejection, protect compliance, and quantify recovered users. Weak answers propose removing KYC steps.

## 60–90 second closing

"A fall from 62% to 48% on a hypothetical 500,000 monthly starters is 70,000 verified users lost per cohort, so I would decompose the funnel before touching thresholds. If liveness pass fell from 85% to 71% while other steps barely moved, I would slice failures by error code, device, app version, and vendor model version, and align onset with releases. Fix guidance and retry UX for abandonment, vendor thresholds and fallbacks for false rejects — always with compliance in the room and fraud as a guardrail. Add save-and-resume, on-device document quality checks, and progressive KYC where allowed. Restore completion without importing fraud."
