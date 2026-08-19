# Scout: Design System Inventory — `design/` → Next.js port

## 0. Critical deviation from task assumptions (read first)

The task references `design/project/pages/<slug>/`, `design/assets/`, `design/uploads/`. **None of these exist on disk.** Verified via `find`, `git status` (whole `design/` dir is untracked: `?? design/`), and `git ls-files`. What actually exists:

- Screens live at `design/templates/<slug>/*.dc.html` (10 folders), NOT `project/pages/`.
- `design/project/` contains only `index.html`, `README.md`, `_ds/hachigin/` (a vendored copy of tokens/styles/bundle). `design/project/README.md:8` documents a `pages/<slug>/` and `assets/` subtree that is **missing from this checkout**.
- `design/project/index.html` (its nav hub) links to `pages/storefront/Storefront.dc.html` etc. — dead links here.
- `_ds_bundle.js:1` manifest JSON lists source hashes for `project/pages/{about,account,blind-boxes,...}/ds-base.js` — proving this subtree existed when the bundle was built but was stripped/never copied into this checkout.
- No `design/assets/`, no `design/uploads/`, **zero image files anywhere in the repo** (`find … -iname '*.png' -o -iname '*.jpg' -o -iname '*.svg'` → empty). `readme.md:12,17` references `uploads/logoHaChiGin.png` → `assets/logo.png` and SVG toy placeholders — none present.

**I substituted `design/templates/<slug>/*.dc.html` for the requested `pages/` screens** — per `design/templates/*/support.js:1` these are literally the source the missing `project/pages/*` screens were built from (same runtime, same markup conventions, generic placeholder data instead of "real" product copy — see §7). All findings below (§4, §5) are drawn from `templates/`.

---

## 1. Tokens (`design/tokens/*.css`)

All plain `:root{ … }` blocks, no nesting, no `prefers-color-scheme`/media-query logic anywhere (`grep -rn "prefers-color-scheme\|dark" tokens/*.css styles.css` → no hits). No dark mode. Directly portable to Tailwind v4 `@theme` (flat custom props, mostly hex/rgba literals, a few token-referencing-token aliases via `var()`).

- **`colors.css`** (69 vars) — groups: brand anchors (`--hcg-orange`, `--hcg-blue`), pink/sky/butter/mint/grape/coral pastel ramps (50–600 steps), cream/ink/line neutrals, semantic aliases (`--color-primary`, `--surface-app`, `--text-strong`, `--border-focus`…), badge semantics (`--badge-new`, `--badge-hot`, `--badge-secret` + `-soft` variants), state colors (`--state-success/warning/danger`). Example: `--pink-400:#FF83B0;` (primary), `--surface-secret:linear-gradient(135deg,var(--grape-300),var(--butter-300));` (one token is a gradient, not a flat color — note for Tailwind mapping).
- **`effects.css`** (14 vars) — shadow scale (`--shadow-xs/sm/md/lg`), colored glows (`--shadow-pink/sky/butter`), `--shadow-inset`, `--ring-focus`, motion easings (`--ease-bounce`, `--ease-soft`) + durations (`--dur-fast/med/slow`: 140/240/420ms).
- **`fonts.css`** (0 custom props) — just a Google Fonts `@import` for Fredoka + Nunito.
- **`spacing.css`** (19 vars) — spacing scale `--sp-1..20` (4px base), radii `--radius-sm..2xl` + `--radius-pill`, container tokens (`--container-max:1200px`, `--container-pad:24px`).
- **`typography.css`** (20 vars) — font families (`--font-display`, `--font-body`), weights `--fw-regular..extrabold`, type scale `--fs-display..xs` (rem), line-heights `--lh-tight/snug/normal`, letter-spacing `--ls-tight/caps`.

`design/styles.css` (5 lines) is just `@import` of all 5 token files in order: fonts, colors, typography, spacing, effects — the single entry point.

---

## 2. Components (`design/components/{forms,display,commerce}/`)

