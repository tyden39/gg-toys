---
phase: 4
title: "Component library port (12 components)"
status: todo
priority: P1
effort: "6-9h"
dependencies: [2, 3, 5]
---

# Phase 4: Component library port (12 components)

## Overview

Port all 11 design-system components from `design/components/**/*.jsx` into typed TSX with correct React Server Component boundaries, converting their inline `style={{ … }}` objects to Tailwind utilities backed by the Phase 03 theme. Add a 12th (`Textarea`), introduce `<ProductImage>` — the seam that lets the site ship despite there being **zero image files in the repo** — and `<ProductCardLink>`, the client wrapper that lets Server screens render product grids at all.

**This phase now depends on Phase 05.** Two of the `.d.ts` contracts are unimplementable without the domain model: `PriceTag` needs `formatPrice`, `RarityTag` needs `RarityTier`. Porting them blind is how the currency and rarity defects reach Phase 07 undetected.

## Requirements

**Functional**
- [ ] All 11 DS components as `.tsx`, plus a 12th (`Textarea`), with the **four documented contract deviations** below applied
- [ ] `"use client"` on exactly the 9 that need it — no more, no less
- [ ] `<ProductImage>` renders a deterministic pastel SVG placeholder when `src` is absent
- [ ] `<ProductCardLink>` client wrapper exists so Server Components can render product grids
- [ ] Every variant/size/state verified against `design/components/*/*.card.html` served locally — **no `/dev/*` route is added**

**Non-functional**
- [ ] Visual parity with `design/components/**/*.card.html` showcase pages
- [ ] Zero hydration warnings
- [ ] No component imports a mock-data module directly (Phase 05 owns data; `formatPrice` and the `RarityTier` type are pure and may be imported)
- [ ] `npm run size` re-run and the gzip delta against Phase 02's baseline recorded here

## Architecture

### The components are genuinely near-drop-in

Scouting confirmed these are idiomatic React function components — `import React from 'react'` + `export function X()`, real JSX, **zero** `window`/`document`/`localStorage` usage, no refs, no portals, no `useEffect`. They are not entangled with the `dc-runtime` DSL. `design/_ds_bundle.js` (the 924-line IIFE that registers onto `window.HaChiGinToysDesignSystem_a6b100` and requires a global `React`) is a build artifact for the static-HTML demo context — **it is dead weight and gets deleted, not ported.**

### The `.d.ts` files are a starting point, not a frozen contract

The earlier draft required "props matching their `.d.ts` contracts **exactly**" and told the implementer to use the typings "verbatim as the contract." That criterion is false: four things the plan requires elsewhere are impossible under the original signatures. Each deviation below is deliberate, and each is recorded so Phase 07 does not rediscover it as a bug.

