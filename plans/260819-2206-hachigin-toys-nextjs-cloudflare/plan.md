---
title: "HachiGin Toys — Next.js 16 + Cloudflare Workers"
description: "Scaffold a Next.js 16.3.1 App Router storefront for HachiGin Toys, port the existing design system (tokens + 11 React components, plus a 12th) to Tailwind v4, rebuild all 10 screens from the dc-runtime prototypes with typed mock data, and ship to Cloudflare Workers via @opennextjs/cloudflare within the free tier."
status: pending
priority: P1
effort: "7-10 days"
tags: [nextjs, cloudflare, workers, opennext, tailwind, design-system, e-commerce]
created: 2026-08-19
blockedBy: []
blocks: []
---

# HachiGin Toys — Next.js 16 + Cloudflare Workers

## Overview

`gg-toys` is currently an empty repo (one commit, `README.md` only) plus an **untracked `design/` folder** holding a complete, hand-authored design system for **Ha Chi Gin Toys** — an art-toy / blind-box e-commerce store ("Unbox the surprise, collect the magic").

This plan turns that static design kit into a real, deployed Next.js site:

1. Scaffold **Next.js 16.3.1** (App Router, TypeScript, Tailwind v4) — no legacy carryover.
2. Wire **Cloudflare Workers** deployment via **`@opennextjs/cloudflare` 1.20.2** from day one.
3. Port the design system: 5 token files → Tailwind v4 `@theme`; 11 React components → typed TSX, plus a 12th (`Textarea`) and a `ProductCardLink` client wrapper.
4. Rebuild all **10 screens** from the `dc-runtime` prototypes as real App Router routes.
5. Back them with a **typed mock-data repository** that a future D1/CMS can slot behind without UI changes.
6. Keep the whole thing inside the **Cloudflare free tier**.

### What already exists (verified, not assumed)

| Asset | State | Reuse |
|---|---|---|
| `design/tokens/*.css` (5 files, ~122 vars) | Plain `:root` custom props, no dark mode, no media queries | **~95% portable** to Tailwind v4 `@theme` |
| `design/components/**/*.jsx` (11 components) | Idiomatic React function components, `import React` + `export function`, inline `style={{}}` using `var(--token)`, **zero** `window`/`document`/`localStorage` | **~90% drop-in** by body; 4 use `useState` but **9 of 12 need `"use client"`** once handler props are counted. Four `.d.ts` contracts need deliberate revision — see Red Team finding 1 |
| `design/components/**/*.d.ts` | Real prop typings for all 11 | Reusable as the TSX prop contract |
| `design/templates/<slug>/*.dc.html` (10 screens) | Bespoke **`dc-runtime` DSL** — `<x-dc>`, `{{ }}` mustache, `<sc-for>`/`<sc-if>`, `class Component extends DCLogic`, interpreted by a 1911-line `support.js` that CDN-loads React 18 + Babel from unpkg | **0% runnable**, but markup + inline CSS ~60-70% salvageable, and `renderVals()` **partly** liftable — in 8 of 10 templates it returns bound handlers and `React.createElement` output, not derived values, so it splits into data (liftable) and behaviour (must be rebuilt client-side) |
| `design/_ds_bundle.js` **and its byte-identical twin** `design/project/_ds/hachigin/_ds_bundle.js` | Two copies of the same generated 924-line IIFE requiring `window.React`, registering to `window.HaChiGinToysDesignSystem_a6b100`; plus 10 `ds-base.js` loaders and a **duplicate token set** at `design/project/_ds/hachigin/tokens/*.css` (byte-identical to `design/tokens/*.css`) | **0% — dead weight.** Never imported. Bundle-leakage audits must grep `design/` broadly, not two filenames |
| Images / product photography | **Zero image files exist anywhere in the repo** | Nothing to reuse — see Risk R2 |
| `design/project/pages/` | **Does not exist** in this checkout despite being documented in `design/project/README.md` | N/A — port from `templates/` instead |

### Verified stack (npm registry + official docs, 2026-08-19)

| Package | Version | Note |
|---|---|---|
| `next` | **16.3.1** | Turbopack default; `middleware`→`proxy`; async request APIs enforced; `next lint` removed |
| `react` / `react-dom` | **19.2.8** | |
| `@opennextjs/cloudflare` | **1.20.2** | peerDep `next: ">=15.5.21 <16 \|\| >=16.2.11"` → 16.3.1 supported ✅ |
| `wrangler` | **4.124.0** | peerDep of adapter is `^4.86.0`; local global is 4.67.0 → project-local install required |
| `tailwindcss` + `@tailwindcss/postcss` | **4.3.3** | CSS-first `@import "tailwindcss"` + `@theme` |
| Node | **22.21.1** local | Next 16 requires ≥20.9 ✅ |

