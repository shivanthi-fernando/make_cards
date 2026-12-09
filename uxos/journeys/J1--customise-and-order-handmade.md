---
artifact: journey
project: merrymade
id: J1
name: Customise and order a handmade card
state: proposed
feature: "B1–B6 (Customer website: choose, customise, message, get your card, delivery, checkout)"
personas: [busy-handmade-lover]
surfaces: [B, C]
status: approved
confidence: designed
source_driver: to-be-solved 1.1, 2.1, 2.2, 3.1, 4.1, 4.2, 5.1, 5.2
---

# J1 — Customise and order a handmade card

## Primary user goal
Turn one of the founder's designs into *their* card, and know for certain it will arrive in time.

## Journey

| Step | How the user would do it | Why the user would do it | Technical delights to ease pain |
|---|---|---|---|
| 1. Arrive on the home page: see what Merrymade is, and the order closing dates | — | — | — |
| 2. Browse the 3 designs | — | — | — |
| 3. Open a design | — | — | — |
| 4. Customise it with the preset options (colours, patterns, ribbons, swaps), watching the live preview | — | — | — |
| 5. Write the message inside (start from a sample wish if they like; pick a handwriting style) | — | — | — |
| 6. Check the front and inside, with the "each card is handmade" note | — | — | — |
| 7. Choose **Order the handmade card** (the digital copy is included free) | — | — | — |
| 8. Choose delivery for this card: to me · someone in Sri Lanka (standard or Colombo express) · collect · someone abroad (closed options shown as closed) | — | — | — |
| 9. Enter the address and a "from" name, then **Add to basket** | — | — | — |
| 10. **Add another card** (back to step 2), or open the basket: check every card, enter contact details once, add a discount code | — | — | — |
| 11. Pay with PayHere | — | — | — |
| 12. See the confirmation with free digital downloads, and get an email with pictures of the cards and the dates | — | — | — |

## Core Experience
Which card? → make it mine → what does it say? → can it still arrive in time? → paid, and I know when it lands.

## Flow diagram

```mermaid
flowchart TD
    A[Home page + closing dates] --> B[Browse 3 designs]
    B --> C[Open a design]
    C --> D[Customise with preset options]
    D --> E[Write message inside]
    E --> F[Check front + inside]
    F --> G{Download or order?}
    G -->|order| H{Orders still open?}
    G -->|download| J2[See J2]
    H -->|sold out / closed| J2
    H -->|open| I[Choose delivery for this card]
    I --> K[Address + from name: Add to basket]
    K --> P{Another card?}
    P -->|yes| B
    P -->|no| L[Basket: details once + discount code]
    L --> M{Payment OK?}
    M -->|no| L
    M -->|yes| N[Confirmation + free downloads + email]
    N --> J3[Order appears in back office: J3]
```

## Business rules applied
None recorded yet. Closing dates per delivery option and the order limit will be added to `business-rules.md` as `state: proposed` once the founder sets them (open-questions.md).

## Notes
- Greenfield: the planned flow, not observed. Built from the approved scope, with the Claude Design draft as a reference.
- If orders are sold out or closed, the buyer is offered the digital card (J2), so they don't leave with nothing.
- Steps 4–5 depend on open answers: what can be changed on each design (2.3), and whether the message is handwritten or printed (3.2).
- Several cards per order (basket), each with its own design, message and address (founder 2 Dec).
- Handover: after payment, the order continues in the founder's back office (J3).

## Change log
| Date | Change | Driver |
|---|---|---|
| 2026-12-02 | Steps 7–12: basket (add another card, contact details once), discount code, Colombo express and collection, free digital copy with handmade orders | Founder decisions during screen-spec J1 |
