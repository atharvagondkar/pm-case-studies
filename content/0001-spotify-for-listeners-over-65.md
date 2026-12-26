---
title: Spotify for listeners over 65
group: PM Cases
order: 1
---
# Spotify for listeners over 65

> All company figures below are hypothetical teaching numbers, not internal data.

## Prompt, objective, constraints

Design Spotify for listeners over 65. The objective is not a separate "senior app" but higher weekly retained listening and Premium conversion in a cohort with strong nostalgia demand, lower digital confidence, and higher churn after confusing updates. Constraints: one squad for two quarters, no fork of the playback stack, accessibility must meet WCAG 2.2 AA, and changes must not degrade the core app for younger users. Success means a 65+ listener can find a familiar song, resume it tomorrow, and understand what they are paying for without calling a family member.

## Clarifying questions

- Which sub-segment first: independent smartphone users 65–74, or 75+ users often onboarded by children? Their needs differ sharply.
- Is the goal acquisition, retention of existing older users, or Premium conversion? I will assume retained weekly listening first, conversion second.
- What do we know about failure points: search spelling, small targets, ads mistaken for controls, or password resets?
- Are voice assistants and TV/car surfaces in scope, since many older listeners prefer them to phones?
- Any licensing limits on lyrics, radio-style lean-back playback, or offline downloads in target markets?

## Structure

Segment by confidence and device, map the jobs (reminisce, routine, companionship, discovery through family), audit the top five friction points, then prioritise by reach × severity ÷ build cost. Validate with moderated usability tests before any ranking change.

## Model solution

**Segmentation.** Split 65+ into three behavioural groups, not age bands alone: (1) confident streamers who already use playlists; (2) radio refugees who want one-tap lean-back stations by era, artist, or mood; (3) assisted users whose children set up the account and who mainly press play on Home. Group 2 is the wedge: large, underserved, and poorly served by search-first design.

**Design.** Ship an opt-in "Simple Home" mode, toggled in settings and offered during onboarding when a user picks large text: 20pt minimum type, 56dp touch targets, high-contrast labels, no swipe-only gestures, and every destructive action behind a labelled button with undo. Home becomes four large cards — Continue listening, Your era (e.g. 1960s–70s hits), Family-shared playlists, and Radio stations — instead of a dense carousel. Search gains voice input, forgiving fuzzy matching for misheard artist names, and results sorted with the original recording above covers and karaoke versions, each labelled in plain words. A persistent "Play something familiar" button starts a personalised oldies station in one tap. Ads on free tier get a clear "Advertisement — your music returns in 0:15" banner and are never styled as play buttons; tapping one by mistake is a trust-destroying event for this cohort. Billing gets a plain-language page: price, renewal date, cancel button, and a printable receipt, because fear of an un-cancellable subscription suppresses conversion more than price.

**Quantification (hypothetical).** Suppose 8M monthly users are 65+, 55% free, and weekly retention is 41% versus 58% platform-wide. If Simple Home reaches 40% adoption among them and lifts their weekly retention by 6 points, retained weekly listeners rise by 8M × 0.40 × 0.06 = 192,000. If 12% of those incremental retained users eventually convert at a hypothetical $6/month, that is roughly 23,000 subscribers and about $1.7M annual recurring revenue. Sensitivity: if adoption is only 15%, the gain falls to 72,000 retained listeners, so onboarding discoverability, not the mode itself, is the swing factor. Test accordingly: randomise the onboarding offer, measure D28 retained listening, task success (find and play a named song unaided), and support contacts per 1,000 users as guardrail.

**Rollout.** Phase 1: usability lab with 30 users across the three segments; ship only if unaided task success exceeds 85%. Phase 2: 5% A/B on new 65+ signups plus existing users who enlarged system font — a strong intent signal. Phase 3: family-plan invite flow ("Add Mum, we set it up together") with shared playlists as the emotional hook.

## Diagram

```text
[65+ listener] -> segment by confidence (confident / radio / assisted)
      |
      v
[Opt-in Simple Home] -> 4 large cards + one-tap familiar radio
      |                         |
      v                         v
[Voice/fuzzy search: original > cover]   [Plain billing + clear ad label]
      |                         |
      +------------+------------+
                   v
[Gate: >=85% unaided task success] -> A/B onboarding -> D28 retention
```

## Alternate solutions

- **Voice-first companion (smart speaker / TV app):** wins if research shows most listening already happens off-phone; loses because discovery, billing, and account recovery still need a screen, and hardware partnerships slow iteration.
- **Separate "Spotify Classic" app:** wins on total design freedom and clear positioning; loses on duplicated maintenance, split catalogs and playlists, and the stigma of a segregated product. Choose it only if Simple Home testing shows the core app's density is irreconcilable.

## Scaling and deployment

Ranking for era stations reuses existing recommendation infrastructure; the new work is client-side layout, larger artwork caches, and voice-search error correction. At 10× adoption, support content and localised plain-language billing matter more than compute. If built on cloud, keep it boring: AWS (CloudFront for artwork, DynamoDB for preferences), Google Cloud (Vertex AI Search for fuzzy catalog matching), or Azure (AI Search, Front Door) are interchangeable here — data residency and existing identity decide, not model features. Offline downloads deserve priority for users on metered connections.

## Traps

- Designing from stereotypes: many 65-year-olds are expert users; patronising copy ("easy mode for seniors") kills adoption. Name it by benefit, not age.
- Treating font size as the whole problem while ignoring ad confusion, password resets, and ambiguous icons.
- Measuring clicks instead of unaided task completion; assisted users generate clicks their children made.
- Letting covers/karaoke outrank originals because they are cheaper or newer — for nostalgia listening that is a correctness failure.
- Dark-pattern retention in cancellation, which this cohort experiences as fraud and reports to family and regulators.

## Interview follow-ups

**Q: How do you avoid harming younger users?** Simple Home is opt-in and preference-scoped; shared ranking changes (original above cover) are tested platform-wide with skip-rate guardrails before shipping.

**Q: What if adoption is tiny?** Then the font-size signal targeting failed; pivot distribution to family invites and carrier/retail onboarding rather than adding features.

**Q: How do you price Premium for pensioners?** Test a single-device, ad-free tier at ~40% below standard with annual billing framed monthly; watch cannibalisation from existing full-price older subscribers, capped by eligibility on new accounts first.

**Q: Accessibility beyond vision?** Hearing: loudness normalisation and mono option. Motor: no long-press-only actions. Cognitive: consistent placement, resume-where-you-left-off, and no autoplaying video.

## Scoring rubric

Strong answers segment behaviourally, name a wedge, quantify retention and conversion with stated assumptions, and include trust/billing design. Weak answers list bigger fonts and oldies playlists without adoption mechanics, metrics, or guardrails.

## 60–90 second closing

"Older listeners do not need a different Spotify; they need the same catalog without the traps. I would segment by confidence, target radio-style listeners first, and ship an opt-in Simple Home: large targets, four clear cards, one-tap familiar radio, honest ad labelling, and billing a person can understand and cancel. Hypothetically, 40% adoption lifting weekly retention six points retains about 192,000 more weekly listeners from an 8M cohort, with family-plan attach as upside. I would gate launch on 85% unaided task success in usability tests, then A/B the onboarding offer against D28 retention and support contacts. If adoption stalls, distribution through family invites — not more features — is the fix."