| Component | Original contract | Why it cannot stand | Deviation |
|---|---|---|---|
| `PriceTag` | `PriceTag.jsx:6,8` — `currency = '$'` and ``fmt = n => `${currency}${Number(n).toFixed(2)}` `` | Prefix symbol, two decimals. With Phase 05's integer đồng, `<PriceTag price={349000}/>` renders **`$349000.00`**; passing `currency="₫"` gives `₫349000.00` — wrong position, wrong grouping, wrong precision. `ProductCard.jsx:73` renders prices *only* through this component, so every grid on every screen is affected while `/cart` (which uses `formatPrice`) shows `349.000₫`. Phase 05's "`formatPrice()` is the only place currency is rendered" is otherwise unsatisfiable | **Drop the `currency` prop.** Format via `formatPrice` from Phase 05, or accept an injected `format?: (n: number) => string` defaulting to it |
| `RarityTag` | `RarityTag.d.ts:4` — `'common' \| 'rare' \| 'secret'` (3 tiers) | Phase 05's `RarityTier` has **4**, correctly: the prototypes carry `super` with its own coral treatment (`ProductDetail.dc.html:36`, `.hcg-rar.super{background:#FFE7DE;color:var(--coral-500)}`) and real data uses it (`ProductDetail.dc.html:188` `rar:'super'`; `BlindBoxes.dc.html:168` maps `'Super Rare'→'super'`). `RarityTag.jsx:12` resolves misses as `map[rarity] \|\| map.common`, so a Super Rare 1/48 figure renders as a blue **"Common"** pill — passing typecheck, lint and build. The DS component is strictly *less* capable than the markup it replaces | **Extend to 4 tiers** using the prototype's coral. Type the map `satisfies Record<RarityTier, …>` so a missing tier is a compile error |
| `ProductCard` | `ProductCard.d.ts:2-20` — no `id`, `slug`, `href`, or `seed`; root is `<div onClick={onOpen}>` (`ProductCard.jsx:26-29`) | Two separate blockers. (a) `<ProductImage seed>` is specified to hash the *product id* — which the card does not receive, so "a stable, distinct placeholder per seed" is unmeetable in the one place it matters, the grid. (b) No `href` means zero crawlable `<a>` to any product: the sitemap lists 12-16 URLs with no internal link graph, keyboard users cannot reach or open a product at all, middle-click and open-in-new-tab are dead, and `next/link` prefetch never engages. Phase 10's Lighthouse ≥ 90 on Accessibility *and* SEO both fail on the site's primary interaction | **Add required `id` (or `seed`) and `href`.** Render the root as `next/link`; keep `onAdd`/`onToggleLike` as nested interactive elements outside the anchor with `stopPropagation`. `onOpen` becomes optional/removed |
| `Input` | `Input.d.ts:3-15` — 10 props, none of `id`, `name`, `required`, `onBlur`, `aria-*`, or an index signature | Phase 08 requires inline errors tied to inputs via `aria-describedby` and `aria-invalid`, plus labels bound to inputs. None of it types. The source `.jsx` *does* spread `...rest` onto the inner `<input>` (`Input.jsx:17,44`) — the escape hatch exists in the implementation and was dropped by the typings | **Extend with `Omit<ComponentPropsWithoutRef<'input'>, …>`**, preserve the rest-spread, and wire `aria-invalid={invalid}` so the visual `invalid` state is also announced |
| *(new)* `Textarea` | does not exist | `Contact.dc.html:81` is a `<textarea rows="5">`; the DS has no textarea, and grepping the whole plan for `textarea` returned zero hits. Without it Phase 08 either hand-rolls a raw element outside the design system or blocks | **Add as a 12th component**, same treatment as `Input` |

### Server Components cannot pass handler props — the wrapper is mandatory

The earlier draft claimed that marking handler-taking components `"use client"` *"avoids a class of confusing 'Event handlers cannot be passed to Client Component props' errors during Phases 07-08."* **That is backwards.** The error is *caused* by a Server Component passing a function across the RSC boundary; making the child a Client Component is the precondition for it, not the cure.

The draft then compounded it: *"screens in Phases 07-08 stay Server Components that compose these leaves."* Phase 07 renders a `<ProductCard>` rail on `/` and a related-products grid inside the Server `/product/[slug]` page; Phase 08 renders a `<ProductCard>` grid on `/wishlist`. `ProductCard.d.ts:16-18` requires `onToggleLike`, `onAdd` and `onOpen` to be functions. All three pages would fail `next build` with `Functions cannot be passed directly to Client Components`. Only Shop and Blind Boxes were given a client wrapper.

So this phase ships **`<ProductCardLink>`** — a client component that receives only serialisable product data (`id`, `slug`, `href`, `title`, `series`, `price`, `compareAt`, `badge`, `rarity`, image seeds) and creates the handlers itself, delegating to the Phase 09 store once it exists. Server screens render `<ProductCardLink {...product} />` and never touch a function. Every product surface in Phases 07-09 goes through it.

### Client boundaries — the 9

Scouting found only 4 components using `useState`. But **any component accepting a function prop cannot receive that prop from a Server Component** — `Button` (`onClick`), `IconButton` (`onClick`), `Chip` (`onClick`) and `QuantityStepper` (`onChange`) are pure by body yet interactive by API. The rule this phase adopts: **a component whose props include a handler is marked `"use client"`, and any Server screen that needs one composes it through a client wrapper that owns the handler.** The `"use client"` marking makes the component *usable* from a client parent; it does not make it receivable from a server parent.

