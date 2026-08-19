---
phase: 7
title: "Screens — catalog core (5)"
status: todo
priority: P1
effort: "16-22h"
dependencies: [4, 5, 6]
---

# Phase 7: Screens — catalog core (5)

## Overview

Port the five commercially-important screens — Home, Shop, Blind Boxes, Product Detail, Series — from their `dc-runtime` prototypes into real App Router pages. This phase also **establishes the mechanical transform table** that Phase 08 reuses, so the first screen is deliberately the slowest and the rest accelerate.

## Requirements

**Functional**
- [ ] `/`, `/shop`, `/blind-boxes`, `/product/[slug]`, `/series` fully built
- [ ] `/series/[slug]` renders a filtered listing
- [ ] Shop: **all six** prototype controls — free-text query, category, series, price band, availability, sort — all client-side over prerendered data, plus the collapsible filter drawer and clear-all
- [ ] Product detail: gallery, blind-box lineup with rarity odds, quantity stepper, related products
- [ ] All data flows through the Phase 05 repository

**Non-functional**
- [ ] Visual parity with each `.dc.html` prototype, verified side by side
- [ ] Every route stays `○ (Static)`
- [ ] Mobile-first responsive; product grids 3-4 columns on desktop

## Architecture

### The prototypes are not React — the transform is manual but regular

The `.dc.html` files are written in a bespoke `dc-runtime` DSL, interpreted at runtime by a 1911-line `support.js` that CDN-loads React 18 and Babel from unpkg. **None of it runs in Next.js.** But the DSL is regular enough that the conversion is systematic rather than creative:

**Split every construct into *data* (liftable into the Server Component) and *behaviour* (must be reconstructed inside a client component).** The original table had one row for `renderVals()` calling it "derived values", which is a mis-trace: `renderVals()` is re-invoked every render and returns **bound event handlers and prebuilt React elements** in 8 of the 10 templates. Lifting it wholesale into a Server Component produces `Functions cannot be passed directly to Client Components` at build time — on routes this phase requires to be `○ (Static)`.

| `dc-runtime` | React/TSX | Side |
|---|---|---|
| `<x-dc> … </x-dc>` | the component's returned JSX | — |
| `{{ expr }}` | `{expr}` | — |
| `<sc-for list="{{ items }}" as="item"> … </sc-for>` | `{items.map((item) => ( … ))}` — **add a stable `key`** | data |
| **nested `<sc-for>`** (`Account.dc.html:95` orders → `:107` `o.items`) | nested `.map()`; key on both levels | data |
| `<sc-if value="{{ cond }}"> … </sc-if>` | `{cond && ( … )}` | data |
| `class Component extends DCLogic { state = {…} }` | `useState` in a **client** component | behaviour |
| `renderVals()` returning **plain values** | derived values — plain computation at render, `useMemo` only if measured | data |
| `renderVals()` returning **closures** (`onQ`, `onCat`, `inc`, `dec`, `remove`, `addToCart`, `openMenu`) | handlers created **inside** the client component — never passed from a Server Component | behaviour |
| `renderVals()` returning **`React.createElement(...)`** (`Shop.dc.html:197`, `Cart.dc.html:136`, `Series.dc.html:115`, `Storefront.dc.html:153`, `Account.dc.html:133`, `ProductDetail.dc.html:170`, `BlindBoxes.dc.html:176`) | delete the field; render the element in JSX. For images this becomes `<ProductImage>` anyway | behaviour |
| **class methods outside `renderVals()`** (`Cart.dc.html:130-131` `setQty`/`remove`; `Wishlist.dc.html:115`; `ProductDetail.dc.html:166,170`; `Shop.dc.html:161`/`BlindBoxes.dc.html:152` `catalog`) | pure helpers → module functions; state mutators → reducer actions or `useState` setters | mixed |
| `this.setState(updater)` (20 sites) | `setState` updater form in the client component | behaviour |
| **`componentDidMount` / `componentWillUnmount`** (`Shop.dc.html:158-159`) | `useEffect` with cleanup — see the skeleton decision below | behaviour |
| `<helmet><style> … </style></helmet>` | Tailwind utilities (Phase 03 tokens); arbitrary values where no utility fits | — |
| **`@media(max-width: N)` inside `<helmet>`** | invert to mobile-first using Phase 03's `--breakpoint-hcg-*` variants | — |
| `@keyframes hcgFloat/hcgTwinkle/hcgShim` | Phase 03's `--animate-*` | — |
| `class="hcg-card"` | Tailwind utilities | — |
| inline `<img src="../../assets/x.png">` | `<ProductImage seed={…} />` (Phase 04) | — |

**Product grids go through `<ProductCardLink>` (Phase 04), not `<ProductCard>` directly.** The screens stay Server Components; the wrapper owns the handlers. Passing `onAdd`/`onToggleLike` from a Server page is the build failure above.

