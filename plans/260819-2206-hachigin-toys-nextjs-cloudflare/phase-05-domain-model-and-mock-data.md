---
phase: 5
title: "Domain model + mock data repository"
status: todo
priority: P1
effort: "4-5h"
dependencies: [1, 2]
---

# Phase 5: Domain model + mock data repository

## Overview

Turn the domain model that currently exists only as scattered inline object literals across 10 `.dc.html` prototypes into a typed TypeScript schema, behind a **repository interface** that a Cloudflare D1 (or CMS) implementation can replace later without touching a single component. Also encode the business rules the prototypes imply — cart totals, discount and free-shipping thresholds, rarity tiers.

**This phase now runs *before* Phase 04, not alongside it.** File-level there is no overlap with Phases 03/04, which is why the original plan called it parallelizable. Contract-level that is false: `PriceTag` needs `formatPrice` and `RarityTag` needs `RarityTier`, and porting those components without the domain model is exactly how the currency and rarity defects reach Phase 07 undetected. `types.ts` and `pricing.ts` must exist before the component port begins; the seed data can still be authored in parallel with Phase 03.

## Requirements

**Functional**
- [ ] Typed entities: `Product`, `Series`, `BlindBoxFigure`, `CartLine`, `Order`, `WishlistItem`, `RarityTier`
- [ ] `ProductRepository` / `SeriesRepository` interfaces with async signatures
- [ ] An in-memory mock implementation with coherent, complete seed data
- [ ] Pure cart-pricing functions encoding the prototype's rules

**Non-functional**
- [ ] Every repository method is `async` even though the mock is synchronous — so a D1 swap needs no call-site changes
- [ ] No component imports mock data directly; all access goes through the repository
- [ ] Data volume kept modest to protect the Worker bundle budget (Risk R1)

## Architecture

### Why a repository interface rather than importing JSON

The user chose mock data now with D1 later. The only thing that makes "later" cheap is that call sites never learn where data comes from. So every screen calls `getProductBySlug(slug)`, never `products.find(…)`. Methods are `async` from day one: the mock resolves immediately, D1 will await a query, and no consumer changes.

