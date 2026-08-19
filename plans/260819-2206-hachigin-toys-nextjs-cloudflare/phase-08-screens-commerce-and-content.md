---
phase: 8
title: "Screens — commerce & content (5)"
status: todo
priority: P1
effort: "8-12h"
dependencies: [4, 5, 6]
---

# Phase 8: Screens — commerce & content (5)

## Overview

Port the remaining five screens — Cart, Wishlist, About, Contact, Account — reusing the transform table established in Phase 07. These are lighter than the catalog screens (124-160 lines each) and mostly presentational; the interactive state that Cart and Wishlist need is deliberately deferred to Phase 09.

## Requirements

**Functional**
- [ ] `/cart`, `/wishlist`, `/about`, `/contact`, `/account` fully built
- [ ] Cart renders editable lines with a correct totals panel driven by `src/lib/pricing.ts`
- [ ] Wishlist renders saved products with an empty state
- [ ] Contact has a validated, accessible form whose **native submission is suppressed**, plus an FAQ
- [ ] Account renders profile and order history presentationally

**Non-functional**
- [ ] Visual parity with each `.dc.html` prototype
- [ ] All routes stay `○ (Static)`
- [ ] Forms are keyboard- and screen-reader-accessible

## Architecture

### Where the state lives

Cart and Wishlist are the only two screens whose content is user-specific. Since every route is prerendered, their **shell** is static HTML and the **contents** hydrate from client state. This phase builds them against a temporary local `useState` seeded with sample lines, and Phase 09 swaps that for the real persisted store. The component contracts are written now so the swap is a provider change, not a rewrite.

**Both pages must prerender the full catalog into their payload** (specified in Phase 06). The store holds only `{ productId, qty }` — no names, prices or images — and these routes are built at a time when no visitor cart exists, so `getByIds()` cannot help. The Server page calls `list()` at build time and hands the catalog to the client boundary, which resolves ids against it. This is what keeps the three bad escapes closed: importing seed data from a client component (violates the repository rule and ships the data to the browser), re-denormalising product data into `localStorage` (reintroduces the stale-price bug the `CartLine` shape exists to prevent), or fetching at request time (loses static rendering).

Crucially, the cart's *math* is not deferred: it comes from Phase 05's `calculateCartTotals()`, already unit-tested at the boundaries (subtotal ≥ **500.000₫** → 10% off; post-discount ≥ **700.000₫** → free shipping, else **30.000₫**; empty cart ships free). The screen renders those numbers, it does not recompute them, and it never formats currency except through `formatPrice()`.

### Presentational scope

`/account` is explicitly out of scope for real auth (a plan non-goal). It renders the prototype's profile block and order history from mock `Order` data. No login, no session, no mutation. Same for `/contact`: the form validates and shows success/error states, but there is no backend to submit to. A real submission would need either a Worker route handler (which costs invocations, though well within 100k/day) or a third-party form service — a decision worth making only when someone actually wants the messages.

This is a deliberate boundary, not an oversight: it keeps the site fully static and free to host, which is what the user asked for.

### Date and currency normalisation

The prototype stores dates as pre-formatted strings (`'Aug 12, 2026'`) and totals as pre-formatted strings (`'$54.97'`). Phase 05 normalised these to ISO 8601 and integer đồng. Rendering must therefore format at the render site — and formatting on the client after prerendering a different string on the server is a classic hydration mismatch.

Both formatters carry the same risk and the same rule: **pin the locale and timezone explicitly, never use the ambient ones.** Dates render through a fixed `vi-VN` (or ISO-derived) format in UTC; prices render only through `formatPrice()`, which Phase 05 already verified produces identical output under Node and `workerd`. `suppressHydrationWarning` is not an acceptable fix here — it hides a real bug that will also affect the cart.

## Related Code Files

- Modify (stubs created in Phase 06): `src/app/cart/page.tsx`, `src/app/wishlist/page.tsx`
- Modify: `src/app/about/page.tsx`, `src/app/contact/page.tsx`, `src/app/account/page.tsx`
- Create: `src/components/commerce/{cart-line-item,cart-summary,empty-state}.tsx`
- Create: `src/components/forms/contact-form.tsx`
- Create: `src/components/content/{stat-band,faq-accordion,order-row}.tsx`
- Reference only: `templates/{cart,wishlist,about,contact,account}/*.dc.html`

## Implementation Steps

1. **Port `/cart`.** The most structural of the five.
   - `<CartLineItem>` — thumbnail via `<ProductImage>`, name, series, `<PriceTag>`, `<QuantityStepper>`, remove button.
   - `<CartSummary>` — subtotal, "Collector discount", shipping, total, all from `calculateCartTotals()`. Render the discount with U+2212 (`−`) as the prototype does, not a hyphen. Show the free-shipping nudge (*"Thêm X nữa để được miễn phí vận chuyển"*, from the `:154` formula) since it is a real conversion lever and the threshold logic already exists.
   - Promo-code field: present and styled per the prototype, but inert — the discount rule is threshold-based, not code-based. Do not fake a code system.
   - Empty state in brand voice: *"Your bag is empty. Go pull a surprise!"*

2. **Port `/wishlist`.** Grid of `<ProductCard>` with `liked` set, remove and move-to-cart actions (stubs until Phase 09), and an empty state.