All 11 are small, idiomatic, framework-plain React function components — **not** wrapped in any proprietary runtime. `import React from 'react'`, JSX syntax (source `.jsx`, not `React.createElement` calls — those only appear in the *compiled* bundle, see §3), `export function Name(...)`. No global registration in the source files themselves.

### `ProductCard.jsx` — top ~15 lines + export (verbatim, `components/commerce/ProductCard.jsx:1-24`)
```jsx
import React from 'react';
import { Badge } from '../display/Badge.jsx';
import { PriceTag } from '../display/PriceTag.jsx';
import { FavoriteButton } from './FavoriteButton.jsx';

/**
 * The centerpiece: a blind-box product card with hover lift, image reveal,
 * badges, wishlist, and add-to-cart.
 */
export function ProductCard({
  title,
  series,
  price,
  compareAt,
  image,
  image2,
  badge,          // 'new' | 'hot' | 'secret' | 'sale'
  liked = false,
  onToggleLike,
  onAdd,
  onOpen,
  style = {},
}) {
  const [hover, setHover] = React.useState(false);
  return (
```
Uses only `React.useState` for hover state; all styling is **inline `style={}` objects** referencing CSS custom properties (`var(--surface-card)`, `var(--shadow-lg)`, etc.) — no `className` on custom classes, no imported CSS file per-component. Component styles live entirely in the design tokens (consumed via inline `var(--…)`) + the global `styles.css`/token imports loaded by the page. There is no component-scoped stylesheet.

### Props (`.d.ts`, verbatim signatures)
- **Button** (`components/forms/Button.d.ts`): `{ children?; variant?: 'primary'|'secondary'|'ghost'|'subtle'; size?: 'sm'|'md'|'lg'; block?: boolean; disabled?: boolean; iconLeft?; iconRight?; type?: 'button'|'submit'|'reset'; onClick?: (e) => void; style? }`
- **IconButton** (`components/forms/IconButton.d.ts`): `{ children?; label: string; variant?: 'soft'|'primary'|'ghost'; size?: 'sm'|'md'|'lg'; active?: boolean; disabled?: boolean; onClick?; style? }`
- **Input** (`components/forms/Input.d.ts`): `{ value?: string; onChange?: (e: ChangeEvent<HTMLInputElement>)=>void; placeholder?; type?: string; iconLeft?; invalid?: boolean; disabled?: boolean; size?: 'sm'|'md'; block?: boolean; style? }`
- **SearchBar** (`components/forms/SearchBar.d.ts`): `{ value?; onChange?; onSubmit?: (value?: string)=>void; placeholder?; size?: 'md'|'lg'; style? }`
- **QuantityStepper** (`components/forms/QuantityStepper.d.ts`): `{ value?: number; min?: number; max?: number; onChange?: (value: number)=>void; size?: 'sm'|'md'; style? }`
- **Badge** (`components/display/Badge.d.ts`): `{ children?; tone?: 'new'|'hot'|'secret'|'sale'|'soft'|'neutral'; size?: 'sm'|'md'; icon?; style? }`
- **Chip** (`components/display/Chip.d.ts`): `{ children?; selected?: boolean; icon?; count?: number; onClick?; style? }`
- **PriceTag** (`components/display/PriceTag.d.ts`): `{ price: number; compareAt?: number; currency?: string; size?: 'sm'|'md'|'lg'; style? }`
- **RarityTag** (`components/display/RarityTag.d.ts`): `{ rarity?: 'common'|'rare'|'secret'; ratio?: string; style? }`
- **FavoriteButton** (`components/commerce/FavoriteButton.d.ts`): `{ active?: boolean; onToggle?: (next: boolean)=>void; size?: 'sm'|'md'; style? }`
- **ProductCard** (`components/commerce/ProductCard.d.ts`): `{ title: string; series?: string; price: number; compareAt?: number; image?: string; image2?: string; badge?: 'new'|'hot'|'secret'|'sale'; liked?: boolean; onToggleLike?: (next:boolean)=>void; onAdd?: ()=>void; onOpen?: ()=>void; style? }`

