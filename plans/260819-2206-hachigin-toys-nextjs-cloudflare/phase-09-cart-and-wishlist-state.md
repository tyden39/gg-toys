---
phase: 9
title: "Cart & wishlist client state"
status: todo
priority: P2
effort: "4-6h"
dependencies: [7, 8]
---

# Phase 9: Cart & wishlist client state

## Overview

Replace the placeholder state in Cart, Wishlist, the header badge and every add/favorite button with one real, persisted client store. This is what turns ten static screens into something that behaves like a store — while keeping the site fully prerendered and free to host, because all of it runs in the browser.

## Requirements

**Functional**
- [ ] Cart: add, remove, change quantity; persists across reloads
- [ ] Wishlist: toggle favorite from anywhere; persists across reloads
- [ ] Header cart badge reflects live item count
- [ ] `<ProductCard>` and product detail wire to real actions
- [ ] Wishlist "move to cart" works

**Non-functional**
- [ ] Zero hydration mismatch — this is the central technical challenge
- [ ] State survives reload via `localStorage`
- [ ] No server state, no Worker invocations, no cost
- [ ] Corrupt, stale, hostile or oversized persisted data degrades gracefully
- [ ] State survives a tab close mid-interaction, and two open tabs do not destroy each other's changes

## Architecture

### Why client-only

Every route is prerendered to static HTML (Phase 02/06). Server-side cart state would require request-time rendering, which means Worker invocations, dynamic routes, and eventually a session store — directly against the free-tier goal. `localStorage` + React context costs nothing, needs no backend, and is the correct scope for a site with no checkout (a plan non-goal).

The tradeoff, stated plainly: cart is per-device and per-browser, and clearing site data clears the cart. That is acceptable for this scope and is exactly what a future D1-backed account system would replace.

### The hydration problem — the real work of this phase

Prerendered HTML is generated at build time with an **empty** cart. The browser then reads `localStorage` and may have three items. Rendering the real count on the first client pass produces a server/client mismatch, which React reports as a hydration error and which can visibly flash.

The fix is a deliberate two-pass render:

1. Server and first client render both use the **initial (empty) state** — identical markup, no mismatch.
2. An effect after mount loads `localStorage` and commits the real state; the UI updates on the second pass.
3. Anything count-dependent renders a stable neutral until mounted — the cart badge is hidden (not "0", which would flicker to "3"), and cart contents show a brief skeleton.

A `useHydrated()` hook (false during SSR and first render, true after mount) makes this explicit and reusable rather than ad hoc per component. `suppressHydrationWarning` is **not** an acceptable substitute — it hides the symptom and leaves the flash.

### Store shape

Deliberately minimal, and aligned with Phase 05's `CartLine` (`productId` + `qty` only):

```ts
interface StoreState {
  cart: CartLine[];
  wishlist: WishlistItem[];
}
```

Product details are **not** duplicated into the store. Screens resolve `productId` against the prerendered catalog they already hold — which is only true because Phase 06/08 explicitly require `/cart`, `/wishlist` and every wishlist-aware product surface to prerender the full catalog into their payload. Without that requirement this sentence is an assumption with nothing behind it, and the fallbacks are all bad (client-side seed import, denormalised `localStorage`, or request-time fetching). This means a price change in the catalog is reflected immediately in an existing cart, rather than a stale copy persisting in `localStorage` forever — the bug the prototype's denormalised cart lines would have had.

React Context + `useReducer` is sufficient here; no state library is added. That is also a bundle-budget decision (Risk R1).

### Persistence and resilience

The payload is tiny — `{productId, qty}[]` — so **write synchronously on mutation**. If a debounce is kept for any reason, it must be flushed on `pagehide` and on `visibilitychange: hidden`; otherwise a user who adds an item and immediately closes the tab (or is backgrounded on mobile Safari) loses the write, and the success criterion "state persists across reload" still passes because a manual reload is always slower than the debounce window.

**Reconcile across tabs.** Each tab holds its own `useReducer` state hydrated at its own mount time, so without reconciliation two tabs silently clobber each other: tab A adds a fourth item and writes `[4]`; tab B, still holding the three it read at mount, removes one and writes `[2]` — destroying A's addition while A's UI still shows four. Add a `window.addEventListener('storage', …)` handler that dispatches `HYDRATE` with the validated incoming payload. Two open tabs is the normal pattern for a catalog site, not an edge case.