Because every route is prerendered at build time (Phase 02's free-tier architecture), the mock repository runs during `next build` and its data is baked into static HTML — it never ships to the client, and never costs a Worker invocation.

### Schema — derived from the prototypes, not invented

Scouting extracted the shapes from `renderVals()`/`state` blocks across all 10 templates. The prototypes are inconsistent (prices sometimes numbers, sometimes pre-formatted strings; dates as `'Aug 12, 2026'`); this phase **normalises** them:

```ts
type RarityTier = 'common' | 'rare' | 'super' | 'secret';
type BadgeTone  = 'new' | 'hot' | 'secret' | 'sale';

interface Product {
  id: string;              // 'p1'…'p12' in prototypes → stable slug-friendly ids
  slug: string;            // NEW — prototypes had no URL identity; required for routing
  name: string;
  seriesId: string;        // NEW — was a free-text `series` string; now a real relation
  price: number;           // integer đồng (VND) — no decimals, round to 1.000₫
  compareAt?: number;      // integer đồng
  description?: string;
  images: string[];        // NEW — was single `img`; detail screen needs a gallery
  category: 'blind-box' | 'plush' | 'keychain' | 'mega';
  badge?: BadgeTone;
  rarity?: RarityTier;
  tags: string[];          // 'new' | 'best-seller' | 'limited' | 'secret'
  availability: 'in-stock' | 'pre-order' | 'sold-out';
  lineup?: BlindBoxFigure[];   // present when category === 'blind-box'
  relatedIds: string[];
}

interface BlindBoxFigure {
  name: string;
  rarity: RarityTier;
  ratio: string;           // '1/12', '1/144' — brand writes odds as ratios, keep as string
  image?: string;
}

interface Series {
  id: string;
  slug: string;
  name: string;
  brand: string;           // licensor/IP owner: 'POP MART' | 'HaChiGin' | 'Sanrio' | 'Kawaii Cove'
  coverImage?: string;
  figureCount: number;
  priceFrom: number;       // integer đồng
}

interface CartLine { productId: string; qty: number; }   // price resolved at render, never stored
interface WishlistItem { productId: string; addedAt: number; }

interface Order {
  id: string;              // '#HCG-20418'
  placedAt: string;        // ISO 8601 — normalised from the prototype's 'Aug 12, 2026'
  status: 'processing' | 'in-transit' | 'delivered';
  lines: CartLine[];
  total: number;           // integer đồng
}
```

Four deliberate changes from the prototype data, each with a reason:
- **`slug` added** — prototypes are single-file demos with no URLs; App Router needs a routable identity for `/product/[slug]`.
- **`seriesId` replaces free-text `series`** — the Series screen needs a real relation, not string matching.
- **`images[]` replaces single `img`** — the product-detail gallery has a hero plus a thumbnail strip.
- **`CartLine` stores only `productId` + `qty`** — the prototype duplicated name/price/img into each line, which lets cart data drift from catalog data. Price is resolved at render.

### Business rules

Verified verbatim from `templates/cart/Cart.dc.html:143-146`:

```js
const subtotal = items.reduce((n, i) => n + i.price * i.qty, 0);
const discount = subtotal >= 40 ? subtotal * 0.1 : 0;
const shipping = subtotal - discount >= 50 || subtotal === 0 ? 0 : 4.99;
const total    = subtotal - discount + shipping;
```

Plus the free-shipping nudge at `:154`: `'Add $' + (50 - (subtotal - discount)).toFixed(2) + ' more for free shipping'`.

The **shape** of these rules is preserved exactly; only the thresholds are re-denominated for VND (below). Two details are easy to get wrong and are faithful to the prototype: the free-shipping test runs against the **post-discount** amount, and an **empty cart ships free** (`subtotal === 0` short-circuits). The discount is labelled *"Collector discount"* and rendered with U+2212 (`−`), not a hyphen.

These are **rules, not data** — pure functions in `src/lib/pricing.ts`, unit-tested.

### Currency: VND (Validation Decision V1)

The prototypes are USD (`$14.99`, 2 decimals). The store is VND-only. This is a **re-denomination, not a runtime conversion** — no exchange rate exists anywhere in the code.

| Concern | VND rule |
|---|---|
| Storage | `price: number` = **integer đồng**. No decimals, no minor units — VND has no subunit in practice. |
| Formatting | `vi-VN` grouping with `.` separators and a trailing `₫`: **`349.000₫`**. One implementation in `formatPrice()`. |
| Rounding | All seed prices and thresholds are round to the nearest **1.000₫**. The 10% discount is rounded to the nearest 1.000₫ before use, so no total ever shows stray đồng. |

**Confirmed thresholds (Validation Decision V5).** These preserve the prototype's structure — the free-shipping threshold sits 40% above the discount threshold, so the "spend X more" nudge stays meaningful — using numbers realistic for the Vietnamese art-toy market:

| Rule | USD original | VND (confirmed) |
|---|---|---|
| Product price band | $9.99 – $19.99 | **199.000₫ – 899.000₫** |
| Collector discount 10% at | $40 | **500.000₫** |
| Free shipping at (post-discount) | $50 | **700.000₫** |
| Flat shipping fee | $4.99 | **30.000₫** |

**Plus the three Shop price bands**, which the original V5 table omitted:

| Band | USD original | VND |
|---|---|---|
| Low | `Under $15` | **Dưới 400.000₫** |
| Mid | `$15–$18` | **400.000₫ – 600.000₫** |
| High | `Over $18` | **Trên 600.000₫** |

All seven values — four rules plus three bands — live in a single `PRICING` constants object in `src/lib/pricing.ts`, and every render goes through `formatPrice()`. A later revision is a one-file change for the rules, though the seed prices themselves would need re-authoring.

## Related Code Files

- Create: `src/lib/domain/types.ts` (entities + enums)
- Create: `src/lib/domain/repository.ts` (interfaces)
- Create: `src/lib/data/products.ts`, `series.ts` (seed data)
- Create: `src/lib/data/mock-repository.ts` (in-memory implementation)
- Create: `src/lib/pricing.ts` (cart math + `formatPrice`)
- Create: `src/lib/pricing.test.ts`
- Reference only: `design/templates/*/*.dc.html` (the `<script type="text/x-dc">` blocks)

## Implementation Steps

1. **Write `types.ts`** from the schema above. Keep it dependency-free — pure types, no imports.

2. **Write `repository.ts`** — interfaces only, with a named consumer for every method:
   ```ts
   export interface ProductRepository {
     list(filter?: ProductFilter): Promise<Product[]>;   // /shop, /blind-boxes, /series/[slug], /cart, /wishlist, /
     getBySlug(slug: string): Promise<Product | null>;   // /product/[slug]
     getByIds(ids: string[]): Promise<Product[]>;        // related products on /product/[slug]
     listSlugs(): Promise<string[]>;                     // generateStaticParams + sitemap
   }
   export interface SeriesRepository {
     list(): Promise<Series[]>;                          // /series
     getBySlug(slug: string): Promise<Series | null>;    // /series/[slug]
     listSlugs(): Promise<string[]>;                     // generateStaticParams + sitemap
   }
   ```

   **Naming is `getBySlug`, everywhere.** An earlier draft promised "every screen calls `getProductBySlug(slug)`" in prose while declaring `getBySlug` in the interface. One name, used consistently.

   **Both accessors exist:** `getProductRepository()` *and* `getSeriesRepository()`. The draft specified only the first while defining two interfaces.

   **`ProductFilter` must cover what Shop actually has, which is six controls, not three.** `Shop.dc.html:156` declares `{ q, cat, series, price, avail, sort }` and `:180-186` filters on all of them:

   ```ts
   export interface ProductFilter {
     q?: string;                       // Shop.dc.html:184 — free-text over name/series
     category?: Product["category"];
     seriesId?: string;
     tags?: string[];
     rarity?: RarityTier;
     availability?: Product["availability"];   // Shop.dc.html:181
     priceBand?: PriceBandId;                  // Shop.dc.html:180
     sort?: "featured" | "price-asc" | "price-desc" | "newest";
   }
   ```

   Two consequences the draft missed:
   - **`sort: 'newest'` has nothing to sort on.** `Product` has no date field. The prototype sorts on an `isNew` flag (`Shop.dc.html:190`). Add `isNew: boolean` to `Product` (matching the prototype) or drop the option — decide here, before seed data is authored, not in Phase 07.
   - **The price bands are still USD.** `Shop.dc.html:180` hardcodes `'Under $15'` / `'$15–$18'` / `'Over $18'`. V1/V5 re-denominated four numbers and missed these three. They are user-visible thresholds of the same class, so they belong in `PRICING` alongside the others (see below).

   Where filtering runs is a separate question from where it is *typed*: Phase 06/07 keep Shop's interactive filtering client-side over the prerendered list to preserve static rendering. `ProductFilter` is still the one shared shape, used server-side for `category`/`seriesId` prerendering and reused as the client grid's local filter type — one vocabulary, not two.

3. **Author seed data.** Extract the real names, series and rarity ratios from the templates rather than inventing them — the brand voice matters ("Bunny Berry — Whole Series Box", `1 Secret · 1/144`). **Prices are re-denominated to VND**, not copied: map each USD price onto the 199.000₫-899.000₫ band, rounded to 1.000₫, keeping the relative ordering (a $19.99 mega box stays the most expensive). Target roughly **12-16 products across 4-5 series**, with at least one full blind-box `lineup` of 6 figures including a `secret` at `1/144`. Enough to fill 3-4 column grids on every screen without bloating the bundle. The four thresholds are confirmed (V5) — no further sign-off needed before authoring.

4. **Implement `mock-repository.ts`** — in-memory, implementing both interfaces, with filtering and sorting done in plain TS. Every method `async` despite being synchronous.

5. **Export singleton accessors** (`getProductRepository()`, `getSeriesRepository()`) so swapping to D1 later is one file change. Do **not** instantiate a client at module scope — a habit worth keeping now, because Workers isolates are reused across requests and long-lived DB clients cause "I/O on different requests" errors once D1 is real.

   **The same reasoning applies to the seed data itself, and the draft only applied it to clients.** The seed arrays live at module scope, which makes them **process-global** for the lifetime of the module instance. `Array.prototype.sort` mutates in place, so a `list({ sort: 'price-desc' })` call from `/shop` reorders the shared array, and whichever route that build worker prerenders next — `/` ("fresh drops"), `/blind-boxes`, `/series/[slug]` — bakes the reordered array into its static HTML. The result is prerendered output that depends on route scheduling: the homepage product order changes between builds for no visible reason, every route still reports `○ (Static)`, and CI stays green. The prototype gets this right and the plan dropped it: `Shop.dc.html:186-188` copies before sorting (`[...list].sort(…)`) in all three places.

   Requirements:
   - Type entities `readonly` / `ReadonlyArray` so in-place mutation is a compile error.
   - `Object.freeze` the seed arrays at module load (dev at minimum).
   - **Every repository method returns a fresh array** — `[...arr].filter(…).sort(…)` — never a reference into the seed.
   - Never hand out mutable references to nested arrays (`tags`, `relatedIds`, `lineup`) either.

6. **Write `pricing.ts`** — `calculateCartTotals(lines, products)`, `formatPrice(n)`, plus a `PRICING` constants object holding the four VND thresholds in one place. Pure, no I/O. `formatPrice` uses `Intl.NumberFormat('vi-VN')` grouping with a trailing `₫`; verify the output string is byte-identical in Node and `workerd` (ICU differences between runtimes are a real hydration-mismatch source — if they differ, hand-roll the grouping instead).

7. **Unit-test the pricing rules** — the boundaries are where bugs live: subtotal exactly **500.000₫** (discount applies), exactly **700.000₫** post-discount (shipping free), empty cart (free, not 30.000₫), and a case where the 10% discount pushes the total *below* the free-shipping threshold so shipping re-applies. Also test that the discount rounds to a whole 1.000₫. Add a lightweight test runner (`node --test` is built into Node 22 — no new dependency, which protects the bundle budget).

8. **Validate referential integrity** — every `seriesId`, `relatedIds` entry, and slug resolves; slugs are unique. A tiny script or test, run once.

9. **Test determinism.** Call `list({ sort: 'price-desc' })`, then `list()` with no filter, and assert the second result is still in the seed's declared order. This is the regression test for the in-place-sort hazard above, and it is cheap.

10. **Commit** as `feat: add typed domain model and mock data repository`.

## Success Criteria

- [ ] All entities typed in `types.ts` with no `any`
- [ ] Both repository interfaces defined with a named consumer per method; the mock implements them fully; **both** `getProductRepository()` and `getSeriesRepository()` are exported
- [ ] `ProductFilter` includes `q`, `availability` and `priceBand`, matching Shop's six actual controls (`Shop.dc.html:156,180-186`)
- [ ] `sort: 'newest'` either has a field to sort on (`isNew`) or has been removed — not left dangling for Phase 07
- [ ] The three VND price bands live in `PRICING` alongside the four rule thresholds — seven values, one object
- [ ] Seed entities are `readonly`; every repository method returns a fresh array; `list()` after a sorted call still returns the declared order
- [ ] 12-16 products across 4-5 series, at least one with a complete 6-figure lineup including a secret
- [ ] Every repository method returns a Promise
- [ ] `listSlugs()` returns every product/series slug (feeds `generateStaticParams`)
- [ ] Pricing tests pass, including all four boundary cases and the 1.000₫ discount rounding
- [ ] Referential integrity check passes — no dangling `seriesId` or `relatedIds`
- [ ] `formatPrice()` is the only place currency is rendered, and outputs `349.000₫` form
- [ ] Every price is an integer đồng — no float, no decimals anywhere in the seed data
- [ ] `formatPrice()` produces identical output under Node and `workerd`
- [ ] The four VND thresholds live in one `PRICING` constants object
- [ ] `npm run typecheck` clean

## Risk Assessment

- **Schema guesses wrong because the real product data is missing.** `design/project/pages/` — documented to hold the real copy, prices and photography — is absent from this checkout (Open Question 2 in `plan.md`). *Signal:* the user supplies the real catalog later and it does not fit these types. *Response:* the schema is derived from the templates' actual literals plus four justified normalisations, so it is grounded rather than invented; the repository interface means a reshape touches `types.ts` + the mock, not the screens.
- **Seed data bloats the Worker bundle (feeds Risk R1).** *Signal:* Phase 02's measured size jumps after this phase. *Response:* prerendering means seed data is consumed at build time and baked into HTML — it should not reach the Worker at all. Verify this assumption when re-measuring in Phase 10; if data *is* in the bundle, something is fetching at request time and should not be.
- **Module-global seed data mutated in place by sorting.** *Signal:* the homepage "fresh drops" order differs between otherwise-identical builds; a route's prerendered order depends on which route the build worker handled first. Nothing fails — build passes, every route is `○ (Static)`, CI is green. *Response:* `readonly` types, frozen seeds, copy-before-sort, and the determinism test in step 9. The same hazard becomes cross-request state leakage inside a reused Workers isolate the moment anything fetches at request time.
- **The four VND thresholds are confirmed (V5); the three Shop price bands were not.** *Signal:* Phase 07 invents its own VND buckets outside `PRICING`. *Response:* the bands are specified above and live in `PRICING` with everything else, so there is nothing left to invent.
- **`Intl.NumberFormat('vi-VN')` behaves differently in Node vs `workerd`.** Workers ship a trimmed ICU; a locale that formats one way at build time and another at runtime produces a hydration mismatch on every price on the page. *Signal:* prices render differently in `npm run preview` than in `next dev`, or React reports a text-content mismatch. *Response:* step 6 tests this explicitly; the fallback is a hand-rolled grouping function, which is ten lines and removes the dependency on runtime ICU entirely.
- **Cart pricing rules misread from the prototype.** *Signal:* totals in the ported Cart screen disagree with `templates/cart/Cart.dc.html` running in a browser. *Response:* the four boundary tests; and the prototype can be run locally to compare outputs directly.
