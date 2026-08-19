---
phase: 6
title: "App shell & routing"
status: todo
priority: P1
effort: "4-5h"
dependencies: [3, 4, 5]
---

# Phase 6: App shell & routing

## Overview

Build the persistent chrome every screen sits inside — sticky translucent header, footer, mobile navigation — and lay down the full App Router route tree for all 10 screens as prerendered stubs. After this phase every URL in the site resolves and the shell is done, so Phases 07-08 only have to fill page bodies.

## Requirements

**Functional**
- [ ] All 11 routes resolve with correct URLs (the 10 screens + the derived `/series/[slug]`) — and **no others**; there is no `/dev/*` route
- [ ] Sticky header matching the prototype: logo, nav, **icon-only search button**, account, cart-count — **no search input, no wishlist icon**
- [ ] Mobile navigation (drawer or sheet) at the DS burger breakpoint, not Tailwind's `md`
- [ ] Footer: a single flat row of links plus copyright, as the prototype has
- [ ] `/wishlist` is reachable from the persistent chrome
- [ ] Per-route metadata (title + description)
- [ ] `not-found.tsx`, `error.tsx`, `loading.tsx`

**Non-functional**
- [ ] Every route reports `○ (Static)` in the build output, and both dynamic routes set `dynamicParams = false`
- [ ] Header/footer stay Server Components; only the interactive bits are client
- [ ] Keyboard navigable, correct landmarks, skip-to-content link

## Architecture

### Route tree

| Screen | Route | Source prototype |
|---|---|---|
| Home | `/` | `templates/storefront/Storefront.dc.html` |
| Shop | `/shop` | `templates/shop/Shop.dc.html` |
| Blind Boxes | `/blind-boxes` | `templates/blind-boxes/BlindBoxes.dc.html` |
| Product detail | `/product/[slug]` | `templates/product/ProductDetail.dc.html` |
| Series index | `/series` | `templates/series/Series.dc.html` |
| Series detail | `/series/[slug]` | *(derived — the prototype has no detail screen; the index links somewhere)* |
| Cart | `/cart` | `templates/cart/Cart.dc.html` |
| Wishlist | `/wishlist` | `templates/wishlist/Wishlist.dc.html` |
| About | `/about` | `templates/about/About.dc.html` |
| Contact | `/contact` | `templates/contact/Contact.dc.html` |
| Account | `/account` | `templates/account/Account.dc.html` |

`/series/[slug]` is an addition, **kept by user decision**. The original justification was wrong and is corrected here: the series cards contain no anchor and no `href` at all — `Series.dc.html:69-71` renders `<div class="hcg-scard">` inside an `<sc-for>`, styled `cursor: pointer` with a hover lift (`:27-28`). There is no dead link to repair. The honest justification is that the cards are *styled as navigable* and a static demo simply never wired the destination; giving them one makes the nav coherent. It reuses the Shop grid filtered by `seriesId`, and it is the reason `SeriesRepository.getBySlug`/`listSlugs` exist.

**Route count is 11 throughout this plan** — 10 screens plus `/series/[slug]`. `plan.md`, this phase and Phase 10 all use that number.

### Prerendering — the free-tier requirement

Every route is fully static. `/product/[slug]` and `/series/[slug]` use `generateStaticParams()` fed by the repository's `listSlugs()` (Phase 05), so each product gets its own prerendered HTML file at build time. No route sets `dynamic = 'force-dynamic'`; nothing reads `cookies()`, `headers()`, or request-time `searchParams` in a way that opts out of static rendering.

**`export const dynamicParams = false` on both dynamic routes — this is the opt-out the original list missed.** `dynamicParams` defaults to `true`, so any slug *not* returned by `listSlugs()` is rendered **on demand at request time**. The build route table still prints `○ (Static)`, so every prerender check in this plan passes while the guarantee quietly does not hold. Consequences: a crawler, scanner or stale link hitting `/product/anything` triggers a full React server render inside a 10 ms CPU budget (HTTP 1102, Risk R5), and arbitrary slugs become an unauthenticated way to burn the 100,000/day request quota. `notFound()` does not help — it runs *after* the dynamic render has already begun. With `dynamicParams = false`, unknown slugs return the prerendered 404 with no Worker render at all.