**`@cloudflare/next-on-pages` is deprecated — repo archived 2025-09-29.** Cloudflare Pages is legacy for new projects. Workers + OpenNext is the only maintained path.

## Goals

| # | Goal | Priority |
|---|------|----------|
| 1 | Next.js 16.3.1 App Router + TypeScript strict scaffold, clean repo hygiene | P1 |
| 2 | Green `deploy` to Cloudflare Workers via `@opennextjs/cloudflare`, verified in `workerd` | P1 |
| 3 | Design tokens live in Tailwind v4 `@theme`; utilities generated, no token drift from `design/tokens/` | P1 |
| 4 | All 12 DS components as typed TSX with correct RSC/client boundaries and visual parity | P1 |
| 5 | All 10 screens as App Router routes, prerendered, visually faithful to the `.dc.html` prototypes | P1 |
| 6 | Typed domain model + repository interface over mock data — swappable for D1 later with zero UI edits | P1 |
| 7 | Site runs and stays inside the **Cloudflare free tier** ($0/month) | P1 |
| 8 | Working cart + wishlist client state (localStorage-persisted) | P2 |

## Non-goals (explicitly out of scope)

- Real backend, database, or CMS — mock data only (D1 deliberately deferred; the repository interface is the seam).
- Checkout, payments, order placement, real auth. Account screen is presentational.
- Real product photography or brand asset sourcing — generated placeholders only (Risk R2).
- Dark mode — the design system has none, and adding one is not requested.
- Rewriting or maintaining `dc-runtime`; `support.js` / `_ds_bundle.js` are read-once references, then dropped.
- i18n / multi-currency. The site is **VND-only** (see Validation Decision V1); no locale switching, no currency conversion at runtime.
- A working contact form. The form validates and shows a success state but submits nowhere (Validation Decision V4). Native submission is explicitly suppressed so no field value ever reaches a URL, browser history, or a Cloudflare request log.
- A deployed design-system gallery. `/dev/tokens` and `/dev/components` are **not built** — parity is checked against `design/guidelines/*.html` and `design/components/*/*.card.html` served locally.

## Key decisions (locked with the user)

| Decision | Choice | Rationale |
|---|---|---|
| Scope | Scaffold + port all 10 screens with mock data | User-selected |
| Deploy target | Cloudflare **Workers** + `@opennextjs/cloudflare` | User-selected; `next-on-pages` deprecated, Pages legacy; no adapter-migration cliff when cart/checkout land |
| Styling | **Tailwind v4 + `@theme`** | User-selected, with an explicit Next.js-compat guard rail (see below) |
| Data | **Mock data behind a repository interface** | User-selected; D1 slots in later without touching UI |
| Hosting cost | **Cloudflare free tier**, $0/month | User-requested; drives the prerender-everything architecture |
| Currency | **VND**, integer đồng, no decimals | Validation Decision V1 — replaces the prototype's USD |
| Product imagery | **Generated SVG placeholders** | Validation Decision V2 — no image files exist; `images.unoptimized: true` |
| 3 MiB gate failure | **Stop and ask the user** | Validation Decision V3 — a cost/architecture call, not a technical one |
| Package manager | **npm** | Matches every official OpenNext/C3 doc example 1:1; `pnpm` has documented symlink friction with the adapter (`shamefully-hoist` workaround, `wrangler dev` failures) |
| Scaffold route | `create-next-app` **+ manual adapter** (not C3) | C3's `--framework=next` template pins its own opinions; manual gives exact control over Next version and config, per OpenNext's own "existing app" guide |
| DS component contracts | **The `.d.ts` files are a starting point, not a frozen contract** | Red Team finding 1 — four required behaviours (VND formatting, the `super` rarity tier, product links + placeholder seeds, form ARIA) are impossible under the original signatures. Phase 04 owns the deviations and documents each one |
| Design-system parity harness | **`design/` served locally** — no `/dev/*` routes in the app | User decision. `/dev/tokens` and `/dev/components` would have deployed publicly (a `(dev)` route group strips the URL segment, not the build) and duplicated `design/guidelines/*.html` + `design/components/*/*.card.html`, which already exist |
| Header composition | **Icon-only search button; Account, not Wishlist** | User decision. No prototype header contains a search `<input>`; only `wishlist/` swaps Account for a Wishlist icon. Matching the prototype keeps the "visual parity" criterion meaningful |
| Prototype breakpoints | **Mapped as `--breakpoint-*`, not snapped to Tailwind's defaults** | User decision. The prototypes use nine desktop-first `max-width` breakpoints; snapping to 640/768/1024/1280 would silently move the burger threshold and the grid column steps on every screen |

