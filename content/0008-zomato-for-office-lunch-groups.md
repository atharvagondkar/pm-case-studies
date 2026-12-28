---
title: Zomato for office lunch groups
group: PM Cases
order: 8
---
# Zomato for office lunch groups

> All figures below are hypothetical teaching numbers, not internal data.

## Prompt, objective, constraints

Design Zomato for office lunch groups. Objective: turn the daily 12:30 p.m. chaos — one person collecting orders on chat, paying upfront, chasing repayments — into a group order that assembles itself by a deadline. Constraints: lunch is time-boxed (45–60 minutes), dietary preferences vary (veg/non-veg, Jain, allergies), office buildings complicate delivery, and restaurants face a sharp peak. Success: group orders per office per week and on-time delivery within the lunch window.

## Clarifying questions

- Group size and frequency: 4–8 colleagues daily, or 20-person team lunches weekly?
- Who pays: split in-app, one payer reimbursed, or company wallet?
- Delivery point: office reception, floor, or a designated pickup shelf?
- Is the goal frequency among existing users or new office acquisition?
- Restaurant capacity at peak: can kitchens handle a 12-item group order reliably?

## Structure

Map the coordination failure (choosing restaurant, collecting items, splitting payment, timing delivery), then design around a deadline and a shared cart, with restaurant operations as a first-class constraint.

## Model solution

**Group cart with deadline.** An organiser creates a lunch group for their office/floor, picks a restaurant (or a shortlist the group votes on by 11:45), and shares a link. Each member adds their own items, sees veg/Jain/allergen filters applied to their view, and pays their share in-app — no organiser fronting ₹3,000. Cart locks at the deadline (default 12:15), order fires to the restaurant as one ticket with items labelled by name, and delivery targets a single office drop point with a pickup code. Latecomers get a "join next order" nudge, not a reopened cart.

**Repeat machinery.** Saved groups ("Floor 4 lunch crew"), one-tap reorder of last Tuesday's group order with individual confirmations, and a rotating organiser suggestion so the same person is not burdened daily. Office-level page shows which restaurants deliver reliably to that building by 1 p.m., based on actual data.

**Restaurant operations.** Group orders are scheduled, not instant: kitchen sees the locked order 30–45 minutes ahead, can cap group size by capacity, and prep is batched. Packaging labelled per person cuts the distribution scramble that eats the lunch break. Incentivise off-peak lock times (order by 11:30, deliver 12:45) to flatten the peak.

**Quantification (hypothetical).** Suppose 10,000 offices in launch cities, average group 6 people, average item spend ₹280, so group order value ₹1,680 versus ₹420 solo. If 20% of offices run 3 group orders/week, that is 2,000 × 3 × 4.33 ≈ 26,000 group orders/month, GMV ≈ ₹4.37 crore. At a hypothetical 18% take rate, revenue ≈ ₹78.6L/month, plus delivery fee consolidated into one drop (cheaper per order than six solo deliveries). Sensitivity: if groups average 4 people and 2 orders/week, GMV falls to about ₹1.94 crore — still viable, but office acquisition cost must stay low, hence organiser-led viral invites rather than paid marketing. Guardrails: on-time-to-building rate ≥90% within promised window, refund rate per group order, and organiser repeat rate.

**Payment and trust.** Split payment with UPI/cards; if one member has not paid by lock time, their items drop automatically with a polite notice — the group is never held hostage. Company wallet option for firms subsidising lunch, with per-employee caps.

**Office-level learning.** Each building develops its own pattern: security-desk delays, floor-wise preferences, restaurants that reliably hit the 1 p.m. window. Surface that learning in the product — estimated building-entry time, reliable-restaurant badges for that address, and group favourites — so the second week is visibly easier than the first. Organisers get a small recognition loop (thanks from members, rotating organiser credit) because social reward sustains the habit better than discounts. Measure office-level cohort retention weekly; an office that orders three times in week one and never again signals a delivery or payment failure worth a human follow-up.

## Diagram

```text
[Organiser starts group cart] -> invite link -> deadline (e.g. 12:30)
      |
      v
[Each member adds + pays own share]  veg/Jain/allergen filters per person
      |
      v
[One consolidated order] -> restaurant prep slot -> single office drop
      |
      v
[Repeat machinery: usuals, weekly rhythm] -> office-level learning
```

## Alternate solutions

- **Corporate catering marketplace:** wins on large planned orders and company contracts; loses the daily informal group habit and moves slowly through procurement.
- **Chat-based ordering bot (WhatsApp/Slack):** wins on meeting users where coordination already happens; loses on payment splitting, menu structure, and restaurant integration depth.

## Scaling and deployment

Shared-cart state with deadline locking, split payments with partial-failure handling, and building-level delivery intelligence are the core systems. Cloud: AWS (DynamoDB cart state, Step Functions for lock/fire workflow, SQS for restaurant dispatch), Google Cloud (Firestore realtime cart, Cloud Tasks, Pub/Sub), Azure (Cosmos DB, Durable Functions, Service Bus). Peak load is spiky (11:30–13:00); autoscale for the lunch window and precompute office-restaurant reliability scores nightly. Fraud: split-payment abuse and refund farming in groups need per-member accountability.

## Traps

- Letting one unpaid member block the whole group's lunch.
- Ignoring dietary segregation: veg and non-veg items packed together can ruin trust for some users; label and separate.
- Promising 30-minute delivery at peak when kitchens and building security add 15 minutes.
- Designing for the organiser only; members who must install and register to add one item will not.
- Discount-led growth that trains offices to wait for offers instead of forming the habit.

