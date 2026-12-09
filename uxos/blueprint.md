---
artifact: blueprint
project: merrymade
status: approved
confidence: proposed
note: greenfield — every node is proposed, built from approved to-be-solved.md items (2 Dec 2026)
---

# Feature Map — Merrymade

```mermaid
flowchart TB
    A[Merrymade]

    A --> B[1. Customer website · buyers]
    B --> B1[1.1 Choose a design]
    B1 --> B1a[Gallery of 3 designs]
    B1 --> B1b[Use as is / skip customising]
    B1 --> B1c[How your card is made: photos + videos · proposed]
    B --> B2[1.2 Customise]
    B2 --> B2a[Preset options per design]
    B2 --> B2b[Live preview + handmade note]
    B --> B3[1.3 Message inside]
    B3 --> B3a[Write message + sample wishes]
    B3 --> B3b[Lettering style + ink colour]
    B --> B4[1.4 Get your card]
    B4 --> B4a[Download digital card]
    B4 --> B4b[Order handmade card]
    B --> B5[1.5 Delivery]
    B5 --> B5a[To me / Sri Lanka standard or Colombo express / collect / abroad + address]
    B5 --> B5b[Last order dates, closed options shown as closed]
    B --> B6[1.6 Checkout]
    B6 --> B6a[Pay with PayHere]
    B6 --> B6b[Confirmation + email + free digital downloads]
    B6 --> B6c[Basket: several cards, details once · proposed]
    B6 --> B6d[Discount code · proposed]
    B --> B7[1.7 Information]
    B7 --> B7a[Closing dates and delivery info]
    B7 --> B7b[Refund and late-delivery policy]
    B7 --> B7c[Business orders: contact us · proposed]

    A --> C[2. Back office · founder]
    C --> C1[2.1 Orders]
    C1 --> C1a[Order list]
    C1 --> C1b[Order detail: cards, message, address, due date, print-ready inside page]
    C1 --> C1c[Mark made / posted per card or all + email customer]
    C1 --> C1d[Print address labels · proposed]
    C --> C2[2.2 Settings]
    C2 --> C2a[Order limit + sold out]
    C2 --> C2b[Closing date per delivery option]
    C2 --> C2c[Prices: card incl. free SL delivery, international fee · proposed]
    C --> C3[2.3 Discount codes · proposed]

    A --> D[3. What recipients receive · not a website]
    D --> D1[Handmade card + packaging + from note]
    D --> D2[Digital file sent on by the buyer]
```

## Confidence

| Node(s) | Basis |
|---|---|
| B1a, B1b | proposed — to-be-solved 1.1, 1.2 |
| B2a, B2b | proposed — to-be-solved 2.1, 2.2 |
| B3a, B3b | proposed — to-be-solved 3.1 |
| B4a, B4b | proposed — to-be-solved 6.1, 4.1 |
| B5a, B5b | proposed — to-be-solved 4.1, 4.2 |
| B6a, B6b | proposed — to-be-solved 5.1, 5.2 |
| B7a, B7b | proposed — compliance C3; closing dates from 4.2 |
| C1a, C1b, C1c | proposed — to-be-solved 7.1, 7.2 |
| C2a, C2b | proposed — to-be-solved 7.3 |
| D1, D2 | proposed — to-be-solved 8.1 (escalate: packaging), 6.1 |
| B1c, B6c, B6d, C3 | proposed — founder decisions during screen-spec J1 (to-be-solved 9.1–9.3) |
| B7c | proposed — to-be-solved 11.3 |
| C1d, C2c | proposed — founder decisions during screen-spec J3 (to-be-solved 10.1–10.4) |

## Structure note
The top level maps 1:1 to the three confirmed user groups:
- **B (Customer website)** is UG1, people sending cards.
- **C (Back office)** is UG2, the founder. It's private, behind a login.
- **D (What recipients receive)** is UG3. It's not a website at launch; recipients get the physical card or a file the buyer sends on. Recipients opening cards by link (8.2) is deferred.

Search basics (page titles, descriptions, share previews) and visitor analytics (to-be-solved 11.4, 11.5) apply across the whole customer website, so they have no node of their own.

What can be changed on each design (to-be-solved 2.3, escalate) is founder-defined data held in code at launch, so it has no settings screen.

## Change log
| Date | Node(s) | Change | Source |
|---|---|---|---|
| 2026-12-02 | B1c | Added: making-of photos and videos | Founder, screen-spec J1 S1 |
| 2026-12-02 | B5a | Delivery options: Colombo express, collection | Founder, screen-spec J1 S5 |
| 2026-12-02 | B6b, B6c, B6d | Basket; discount code; free digital downloads on confirmation | Founder, screen-spec J1 S4–S7 |
| 2026-12-02 | C1b, C3 | Print-ready inside page; Discount codes page | Founder, screen-spec J1 S3, S6 |
| 2026-12-02 | C1c, C1d, C2c | Per-card status + mark all; address labels; editable prices | Founder, screen-spec J3 |
| 2026-12-02 | B7c | Business orders contact | Founder, marketing item 11.3 |