**Validate as a schema, not as a list of remembered cases.** Persisted data is untrusted input: older schema, hand-edited, written by an extension, or referencing products that no longer exist. Specify it as:

- cap the raw string length before `JSON.parse`;
- `Array.isArray` on both collections (the earlier spec never checked the containers, only the items);
- `Number.isSafeInteger(qty) && qty >= 1 && qty <= MAX_QTY` — an integer check *and* an upper bound;
- cap the number of lines (e.g. 100);
- drop unknown `productId`s;
- fall back to empty state on any parse or shape error rather than crashing.

**Clamp inside `HYDRATE`, not in the add path.** The earlier draft put "quantities clamp to a sane max" in the reducer's `ADD_TO_CART` — but hydration dispatches `HYDRATE`, so the clamp sat on a path the persisted data never travels. A stored `qty: 1e308` passes a positive-number check, and `calculateCartTotals` then yields `subtotal = Infinity`, `discount = Infinity`, `total = NaN`, rendering `NaN₫` across the cart and the header badge while the free-shipping nudge shows `-Infinity`. A stored `qty: 0.5` silently produces fractional-đồng totals that violate Phase 05's integer-đồng criterion.

Version the payload (`{ v: 1, cart: [], wishlist: [] }`) so a future schema change can migrate or discard cleanly — the version envelope is also the natural hook for the `storage` listener.

## Related Code Files

- Create: `src/lib/store/{store-provider,store-context,store-reducer,persistence}.ts(x)`
- Create: `src/lib/hooks/{use-cart,use-wishlist,use-hydrated}.ts`
- Modify: `src/app/layout.tsx` (wrap in `<StoreProvider>`)
- Modify: `src/components/layout/cart-button.tsx` (live count)
- Modify: `src/components/commerce/product-card.tsx` (real `onAdd`/`onToggleLike`)
- Modify: `src/app/cart/page.tsx`, `src/app/wishlist/page.tsx`, `src/app/product/[slug]/page.tsx`

## Implementation Steps

1. **Build the reducer** — actions: `ADD_TO_CART`, `REMOVE_FROM_CART`, `SET_QTY`, `CLEAR_CART`, `TOGGLE_WISHLIST`, `HYDRATE`. Pure, no I/O, unit-testable. Adding an existing product increments rather than duplicating; `SET_QTY` to 0 removes the line; quantities clamp to a sane max.

2. **Build persistence** — versioned `localStorage` read/write with a validator. Guard every access in a `try/catch` (Safari private mode throws on write) and treat failure as "persistence unavailable", not "app broken". Debounce writes.

3. **Build `<StoreProvider>`** — client component wrapping the app. Initial state is always empty; a mount effect dispatches `HYDRATE` with validated persisted data. Mount it in `layout.tsx` **inside** the shell so Header can consume it.

   Because it lives in the root layout, a throw here is **not** catchable by `error.tsx` — a root error boundary does not cover the root layout's own subtree. Phase 06 therefore ships `global-error.tsx`; without it, a Safari private-mode user gets a blank page, contradicting this phase's "no crash, no blank screen" criterion.

4. **Build `useHydrated()`** — returns false on server and first client render, true after mount. This is the guard used everywhere count-dependent UI renders.

5. **Wire `<CartButton>`** — hide the badge entirely until hydrated, then show the live count. Verify no flash of "0".

6. **Wire `<ProductCard>`** — `onAdd` dispatches `ADD_TO_CART`; `onToggleLike` dispatches `TOGGLE_WISHLIST`; `liked` reads from the store. Preserve the heart's pop animation from Phase 04 and give add-to-cart brief visual feedback ("Added!") — the brand's whole register is tactile and playful, and a silent add feels broken.

7. **Wire `/cart`** — replace Phase 08's temporary `useState` with `useCart()`. Line quantity and removal dispatch; totals recompute through `calculateCartTotals()`. Show a skeleton until hydrated, then real contents or the empty state.

8. **Wire `/wishlist`** — real items, remove, and move-to-cart (adds to cart and removes from wishlist in one dispatch).

9. **Wire product detail** — add-to-cart honours the quantity stepper value; the favorite button reflects and toggles wishlist state.

