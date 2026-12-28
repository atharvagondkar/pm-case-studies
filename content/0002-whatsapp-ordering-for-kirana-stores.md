---
title: WhatsApp ordering for kirana stores
group: PM Cases
order: 2
---
# WhatsApp ordering for kirana stores

> All figures below are hypothetical teaching numbers, not internal data.

## Prompt, objective, constraints

Design WhatsApp ordering for kirana (neighbourhood grocery) stores in India. Objective: let a customer order their usual basket in under two minutes, and let a shopkeeper fulfil it without extra staff or a new app to learn. Constraints: customers and owners already live on WhatsApp; many orders are credit-based (udhaar/khata), pack sizes are loose and local, connectivity is patchy, and margins are 5–12%, so any per-order fee must be tiny. Success is repeat weekly orders per store, not downloads.

## Clarifying questions

- Who pays: customer delivery fee, store commission, or a flat SaaS fee? This decides the whole design.
- Is delivery by the store's own staff, customer pickup, or a third-party fleet?
- Must the system handle khata credit and month-end settlement, or only prepaid UPI?
- Catalog source: does each store maintain SKUs, or do we seed a standard basket and let stores edit prices?
- Languages: Hindi/regional voice notes are how many customers already order — in scope?

## Structure

Map both sides of the counter: customer job (replenish fast, trust the total) and owner job (no missed orders, no price disputes, faster khata collection). Then design the order object — structured enough for fulfilment, forgiving enough for "atta 5 kilo, woh wala" — and price it against kirana margins.

## Model solution

**Customer flow.** The store gets a WhatsApp Business number with a QR code on the counter and printed on bills. Tapping it opens a chat with three buttons: Order again (last basket), Browse essentials, Send voice/list photo. The catalog is a short, store-priced list of ~300 fast-moving SKUs with local names and pack sizes, searchable by typing or voice note in Hindi, Hinglish, or regional language; a photo of a handwritten list is OCR'd into line items the customer confirms. Every order ends with an itemised estimate, delivery slot, and payment choice: UPI now, cash on delivery, or add to khata. Confirmation shows a running khata balance — transparency that builds trust and speeds repayment.

**Owner flow.** Orders land in a simple queue inside WhatsApp Business or a lightweight companion app: accept, mark packed, out for delivery, delivered. One tap sends the customer a status message. Prices are edited by exception: a seeded price list per city, owner overrides only what differs. End-of-day summary shows orders, khata outstanding, and top stock-outs, which feeds a suggested reorder list to distributors — the retention hook for the owner.

**Quantification (hypothetical).** A typical store serves 400 households; assume 25% adopt ordering, each placing 3 orders/month of ₹650 average. That is 100 × 3 × ₹650 = ₹1.95L monthly GMV per store. At 8% gross margin that GMV carries ~₹15,600 gross profit; if only half the GMV is truly incremental, incremental gross profit is ~₹7,800. Charging the store 1.5% of GMV (₹2,925/month) or a ₹999 flat fee plus 0.5% is defensible; charging 5% (₹9,750) would consume most of the gain and fail. WhatsApp conversation costs must be modelled: if template messages cost a hypothetical ₹0.35 each and an order uses 4, that is ₹1.40/order against ₹52 margin per ₹650 order at 8% — acceptable, but free-form session messages should carry status updates. Sensitivity: if adoption is 10% not 25%, GMV falls to ₹78k and only the flat-fee model survives, so onboarding (QR placement, first-order help) is the product, not the catalog.

**Trust and accuracy.** Weight-based items (vegetables, loose dal) are billed on actual packed weight with a photo of the scale slip for orders above ₹1,000. Substitutions require one-tap customer approval; silent substitution is the fastest way to lose a neighbourhood customer forever. Delivery promise is honest slots ("by 8 pm"), not fake 10-minute claims the store cannot meet.

**Rollout.** Start with 50 stores in two neighbourhoods, owner onboarding in person, first 20 orders hand-held. Gate expansion on: ≥60% of first-order customers reordering within 14 days, order error rate <3%, and owner weekly active usage >80%.

## Diagram

```text
[Customer scans QR] -> WhatsApp buttons: reorder / browse / voice-photo list
      |
      v
[OCR + ~300-SKU store catalog] -> itemised estimate -> UPI / COD / khata
      |
      v
[Owner order queue] -> confirm -> pack (actual weight) -> delivery slot
      |
      v
[Status in chat] -> reorder loop; gate: >=60% reorder in 14 days, errors <3%
```

## Alternate solutions

- **Full marketplace app (quick-commerce style):** wins on discovery and logistics control; loses because kirana customers are loyal to a store and a khata relationship, and customer acquisition cost dwarfs basket margin.
- **Pure chat with no structure (status quo plus payments):** wins on zero learning curve; loses on missed messages, price disputes, and no data for reordering or credit. It is the fallback if owners reject even a queue screen.

## Scaling and deployment

The hard scaling problems are catalog hygiene across thousands of stores, language coverage for voice orders, and khata ledger integrity. Architecture stays simple: webhook ingestion, a queue, a Postgres ledger with append-only entries, object storage for list photos. On AWS that is API Gateway + Lambda/SQS + RDS; Google Cloud: Cloud Run + Pub/Sub + Cloud SQL; Azure: Container Apps + Service Bus + Azure SQL. Pick by team familiarity; the differentiator is field onboarding, not infrastructure. At scale, aggregated demand data enables distributor credit and insurance offers — monetise those, not the order.

## Traps

- Ignoring khata: a prepaid-only product excludes the core kirana relationship.
- Forcing English SKU names when customers ask for "sarson tel" or brand nicknames.
- Pricing like food delivery; kirana margins cannot carry 15–25% commission.
- Promising quick-commerce delivery times a single store cannot staff.
- Treating the owner as a user to be "digitised" rather than a partner whose counter QR placement decides adoption.

