---
artifact: to-be-solved
project: merrymade
status: approved
derived_from: problem-validation
grouping: theme
decided: 2026-12-02
---

# To-Be-Solved List — Merrymade (launch, Tue 8 Dec 2026)

The scope contract for the first release. Decisions by the founder at gate G2 (2 Dec 2026, "accept all").
Sources: personas (`personas/*.md`) and `domain.md`.

## Business Goals
1. **G1** — Launch by Tue 8 Dec 2026 — founder
2. **G2** — Take handmade orders as late as each delivery option allows — founder
3. **G3** — Never take more orders than the founder can make — founder (capacity unknown)
4. **G4** — Keep the structure ready for other occasions and a new brand name later — founder

## Compliances
1. **C1** — Posting abroad follows Sri Lanka Post restrictions: registered post abroad takes documents only (from 1 Jan 2026); EU partly suspended; US needs DDP; Israel, Qatar, Saudi Arabia and Lebanon suspended — domain.md §7
2. **C2** — Payments through PayHere (Stripe isn't available in Sri Lanka) — domain.md, Sri Lanka-specific
3. **C3** — A clear refund and late-delivery policy for personalised cards — domain.md §7

## Pain points, goals & needs — by theme

### Theme 1 — Choosing a design
**Severity:** High · **Impact:** all buyers · **Depends on:** none · **Phase:** Core

| # | Pain / goal / need | To be solved? | Response type |
|---|---|---|---|
| 1.1 | Gallery of the founder's 3 finished designs (snowflake tree, stack of presents, button wreath) | yes | new-feature |
| 1.2 | "Use as is": skip customising entirely — quick picker: "not a creative person" | yes | new-feature |

### Theme 2 — Customising, only what the founder can make
**Severity:** Critical · **Impact:** buyers + founder · **Depends on:** 2.3 (founder's list) · **Phase:** Core

| # | Pain / goal / need | To be solved? | Response type |
|---|---|---|---|
| 2.1 | Choose from preset options per design (colours, patterns, ribbons, a few swaps) instead of free dragging — avoids orders that can't be made [domain.md §6] | yes | new-feature |
| 2.2 | The preview matches the real card, with an honest "each card is handmade, small variations" note — buyers worry the real card won't look like the screen [domain.md §6] | yes | new-feature |
| 2.3 | The founder defines what can be changed for each design | yes | escalate |

### Theme 3 — The message inside
**Severity:** High · **Impact:** all buyers · **Depends on:** none · **Phase:** Core

| # | Pain / goal / need | To be solved? | Response type |
|---|---|---|---|
| 3.1 | Write a message, with sample wishes and a choice of handwriting style | yes | new-feature |
| 3.2 | Message is **printed** (founder 2 Dec); Sinhala and Tamil supported | yes | new-feature |

### Theme 4 — Delivery, on time
**Severity:** Critical · **Impact:** buyers + recipients · **Depends on:** Theme 7 (closing dates) · **Phase:** Core

| # | Pain / goal / need | To be solved? | Response type |
|---|---|---|---|
| 4.1 | Choose: to me · to someone in Sri Lanka · to someone abroad, with the right address form | yes | new-feature |
| 4.2 | Show the last order date for each option, and hide options that can't arrive by Christmas — late delivery is the biggest complaint [domain.md §6] | yes | new-feature |
| 4.3 | Abroad: express courier only, block restricted countries [domain.md §7] | needs-verification | — |

### Theme 5 — Paying
**Severity:** Critical · **Impact:** all ordering buyers · **Depends on:** C2 · **Phase:** Core

| # | Pain / goal / need | To be solved? | Response type |
|---|---|---|---|
| 5.1 | Pay by card with PayHere, foreign cards included (+1% fee) | yes | new-feature |
| 5.2 | Order confirmation by email, with a picture of the card and the delivery date | yes | new-feature |

### Theme 6 — Digital card
**Severity:** High · **Impact:** buyers, especially those sending abroad · **Depends on:** none · **Phase:** Core

| # | Pain / goal / need | To be solved? | Response type |
|---|---|---|---|
| 6.1 | Download front and inside as a print-at-home PDF and an image to share | yes | new-feature |
| 6.2 | Digital card is **always free**, and included free with handmade orders (founder 2 Dec) | yes | new-feature |

### Theme 7 — Running the orders (founder)
**Severity:** Critical · **Impact:** founder (operations) · **Depends on:** none · **Phase:** Core

| # | Pain / goal / need | To be solved? | Response type |
|---|---|---|---|
| 7.1 | Order list: card picture, message, address, delivery type, due date | yes | new-feature |
| 7.2 | Mark as made or posted, and the customer is emailed | yes | new-feature |
| 7.3 | Set the maximum number of orders and closing dates; the site shows "sold out" or "closed" — the Christmas rush [domain.md §6] | yes | new-feature |

### Theme 8 — The recipient's moment
**Severity:** Medium · **Impact:** recipients · **Depends on:** Theme 4 · **Phase:** Core / Enhancement

| # | Pain / goal / need | To be solved? | Response type |
|---|---|---|---|
| 8.1 | Card arrives undamaged and clearly from the sender (packaging, a "from" note) | yes | escalate |
| 8.2 | Recipients open digital cards on the site through a link | defer | — |

### Theme 9 — Added by the founder during screen-spec J1 (2 Dec)
**Severity:** Medium–High · **Impact:** buyers + founder · **Depends on:** Themes 4, 5, 7 · **Phase:** Core
`driver: stakeholder-unvalidated` (founder decisions, not from persona research)

| # | Pain / goal / need | To be solved? | Response type |
|---|---|---|---|
| 9.1 | Basket: several cards per order, each with its own design, message and address; one payment | yes | new-feature |
| 9.2 | Discount codes at launch (created in the back office) | yes | new-feature |
| 9.3 | "How your card is made" photos and videos on the home page (no founder name) | yes | new-feature |
| 9.4 | Sri Lanka delivery: Colombo express (~22 Dec) and collection (~23 Dec) | yes | new-feature |
| 9.5 | Messages in Sinhala and Tamil | yes | new-feature |

### Theme 10 — Added by the founder during screen-spec J3 (2 Dec)
**Severity:** Medium–High · **Impact:** buyers + founder · **Depends on:** Themes 4, 7 · **Phase:** Core
`driver: stakeholder-unvalidated` (founder decisions)

| # | Pain / goal / need | To be solved? | Response type |
|---|---|---|---|
| 10.1 | Free delivery within Sri Lanka (incl. Colombo express and collection), built into the card price; abroad adds an international fee; discounts apply to the card price only | yes | new-feature |
| 10.2 | Prices editable by the founder in Settings | yes | new-feature |
| 10.3 | Address label per card (and "print all") | yes | new-feature |
| 10.4 | Status per card, with "mark all made / posted" for the whole order; email alert for every new order | yes | new-feature |
| 10.5 | Optional email on free download (copy + opt-in news) to build a customer list | yes | new-feature |

### Theme 11 — Getting and keeping customers (founder-requested, 2 Dec)
**Severity:** Medium · **Impact:** business growth · **Depends on:** Themes 1, 6 · **Phase:** Core (launch items) / Enhancement (deferred)
`driver: stakeholder-unvalidated` — marketing practices suggested outside uxos's procedures and accepted by the founder; not derived from persona research.

| # | Pain / goal / need | To be solved? | Response type |
|---|---|---|---|
| 11.1 | Card mark: subtle "made by hand · [site]" on digital cards; stamp or sticker on the back of handmade cards | yes | new-feature (digital) + escalate (handmade) |
| 11.2 | Abroad-to-home message: "Living abroad? Send a handmade card to family in Sri Lanka — free delivery" | yes | new-feature |
| 11.3 | Business orders: "Sending 10+ cards? Contact us" via WhatsApp or email | yes | new-feature |
| 11.4 | Search basics: page titles, descriptions, share previews | yes | new-feature |
| 11.5 | Visitor analytics: which pages and posts bring visitors and orders | yes | new-feature |
| 11.6 | Thank-you note in each package with a next-order discount code | yes | escalate |
| 11.7 | Customer reviews and photos on the home page | defer | — |
| 11.8 | After-Christmas email to opt-in list ("birthday and anniversary cards coming soon") | defer | — |
| 11.9 | "Remind me next year" on the confirmation page | defer | — |

## Deferred / not now
- 8.2 Recipients opening digital cards by link — after launch
- Customer accounts — not needed for launch
- Sending cards by email from the site — after launch
- Share links — after launch
- "Curly reindeer" and "Gingerbread house" designs — not finished
- Other occasions (birthday, anniversary, graduation) — later releases
- Order tracking pages — after launch (confirmation and "posted" emails cover launch)
- 11.7 Customer reviews — after launch, once there are customers
- 11.8 After-Christmas email — after launch
- 11.9 "Remind me next year" — later

## Needs verification before deciding
- 4.3 Express abroad: cost, days, restricted countries — Sri Lanka Post / couriers (also in open-questions.md)

## Change log
| Date | Change |
|---|---|
| 2026-12-02 | 3.2 settled (printed); 6.2 settled (free); Theme 9 added (9.1–9.5) — founder decisions during screen-spec J1 |
| 2026-12-02 | Theme 10 added (10.1–10.4) — founder decisions during screen-spec J3 |
| 2026-12-02 | Theme 11 added (11.1–11.6 in, 11.7–11.9 deferred) — founder-requested marketing items |