**The Shop loading skeleton — decide, do not drift.** `Shop.dc.html:158-159` mounts an 850 ms timer that drives a `loading` state, eight `skeletons`, and a `countLabel: 'Loading toys…'`. It is a visible screen state the side-by-side check will compare against. **Decision: drop it.** The prototype needed it because `support.js` interpreted the DSL at runtime; the ported page is prerendered HTML with data already baked in, so there is nothing to wait for and an artificial 850 ms delay would be a regression. Record it as an intentional divergence so the parity review does not flag it as missing.

The `<style>` blocks inside each `<helmet>` are plain CSS using `hcg-*` class names — readable, portable, and the fastest route to visual parity is to convert them to utilities rather than to reason about the layout from scratch.

Note the prototypes **do not use the design-system components** — each screen re-implements markup with raw `<button>`/`<img>`/`<svg>` and `hcg-*` classes. So porting means *replacing* those ad-hoc implementations with the Phase 04 components (`Button`, `Chip`, `ProductCard`, `RarityTag`, …), not just transcribing. That is a quality upgrade, and it is where visual drift can creep in — hence the side-by-side check.

### Static-first filtering

Shop exposes **six** controls, not three: free-text query, category, series, price band, availability and sort, plus a collapsible filter drawer and clear-all (`Shop.dc.html:156` state, `:180-186` filtering, `:212-219` handlers). Blind Boxes adds tag chips — note its chips are `['All','New','Best Sellers','Limited','Secret']`, which are **tags, not rarity tiers** (`BlindBoxes.dc.html:93-94`); rarity is a property of lineup *figures*, not of products.

Reading any of this from `searchParams` would make the routes dynamic and break the free-tier model (Phase 02). Instead: the page is a **Server Component** that fetches the full product list at build time and passes it to a small **client** `<ProductGrid>` that filters and sorts in memory, using Phase 05's `ProductFilter` shape as its local filter type. With 12-16 products this is trivially fast, needs no pagination, and costs zero Worker invocations. Price bands come from Phase 05's `PRICING`, in VND — never re-derived here.

Optionally the client can mirror filter state into the URL with `history.replaceState` for shareable links — without `useSearchParams`, which would opt the route out of static rendering.

### Suggested order