| Component | Lines | State | Handler props | Boundary |
|---|---|---|---|---|
| `display/Badge` | 29 | none | none | **Server** ✅ |
| `display/PriceTag` | 20 | none | none | **Server** ✅ |
| `display/RarityTag` | 23 | none | none | **Server** ✅ |
| `forms/Button` | 66 | none | `onClick` | `"use client"` |
| `forms/IconButton` | 50 | none | `onClick` | `"use client"` |
| `display/Chip` | 28 | none | `onClick` | `"use client"` |
| `forms/QuantityStepper` | 35 | none (controlled) | `onChange` | `"use client"` |
| `forms/Input` | 48 | `useState` | `onChange` | `"use client"` |
| `forms/SearchBar` | 45 | `useState` | `onChange`, `onSubmit` | `"use client"` |
| `commerce/FavoriteButton` | 30 | `useState` + `setTimeout` | `onToggle` | `"use client"` |
| `commerce/ProductCard` | 92 | `useState` (hover) | `onToggleLike`, `onAdd`, `onOpen` | `"use client"` |
| `forms/Textarea` *(new)* | — | none | `onChange` | `"use client"` |
| `commerce/ProductCardLink` *(new wrapper)* | — | none | creates its own | `"use client"` |

Net: **9 of the 12 DS components are client, 3 are server**, plus the `ProductCardLink` wrapper. Marking the handler-only components as client is cheap — they are tiny and always render inside interactive screens anyway. What actually prevents the "Event handlers cannot be passed to Client Component props" build failure is the wrapper, not the marking.

### Styling conversion

Source components style entirely through inline `style={{ background: 'var(--surface-card)', … }}` objects. Since Phase 03 put those same values behind Tailwind utilities, conversion is mechanical:

| Source inline style | Ported |
|---|---|
| `background: 'var(--surface-card)'` | `bg-surface-card` |
| `borderRadius: 'var(--radius-xl)'` | `rounded-xl` |
| `boxShadow: 'var(--shadow-sm)'` | `shadow-sm` |
| `color: 'var(--text-strong)'` | `text-ink-strong` |
| `transition: 'all var(--dur-med) var(--ease-soft)'` | `transition-all duration-[var(--dur-med)] ease-soft` |
| `background: 'var(--surface-secret)'` | `bg-[image:var(--surface-secret)]` (gradient — no utility) |

Variant/size maps become lookup objects of class strings rather than style objects. The `style?: CSSProperties` escape-hatch prop present on all 11 source components is **kept** (and carried into `Textarea`) — screens in Phases 07-08 rely on it for one-off positioning.

### The image problem (Risk R2)

There are **no image files anywhere in the repo**. Every template references `../../assets/product-*.png`, `mascot.png`, `logoHaChiGin.png` — all dangling. `ProductCard` takes `image` and `image2` (the hover-reveal). Without a solution, every product surface renders broken images.

`<ProductImage>` solves it behind a seam: given a `src`, it renders the image; given none, it generates a deterministic pastel SVG data-URI placeholder — the `box(a,b)` pattern already prototyped at `design/components/commerce/commerce.card.html:13`:

```js
const box=(a,b)=>`data:image/svg+xml;utf8,${encodeURIComponent(
  `<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 120 120'>
     <rect x='18' y='30' width='84' height='70' rx='12' fill='${a}'/>
     <path d='M18 42 L60 30 L102 42 L60 54 Z' fill='${b}'/>
     <circle cx='60' cy='72' r='16' fill='#fff' opacity='.85'/>
   </svg>`)}`;
```

Rounded box + lid triangle + highlight circle, parameterised by two hex colours, already using `encodeURIComponent` (not `btoa`) — so it is SSR-safe in `workerd` as written. The port derives the colour pair from a hash of the product id so each product gets a stable, distinct placeholder. **Confirmed as the shipping approach (Validation Decision V2).** When real photography arrives, populating `src` changes nothing else.

## Related Code Files

- Create: `src/components/ui/{button,icon-button,input,textarea,search-bar,quantity-stepper}.tsx`
- Create: `src/components/ui/{badge,chip,price-tag,rarity-tag}.tsx`
- Create: `src/components/commerce/{favorite-button,product-card,product-card-link,product-image}.tsx`
- Create: `src/components/ui/index.ts`, `src/components/commerce/index.ts` (barrel exports)
- Create: `src/lib/placeholder-image.ts` (deterministic SVG data-URI generator)
- Reference only: `design/components/**/*.jsx`, `*.d.ts`, `*.card.html`, `*.prompt.md`
- Delete (never port): `design/_ds_bundle.js` stays in `design/` as reference but is never imported

## Implementation Steps

