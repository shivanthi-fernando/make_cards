---
artifact: journey
project: merrymade
id: J3
name: Process an order from new to posted
state: proposed
feature: "C1, C2, D1 (Back office: orders, settings; what recipients receive)"
personas: [founder-maker]
surfaces: [C, D]
status: approved
confidence: designed
source_driver: to-be-solved 7.1, 7.2, 7.3, 8.1
---

# J3 — Process an order from new to posted

## Primary user goal
Know exactly what to make, for whom and by when, and get every card out on time, without taking on more than the founder can make.

## Journey

| Step | How the user would do it | Why the user would do it | Technical delights to ease pain |
|---|---|---|---|
| 1. Get an email for **every** new order (WhatsApp/SMS if a messaging service is set up) | — | — | — |
| 2. Log in to the back office | — | — | — |
| 3. See the order list, soonest "post by" date first (new · made · posted) | — | — | — |
| 4. Open the order: one or more cards, each with a picture of the front and inside, chosen options, message, address, delivery type, post-by date, and a **print-ready inside page** | — | — | — |
| 5. Check it can be made. If there's a problem, contact the customer *(manual at launch)* | — | — | — |
| 6. Print the inside page and make each card | — | — | — |
| 7. Mark it **Made**: per card, or "Mark all made" for the whole order | — | — | — |
| 8. Print the **address label**, pack with the "from" note, send by courier or post. Add a tracking number if there is one | — | — | — |
| 9. Mark it **Posted** (per card or "Mark all posted"), and the customer gets an email automatically | — | — | — |

## Core Experience
What's due next? → exactly what do I make? → made → posted, and the customer knows.

## Flow diagram

```mermaid
flowchart TD
    A[Email: new order] --> B[Log in to back office]
    B --> C[Order list: soonest post-by first]
    C --> D[Open order: card, message, address, date]
    D --> E{Can it be made?}
    E -->|problem| F[Contact customer: manual]
    F --> D
    E -->|yes| G[Make the card]
    G --> H[Mark Made]
    H --> I[Pack + from note + send]
    I --> K[Mark Posted]
    K --> L[Customer emailed automatically]
```

## Business rules applied
None recorded yet. Order limit and closing dates (C2) will be added to `business-rules.md` once set.

## Notes
- Greenfield: the planned flow, not observed. Continues from J1 after payment.
- Orders can hold several cards (basket). The order limit counts cards, not orders.
- Messages are printed (founder 2 Dec), so each card has a print-ready inside page.
- **Separate, any time:** in **Discount codes**, create a code (percentage or amount off, end date).
- Back office is phone-first (Inferred — alerts arrive on the founder's phone). Single login, founder only.
- Status is stored per card; "mark all" shortcuts give the per-order way (founder 2 Dec).
- **Separate, any time:** in Settings, edit prices (card price incl. free delivery in Sri Lanka; international fee; option surcharges).
- **Separate, any time:** in Settings, change the order limit or a closing date; the website updates straight away to show "sold out" or "orders closed" (C2).
- With preset-only customising, step 5 problems should be rare. It's a safety net.
- Refunds and cancellations are handled by hand in PayHere at launch, following the founder's policy (C3).
- Tracking numbers are optional. Local couriers don't all offer tracking, and Pronto's tracking may be offline during a system migration [domain.md].

## Change log
| Date | Change | Driver |
|---|---|---|
| 2026-12-02 | Multi-card orders; print-ready inside page; Discount codes page; order limit counts cards | Founder decisions during screen-spec J1 |
| 2026-12-02 | Every-order email alert; per-card status with mark-all shortcuts; address labels; prices editable in Settings; phone-first | Founder decisions during screen-spec J3 |