### Styling compatibility guard rails (the user's explicit concern)

Tailwind v4 `@theme` is **not** a drop-in for `:root`. These are the concrete Next-16 compat rules this plan commits to:

1. **`@theme` must be top-level** — never nested in a selector or media query.
2. **Only namespaced prefixes generate utilities**: `--color-*`, `--font-*`, `--text-*`, `--font-weight-*`, `--tracking-*`, `--leading-*`, `--spacing-*`, `--radius-*`, `--shadow-*`, `--breakpoint-*`, `--ease-*`, `--animate-*`. The DS's `--dur-fast/med/slow`, `--container-max`, `--container-pad`, `--ring-focus`, and `--sp-1..20` have **no matching namespace** → they stay in plain `:root` and are consumed via `var()` / arbitrary values.
3. **`next/font` variables require `@theme inline`** — `--font-display: var(--font-fredoka)` inside a plain `@theme` resolves at definition site and silently falls back. This is the single most common Next+Tailwind-v4 breakage; it is a hard requirement in Phase 03.
4. **`--surface-secret` is a `linear-gradient(...)`, not a color** — it cannot live in the `--color-*` namespace (Tailwind would emit broken `bg-*`/`text-*`/`border-*` utilities). Keep it in `:root`.
5. **Keep Google Fonts out of CSS `@import`** — `design/tokens/fonts.css` imports Fredoka/Nunito from `fonts.googleapis.com`, which costs a render-blocking third-party round trip on every page. Replace with `next/font/google` (self-hosted, zero layout shift, no external request from the Worker).
6. Tailwind v4 runs through **`@tailwindcss/postcss`**, which works with Turbopack (Next 16 default). No `tailwind.config.js` — configuration is CSS-first.

### Free-tier architecture (the user's explicit ask)

Verified Cloudflare Workers **Free** limits:

| Limit | Free | Paid |
|---|---|---|
| Worker requests | **100,000/day** | 10M/mo included |
| **Worker bundle (gzip)** | **3 MiB** | 10 MiB |
| CPU per invocation | **10 ms** | 30 s (to 5 min) |
| Memory per isolate | 128 MB | 128 MB |
| Subrequests/request | 50 | 10,000 |
| Static asset files | 20,000 (25 MiB each) | same |
| **Static asset requests** | **free and unlimited — do not count toward the 100k/day and do not invoke the Worker** | same |

That last row is the whole strategy. The plan therefore commits to:

- **Prerender every one of the 11 routes** (full SSG), with `dynamicParams = false` so unknown slugs cannot fall through to request-time rendering. No `dynamic = 'force-dynamic'`, no request-time data. Cart/wishlist are client-side, so they cost nothing server-side.
- `assets.run_worker_first: false` (the default) in `wrangler.jsonc`, so assets are intercepted before the Worker and stay unbilled.
- `staticAssetsIncrementalCache` in `open-next.config.ts` — a read-only build-time cache. It cannot revalidate, which is exactly right for a fully static catalog and avoids paying for R2/KV.
- **3 MiB gzip is the sharp edge.** Next 16 + React 19 + OpenNext runtime is a documented free-tier failure mode (`cloudflare/workers-sdk` discussion #7030, `opennextjs-cloudflare` #659). Phase 02 measures it on a hello-world **before** 10 screens get built on top, and every subsequent phase records its gzip delta. **The measurement target is the Wrangler-bundled output, not `.open-next/worker.js`** — that file is only the OpenNext entry stub and gzips to a few KB, so measuring it produces a gate that can never fail (Red Team finding 3).
- **Every HTML navigation invokes the Worker; only assets are free.** That makes the 100,000/day quota an availability surface, not just a cost one — an unthrottled request loop can exhaust it and take every page offline for the rest of the UTC day while assets keep serving. Phase 10 therefore ships an HTML edge-cache policy plus a Cloudflare rate-limiting rule and a request-count notification (Red Team finding 12).
- Cost at $0: `*.workers.dev` subdomain is free. A custom domain is free too *if* its DNS is on Cloudflare — only the domain registration itself costs money.

## Phases

| # | Phase | Status | Depends on | Effort |
|---|-------|--------|-----------|--------|
| 1 | [Scaffold & repo hygiene](./phase-01-scaffold.md) | Pending | — | 2-3h |
| 2 | [Cloudflare Workers pipeline + free-tier gate](./phase-02-cloudflare-workers-pipeline.md) | Pending | 1 | 3-4h |
| 3 | [Design tokens → Tailwind v4 `@theme`](./phase-03-design-tokens-to-tailwind.md) | Pending | 1, **2** | 3-4h |
| 4 | [Component library port (12 components)](./phase-04-component-library-port.md) | Pending | **2**, 3, **5** | 6-9h |
| 5 | [Domain model + mock data repository](./phase-05-domain-model-and-mock-data.md) | Pending | 1, **2** | 4-5h |
| 6 | [App shell & routing](./phase-06-app-shell-and-routing.md) | Pending | 3, 4, **5** | 4-5h |
| 7 | [Screens — catalog core (5)](./phase-07-screens-catalog-core.md) | Pending | 4, 5, 6 | **16-22h** |
| 8 | [Screens — commerce & content (5)](./phase-08-screens-commerce-and-content.md) | Pending | 4, 5, 6 | 8-12h |
| 9 | [Cart & wishlist client state](./phase-09-cart-and-wishlist-state.md) | Pending | 7, 8 | 4-6h |
| 10 | [Production hardening + free-tier verification](./phase-10-production-hardening-and-free-tier.md) | Pending | 9 | 5-7h |

**Critical path:** 1 → 2 (gate) → 5 → 3 → 4 → 6 → 7 → 8 → 9 → 10.

**Phase 2 is a real dependency, not just prose.** It appears in the `dependencies` frontmatter of Phases 03, 04 and 05, so no executor — human or parallel — can build on an unmeasured bundle baseline.

**Phase 5 is *not* freely parallelizable with 3/4.** File-level there is no overlap, but contract-level there are two hard collisions that only surface in Phase 07 if 4 and 5 run blind to each other: `PriceTag`'s currency formatting and `RarityTag`'s tier vocabulary (see Red Team findings 1). Phase 04 therefore depends on Phase 05, and Phase 05's `types.ts` + `pricing.ts` must exist before the component port begins. Phase 05 *can* still start as soon as Phase 02's gate clears.

## Risks

| ID | Risk | Impact | Signal it broke | Response |
|---|---|---|---|---|
| **R1** | **Worker bundle exceeds 3 MiB gzip on the free plan** | High — blocks free hosting entirely | `wrangler deploy` error code 10027, or the size check at Phase 02, 04, 06, 07, 08, 09 or 10. **The check must measure the Wrangler-bundled output** — gzipping `.open-next/worker.js` measures an entry stub and always passes | Phase 02 measures it on hello-world first. Cheap mitigations, applied without asking: verify no `design/_ds_bundle.js` or `support.js` leaked into the bundle → drop unused deps → `experimental.optimizePackageImports`. **If it still exceeds 3 MiB: stop and report the measured number with options — do not silently switch strategy** (Validation Decision V3). The two escalations are Workers Paid ($5/mo, 10 MiB) or `output: 'export'` static-only (still $0, drops the 3 MiB and 10 ms limits entirely, but forecloses future SSR/API) — both are the user's call because both trade away a stated goal |
| **R2** | **Zero image assets exist.** Every template references `../../assets/product-*.png`, `mascot.png`, `logoHaChiGin.png` — all dangling | High — a product grid with no images is not a shippable site | Known now, not a surprise | Phase 04 ships a `<ProductImage>` that renders a deterministic pastel SVG placeholder (the `box(a,b)` data-URI pattern already in `commerce.card.html:13`) whenever `src` is missing. Real photos drop in later by populating `src` — zero UI change. **Confirmed as the shipping approach (Validation Decision V2).** |
| **R3** | `.dc.html` → TSX port drifts visually from the prototype | Medium — the design system is the whole point | Side-by-side comparison diverges | Port markup + inline `<style>` CSS verbatim first, *then* substitute tokens/components. Keep the original open side by side. Phase 07/08 success criteria require visual comparison against the served `.dc.html`. |
| **R4** | Next 16 breaking changes bite mid-build (async `params`/`searchParams`, `proxy` rename, Turbopack chunk-loading with OpenNext) | Medium | Build/type errors, "failed chunk loading" at preview | Phase 01 sets TS strict + Next 16 idioms from line one (always `await params`). Known Turbopack+OpenNext chunk bug → keep `@opennextjs/cloudflare` at latest; documented fallback is `next build --webpack`. |
| **R5** | 10 ms CPU/invocation on free tier throttles page renders | Medium | 1102 "Worker exceeded CPU" errors in prod | Full prerender means the Worker serves cached HTML, not React SSR. Phase 10 verifies via a real deployed smoke test, not local timings. |
| **R6** | Cloudflare account not authenticated (`wrangler whoami` → not logged in) | Low — but hard-blocks first deploy | Phase 02 step 1 | User runs `wrangler login` interactively. Cannot be automated; called out as a prerequisite in Phase 02. |
| **R7** | 10 screens is the bulk of the effort and is easy to under-estimate | Medium — schedule | Phase 07 runs long | Screens are split 5/5 across two phases with a transform table established in Phase 07 and reused in Phase 08. **Re-forecast after red team:** the table originally covered only 3 of 7 DSL construct classes, and Phase 07 also builds 8 net-new composite components. Phase 07 is now 16-22h, and the transform table carries explicit rows for lifecycle, class methods, `setState`, element-valued `renderVals()` and nested loops. |
| **R8** | **A route silently opts out of prerendering via `dynamicParams`** | High — puts request-time React SSR inside a 10 ms CPU budget and makes the 100k/day quota attackable | HTTP 1102 in the dashboard, or a Worker-request count that outruns real page views | `export const dynamicParams = false` on `/product/[slug]` and `/series/[slug]` (Phase 06 step 8). The build route table still shows `○ (Static)` either way, so this cannot be caught by inspection — Phase 10 asserts `/product/does-not-exist` returns a static 404. |
| **R9** | **Phase 03's token rename orphans the 513 `var()` references in the prototypes** | High — defeats the plan's primary anti-drift strategy, and fails silently | Ported screens render black-on-white with collapsed padding; no build, type or lint error | Phase 03 emits a legacy-alias block covering all 122 original token names, plus a CI grep that fails on any `var(--x)` not declared in the token layer. Aliases are deleted only after Phase 08 signs off. |
| **R10** | **Server Components pass function props to client DS components** | High — hard `next build` failure on `/`, `/product/[slug]` and `/wishlist` | `Functions cannot be passed directly to Client Components` at build | Phase 04 ships a client wrapper that owns the handlers; Server screens pass serialisable product data only. The original claim that marking a component `"use client"` *avoids* this error was backwards. |
| **R11** | **Free-tier quota exhausted by unthrottled traffic** | Medium — every HTML route offline for the rest of the UTC day while assets keep serving, so availability monitoring stays green | Worker request count spikes; pages 5xx while `/_next/static/*` is fine | Phase 10 adds an HTML `Cache-Control` edge-cache policy, a Cloudflare rate-limiting rule, and a request-count notification. |

## Success Criteria

- [ ] `npm run build` passes clean with TypeScript strict and zero ESLint errors
- [ ] `npm run deploy` publishes to Cloudflare Workers; the `*.workers.dev` URL serves the live site
- [ ] Deployed Worker bundle is **< 3 MiB gzip** (free-plan limit), measured from the Wrangler-bundled output with headroom recorded, and re-measured with a recorded delta at Phases 04, 06, 07, 08, 09
- [ ] Security headers present on **HTML** responses (CSP, `X-Frame-Options`, `nosniff`, `Referrer-Policy`, `Permissions-Policy`, HSTS), verified by curling the deployed URL
- [ ] All **11 routes** (10 screens + `/series/[slug]`) are **prerendered** — `next build` output shows `○ (Static)` for every one, and `dynamicParams = false` on both dynamic routes so an unknown slug cannot trigger request-time SSR
- [ ] No `/dev/*` route exists in `src/app/` — the design-system parity harness is `design/` served locally, not a deployed page
- [ ] All 122 design tokens are reachable: Tailwind utilities where namespaced, `var()` where not; no hardcoded hex outside the token layer
- [ ] All 12 DS components render as typed TSX with correct `"use client"` boundaries and no hydration warnings, and the four documented `.d.ts` deviations are applied
- [ ] Each of the 10 screens is visually faithful to its `.dc.html` prototype (side-by-side check)
- [ ] Cart and wishlist persist across reload and survive hydration without mismatch
- [ ] Product data flows through the repository interface only — no component imports a mock-data module directly
- [ ] Monthly hosting cost is **$0** on the Cloudflare free plan
- [ ] Lighthouse ≥ 90 on Performance, Accessibility, Best Practices, SEO for the storefront route

## Open Questions

1. ~~Product imagery~~ — **resolved (V2)**: generated SVG placeholders behind the `<ProductImage>` seam.
2. **The missing `design/project/pages/` subtree.** `design/project/README.md` and the `_ds_bundle.js` manifest both document 10 wired screens with *real* product copy, prices, and photography at `design/project/pages/<slug>/` — that subtree is absent from this checkout and unrecoverable from git (`design/` is untracked). This plan ports from `design/templates/` (same runtime and markup, generic placeholder data). If a copy with the real product copy exists elsewhere, supplying it would improve Phases 07/08 materially. **Still open — does not block any phase.**
3. **Domain name.** `*.workers.dev` is assumed for now. If a custom domain is wanted, it must be on Cloudflare DNS to stay free. **Still open — decide before Phase 10.**
4. ~~Currency~~ — **resolved (V1 + V5)**: VND, with the price band and all three business-rule thresholds confirmed. Phase 05 is unblocked.

**Remaining open: 2 and 3 only — neither blocks any phase.**

5. **Whether `design/` is committed or gitignored.** Phase 01 previously left this as "untracked-or-committed per user preference" inside a phase that ends by committing. It now defaults to **gitignored** with a `docs/` pointer, because `design/` is a read-once reference containing 10 copies of a 1911-line interpreter. Say so if you want it committed instead. **Resolved by default — does not block.**

## Validation Log

### Session 1 — 2026-08-19

#### Verification Results
- **Tier:** Full (10 phases, all 4 roles)
- **Claims checked:** 31 · **Verified:** 28 · **Failed:** 3 · **Unverified:** 0

Verified: 122 tokens (colors 69 / effects 14 / fonts 0 / spacing 19 / typography 20); 11 source components with exact line counts matching the Phase 04 table; exactly 4 `useState` users (`Input`, `SearchBar`, `FavoriteButton`, `ProductCard`); zero `window`/`document`/`localStorage` in any component; every handler prop in the Phase 04 boundary table; `IconButton.label` required (`IconButton.d.ts:5`); full `ProductCard` signature; all 10 template line counts; `support.js` 1911 lines and byte-identical across all 10 templates; `_ds_bundle.js` 924 lines; DSL construct counts (10 `<x-dc>`, 10 `DCLogic`, 10 `renderVals`; `<sc-for>`/`<sc-if>` **corrected by red team to 13 and 19** — the previously recorded 26/38 counted opening *and* closing tags); `support.js` CDN-loads React 18.3.1 + ReactDOM 18.3.1 + Babel 7.29.0 from unpkg; zero image files repo-wide; `design/project/pages/` absent; `--sp-*` scale is pure 4px multiples; `--surface-secret` is a gradient; `--container-max` is 1200px.

**Cart pricing rules verified verbatim** at `templates/cart/Cart.dc.html:143-146`, matching Phase 05's stated rules exactly. Bonus find: the free-shipping nudge formula at `:154`, and the discount label is "Collector discount" using U+2212 (−), not a hyphen.

#### Failures (all corrected in this session)
1. **[Fact Checker] Phase 06** — claimed the header/footer markup is "duplicated identically across all 10 `.dc.html` files". **False:** 10 distinct header hashes, 4 distinct footer variants.
2. **[Fact Checker] Phase 06** — instructed porting the header from `templates/product/ProductDetail.dc.html`. **Wrong source:** that variant's burger button has no handler and no drawer markup. Only `about`, `account` and `contact` carry the real mobile drawer (`hcg-drawer`, `{{ openMenu }}`, `{{ drawerCls }}`, 27-line header vs 17). Porting from `product/` would have shipped a dead button while Phase 06 simultaneously requires a working mobile drawer.
3. **[Fact Checker] Phase 04** — cited the `box(a,b)` placeholder generator at `commerce.card.html:9`. **Actual line: 13.** The description was accurate, including its use of `encodeURIComponent`.

#### Decisions
| # | Question | Decision |
|---|---|---|
| **V1** | Display currency | **VND**, integer đồng, no decimals, `vi-VN` formatting (`349.000₫`). All prices and the three business-rule thresholds are redefined, not converted at runtime. Propagated to Phases 05, 07, 08. |
| **V2** | Product imagery | **Generated SVG placeholders** via `<ProductImage>` + the `box(a,b)` pattern. `images.unoptimized: true` in Phase 10. |
| **V3** | Response if the Phase 02 3 MiB gate fails | **Stop and report to the user** after cheap mitigations. Do not silently switch to static export or a paid plan — both trade away a stated goal. Propagated to Phases 02 and 10 and Risk R1. |
| **V4** | Contact form | **Inert stub** — validates and shows success, submits nowhere, documented in code and as a plan non-goal. Keeps the site fully static. |
| **V5** | VND price band and the three business-rule thresholds | **Confirmed as proposed:** products 199.000₫-899.000₫ · 10% collector discount at ≥ 500.000₫ · free shipping at ≥ 700.000₫ post-discount · flat shipping 30.000₫. Preserves the prototype's structure (free-ship threshold 40% above the discount threshold, keeping the nudge meaningful). Phase 05 needs no further sign-off before authoring seed data. |

#### Whole-Plan Consistency Sweep
Re-read `plan.md` and all 10 phase files after propagation. Reconciled: currency references (USD → VND) in the Phase 05 schema, business rules, `formatPrice`, and the Phase 07/08 price examples; the Phase 06 header-source instruction and its "identical across all 10" premise; the Phase 04 `box()` line citation; the R1 escalation response in `plan.md`, Phase 02 and Phase 10; the contact-form non-goal in `plan.md` and Phase 08. **Unresolved contradictions: 0.**

## Red Team Review

### Session — 2026-08-19
**Reviewers:** 4 hostile lenses (Security Adversary · Failure Mode Analyst · Assumption Destroyer · Scope & Complexity Critic), Full verification tier.
**Findings:** 38 raw → 20 accepted after deduplication (5 Critical, 10 High, 5 Medium), 3 sub-claims rejected.
**All accepted findings carried `file:line` evidence.** Three reviewers independently converged on the same contract-collision cluster.

| # | Finding | Severity | Disposition | Applied To |
|---|---|---|---|---|
| 1 | "Props match `.d.ts` exactly" is false — `PriceTag` (USD formatting), `RarityTag` (3 of 4 tiers, `super` silently renders "Common"), `ProductCard` (no `id`/`slug`/`seed`/`href`), `Input` (no `id`/`name`/`aria-*`), no `Textarea` exists | Critical | Accept | Phase 04, 05, 08 |
| 2 | Server Components pass handler props to client DS components → `next build` fails on `/`, `/product/[slug]`, `/wishlist`; the draft's rationale was inverted | Critical | Accept | Phase 04, 07, 08 |
| 3 | Bundle gate measures `.open-next/worker.js` (an entry stub) so it can never fail; Phase 2 absent from every `dependencies` array; no re-measurement across 8 phases | Critical | Accept | Phase 02, 03, 04, 05, 06, 07, 08, 09, 10, plan.md |
| 4 | `dynamicParams` never disabled → request-time SSR inside the 10 ms CPU budget; build table still shows `○ (Static)` | Critical | Accept | Phase 06, 10 |
| 5 | Transform table covered 3 of 11 DSL construct classes; `renderVals()` returns handlers and elements, not derived values; Shop has 6 filter controls not 3; effort under-forecast | Critical | Accept | Phase 07 |
| 6 | Phase 03's rename orphans 513 `var()` refs and deletes `--sp-*`, silently defeating the verbatim-CSS parity strategy; `--spacing: 4px` breaks rem scaling for no gain | High | Accept | Phase 03 |
| 7 | Nine prototype breakpoints unmapped; the canonical `about/` header shifts the burger threshold 820→860px on 7 screens; the responsive checkpoints cannot detect it | High | Accept | Phase 03, 06, 07 |
| 8 | Repository contract mismatched its consumers — missing `q`/price/`availability`, USD price bands, `getBySlug` naming contradiction, `sort:'newest'` with no field, no `getSeriesRepository()` | High | Accept | Phase 05, 07 |
| 9 | Module-global seed arrays sorted in place → prerender order depends on build-worker scheduling | High | Accept | Phase 05 |
| 10 | No specified path from the build-time repository to the client store for `/cart` and `/wishlist` | High | Accept | Phase 06, 08, 09 |
| 11 | Persistence loses data three ways (cross-tab clobber, unflushed debounce, uncatchable root-layout throw); validator specified against the wrong failure classes with phantom tests | High | Accept | Phase 06, 09 |
| 12 | Zero security headers, and `public/_headers` cannot reach HTML responses; no HTML cache policy and no rate limiting, so the 100k/day quota is trivially exhaustible | High | Accept | Phase 02, 10 |
| 13 | `/dev/tokens` + `/dev/components` deploy publicly (a `(dev)` route group strips the URL, not the build); route counts disagreed 10 / 11 / 13 | High | Accept — **routes deleted entirely** (user decision) | Phase 03, 04, 10, plan.md |
| 14 | Contact form had no submit suppression → name/email/message into the URL, history and request logs, returning 200 as if sent | High | Accept | Phase 08 |
| 15 | Header requirements invented (search input, wishlist icon, footer link groups exist in no prototype); `/wishlist` unreachable from any nav in all 10 templates | High | Accept — **search + wishlist icon dropped** (user decision) | Phase 06 |
| 16 | `.dev.vars` not globbed so `.dev.vars.<env>` is committable; `@latest` installs contradict the pinned table; CI lacked `npm ci`, SHA-pinned actions, a `permissions` block and job isolation | Medium | Accept | Phase 01, 02, 10 |
| 17 | `design/` accounting wrong (two `_ds_bundle.js` copies, a duplicate token tree, `ds-base.js` loaders); commit-or-ignore left undecided inside a phase that commits; `tsconfig exclude` ≠ bundler exclusion | Medium | Accept | Phase 01, plan.md |
| 18 | Phase 01's scaffold command used a nonexistent flag and an invalid directory name, and its fallback contradicted the flag's intent | Medium | Accept | Phase 01 |
| 19 | No preview environment, auto-deploy on `main` with no smoke gate, rollback never rehearsed, and Phase 10's Worker-request check unachievable by design | Medium | Accept | Phase 10 |
| 20 | `/series/[slug]` justified by a false premise — series cards have no `href` at all | Medium | Accept (premise corrected) — **route kept** (user decision) | Phase 06 |
| R1 | Barrel exports harm the bundle | — | **Reject** | — |
| R2 | unpkg CDN is an unpinned supply-chain risk | — | **Reject** | — |
| R3 | `.next-scaffold` shadowed by the `.next/` ignore rule | — | **Reject** | — |

**Rejection rationale.** R1: `optimizePackageImports` targets `node_modules` packages, not local barrels, and no evidence of actual bundle harm was produced — speculative. R2: the reviewer self-rejected on inspection — the unpkg URLs are version-pinned with `sha384` SRI at `support.js:1143-1148`, and none of it ships. R3: `.next/` with a trailing slash matches a directory named exactly `.next`, not `.next-scaffold`; the surrounding finding was accepted, only this sub-claim was not.

### User decisions taken during adjudication
| Question | Decision |
|---|---|
| `/dev/*` specimen routes | **Deleted entirely**, not gated. Parity harness is `design/` served locally |
| Header `SearchBar` + wishlist icon | **Dropped** — match the prototype (icon-only search button, Account). `/wishlist` gets a footer + drawer link so it stays reachable |
| `/series/[slug]` | **Kept**; the false "dead link" justification corrected |
| Prototype breakpoints | **Mapped as `--breakpoint-hcg-*`**, not snapped to Tailwind's defaults |

### Whole-Plan Consistency Sweep
- **Files reread:** `plan.md`, `phase-01` … `phase-10` (11 files)
- **Decision deltas checked:** 24
- **Reconciled stale references:** 19 — route counts standardised to *10 screens / 11 routes* across `plan.md`, Phase 06, 09 and 10; component count 11 → 12 in the description, overview, Goal 4 and the success criteria; `/dev/*` references in the Phase 03 and Phase 04 risk sections; `renderVals()` "~100% liftable" and "4 need `use client`" in the *What already exists* table; the Validation Log's `<sc-for>`/`<sc-if>` counts (26/38 → 13/19); Phase 04 effort 5-7h → 6-9h and Phase 07 10-14h → 16-22h, with the plan total 6-9 → 7-10 days; the `_ds_bundle.js` single-copy claim; the "Phase 5 is parallelizable" claim.
- **Dependency graph re-verified:** `1:[] · 2:[1] · 3:[1,2] · 4:[2,3,5] · 5:[1,2] · 6:[3,4,5] · 7:[4,5,6] · 8:[4,5,6] · 9:[7,8] · 10:[9]` — acyclic, and consistent with the stated critical path `1 → 2 → 5 → 3 → 4 → 6 → 7 → 8 → 9 → 10`.
- **Unresolved contradictions: 0**

<!-- slug: hachigin-toys-nextjs-cloudflare -->