Start with **Product Detail**. It is the densest screen (218 lines, gallery + lineup + stepper + related) and exercises nearly every component and both dynamic-route mechanisms. Getting it right validates the transform table before it is applied four more times. Then Shop (225 lines, the filtering model), Blind Boxes (201, reuses Shop's grid), Storefront (158, hero + composition), Series (124, simplest).

**Effort re-forecast: 16-22h, up from 10-14h.** The original figure assumed a transform table covering three construct classes; it actually needs eleven. This phase also builds **eight net-new composite components** (`product-grid`, `product-filters`, `product-gallery`, `blind-box-lineup`, `series-card`, `hero`, `benefits-strip`, `section-heading`) on top of six routes, a breakpoint-boundary responsive pass and a motion pass — several of them (a cross-fading gallery, a six-control filter bar) strictly harder than the Phase 04 ports budgeted at 6-9h for twelve components. Forecast per deliverable, not as a lump sum, and re-check after Product Detail.

## Related Code Files

- Modify (stubs created in Phase 06): `src/app/page.tsx` (Home)
- Modify: `src/app/shop/page.tsx`, `src/app/blind-boxes/page.tsx`
- Modify: `src/app/product/[slug]/page.tsx`, `src/app/series/page.tsx`, `src/app/series/[slug]/page.tsx`
- Create: `src/components/commerce/{product-grid,product-filters,product-gallery,blind-box-lineup,series-card}.tsx`
- Create: `src/components/marketing/{hero,benefits-strip,section-heading}.tsx`
- Reference only: `templates/{storefront,shop,blind-boxes,product,series}/*.dc.html`

## Implementation Steps

1. **Set up a side-by-side harness.** Serve `design/` over a static file server (`npx serve design`) so each `.dc.html` renders in one browser window with the Next.js version beside it. Without this, parity is guesswork. Note the prototypes need network access for the unpkg React/Babel CDN. This is also the harness for the design-system components — there is no `/dev/*` route in the app.

2. **Port `/product/[slug]` first.**
   - Server Component; `await params` (**Next 16 requires this** — sync access was removed).
   - `generateStaticParams()` from `listSlugs()`; `generateMetadata()` per product.
   - `<ProductGallery>` — client, hero image + thumbnail strip, cross-fade on select, images via `<ProductImage>`.
   - `<BlindBoxLineup>` — the six-figure grid with `<RarityTag>` showing rarity and odds. This is the brand's signature content: *"Six figures to collect — plus one secret you can only find by chance."*
   - Quantity stepper + add-to-cart (`<QuantityStepper>`, `<Button>`); the handler is a stub until Phase 09.
   - Related products via `relatedIds` → `<ProductCard>` grid.
   - `notFound()` for an unknown slug.

3. **Port `/shop`.** Server Component fetches the catalog; client `<ProductGrid>` + `<ProductFilters>` handle **all six controls** — query, category chips (`<Chip>`), series, price band (VND, from `PRICING`), availability, sort — plus the collapsible filter drawer, clear-all, and result count. Empty state in brand voice. The 850 ms skeleton is intentionally not ported (see above).

4. **Port `/blind-boxes`.** Reuses `<ProductGrid>` filtered to `category: 'blind-box'`, adding rarity-tier chips. Lean on Phase 07's grid rather than writing a second one.

5. **Port `/` (Storefront).** Hero with the two-colour pastel gradient (pink→sky) and the brand's hero copy, "fresh drops" `<ProductCard>` rail, benefits strip, series teaser. This is the highest-traffic page — mind the LCP image.

6. **Port `/series` and `/series/[slug]`.** Index of `<SeriesCard>`s (cover, brand, figure count, "from $X"); detail reuses `<ProductGrid>` filtered by `seriesId`.

7. **Responsive pass — test *at* the breakpoints, not at four arbitrary widths.** The prototypes use nine desktop-first breakpoints (430, 520, 560, 720, 820, 860, 900, 1000px, mapped in Phase 03). Checking 375/768/1280/1920 probes none of them: 768 sits below every header breakpoint and 1280 above every one, so the burger renders identically either way, and the grid's 4→2 step at 1000px is invisible between 768 and 1280. Test each relevant boundary at ±1px, plus 375 for the smallest layout. Grids: 1 column mobile → 2 tablet → 3-4 desktop, per the brand's layout guidance.

8. **Motion pass.** Confirm the signature interactions survived the port: `ProductCard` hover lift + image cross-fade, chip select fill, button press shrink, `--ease-bounce` on presses and `--ease-soft` on card lifts.

9. **Verify static output.** `npm run build` — every route including each product slug must still be `○ (Static)`, and `dynamicParams = false` still set on both dynamic routes.

10. **Re-measure the bundle.** `npm run size`; record the gzip delta against the Phase 06 figure here. This is the phase most likely to move the number.

11. **Commit** as `feat: port catalog screens to app router`.

## Success Criteria

- [ ] All six routes render fully with real repository data
- [ ] Side-by-side visual comparison against each `.dc.html` shows no material drift
- [ ] Product detail: gallery switching, lineup with correct odds (including a `1/144` secret), stepper clamping, related products
- [ ] All six Shop controls work client-side (query, category, series, price band, availability, sort) plus filter drawer and clear-all; result count is accurate; empty state is in brand voice
- [ ] Product grids render via `<ProductCardLink>`; no Server Component passes a function prop, and `next build` succeeds on `/`, `/product/[slug]` and `/series/[slug]`
- [ ] Every product tile is a real `<a href>` — keyboard-reachable and activatable
- [ ] Prices render as VND through `formatPrice`; no `$` appears anywhere in the rendered output
- [ ] The blind-box lineup renders a visually distinct pill for `super`, not a "Common" fallback
- [ ] `generateStaticParams()` produces one prerendered page per product and per series
- [ ] Build route table shows `○ (Static)` for every route
- [ ] Responsive verified at each mapped breakpoint boundary (±1px) plus 375, with no horizontal scroll
- [ ] `npm run size` re-run; gzip delta vs Phase 06 recorded here
- [ ] Signature motion (card lift + cross-fade, press shrink) present
- [ ] Unknown slug returns the 404 page
- [ ] No component reaches around the repository to import mock data
- [ ] `npm run build`, `typecheck`, `lint` clean

## Risk Assessment

- **Visual drift from the prototypes (Risk R3) — the main risk of this phase.** Replacing ad-hoc `hcg-*` markup with DS components changes rendering subtly, and 5 screens compound it. *Signal:* the side-by-side harness shows differences in spacing, radius, shadow or type. *Response:* port markup+CSS first for structural parity, then substitute components one at a time, re-checking. Where the DS component and the prototype genuinely disagree, **the design system wins** — the prototypes predate it and re-implement rather than consume it.
- **Effort underestimated (Risk R7).** Re-forecast to 16-22h after the red team found the transform table covered 3 of 11 construct classes and that this phase also builds 8 net-new components. *Signal:* Product Detail alone exceeds ~5h. *Response:* that screen is deliberately first as the calibration point; if it runs long, re-forecast Phase 08 before starting it rather than discovering the overrun twice.
- **A `renderVals()` field carrying a closure or a React element is lifted into the Server Component.** *Signal:* `Functions cannot be passed directly to Client Components` at build, or a serialisation error on an element-valued field. *Response:* the data/behaviour column in the transform table; handlers are constructed inside the client component, and element-valued fields are deleted rather than transformed.
- **A screen needs `searchParams` and silently goes dynamic.** *Signal:* `ƒ (Dynamic)` in the build table. *Response:* client-side filtering is the designed answer; use `history.replaceState` for shareable URLs, never `useSearchParams`.
- **Missing images make the catalog look broken (Risk R2).** *Signal:* grids of identical grey boxes. *Response:* Phase 04's `<ProductImage>` gives each product a *distinct, stable* pastel placeholder, which reads as intentional styling rather than breakage. Open Question 1 still needs an answer before launch.
- **`await params` forgotten.** Next 16 removed sync access. *Signal:* type error or runtime error on dynamic routes. *Response:* caught by `typecheck`; codemod `npx @next/codemod@canary next-async-request-api .` exists if it appears repeatedly.