3. **Port `/about`.** Static content: story, stats band, brand values. Pure Server Component — the cheapest screen in the plan. Preserve the brand voice from `design/readme.md` rather than writing new marketing copy.

4. **Port `/contact`.** Form using `<Input>` (name, email, subject) and `<Textarea>` (message, `rows=5`, matching `Contact.dc.html:81`) from Phase 04 — both extended in that phase to accept `id`/`name`/`aria-*`, which the original `.d.ts` did not expose. Client-side validation, inline errors tied to inputs via `aria-describedby`, `aria-invalid` on failure, and a success state. Plus the FAQ accordion (`<details>`/`<summary>` is the accessible default and needs no JS).

   **Submission is a deliberate no-op stub (Validation Decision V4)** — no Worker route, no third-party form service, so the site stays fully static and free. Three things this requires, none of which were specified before:

   - **Suppress the native submit explicitly.** `<form onSubmit={(e) => e.preventDefault()}>`, or drop the `<form>` element and use `<Button type="button">`. Without it, a `<Button type="submit">` (`Button.d.ts:12` allows it) performs a native **GET to the current URL**: `/contact?name=…&email=…&message=…`. Because `/contact` is prerendered and ignores query strings it returns **200 with the page intact**, indistinguishable from success — while the sender's email address and free-text message are now in their browser history, in the URL bar, and in Cloudflare's request logs. On a site whose threat model is "no PII collected", this form is the one place PII exists. `SearchBar.jsx:18` already does this correctly (`onSubmit={(e) => { e.preventDefault(); … }}`); the contact form is not that component and does not inherit it.
   - **`autoComplete="off"` on the message field.**
   - **Tell the user it does not send.** A code comment protects the next developer, not the person typing their email address. Put a short visible notice next to the submit button. A fake success state on a form that collects an email address is a deception defect, not a styling choice — and it is cheap to avoid.

5. **Port `/account`.** Profile block plus order history using `<OrderRow>` — order id, formatted date, status pill, item thumbnails, total. Status maps to the DS badge tones (delivered → success/mint, in-transit → sky, processing → butter).

6. **Consistency pass across all five.** Same `<Container>`, same section rhythm, same heading scale. It is easy for five separately-ported screens to drift apart in spacing even when each individually matches its prototype.

7. **Accessibility pass.** Form labels bound to inputs; errors announced; accordion keyboard-operable; status pills not colour-only (include text); focus order sane.

8. **Verify static output** — `npm run build`, all routes `○ (Static)`.

8b. **Re-measure the bundle.** `npm run size`; record the gzip delta against Phase 07's figure here.

9. **Commit** as `feat: port commerce and content screens`.

## Success Criteria

- [ ] All five routes render fully
- [ ] Side-by-side visual comparison against each `.dc.html` shows no material drift
- [ ] Cart totals match `calculateCartTotals()` exactly, including the free-shipping nudge
- [ ] Cart and Wishlist empty states render in brand voice
- [ ] Contact form validates, shows inline errors with correct ARIA wiring, and reaches a success state
- [ ] **Submitting the contact form never changes the URL** — no field value appears in the address bar, browser history, or a request log. Verify by submitting with every field filled and inspecting the address bar
- [ ] A visible notice tells the user the form does not deliver messages
- [ ] `/cart` and `/wishlist` resolve every `productId` from a build-time catalog in their own payload; neither imports a seed-data module from a client component
- [ ] FAQ accordion is keyboard-operable
- [ ] Account order history renders with correctly toned status pills
- [ ] Order dates render identically on server and client — no hydration mismatch
- [ ] All routes remain `○ (Static)`
- [ ] `npm run size` re-run; gzip delta vs Phase 07 recorded here
- [ ] `npm run build`, `typecheck`, `lint` clean

## Risk Assessment

- **Hydration mismatch on formatted dates and prices.** Server and client formatting can differ by locale or timezone. *Signal:* React hydration warning in the console on `/account`. *Response:* format with an explicit fixed locale and UTC, never the ambient one; this is an explicit success criterion.
- **Inert promo field and dead contact form read as bugs.** *Signal:* review or user testing flags them. *Response:* both are non-goals stated in `plan.md`; keep them visually complete, add code comments **and a user-visible notice on the contact form** (now a success criterion, not a suggestion). Faking a promo-code system would be worse.
- **The contact form silently leaks what it claims not to collect.** *Signal:* the URL gains a query string after submit. *Response:* explicit `preventDefault` and the address-bar check in the success criteria. This is the single cheapest defect in the plan to prevent and the most embarrassing to ship.
- **Five screens drift from each other even while each matches its own prototype.** *Signal:* the site feels inconsistent when navigating between them. *Response:* step 6's consistency pass, and the shared `<Container>`/`<SectionHeading>` primitives from Phases 06-07.
- **Cart component contracts don't survive the Phase 09 store swap.** *Signal:* Phase 09 requires rewriting `<CartLineItem>`/`<CartSummary>` rather than just re-wiring them. *Response:* write both to take data + callbacks as props now, with the temporary `useState` living only in the page — so Phase 09 replaces the page's state source, not the components.
- **Effort underestimated (Risk R7).** *Signal:* Phase 07 already ran long. *Response:* re-forecast after Phase 07's calibration; About is genuinely trivial and Cart is the only heavy one, so this phase has more slack than Phase 07.
