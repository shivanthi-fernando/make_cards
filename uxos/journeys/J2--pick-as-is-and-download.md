---
artifact: journey
project: merrymade
id: J2
name: Pick a design as is and download it
state: proposed
feature: "B1, B3, B4a (Customer website: choose, message, download)"
personas: [quick-picker]
status: approved
confidence: designed
source_driver: to-be-solved 1.1, 1.2, 3.1, 6.1
---

# J2 — Pick a design as is and download it

## Primary user goal
Get a lovely card done in a few minutes, without making design decisions, and send it on themselves.

## Journey

| Step | How the user would do it | Why the user would do it | Technical delights to ease pain |
|---|---|---|---|
| 1. Arrive on the home page | — | — | — |
| 2. Browse the 3 designs | — | — | — |
| 3. Pick one and choose **Use as is** (skip customising) | — | — | — |
| 4. Write the message inside, or tap a sample wish | — | — | — |
| 5. Check the front and inside | — | — | — |
| 6. Choose **Download the digital card** | — | — | — |
| 7. Optionally leave an email (copy + news, opt-in), then download a print-at-home PDF and an image to share: **free**, instant | — | — | — |
| 8. Send it on to the recipient themselves: WhatsApp, email, or print it (outside the site) | — | — | — |

## Core Experience
Which card? → what does it say? → got it, sent it.

## Flow diagram

```mermaid
flowchart TD
    A[Home page] --> B[Browse 3 designs]
    B --> C[Pick one: Use as is]
    C --> D[Write message or tap a sample wish]
    D --> E[Check front + inside]
    E --> F{Download or order?}
    F -->|order| J1[Continue as J1 from delivery]
    F -->|download| I[Download PDF + image: free]
    I --> K[Buyer sends it on themselves]
```

## Business rules applied
None recorded yet.

## Notes
- Greenfield: the planned flow, not observed.
- A quick picker can also **order the handmade card as is**. That's J1 without the customise step, and it's the order type proposed to close latest (~21 Dec), because the founder can make those cards ahead.
- J2 is also where J1 buyers land when orders are sold out or closed.
- The digital card is always free (founder 2 Dec, settles 6.2). Step 8 happens off the site, because share links are deferred.

## Change log
| Date | Change | Driver |
|---|---|---|
| 2026-12-02 | Payment step removed: the digital card is free | Founder decision 6.2 |
| 2026-12-02 | Optional email before download (opt-in for news); upgrade-to-handmade offer on the download screen | Founder, screen-spec J2 |