1. **Port the 3 pure display components first** — `Badge`, `PriceTag`, `RarityTag`. Smallest, no boundary questions, and they validate the whole styling-conversion approach before it is applied 9 more times. Convert `.d.ts` signatures into real TSX prop interfaces — **applying the documented deviations above**, not verbatim:
   - `PriceTag`: drop `currency`, render through Phase 05's `formatPrice`. Verify with a VND value (`349000`), not the USD demo data in `commerce.card.html:13-16` — checking against the USD showcase would *confirm* the defect.
   - `RarityTag`: 4 tiers, `super` in coral per `ProductDetail.dc.html:36`, map typed `satisfies Record<RarityTier, …>`.
   - `Badge`: unchanged.

2. **Port the interactive primitives** — `Button`, `IconButton`, `Chip`, `QuantityStepper`, `Input`, `SearchBar`, all with `"use client"`. Preserve every documented variant and size:
   - `Button`: `variant` primary|secondary|ghost|subtle × `size` sm|md|lg, plus `block`, `disabled`, `iconLeft`, `iconRight`, `type`
   - `IconButton`: `variant` soft|primary|ghost × `size` sm|md|lg, plus required `label` (accessibility — keep it required), `active`
   - `Input`: `size` sm|md, `invalid`, `disabled`, `block`, `iconLeft` — **extended** with the native input props (`id`, `name`, `required`, `onBlur`, `aria-*`) via `Omit<ComponentPropsWithoutRef<'input'>, …>`, preserving the source's `...rest` spread (`Input.jsx:17,44`) and wiring `aria-invalid={invalid}` so the visual state is announced
   - `Textarea` **(new, 12th component)**: same prop treatment as `Input`, `rows` defaulting to 5 to match `Contact.dc.html:81`. Without it Phase 08's message field has no design-system home
   - `QuantityStepper`: `min`/`max` clamping behaviour
   Preserve the press states the brand specifies: buttons/chips scale to `0.9-0.95` on press via `--ease-bounce`.

3. **Build `src/lib/placeholder-image.ts`** — port the `box(a,b)` generator from `commerce.card.html:13` (quoted in full above). Signature: `placeholderImage(seed: string): string` returning a `data:image/svg+xml,…` URI, picking its colour pair deterministically from the DS pastel ramps by hashing `seed`. Must be pure and SSR-safe — keep the source's `encodeURIComponent` and do not switch to `btoa`, which is not reliably available in both Node and `workerd`.

4. **Build `src/components/commerce/product-image.tsx`** — props `{ src?, alt, seed, className?, priority? }`. With `src`: render `next/image`. Without: render the generated SVG placeholder inside the radial-glow "well" the brand specifies (`radial-gradient(…var(--color-pink-50), var(--color-surface-sunken))`). Keep the API identical in both branches so swapping in real photos is a data change only.