### Authoring / hooks / SSR-safety per file (all `import React from 'react'; export function X(...)`)
| File | Lines | Hooks used | Notes |
|---|---|---|---|
| `forms/Button.jsx` | 66 | none | pure, event handlers only |
| `forms/IconButton.jsx` | 50 | none | |
| `forms/Input.jsx` | 48 | `React.useState` | local focus/value display state |
| `forms/SearchBar.jsx` | 45 | `React.useState` | |
| `forms/QuantityStepper.jsx` | 35 | none | controlled via props |
| `display/Badge.jsx` | 29 | none | |
| `display/Chip.jsx` | 28 | none | |
| `display/PriceTag.jsx` | 20 | none | |
| `display/RarityTag.jsx` | 23 | none | |
| `commerce/FavoriteButton.jsx` | 30 | `React.useState` | pop animation via `setTimeout` |
| `commerce/ProductCard.jsx` | 92 | `React.useState` | composes Badge/PriceTag/FavoriteButton |

**No `window`/`document`/`localStorage` usage anywhere in `components/*/*.jsx`** (`grep -rn "window\.\|document\.\|localStorage" components/*/*.jsx` → zero hits). No refs, no portals, no `useEffect`. All 11 are safe as React Server Components *as far as body logic goes*, but the 4 that call `React.useState` (Input, SearchBar, FavoriteButton, ProductCard) need `"use client"` once ported (event handlers + state require a client boundary in Next.js/RSC).

---

## 3. `_ds_bundle.js`

Not hand-written — a **generated, manifest-driven concatenation** of the 11 component `.jsx` files (build tool unknown/unspecified, likely the same toolchain that stamps `// GENERATED … do not edit` in `support.js`). Header comment (`_ds_bundle.js:1`) is a JSON manifest: `{"format":4,"namespace":"HaChiGinToysDesignSystem_a6b100","components":[...11 entries with sourcePath...],"sourceHashes":{...}}`.

- **Format:** IIFE, not UMD/ESM. `(() => { const __ds_ns = (window.HaChiGinToysDesignSystem_a6b100 = window.HaChiGinToysDesignSystem_a6b100 || {}); … })();`
- Each component is individually wrapped in `try { (() => { …component fn… })(); } catch(e){ __ds_ns.__errors.push(...) }` — isolates one broken component from breaking the whole bundle.
- Inside, JSX has already been transpiled to `React.createElement(...)` calls (Babel-style `/*#__PURE__*/React.createElement(...)`), referencing the **global** `React` — confirms it requires `window.React` to already be loaded (UMD build) before this script runs; it does NOT bundle React itself.
- Ends by assigning each component off a shared `__ds_scope` onto `window.HaChiGinToysDesignSystem_a6b100.<Name>` (e.g. `__ds_ns.ProductCard = __ds_scope.ProductCard;`).
- 924 lines. Identical copy exists at `design/project/_ds/hachigin/_ds_bundle.js` (byte-identical, `diff` confirms) — vendored for the (missing) project site.

---

## 4. Prototype pages — using `design/templates/<slug>/` (see §0 for why)

10 screens, each folder = `<Name>.dc.html` + `ds-base.js` (15 lines, identical across all 10) + `support.js` (1911 lines, **byte-identical across all 10** via md5 check).

| Slug | File | Lines |
|---|---|---|
| storefront | `Storefront.dc.html` | 158 |
| shop | `Shop.dc.html` | 225 |
| blind-boxes | `BlindBoxes.dc.html` | 201 |
| product | `ProductDetail.dc.html` | 218 |
| series | `Series.dc.html` | 124 |
| cart | `Cart.dc.html` | 160 |
| wishlist | `Wishlist.dc.html` | 136 |
| about | `About.dc.html` | 130 |
| contact | `Contact.dc.html` | 131 |
| account | `Account.dc.html` | 151 |

