# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack
Delegated: Next.js (App Router, TypeScript) hosted on Vercel; Supabase for the database (orders, settings, discount codes), the founder's single login, and photo/video storage; PayHere for payments (Stripe isn't available to Sri Lankan businesses), integrated through server routes; transactional email via a hosted email API (e.g. Resend). Cards render as SVG from preset options, so preview, digital download (PDF + image) and the founder's print-ready inside page share one source. Chosen for a phone-first shop with a private back office, low or free hosting at launch scale, and a fast build before a Christmas 2026 launch.

## Users
- **People sending cards (primary).** Busy people who love sending handmade Christmas cards to loved ones but have no time to make them. Two behaviours: those who enjoy customising, and "not creative" quick pickers who want a finished card in minutes. Many are likely Sri Lankans abroad sending cards to family in Sri Lanka.
- **The founder-maker.** Makes every card by hand in Sri Lanka, posts it, and runs the business from a phone-first private back office.
- **Recipients.** Receive the physical card or a digital file the buyer forwards; they don't use the site at launch.

## Product Purpose
A made-to-order handmade Christmas card service. Buyers start from one of the founder's designs, change it only within options the founder can make by hand (or keep it as is), write a printed message inside, then either download the digital card free or order the real handmade card, which the founder makes and posts. Success: orders the founder can fulfil on time before Christmas, without overcommitting.

## Positioning
Designed online, made by a real person's hands. Unlike printed-card sites, every physical card is genuinely handmade from paper-craft materials; unlike handmade craft listings, buyers personalise it themselves first.

## Operating Context
- Christmas 2026 launch target ~10 Dec (8 Dec possible). Handmade orders close per delivery option (proposed: abroad ~11 Dec, Sri Lanka standard ~20 Dec, Colombo express ~22 Dec, collection ~23 Dec).
- Delivery: free within Sri Lanka (standard, Colombo express, collection); abroad by express courier with a fee. Sri Lanka Post restrictions apply abroad.
- Buyers mostly on phones, often arriving from WhatsApp, Instagram or Facebook links.
- The founder checks orders on a phone and prints inside pages and address labels.

## Capabilities and Constraints
- Customisation is preset options only (no free dragging or adding decorations): every card must be makeable by hand.
- Basket of several cards, each with its own design, message and address; one PayHere payment.
- Digital card always free; included free with handmade orders. Optional email (opt-in news) on download.
- Messages printed; Sinhala and Tamil supported.
- Back office: order list, order page (per-card status with mark-all, print inside page, address labels), settings (order limit, closing dates, prices, contact), discount codes (card price only).
- Undecided: final brand name ("Merrymade" is a working name; other occasions planned), prices, options per design, international fee, Colombo express areas.

## Brand Commitments
- Working name "Merrymade" (temporary; a broader name will replace it).
- The founder's name is not shown. "Made by hand in Sri Lanka".
- Founder's chosen feel: handmade, cosy, effortless. Never: generic, mass-produced, complicated.
- Icons: Lucide (founder's choice).

## Evidence on Hand
- Photos of the real handmade cards: `merrymade-christmas-card-creator/project/assets/` (card-gifts, card-tree, card-wreath, card-reindeer, card-gingerbread) and `project/uploads/`.
- Founder will supply making-of photos and videos. No customer reviews, testimonials or sales figures exist yet; do not fabricate any.
- Product model and screen specs: `uxos/` (product-context, personas, journeys, screen-specs J1–J3).

## Product Principles
- Only promise what can be made by hand.
- Always answer "will it arrive in time?" before payment.
- The quick path (use as is → download or order) must stay as short as the creative one is rich.
- Real craft as proof: show the founder's actual cards and making, never stock imagery.

## Accessibility & Inclusion
Phone-first; Sinhala and Tamil message text must render correctly in previews and printed output.