10. **Test the whole loop end to end**: add from Shop → badge increments → open Cart → change quantity → totals update → reload → state persists → remove all → empty state. Then repeat for wishlist. Then reload on every one of the 11 routes and confirm a clean console.

11. **Test the degradation paths — table-driven over malformed payloads, not four hand-picked cases.** The earlier four (corrupt JSON, stale id, negative qty, storage disabled) mapped one-to-one onto the four things the validator already handled, so the suite could not fail. Cover at minimum:

   | Payload | Expected |
   |---|---|
   | not JSON | empty state, app usable |
   | `{"v":1,"cart":{}}` (not an array) | empty state |
   | `qty: 1e308` | clamped to `MAX_QTY`, no `NaN₫` anywhere |
   | `qty: 0.5` | rejected — totals stay integer đồng |
   | `qty: -1` / `qty: 0` | line dropped |
   | 10,000 lines | capped, app responsive |
   | a 5 MB string | rejected before parse |
   | unknown `productId` | line dropped, rest survives |
   | `v: 99` (future version) | discarded cleanly |
   | storage throws on write (Safari private) | in-memory for the session, no crash |

   Then the concurrency and durability cases, which no earlier step covered: **two tabs with interleaved mutations** (neither loses the other's change), and **add-to-cart followed immediately by tab close** (the write survives).

12. **Commit** as `feat: add persisted cart and wishlist state`.

## Success Criteria

- [ ] Add/remove/quantity all work from every surface (Shop, Blind Boxes, product detail, cart)
- [ ] Wishlist toggles from any product surface and stays in sync across screens
- [ ] Header badge shows the live count and never flashes a wrong value
- [ ] State persists across reload and across routes
- [ ] **Zero hydration warnings in the console on all 11 routes**
- [ ] Cart totals match `calculateCartTotals()`, including the free-shipping nudge
- [ ] Every row of the malformed-payload table degrades gracefully — no crash, no blank screen, and never `NaN₫`
- [ ] Two tabs with interleaved cart changes converge; neither silently discards the other's write
- [ ] A cart change followed immediately by closing the tab survives the next load
- [ ] `global-error.tsx` catches a `StoreProvider` throw (test with storage disabled)
- [ ] All routes remain `○ (Static)` in the build output
- [ ] No new runtime dependency was added for state management
- [ ] Reducer unit tests pass; the quantity clamp is exercised through `HYDRATE`, not only through `ADD_TO_CART`
- [ ] `npm run size` re-run; gzip delta vs Phase 08 recorded here
- [ ] `npm run build`, `typecheck`, `lint` clean

## Risk Assessment

- **Hydration mismatch — the defining risk of this phase.** *Signal:* "Text content did not match" or "Hydration failed" in the console; a visible flicker of the cart badge. *Response:* the `useHydrated()` two-pass pattern is the designed answer and is a hard success criterion. Do not paper over it with `suppressHydrationWarning`.
- **Stale `productId`s in persisted state after the catalog changes.** *Signal:* cart renders blank rows or crashes on a missing product. *Response:* validate on hydrate and drop unknown ids; step 11 tests this explicitly.
- **`localStorage` throws (Safari private mode, disabled storage).** *Signal:* app crashes on load in those environments. *Response:* every access wrapped; persistence failure degrades to in-memory-only for the session — and `global-error.tsx` (Phase 06) is what turns a root-layout throw into a rendered error page rather than a blank one.
- **Cross-tab clobber and unflushed writes.** Neither is an edge case: two tabs is normal browsing, and "add then close" is the most common way a session ends. *Signal:* items disappear after using two tabs, or the last action before closing is the one that did not persist. *Response:* synchronous writes (or a `pagehide`/`visibilitychange` flush) plus a `storage` listener, both tested in step 11.
- **Client bundle grows and pressures the 3 MiB Worker budget (Risk R1).** *Signal:* Phase 10's re-measurement shows a jump. *Response:* Context + `useReducer` with no new dependency is the cheapest option available; the store itself is small.
- **Provider placement pushes the whole tree client-side.** Wrapping `layout.tsx` children in a client provider must not convert Server Components into client ones. *Signal:* prerendering degrades or the client bundle grows sharply. *Response:* `<StoreProvider>` takes `children` as a prop — Server Components passed as children stay server-rendered. Verify in the build output, not by assumption.