### What `ds-base.js` / `support.js` do

`ds-base.js` (`templates/product/ds-base.js:1-15`) is trivial: injects `<link>` tags for the 5 token CSS files + `styles.css`, then a `<script src=".../_ds_bundle.js">`, all relative to a hardcoded `base` const (`'../..'`).

`support.js` is **NOT plain HTML/vanilla JS and NOT a thin React-CDN loader** — it is a full custom template-compiler/runtime ("dc-runtime"), stamped `// GENERATED from dc-runtime/src/*.ts — do not edit. Rebuild with 'cd dc-runtime && bun run build'.` (`templates/product/support.js:1`). Responsibilities, confirmed by grep:
- Loads **React 18.3.1, ReactDOM 18.3.1, and @babel/standalone 7.29.0 from `unpkg.com` CDN** at runtime (`support.js:1143-1147`), i.e. real React-from-CDN + in-browser Babel JSX transform for the inline `<script type="text/x-dc" data-dc-script>` component logic.
- Parses a custom `<x-dc>...</x-dc>` template block out of the `.dc.html` file (`parseDcDocument`/`parseDcText`, `support.js:24-55`) containing plain-ish HTML with `{{ expr }}` mustache interpolation and two custom control-flow elements: `<sc-for list="{{...}}" as="x">` and `<sc-if value="{{...}}">` (`DECK_CONTROL_FLOW_RE`, `support.js:487`).
- The paired `<script type="text/x-dc" data-dc-script>` defines `class Component extends DCLogic { state = {...}; renderVals() { return {...} } }` — a bespoke component-logic class (not a React component directly); `renderVals()` output feeds the `{{ }}` bindings (`support.js:838,1085-1088`).
- On boot, mounts via `ReactDOM.createRoot(hostEl).render(...)` (`support.js:196-197`).
- Ships a placeholder/skeleton shimmer CSS system (`.sc-placeholder`, streaming states) for progressive/streamed rendering, plus print CSS — this is an authoring/preview tool feature, not app logic.

This is a **proprietary internal DSL**, not portable React source. It resembles a low-code page builder ("dc" = likely "design card"/"deck compose") layered on top of real React.

### Deep look: `templates/product/ProductDetail.dc.html`

- `<head>`: just a `<script src="./support.js">` — support.js does all the work (parses the rest of the document at runtime).
- `<x-dc>` body sections (real static markup, hand-authored HTML/CSS):
  - `<helmet>` — scoped `<style>` block (BEM-ish `.hcg-*` classes) + `<script src="./ds-base.js">`.
  - Sticky `<header>` — logo/mascot, nav links, search/account/cart icon buttons (inline SVGs), cart count badge `{{ cartCount }}`.
  - `<main>`: breadcrumb; `.hcg-detail` 2-col grid: gallery (`.hcg-hero` image + `<sc-for list="{{ thumbs }}">` thumbnail strip) and info panel (title, price, `.hcg-rar.secret` rarity chip, description, "what's inside" lineup grid via `<sc-for list="{{ lineup }}">`, `QuantityStepper`-style inline `+`/`−` stepper, add-to-cart CTA with `{{ totalStr }}`).
  - "You may also like" related-products `<sc-for list="{{ related }}">` grid, `<sc-if value="{{ item.hasBadge }}">` badge.
  - `<footer>` — static links + copyright.
  - Roughly **70% real hand-authored markup/CSS, 30% component-call-style bindings** (`{{ }}` interpolations + `sc-for`/`sc-if`) — it is NOT built out of calls to the `components/` React library (no `<Button>`/`<ProductCard>` tags appear); instead each screen reimplements markup+CSS inline with `hcg-*` classes and raw `<button>`/`<img>`/`<svg>` elements. The design-system React components exist only as a separate deliverable, not wired into these screens.