## Interview follow-ups

**Q: Members without the app?** Web link ordering with phone-number login and UPI payment; app install is upsold after the first lunch, not required before.

**Q: Restaurant rejects a huge group order?** Capacity caps per restaurant, split across two nearby restaurants with synchronised delivery as fallback, organiser warned before lock.

**Q: How do you acquire offices?** Organiser invites, building-level partnerships, and first-group-free-delivery; measure cost per weekly-active office.

**Q: Metric that matters most?** Repeat group orders per office per week; GMV follows habit, not the reverse.

## Deep dive — sensitivity, failure drills and operating plan

### Habit maths: offices, group size, and the acquisition ceiling

Base case first: 10,000 offices, 20% running group orders, 3 orders a week, 6 people spending ₹280 each. Monthly orders are $2{,}000 \times 3 \times 4.33 \approx 26{,}000$, order value is $6 \times 280 = ₹1{,}680$, GMV is about ₹4.37 crore, and at an 18% take rate revenue is roughly ₹78.6 lakh a month. Alternative one, the case's own downside: groups average 4 people and order twice weekly. Orders become $2{,}000 \times 2 \times 4.33 = 17{,}320$, value per order ₹1,120, GMV about ₹1.94 crore, revenue about ₹34.9 lakh. Alternative two: group behaviour is healthy but only 10% of offices adopt, because organiser-led invites stall at buildings with strict security desks. Orders halve to about 13,000 and revenue to roughly ₹39.3 lakh even at full group size. Alternative three: average spend is ₹200, not ₹280 — plausible outside metro tech parks — so order value is ₹1,200 and base-case revenue falls to $26{,}000 \times 1{,}200 \times 0.18 \approx ₹56.2$ lakh.

Revenue per weekly-active office in the base case is $3 \times 4.33 \times 1{,}680 \times 0.18 \approx ₹3{,}927$ a month. If running the programme (ops, restaurant support, building partnerships) costs a hypothetical ₹15 lakh monthly, break-even needs:

$$\text{active offices} \geq \frac{1{,}500{,}000}{3{,}927} \approx 382$$

That is only 3.8% of the 10,000 offices — comfortable. But in the downside case revenue per office drops to $2 \times 4.33 \times 1{,}120 \times 0.18 \approx ₹1{,}746$, needing about 859 active offices, and paid acquisition quickly becomes the flip factor: with six-month office lifetime, base-case lifetime revenue is about ₹23,600, so acquisition cost per weekly-active office must stay well under that — say under ₹7,800 for a three-month payback. If organiser invites cannot acquire offices below that ceiling, the recommendation flips from citywide launch to dense building-by-building seeding where one organiser recruits neighbouring floors for free.

### Failure drills

Peak kitchen collapse: group carts all lock at 12:15, a popular restaurant receives six 12-item tickets at once, and lunch arrives at 1:40 to a group whose break ended at 1:30. Detection: on-time-to-building rate below 90% in the promised window, or restaurant rejection rate above 3% of group orders. Mitigation: capacity caps per restaurant per slot, staggered lock times incentivised before 11:30, and automatic split across two nearby restaurants with synchronised delivery; roll back a restaurant's group-order eligibility after repeated late slots.

Dietary trust breach: veg and non-veg items packed together, or a Jain member's no-onion-garlic item arrives unlabelled and mixed. Detection: dietary complaint rate above 0.5% of group orders, tracked per restaurant, with any allergen incident treated as severity-one. Mitigation: name-labelled, separately sealed packaging enforced in the restaurant ticket, and immediate suspension from group orders for repeat offenders.

Split-payment hostage and refund farming: one member never pays, or a group systematically claims missing items. Detection: unpaid-at-lock rate above 8% of members, or refund claims per office exceeding twice the city median. Mitigation: unpaid items drop automatically at lock (already designed), per-member accountability for refunds, and company-wallet caps where firms subsidise.

### 30-60-90 days

Days 1–30 (PM, Ops, Design): pick two office clusters, recruit organiser champions floor by floor, baseline solo-order patterns and building entry delays. Gate: at least 50 offices with a named organiser and a designated drop point before building repeat machinery.

Days 31–60 (Eng lead, PM, Restaurant Ops): launch group cart with deadline lock, split payment, dietary filters, and capacity caps. Gate: on-time-to-building at least 90%, organiser repeat rate above 50% week over week, unpaid-at-lock under 8%.

Days 61–90 (Data, Growth, Ops): add saved groups, one-tap reorder, rotating organiser suggestions, and building-level reliability badges. Gate: repeat group orders per office per week trending to 3 in mature offices and acquisition cost per weekly-active office under the ₹7,800 ceiling; expand cluster by cluster, not citywide.

### Sources

- [Zomato](https://www.zomato.com/)
- [Food Safety and Standards Authority of India](https://fssai.gov.in/)

## Scoring rubric

Strong answers fix coordination and split payment, respect the lunch deadline and kitchen peak, and quantify per-office habit value. Weak answers add a "group order" button with no deadline, payment, or operations design.

## 60–90 second closing

"Office lunch fails on coordination, not appetite: one person collects orders, fronts the money, and chases repayments while the lunch window closes. I would build a shared cart with a hard lock deadline, individual item selection with dietary filters, split payment where unpaid items drop automatically, name-labelled packaging, and a single office drop point. Scheduled locking also lets kitchens prep ahead instead of drowning at 12:30. Hypothetically, 2,000 offices running three six-person group orders a week is about ₹4.4 crore monthly GMV. Grow through organiser invites, guard on-time delivery above 90%, and judge success by repeat group orders per office each week."
