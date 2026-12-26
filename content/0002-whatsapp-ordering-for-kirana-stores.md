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

## Scoring rubric

Strong answers design for both sides of the counter, include khata, price against 5–12% margins, and quantify per-store GMV. Weak answers pitch a generic grocery app with WhatsApp as a notification channel.

## 60–90 second closing

"Kirana ordering already happens on WhatsApp; it is just unstructured, disputable, and invisible. I would keep the chat, add a store-priced essentials catalog, voice and photo list ordering, and a transparent khata balance, while the owner gets a simple order queue and a daily summary. Hypothetically, 100 adopting households ordering thrice monthly at ₹650 is about ₹1.95 lakh GMV per store, which supports a roughly ₹1,000 monthly fee but never food-delivery commission. I would launch in 50 stores, hand-hold onboarding, and expand only if 60% of customers reorder within two weeks and errors stay under 3%. The moat is the neighbourhood trust relationship, digitised — not replaced."