5. **Port `FavoriteButton`** — `useState` for the pop animation (scale to `1.18` then settle, per the brand's motion spec) with `setTimeout` cleanup. Guard the timer in an effect cleanup so a fast unmount cannot set state on an unmounted component.

6. **Port `ProductCard`** — the centrepiece, and the only genuinely composite component. It composes `Badge` + `PriceTag` + `FavoriteButton`, and its signature interaction is the hover: card lifts `translateY(-6px)` and the primary image cross-fades to `image2`. Route both images through `<ProductImage>`.

   Props: `id, slug, href, title, series, price, compareAt, image, image2, badge, liked, onToggleLike, onAdd, style` — **`id`/`slug`/`href` added, `onOpen` removed**, per the deviation table. The root becomes `next/link href={href}`; `FavoriteButton` and the add-to-cart button sit outside the anchor (or call `stopPropagation`) so they do not trigger navigation. `id` feeds `<ProductImage seed>`, which is what makes placeholders stable and distinct per product.

   Two source defects worth fixing rather than transcribing: `ProductCard.jsx:81-82` mutates `e.currentTarget.style.transform` on `onMouseDown`/`onMouseUp` with no reset on `onMouseLeave`, so the press-shrink sticks if you drag off the card, and there is no touch equivalent. The hover-only `image2` cross-fade (`:24,46-51`) is inert on touch devices — acceptable, but state it rather than treating the 375px checkpoint as passing.

7. **Build `<ProductCardLink>`** — the client wrapper. Takes only serialisable product data, creates `onAdd`/`onToggleLike` itself (no-op stubs until Phase 09 lands the store), and renders `<ProductCard>`. This is what lets `/`, `/product/[slug]` and `/wishlist` stay Server Components while still showing product grids; without it those three routes fail `next build`.

8. **Barrel exports** in `index.ts` per folder so screens import from `@/components/ui` rather than deep paths.

9. **Verify every variant against the existing showcases.** `design/components/{commerce,display,forms}/*.card.html` already render each component across its variants; serve `design/` locally and compare. **No `/dev/components` route is created** (user decision) — a `(dev)` route group strips the URL segment but not the build, so it would deploy publicly at `/dev/components`, be crawlable under Phase 10's allow-all robots policy, and would be the single largest client chunk in the app (it imports all 9 client components at once) while counting against the 3 MiB budget. If a scratch gallery helps while working, keep it outside `src/app/` and delete it before this phase commits.

   Note the showcases use USD demo data (`commerce.card.html:13-16`, `price={14.99}`). When checking `PriceTag`/`ProductCard`, substitute VND values — otherwise the harness confirms the very defect this phase exists to fix.

10. **Verify boundaries.** Confirm no `"use client"` on `Badge`/`PriceTag`/`RarityTag`; confirm `<ProductCardLink>` compiles when rendered from a Server Component with no function props; confirm zero hydration warnings.

11. **Re-measure the bundle.** Run `npm run size` and record the gzip delta against Phase 02's baseline in this file.

12. **Commit** as `feat: port design system components to typed tsx`.

## Success Criteria

- [ ] All 12 components exist as `.tsx`; props match their `.d.ts` contracts **except the four documented deviations**, each of which is recorded in code comments
- [ ] `PriceTag` renders `349.000₫` for `price={349000}` — no `$`, no decimals
- [ ] `RarityTag` renders a **distinct** pill for every one of the four `RarityTier` values; the map is `satisfies Record<RarityTier, …>` so omitting one is a compile error
- [ ] `ProductCard` root is a real `<a href>` — reachable and activatable by keyboard, middle-clickable, and its nested add/favorite controls do not navigate
- [ ] `Input` and `Textarea` accept `id`/`name`/`aria-*` and set `aria-invalid` when `invalid`
- [ ] `<ProductCardLink>` renders from a Server Component with no function props and `next build` succeeds
- [ ] `Badge`, `PriceTag`, `RarityTag` render as Server Components (no `"use client"`)
- [ ] **No `/dev/*` route exists in `src/app/`**
- [ ] Visual parity confirmed against `design/components/*/*.card.html` side by side, using VND values for price surfaces
- [ ] `npm run size` re-run; gzip delta vs Phase 02 baseline recorded here
- [ ] `<ProductImage>` renders a stable, distinct pastel placeholder per seed — verified in a real grid, where the seed comes from `ProductCard`'s `id` — and switches to a real image when `src` is supplied
- [ ] `ProductCard` hover performs the lift + image cross-fade
- [ ] `FavoriteButton` performs the pop-to-1.18-and-settle animation
- [ ] No component imports mock data or `design/_ds_bundle.js`
- [ ] `npm run build` and `npm run typecheck` clean

## Risk Assessment

- **Visual drift during the inline-style → utility conversion (Risk R3).** Converting a dozen components' worth of style objects by hand invites small errors that compound across 10 screens. *Signal:* a component differs from its `.card.html` reference when compared side by side. *Response:* port the 3 display components first and validate the approach before scaling it; keep the reference HTML open side by side; where a value has no clean utility, use an arbitrary value with the token (`shadow-[var(--shadow-inset)]`) rather than approximating.
- **Over-eager `"use client"` pushes the whole tree client-side.** If a screen's root becomes a client component, prerendering benefits shrink and the bundle grows — which feeds Risk R1. *Signal:* Phase 10's prerender audit shows bloat, or the bundle jumps. *Response:* client boundaries stay at the *leaf* components listed here; screens in Phases 07-08 stay Server Components that compose these leaves.
- **Placeholder images look obviously fake and the site reads as unfinished.** *Signal:* stakeholder review. *Response:* this is the honest state — there is no photography (Open Question 1 in `plan.md`). The `<ProductImage>` seam means resolving it later is a data change, not a rework.
- **`setTimeout` in `FavoriteButton` fires after unmount.** *Signal:* React state-update-on-unmounted warning. *Response:* clear the timer in an effect cleanup. The source `.jsx` does not do this; the port should improve on it.