**`/cart` and `/wishlist` must prerender the full catalog into their payload.** The Phase 09 store holds only `{ productId, qty }`, and its justification is that "screens resolve `productId` against the prerendered catalog they already hold." Nothing previously said these two routes *hold* one. They are prerendered at build time when no visitor cart exists, and `getByIds()` cannot run at request time. So: both pages call `list()` at build time and pass the catalog to their client boundary. The same applies to any route rendering a wishlist-aware `<ProductCardLink>`. The catalog is 12-16 products, so the payload cost is trivial — and the alternatives are all worse (importing seed data from a client component, re-denormalising product data into `localStorage`, or fetching at request time and losing static rendering).

**Consequence for Shop filters:** URL search params (`/shop?category=plush`) would force dynamic rendering and break the free-tier model. Shop filtering is therefore **client-side** over the full prerendered product list. The catalog is 12-16 products — small enough to ship in the page payload with no pagination.

### Server/client split in the shell

The header contains interactive pieces (cart badge count, mobile menu) but is mostly static markup. Keeping it a Server Component with small client islands avoids pushing the whole shell into the client bundle:

- `<Header>` — Server Component: layout, logo, nav links, and an **icon-only search button**
  - `<CartButton>` — client (reads cart count from Phase 09's store)
  - `<MobileNav>` — client (open/close state)
- `<Footer>` — Server Component, fully static

**`<SearchBar>` is deliberately *not* in the shell** (user decision). No prototype header contains a search `<input>` — all 10 render an icon `<button aria-label="Search">` (e.g. `About.dc.html:47`, `Account.dc.html:55`, `Contact.dc.html:53`). There is also no `/search` route anywhere in this plan, so a working-looking field would submit nowhere: exactly the dead-affordance defect this phase rejects two paragraphs later for the burger button. It would additionally plant a `"use client"` island in the shell of all 11 routes, against Phase 04's rule that client boundaries stay at the leaves. `SearchBar` still ships from Phase 04 with no consumer until search exists — that is a fine outcome to state openly.

**No wishlist icon in the header either** (user decision). Only `wishlist/Wishlist.dc.html` carries one, and it *swaps out* Account rather than adding to it. The header keeps Account, matching the other nine.

**But `/wishlist` must still be reachable.** `grep -c 'Wishlist.dc.html' design/templates/*/*.dc.html` returns **0 in all ten templates** — no prototype nav links to it at all. It is prerendered and sitemapped and reachable only from itself. Add it to the footer link row (and to the mobile drawer), which is the smallest fix that keeps the header faithful.

Until Phase 09 lands the cart store, `<CartButton>` renders a hardcoded `0`; wiring it is explicitly Phase 09's job.

### Brand specifics to honour

From `design/readme.md`: the header is **translucent cream with `backdrop-filter: blur(10px)`**, container max-width **1200px** (`max-w-site` from Phase 03) with 24px padding, and the layout is mobile-first with generous whitespace. The footer in the prototype is **one flat row of four links** plus copyright (`ProductDetail.dc.html:157`) — not the "link groups" an earlier draft described. Build what exists; add the `/wishlist` link to that row. The logo is the circular emblem mascot — *do not redraw or recolor it*, and keep clear space equal to the outer ring. Since `assets/logo.png` **does not exist** (Risk R2), the header ships a typographic wordmark in Fredoka as a stand-in, isolated in a `<Logo>` component so dropping in the real file later is a one-component change.

## Related Code Files

- Modify: `src/app/layout.tsx` (fonts, shell, metadata defaults)
- Create: `src/components/layout/{header,footer,mobile-nav,cart-button,logo,container}.tsx`
- Create: `src/app/page.tsx` and `src/app/{shop,blind-boxes,series,cart,wishlist,about,contact,account}/page.tsx`
- Create: `src/app/product/[slug]/page.tsx`, `src/app/series/[slug]/page.tsx`
- Create: `src/app/{not-found,error,loading}.tsx`
- Create: `src/lib/nav.ts` (single source of truth for nav links)
- Reference only: `templates/about/About.dc.html` (**canonical** header — the only variant with a working mobile drawer), `templates/product/ProductDetail.dc.html` (footer)

## Implementation Steps

1. **Extract the shared chrome — from the right source.** Verification found the chrome is **not** identical across the 10 templates: there are **10 distinct header variants and 4 distinct footer variants**. The differences are mostly trivial (active-nav `class="on"`, `{{ cartCount }}` vs a literal `0`, and dead-vs-live nav hrefs), but one is structural and load-bearing:

   > **Only `about`, `account` and `contact` implement the mobile drawer** — a 27-line header carrying `hcg-drawer`, `onClick="{{ openMenu }}"` and `{{ drawerCls }}`. The other seven, **including `product`**, have a 17-line header whose burger button has **no handler and no drawer markup at all**.

   Port the header from **`templates/about/About.dc.html`** (canonical, complete). Porting from `product/` would ship a dead burger button while this phase simultaneously requires a working mobile drawer. Diff the `about`/`account`/`contact` trio to confirm they agree, then diff against `product/` to confirm the only losses are the drawer and the active-link state. For the footer, take the 7-way-identical majority variant (present in `product/`) and diff the three outliers to confirm nothing but link targets differs.

   **Diff the `<helmet><style>` block, not just the `<header>` element.** The canonical source carries a difference the element-level diff cannot see: `about`, `account` and `contact` switch to the burger at **`max-width: 860px`** (`About.dc.html:33`), while the other seven — `product`, `shop`, `storefront`, `cart`, `series`, `wishlist`, `blind-boxes` — switch at **820px**. Porting the header from `about/` and applying it site-wide silently moves the threshold 40px on seven screens, and the responsive checkpoints in Phase 07 (375/768/1280/1920) all fall in gaps where both values behave identically, so nothing catches it.

   Pick one number explicitly and record it. Phase 03 defines both as `--breakpoint-hcg-nav` (820px) and `--breakpoint-hcg-navd` (860px); this phase uses **`hcg-nav` (820px)**, the seven-screen majority, and notes the 40px delta against the three drawer templates.

2. **Build `src/lib/nav.ts`** — primary nav, footer link groups, and route metadata in one typed structure, so Header, Footer, MobileNav and the sitemap (Phase 10) all read from the same place.

3. **Build `<Container>`** — `max-w-site mx-auto px-[var(--container-pad)]`. Used by every screen; prevents 10 slightly different container implementations.

4. **Build `<Header>`** as a Server Component with the translucent sticky treatment: `sticky top-0 z-50 bg-surface-app/80 backdrop-blur-[10px] border-b border-line-soft`. Compose the client islands listed above. Include a skip-to-content link as the first focusable element.

5. **Build `<MobileNav>`** — client component, drawer/sheet below `md`, ported from the `hcg-drawer` block in `templates/about/About.dc.html` (the reference implementation identified in step 1). Trap focus while open, close on Escape and on route change, lock body scroll. The brand's cart drawer uses "a soft plum wash with a light blur" for its scrim — match that.

6. **Build `<Footer>`** — static Server Component from the prototype markup.

7. **Update `src/app/layout.tsx`** — apply both font variables to `<html>` (Phase 03), render Header/Footer around `{children}`, and set default metadata: title template `%s · HachiGin Toys`, description from the brand tagline *"Unbox the surprise, collect the magic."*

8. **Create all 11 route files as stubs** — each a Server Component rendering `<Container>` with a heading, plus its own `export const metadata`. For the two dynamic routes, implement `generateStaticParams()` against the Phase 05 repository **now** (this phase depends on Phase 05 for exactly that reason), so the prerendering assumption is proven early rather than at Phase 10. Add to both:

   ```ts
   export const dynamicParams = false;
   ```

   Prove it: after building, request `/product/does-not-exist` under `npm run preview` and confirm it returns the static 404 without a server render.

9. **Create `not-found.tsx`, `error.tsx`, `loading.tsx` and `global-error.tsx`** in brand voice — the DS supplies the register: *"Your bag is empty. Go pull a surprise!"*. `error.tsx` and `global-error.tsx` must both be client components (React requirement).

   `global-error.tsx` is not optional here. Phase 09 mounts `<StoreProvider>` inside `layout.tsx`, and its own risk assessment notes that `localStorage` access can throw (Safari private mode, storage disabled). **A root `error.tsx` cannot catch a throw originating in the root layout's own subtree** — only `global-error.tsx` can. Without it those users get a blank page, directly contradicting Phase 09's "no crash, no blank screen" criterion.

10. **Verify prerendering.** Run `npm run build` and confirm the route table marks **every** route `○ (Static)` — including each `/product/[slug]`. Any `ƒ (Dynamic)` here is a bug to fix now, not later. Remember the table cannot distinguish `dynamicParams: true` from `false`, so check that separately per step 8.

11. **Re-measure the bundle.** `npm run size`; record the gzip delta against Phase 02's baseline in this file.

12. **Commit** as `feat: add app shell and route tree`.

## Success Criteria

- [ ] All 11 routes resolve and render the shell; no `/dev/*` route exists
- [ ] `npm run build` shows `○ (Static)` for every route, with one prerendered page per product and series slug
- [ ] `dynamicParams = false` on both dynamic routes; `/product/does-not-exist` returns the static 404 with no server render
- [ ] `/cart` and `/wishlist` receive the full catalog at build time (their client boundary can resolve any `productId`)
- [ ] `/wishlist` is linked from the footer and the mobile drawer
- [ ] The header has an icon-only search button and an Account control — no search input, no wishlist icon
- [ ] `global-error.tsx` exists and renders when the root layout subtree throws
- [ ] Header is sticky, translucent, blurred, and matches the prototype
- [ ] Mobile nav opens/closes at the recorded burger breakpoint (`hcg-nav`, 820px), traps focus, closes on Escape and on navigation
- [ ] `npm run size` re-run; gzip delta vs Phase 02 baseline recorded here
- [ ] Skip-to-content link works; `<header>`/`<main>`/`<footer>` landmarks present
- [ ] Full keyboard traversal with a visible focus ring (`--ring-focus`)
- [ ] Each route sets its own title and description
- [ ] Header and Footer are not client components; only the three islands are
- [ ] No layout shift on load (fonts self-hosted from Phase 03)
- [ ] `npm run build` and `npm run typecheck` clean

## Risk Assessment

- **A route accidentally opts out of static rendering.** One `searchParams` read or `cookies()` call flips a route dynamic, which breaks the free-tier model quietly. *Signal:* `ƒ (Dynamic)` in the build route table. *Response:* step 10 checks it every build; Shop filtering is deliberately client-side for this exact reason.
- **Header/footer differ between templates and porting one loses detail — confirmed, not hypothetical.** Verification found 10 header and 4 footer variants, and that 7 of 10 headers (including `product/`) are missing the mobile drawer entirely. *Signal:* the burger button renders but does nothing. *Response:* step 1 now names `about/About.dc.html` as the canonical header source and requires the diffs that prove nothing else was lost.
- **`<CartButton>` hardcoded to 0 is forgotten.** *Signal:* the badge stays 0 after Phase 09. *Response:* it is listed as explicit Phase 09 work, and Phase 09's success criteria cover it.
- **Missing logo undermines the brand shell (Risk R2).** *Signal:* review flags it. *Response:* the typographic `<Logo>` stand-in is isolated to one component; the brand rule "do not redraw or recolor the emblem" means inventing a mark would be worse than a clean wordmark.
- **`/series/[slug]` is scope the user did not name.** *Signal:* it reads as unrequested. *Response:* **kept by explicit user decision.** Note the original justification ("a dead link is worse") was factually wrong — the series cards have no `href` at all (`Series.dc.html:69-71`), so nothing was broken. It is one small filtered listing that gives navigable-looking cards a destination, and it is the sole reason two `SeriesRepository` methods exist.
- **A route silently keeps request-time rendering via `dynamicParams`.** *Signal:* HTTP 1102 in production, or Worker request counts that outrun real page views. Not visible in the build table. *Response:* step 8 sets `dynamicParams = false` and step 8's probe proves it; Phase 10 re-checks on the live URL.