## Interview follow-ups

**Q: How do you handle a customer who never pays khata?** Balance visibility, gentle reminders before month-end, owner-set credit limits, and ordering paused (not shaming messages) beyond the limit.

**Q: Voice-note ordering accuracy?** Speech-to-text tuned for grocery vocabulary plus a confirmation card; target <5% line-item correction, and always confirm quantities above a value threshold.

**Q: Competition from Blinkit/JioMart?** Compete on trust, credit, and loose/local assortment, not speed; the store's regulars are the moat.

**Q: What metric kills the project?** If 14-day repeat rate stays under 35% after onboarding fixes, the habit is not forming and fees will not be paid.

## Deep dive — sensitivity, failure drills and operating plan

### What the kirana margin can actually carry

Rebuild the store maths with the fee as the variable, because that is where this product lives or dies. Base case: 400 households, 25% adoption, 3 orders a month at ₹650 gives monthly GMV of $100 \times 3 \times 650 = ₹195{,}000$. If half is truly incremental and gross margin is 8%, incremental gross profit is $195{,}000 \times 0.5 \times 0.08 = ₹7{,}800$. A 1.5% GMV fee takes ₹2,925 — already 37.5% of the incremental profit. Now stress it. If the store's real margin is 5% (loose staples, heavy discounting to regulars), incremental profit falls to $195{,}000 \times 0.5 \times 0.05 = ₹4{,}875$, and the same ₹2,925 fee eats 60% of it; the owner will churn at the first quiet month. If instead adoption is only 10% — 40 households ordering — GMV drops to $40 \times 3 \times 650 = ₹78{,}000$, incremental profit at 8% is ₹3,120, and even the gentler ₹999-plus-0.5% model charges $999 + 390 = ₹1{,}389$, or 45% of the gain. Message costs bite too: at a hypothetical ₹2 per template message and 4 messages per order, messaging is ₹8 against ₹52 margin on a ₹650 basket at 8% — 15% of margin gone before delivery effort.

Adopt a rule that the fee should stay under 30% of incremental gross profit. For the 1.5% fee, that requires incremental profit of at least $2{,}925 / 0.30 = ₹9{,}750$, i.e. a margin of:

$$\text{margin} \geq \frac{9{,}750}{195{,}000 \times 0.5} = 10\%$$

So the recommendation flips by store type: above roughly 10% margin, a GMV-linked fee is defensible; below it — most pure kirana — only the flat ₹999 fee survives, since it needs incremental profit of just $999/0.30 = ₹3{,}330$, a margin near 3.4% in the base case. Price by segment, not one rate card.

### Failure drills at the counter

Khata dispute spiral: a customer insists the running balance is wrong, the owner loses face in the neighbourhood, and both abandon the ledger. Detection: khata-related support chats or balance-view-then-no-order behaviour in more than 5% of khata households weekly. Mitigation: append-only ledger entries with a one-tap "this looks wrong" flag that freezes reminders (not ordering) until the owner confirms; roll back automated month-end nudges if dispute rate crosses 8%.

Voice/OCR misreads: "sarson tel" becomes the wrong oil, or a handwritten list photo drops quantities, and silent errors destroy trust faster than slow delivery. Detection: line-item correction rate above 5% at confirmation, or substitution complaints above 3% of orders. Mitigation: force confirmation cards for any item above ₹300 or with low recognition confidence, and disable auto-accept for weight-based items until error rates recover.

Owner queue overload at peak: orders pile up between 7–9 p.m., acceptance latency stretches, customers revert to phoning. Detection: median accept time above 10 minutes in the evening peak, or unaccepted orders above 2%. Mitigation: cap concurrent open orders per store, show honest slots ("by 9:30 pm"), and pause new-store onboarding in that neighbourhood until staffing patterns are understood.

### 30-60-90 days

Days 1–30 (Ops lead with PM): onboard 50 stores in two neighbourhoods in person, place counter QR codes, seed each store's ~300-SKU price list. Gate: at least 80% of owners weekly-active and first-order completion above 70% for customers who scan.

Days 31–60 (PM, Eng lead, Data): instrument reorder, error, and khata-dispute rates by store margin band; test flat fee versus GMV fee across matched stores. Gate: 60% of first-order customers reorder within 14 days and order errors stay under 3%; kill the GMV fee in low-margin stores if fee-to-incremental-profit exceeds 30%.

Days 61–90 (Ops, PM, Finance/Legal): expand to the next neighbourhoods only where the gates held; formalise khata terms and UPI reconciliation; publish the distributor reorder summary. Gate: owner churn under 10% monthly and messaging cost per order under ₹3 through session-message discipline.

### Sources

- [Meta for Developers — WhatsApp Business Platform documentation](https://developers.facebook.com/docs/whatsapp/)
- [National Payments Corporation of India — UPI operator](https://www.npci.org.in/)

## Scoring rubric

Strong answers design for both sides of the counter, include khata, price against 5–12% margins, and quantify per-store GMV. Weak answers pitch a generic grocery app with WhatsApp as a notification channel.

## 60–90 second closing

"Kirana ordering already happens on WhatsApp; it is just unstructured, disputable, and invisible. I would keep the chat, add a store-priced essentials catalog, voice and photo list ordering, and a transparent khata balance, while the owner gets a simple order queue and a daily summary. Hypothetically, 100 adopting households ordering thrice monthly at ₹650 is about ₹1.95 lakh GMV per store, which supports a roughly ₹1,000 monthly fee but never food-delivery commission. I would launch in 50 stores, hand-hold onboarding, and expand only if 60% of customers reorder within two weeks and errors stay under 3%. The moat is the neighbourhood trust relationship, digitised — not replaced."
