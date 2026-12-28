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

## Deep dive — sensitivity, failure drills and operating plan

### Stress-testing the 192,000 retained listeners

The headline rests on three multiplied guesses, so treat it as a surface, not a point. With cohort $N=8{,}000{,}000$, Simple Home adoption $a$, and weekly-retention lift $\Delta r$, incremental retained listeners are $\Delta R = N \times a \times \Delta r$. The case assumes $a=40\%$ and $\Delta r=6$ points, giving $8\text{M} \times 0.40 \times 0.06 = 192{,}000$. Now vary each lever alone. If the onboarding offer is buried and only $a=15\%$ of radio refugees and assisted users ever find the toggle, the same 6-point lift yields $8\text{M} \times 0.15 \times 0.06 = 72{,}000$ retained listeners; at 12% eventual conversion and \$6/month, that is $72{,}000 \times 0.12 \times 72 \approx \$0.62\text{M}$ annual recurring revenue, not \$1.7M. Conversely, keep adoption at 40% but suppose the four-card Home only lifts retention by 2 points because covers still outrank originals in voice search: $8\text{M} \times 0.40 \times 0.02 = 64{,}000$, or roughly \$0.55M ARR on the same conversion maths. A third cut matters for the pensioner tier idea: if conversion among incremental retained users is 5% rather than 12% — plausible when billing fear, not price, is the blocker — even the base case falls to $192{,}000 \times 0.05 \times 72 \approx \$0.69\text{M}$.

Set a decision bar before building: say the squad needs at least 100,000 incremental retained weekly listeners to justify two quarters over other retention work. Then the flip condition is explicit:

$$a \times \Delta r \geq \frac{100{,}000}{8{,}000{,}000} = 1.25\%$$

At a 6-point lift, adoption must reach about 20.8%; at 40% adoption, the lift must be at least 3.1 points. Below that frontier, the recommendation flips: stop adding Simple Home features and spend the quarter on distribution (family invites, font-size-triggered offers) or on search correctness, whichever the funnel shows is binding.

### Pre-mortem: how this quietly fails

First, patronising framing. If copy or press coverage labels it a "senior mode," confident streamers aged 65–74 may refuse it and assisted users may feel singled out. Detection: offer-acceptance rate below 20% among users who enlarged system font, or qualitative complaints naming stigma in support tags. Mitigation: rename around benefit ("Simple Home," never age), A/B the offer copy, and roll back any age-based targeting in onboarding.

Second, ad confusion persists despite the banner — for example a free-tier listener taps an advertisement styled like a play button, lands in a browser, and cannot get back. Detection: ad-tap-to-app-exit rate and "I was charged / I got lost" support contacts per 1,000 Simple Home users rising above the pre-launch baseline by more than 10%. Rollback: freeze ad formats in Simple Home to static, clearly bordered units until the exit path is retested with 75+ users.

Third, voice search returns karaoke or cover versions for era requests, so "Play something familiar" feels broken. Detection: skip rate within 10 seconds on era stations above 25%, or original-recording share of first results below 90% for a fixed audit set of 200 classic tracks. Mitigation: pin originals in ranking for this surface and disable fuzzy matching that swaps artist identity.

### 30-60-90 days

Days 1–30 (PM and Design lead, Data supporting): recruit 30 usability participants across the three confidence segments; gate is at least 85% unaided success finding and resuming a named song, plus zero participants mistaking an ad for a control. Eng lead instruments adoption, task success, and support-contact tagging.

Days 31–60 (Eng lead and PM): ship the 5% A/B to new 65+ signups and large-font users. Gate: adoption of at least 21% among those offered (the break-even frontier above) and no regression in skip rate for younger users exposed to original-over-cover ranking. Legal reviews plain-language billing and cancellation copy.

Days 61–90 (PM, Data, Support Ops): read D28 retained listening; expand only if the $a \times \Delta r$ frontier is cleared. Launch the family-plan invite ("set it up together") if assisted users lag, and publish a support guide in large print. If adoption clears but retention does not, pivot effort to search correctness before any pricing tier.

### Sources

- [W3C Web Accessibility Initiative — WCAG standards and guidelines](https://www.w3.org/WAI/standards-guidelines/wcag/)
- [Spotify Support — Accessibility on Spotify](http://support.spotify.com/ie/article/accessibility/)

## Scoring rubric

Strong answers segment behaviourally, name a wedge, quantify retention and conversion with stated assumptions, and include trust/billing design. Weak answers list bigger fonts and oldies playlists without adoption mechanics, metrics, or guardrails.

## 60–90 second closing

"Older listeners do not need a different Spotify; they need the same catalog without the traps. I would segment by confidence, target radio-style listeners first, and ship an opt-in Simple Home: large targets, four clear cards, one-tap familiar radio, honest ad labelling, and billing a person can understand and cancel. Hypothetically, 40% adoption lifting weekly retention six points retains about 192,000 more weekly listeners from an 8M cohort, with family-plan attach as upside. I would gate launch on 85% unaided task success in usability tests, then A/B the onboarding offer against D28 retention and support contacts. If adoption stalls, distribution through family invites — not more features — is the fix."