- **Hardcoded data** lives in the paired `<script type="text/x-dc" data-dc-script>` (`ProductDetail.dc.html:162-215`), inside `class Component extends DCLogic { state = {...}; renderVals() {...} }`. Shape for this screen:
```js
state = { hero: 0, qty: 1, cart: 0 };
// inside renderVals():
lineup = [{ name, rar: 'common'|'rare'|'super'|'secret', ratio: '1/12', img }, ...];   // 6 entries
related = [{ name, series, price: number, img, badge: '' | 'NEW' | 'LIMITED' }, ...]; // 4 entries
// plus derived: heroEl, thumbs[], qty, cartCount, totalStr, inc(), dec(), addToCart()
```
Product title/price/description/rarity ratio for the page itself are hardcoded directly in the JSX-like markup as literal text (`"Bunny Berry — Whole Series Box"`, `"$16.99"`, `"1 Secret · 1/144"`) — **not** in a data object; only the lineup/related sub-lists are structured arrays.

---

## 5. Data model (inferred from all 10 templates' `renderVals()`/`state` blocks)

No formal schema/types exist anywhere (no TS interfaces, no JSON schema) — everything is inline object literals. Inferred shape:

**Product**
```ts
{
  id: string;              // 'p1'..'p12', used as dict key elsewhere
  name: string;
  series: string;          // series/collection name, free text
  price: number;           // 2-decimal USD, no currency field (implicit $)
  img: string;             // single image path per catalog item (list views)
  cat?: string;             // 'Blind Box' | 'Plush' | 'Keychain' | 'Mega' (shop filter)
  isNew?: boolean;
  avail?: string;           // 'In stock' | 'Pre-order'
  badge?: string;           // '' | 'NEW' | 'LIMITED' | 'SECRET' (display-only)
  rarity?: string;          // 'Common' | 'Rare' | 'Super Rare' | 'Secret' (blind-boxes screen)
  tags?: string[];          // ['New','Best Sellers','Limited','Secret'] (blind-boxes filter chips)
  compareAt?: number;       // seen only in component .card.html demo, not in template data
}
```
Product-detail-page-only fields (not in list Product): `image2` (hover reveal image, ProductCard prop only — not present in template hardcoded data), gallery images array, description text, `lineup` (blind-box contents) and `related` (upsell) as sub-collections (see below).

**BlindBoxFigure (lineup entry, product detail only)**
```ts
{ name: string; rar: 'common'|'rare'|'super'|'secret'; ratio: string /* "1/12" */; img: string }
```
→ implies a **RarityTier** enum: `common | rare | super(-rare) | secret`, each with a pull-odds ratio string, not a numeric probability field.

**Series**
```ts
{ name: string; brand: string /* 'POP MART' | 'HaChiGin' | 'Sanrio' | 'Kawaii Cove' */; img: string; cls: string /* cover color class */; figures: number; price: number /* "from $X" */ }
```
Note: `brand` here is really a licensor/IP owner, separate from the "HachiGin Toys" storefront — implies a many-to-one Series→Brand relation.

**CartLine**
```ts
{ id: string; name: string; series: string; price: number; qty: number; img: string }
```
Cart totals logic (derived, not stored — `templates/cart/Cart.dc.html`): `subtotal = Σ price*qty`; `discount = subtotal>=40 ? subtotal*0.1 : 0`; `shipping = (subtotal-discount>=50 || subtotal===0) ? 0 : 4.99`; `total = subtotal-discount+shipping`. Implies a promo/threshold-discount rule and a free-shipping threshold as business rules, not data.

**Order** (`templates/account/Account.dc.html`)
```ts
{ id: string /* '#HCG-20418' */; date: string /* 'Aug 12, 2026' human-formatted, not ISO */; total: string /* pre-formatted '$54.97' */; status: 'Delivered'|'In transit'|'Processing'; statusCls: string; imgs: string[] /* thumbnail images of line items, no per-line detail */ }
```
No `User`/`Account` profile fields beyond the drawer-toggle UI state — no name/email/address modeled anywhere in the prototype data.

**WishlistItem** — reuses Product shape (`templates/wishlist/Wishlist.dc.html`), plus ephemeral in-memory `wish: {[productId]: boolean}` maps used as a client-side "liked" set on `shop`/`blind-boxes` screens (not persisted, resets on reload — no localStorage calls found anywhere in templates or components).

No explicit `Brand`/`Category` entities beyond string fields; no address/payment/shipping-method models; no reviews/ratings; no stock-quantity numeric field (`avail` is just a status string).

---

## 6. Assets

**None exist.** Verified: `find /Users/ducnguyen/gg/gg-toys/design -iname '*.png' -o -iname '*.jpg' -o -iname '*.jpeg' -o -iname '*.svg' -o -iname '*.webp' -o -iname '*.gif'` → zero results. No `design/assets/`, no `design/uploads/`, no `design/project/assets/` directories exist at all (`find -type d -iname 'assets' -o -iname 'uploads'` → empty).

- Templates/pages reference filenames like `../../assets/product-bunny.png`, `product-dreamy.png`, `product-honey.png`, `product-dino.png`, `mascot.png`, `logoHaChiGin.png` — all dangling references, files not present.
- `readme.md:17` describes the intended imagery as "generated pastel SVG 'toy' placeholders," and the one concrete example of that pattern found is in `components/commerce/commerce.card.html:9` — a small inline `box(a,b)` JS function that builds a `data:image/svg+xml` URI (rounded rect + triangle "gift box" glyph + circle) parameterized by two hex colors, used only in the component showcase/demo pages, not shipped as static files.
- `github.md:1-13` explains why: the linked source repo (`tyden39/gg-store-toy`) was **empty** at build time (no commits, 409 on tree API) — the whole system, including imagery, was fabricated from a text brief; real photography was never sourced.
- **Conclusion: zero real photos, zero shipped placeholder image files** — only inline-generated SVG data URIs used transiently in demo HTML, and dead `../../assets/*.png` path references in the templates.

---

## 7. Templates vs. (missing) `project/pages/`

Cannot directly diff since `project/pages/` doesn't exist in this checkout (§0). Based on `design/project/README.md:6-10,35-37` and the shared `dc-runtime`/`.dc.html` format:
- Same file layout per screen (`<Name>.dc.html` + `ds-base.js` + `support.js`), same `dc-runtime`.
- `templates/` = "the reusable starting points these screens were built from" — generic placeholder product data (as seen in §4/§5: p1..p12 generic names, `../../assets/product-*.png` placeholder paths).
- `project/pages/` was meant to hold the **product-specific** version: "Product copy, prices, photography, and screen wiring live here" (real/finalized copy+prices+real photography), plus its own vendored `_ds/hachigin/` copy of the DS (confirmed present and byte-identical to root DS, see §0/§3).
- Each `project/pages/<slug>/ds-base.js` only differs from `templates/` in its `base` path constant (`'../../_ds/hachigin'` per `project/README.md:31` vs `'../..'` in templates, pointing to the vendored vs. root DS copy) — everything else expected to be the same runtime/pattern, just swapped data + relinked asset base.
- **Net: templates and the (missing) project pages are the same markup/DSL/runtime; project pages would only differ in the hardcoded data literals + asset paths + DS base path.** No structural template diff to report since the target doesn't exist to compare against.

---

## 8. Porting assessment — honest read

**(a) Components (`components/*/*.jsx`) — cheap, ~95% drop-in.** These are plain React function components, ES-module `import`/`export`, no proprietary runtime, no browser-only globals in component bodies. Copy the 11 `.jsx` files into `app/components/` (or similar), add `"use client"` to the 4 that call `useState` (Input, SearchBar, FavoriteButton, ProductCard — the rest are safe as Server Components), replace inline `var(--token)` style objects by first porting `tokens/*.css` into a global stylesheet or Tailwind v4 `@theme` block (straightforward 1:1 mapping, flat vars). `.d.ts` files can be dropped in as-is for typing. Effort: low, mostly mechanical (few hours).

**(b) `.dc.html` screens (`templates/*/*.dc.html`) — no mechanical transform; full manual rewrite required.** These are authored in a bespoke internal DSL (`dc-runtime`) with `<x-dc>`, `{{ }}` mustache bindings, `<sc-for>`/`<sc-if>` control-flow custom elements, and a `class Component extends DCLogic { state; renderVals() }` pattern, compiled/interpreted client-side by a 1911-line `support.js` that itself pulls React/ReactDOM/Babel from `unpkg` CDN at runtime. None of this exists in Next.js/React proper. A human (or scripted regex pass, since patterns are fairly regular: `{{ expr }}` → `{expr}`, `<sc-for list="{{ x }}" as="y">…</sc-for>` → `{x.map(y => (…))}`, `<sc-if value="{{ c }}">…</sc-if>` → `{c && (…)}`) would need to hand-convert each screen into JSX/TSX. The inline `hcg-*` CSS in each `<style>` block is plain CSS and portable as-is (module CSS or Tailwind arbitrary classes) — that part is cheap. The `renderVals()`/`state` JS logic (event handlers, derived values, filtering/sorting) is plain JS and can be lifted almost verbatim into `useState`/`useMemo`/handlers. Realistic effort: **1 focused session per screen** (10 screens × maybe 1-3 hrs each) to hand-port markup + wire to real components/data; a semi-mechanical script could reduce this by handling the interpolation/control-flow syntax swap first.

**(c) Rough reusable-as-is percentage:**
- Tokens (`tokens/*.css`, `styles.css`): ~95% reusable as-is (straight port into globals.css or Tailwind `@theme`).
- Components (`components/`): ~90% reusable as-is (minor `"use client"` additions, no logic changes needed).
- `_ds_bundle.js`: **0% reusable** — it's a build artifact for a plain-HTML/CDN-React demo context; Next.js will bundle the `.jsx` sources directly instead, this file is dead weight.
- `.dc.html` screens/`support.js`/`ds-base.js`: **0% directly reusable**, but their *markup and inline styles* (embedded as HTML/CSS strings inside the `.dc.html`, not the DSL wrapper) are maybe ~60-70% salvageable via copy-paste + syntax substitution — the JS `renderVals()` logic and data literals are close to 100% salvageable as plain JS/TS once moved into a real component.
- Data/asset layer: 0% reusable — no real assets exist, and the "data model" is entirely inline literals scattered across 10 files, not a shared schema; needs to be designed from scratch using §5 as the starting spec.
- Overall for the whole `design/` tree: components + tokens (the genuinely portable ~20% of the codebase by file count, but the highest-value part) port cheaply; the screens (~80% of the file weight, since `support.js` alone is 1911 lines × 10) require full manual/semi-scripted rewrite with no image assets to go with them.

---

## Unresolved Questions

- The task's paths (`design/project/pages/<slug>/`, `design/assets/`, `design/uploads/`) don't exist in this checkout — confirm with the user whether a different/newer copy of this repo (with the real `project/pages/` + real photography) exists elsewhere, since `readme.md`/`project/README.md`/the bundle manifest all clearly presuppose it existed at some point.
- No `.git` history available for `design/` (untracked) to recover the missing files from a prior commit.

Status: DONE_WITH_CONCERNS
Summary: Full inventory produced for tokens, 11 React components, `_ds_bundle.js`, and all 10 `.dc.html` prototype screens (substituting `design/templates/<slug>/` for the requested but nonexistent `design/project/pages/<slug>/`); no image/product assets exist anywhere in the repo, and the screens are authored in a bespoke `dc-runtime` DSL (not portable React) requiring full manual/semi-scripted rewrite for Next.js, while the component library and tokens are near drop-in.
