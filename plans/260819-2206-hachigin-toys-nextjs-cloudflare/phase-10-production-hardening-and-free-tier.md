---
phase: 10
title: "Production hardening + free-tier verification"
status: todo
priority: P1
effort: "5-7h"
dependencies: [9]
---

# Phase 10: Production hardening + free-tier verification

## Overview

Take the finished site to production quality and **prove the $0 hosting claim on the real deployment** rather than assuming it. Covers the image strategy, SEO, accessibility, performance, CI, and a final re-measurement of the Worker bundle against the 3 MiB free-plan ceiling that Phase 02 first gated on.

## Requirements

**Functional**
- [ ] Image optimisation strategy chosen and implemented (`sharp` does not exist on Workers)
- [ ] `sitemap.xml`, `robots.txt`, Open Graph and Twitter cards
- [ ] **Security headers on HTML responses**, plus an HTML edge-cache policy and a rate-limiting rule
- [ ] CI pipeline: typecheck + lint + build + size check on every push; gated deploy on `main`
- [ ] A preview environment, a post-deploy smoke gate, and a rehearsed rollback
- [ ] Production deploy verified live

**Non-functional**
- [ ] Worker bundle **< 3 MiB gzip**, with measured headroom recorded
- [ ] All 11 routes prerendered in the production build, with `dynamicParams = false` proven on the live URL
- [ ] No `/dev/*` route exists
- [ ] Lighthouse ≥ 90 on Performance, Accessibility, Best Practices, SEO
- [ ] Confirmed $0/month on the Cloudflare free plan

## Architecture

### Images on Workers

Next's built-in image optimisation depends on `sharp`, a native binary the Workers runtime cannot load. Three options, and the choice depends on Open Question 1:

| Option | When it fits | Cost |
|---|---|---|
| `images.unoptimized: true` | **Current state** — all imagery is generated SVG data-URIs, which need no optimisation at all | $0 |
| Cloudflare Images binding | Real photography arrives and needs resizing/format negotiation | Paid add-on |
| Custom loader → `/cdn-cgi/image/` | Real photography, on a Cloudflare zone, wanting transforms without the Images product | Free on a Cloudflare zone |

**Confirmed for this phase: `unoptimized: true`** (Validation Decision V2), because there are no raster images in the project — every product visual is a generated SVG data-URI. Also note Next 16 changed image defaults (`minimumCacheTTL` 60s→4h, `qualities` defaults to `[75]`, `images.domains` deprecated in favour of `remotePatterns`) and OpenNext does not support `minimumCacheTTL` — irrelevant while unoptimized, but it matters the moment real photos land, so it is recorded here.

### Edge hardening — headers, caching, and an abuse floor

The plan previously contained **zero** security headers, and the one header mechanism it did specify could not have delivered them. `public/_headers` (Phase 02) applies to *asset* responses only; page navigations are served by the Worker, so nothing written there reaches an HTML document. Security headers therefore go through **`headers()` in `next.config.ts`** (OpenNext honours it on Worker responses) or a Cloudflare Transform Rule.

Minimum set, with the one project-specific note that matters:

| Header | Value | Note |
|---|---|---|
| `Content-Security-Policy` | `default-src 'self'; img-src 'self' data:; …` | **`data:` in `img-src` is required** — every product visual is a generated SVG data-URI (V2) |
| `X-Frame-Options` | `DENY` | `/cart` and `/product/[slug]` are otherwise iframe-able, so a clickjack overlay can drive add-to-cart and wishlist writes into a victim's `localStorage` |
| `X-Content-Type-Options` | `nosniff` | |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | |
| `Permissions-Policy` | deny what is unused | |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` | |

The CSP also matters forward: the moment Phase 05's D1/CMS seam is filled, CMS-authored `description` and `images[]` values flow into pages with no XSS containment unless a policy already exists.

**Abuse floor.** Every HTML navigation invokes the Worker and counts against 100,000/day; only assets are free and unlimited. Nothing in the plan bounded that, and there is no HTML cache directive anywhere, so Cloudflare's edge cache cannot absorb repeats. A single `while true; do curl …; done` exhausts the daily quota in well under an hour, after which every HTML route fails for the rest of the UTC day while `/_next/static/*` keeps serving — so uptime monitoring that watches assets sees nothing wrong. Three cheap mitigations, all free-plan:

1. `Cache-Control: public, s-maxage=…, stale-while-revalidate=…` on prerendered HTML, so repeat requests collapse toward the cache-miss rate rather than one Worker invocation each.
2. A Cloudflare rate-limiting rule on the zone.
3. A Cloudflare notification on Worker request count, so quota pressure is visible before it is terminal.

This is the difference between "$0" and "$0 and reachable", and it is the availability dimension of Goal 7.

### Free-tier verification — measured, not assumed

Phase 02 measured a hello-world and every phase since recorded its delta, so arriving here should confirm a number that is already known rather than discover one. This phase measures the finished app, where 10 screens, 12 components, a store and seed data have all been added. The numbers to confirm against the verified free limits:

| Limit | Free plan | How this build stays inside it |
|---|---|---|
| Worker bundle | **3 MiB gzip** | Measure the **Wrangler-bundled output** via `scripts/check-bundle-size.mjs` (built in Phase 02, re-run at 04/06/07/08/09). Gzipping `.open-next/worker.js` measures an entry stub and always passes |
| Worker requests | 100,000/day | Only page navigations invoke the Worker; assets are free and unlimited |
| CPU per invocation | 10 ms | Worker serves prerendered HTML — no React SSR at request time |
| Static asset files | 20,000 (25 MiB each) | Roughly 30-50 files |
| Static asset requests | **free and unlimited** | Where all the traffic goes |

The 10 ms CPU limit is the one that cannot be checked locally — local timings are not `workerd` under load. It has to be verified against the deployed site, watching for HTTP 1102 ("Worker exceeded CPU") in Cloudflare's dashboard.

### CI

GitHub Actions on `tyden39/gg-toys`: typecheck, lint, build, and the bundle-size check on every push; gated deploy on `main`. The size check **fails the build** above a threshold slightly below 3 MiB, so a regression is caught in review rather than at deploy.

The workflow holds a Cloudflare deploy token, so it is a privileged surface and needs the corresponding hygiene:

- **`npm ci`, never `npm install`.** With `npm install`, a PR that mutates `package.json` or the lockfile executes arbitrary install scripts inside a job whose environment contains the token.
- **Pin every action to a commit SHA**, not a mutable tag.
- **`permissions: contents: read`** at the top level.
- **Triggers: `push` on `main` and `pull_request`** — never `pull_request_target`.
- **Isolate deploy in its own job with `environment:` protection**, so the token is not in scope during PR builds.
- **A secret scan** (gitleaks or equivalent) before the deploy job exists, backing up the `.dev.vars*` ignore rule from Phase 01.
- Token scoped to **Workers Scripts: Edit** only, never a global API key.

**Provisioning the two repository secrets (`CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`) is a human prerequisite, exactly like `wrangler login` in Risk R6.** It cannot be automated, and it blocks the deploy job. Call it out before starting this phase rather than discovering it at step 7.

### Environments, smoke gate, and rollback

`wrangler.jsonc` declares a single Worker name and the pipeline deploys straight to it on every merge to `main`, with no non-production target and no gate between deploy and traffic. A change that passes typecheck, lint, build and size check but breaks at runtime — a `nodejs_compat` gap, the Turbopack/OpenNext chunk regression of Risk R4, a provider throw — reaches the only live URL immediately. Recovery is then a *first-time* execution of an untested `wrangler rollback`.

- Add an `env.preview` Wrangler environment (`hachigin-toys-preview`); deploy PRs there.
- Gate the `main` deploy on a post-deploy smoke request (fetch `/`, assert 200 and an expected string) and fail the job if it does not pass.
- **Rehearse the rollback once**, against the live Worker, and record the result. A documented-but-never-executed recovery path is not a recovery path.

## Related Code Files

- Create: `src/app/sitemap.ts`, `src/app/robots.ts`
- Create: `src/app/opengraph-image.tsx` (or a static OG asset)
- Create: `.github/workflows/ci.yml`
- Create: `scripts/check-bundle-size.mjs`
- Create: `docs/deployment.md`
- Modify: `next.config.ts` (images config)
- Modify: `src/app/layout.tsx` (full metadata, OG/Twitter)
- Modify: `README.md`

## Implementation Steps

1. **Images.** Set `images: { unoptimized: true }` in `next.config.ts`, matching the all-SVG reality. Document in `docs/deployment.md` what to switch to when real photography arrives, including the Next-16 default changes noted above.

2. **SEO.** `sitemap.ts` generating entries for all 11 routes plus every product and series slug from the repository (same source as `generateStaticParams`, so they cannot drift). `robots.ts` allowing all and pointing at the sitemap. Per-route canonical URLs.

3. **Social cards.** Open Graph and Twitter metadata in `layout.tsx` with per-route overrides, plus a **static OG image**.

   `next/og` is dropped from the plan. The earlier draft specified it, then conceded "the budget wins", then listed it twice as the first thing to cut if the size gate failed — planning work in order to delete it. A static OG asset costs nothing against the 3 MiB budget, has no `workerd` compatibility question, and is indistinguishable to the social platforms that consume it.

4. **Accessibility pass.** Full keyboard traversal of all 11 routes — including reaching and activating a product tile, which requires the `<a href>` root added in Phase 04; visible focus rings using `--ring-focus`; colour-contrast check on the pastel palette (the light-on-cream combinations are the risky ones — `--color-ink-muted` on `--color-surface-sunken` especially); alt text on every image including generated placeholders; correct heading hierarchy; `prefers-reduced-motion` honoured for the card lift, heart pop and press-shrink animations **and for the two infinite animations** — `hcgFloat` (`Storefront.dc.html:80-82`, `BlindBoxes.dc.html:52`) and `hcgTwinkle` (`Storefront.dc.html:42`), registered as `--animate-*` in Phase 03. Continuous motion is the case that matters most for motion sensitivity, and the earlier list omitted both. The brand is motion-heavy, so reduced-motion support is not optional.

5. **Performance pass.** Lighthouse on the deployed URL, not locally. Verify LCP on the storefront hero, no layout shift (fonts are self-hosted from Phase 03), and that the client JS payload is reasonable. Confirm `public/_headers` immutable caching from Phase 02 is actually applied on `_next/static/*` responses.

6. **Bundle-size gate.** `scripts/check-bundle-size.mjs` already exists — it was built in Phase 02 so the eight intervening phases each had a measurement. Confirm it still measures the Wrangler-bundled output (not `.open-next/worker.js`), keep the threshold at 2.8 MiB under the 3 MiB hard limit, and wire it into CI. **Prove it can fail**: lower `SIZE_THRESHOLD` for one run and confirm a non-zero exit, which is the success criterion "CI fails on a deliberately oversized bundle".

7. **CI workflow.** `.github/workflows/ci.yml` — on push/PR: install, typecheck, lint, build, size check. On `main`: deploy via `wrangler-action` or `npm run deploy` with the scoped token. Confirm secrets are configured in the repo.

8. **Production deploy and verification.** `npm run deploy`, then on the live URL:
   - click through all 11 routes; confirm cart/wishlist persist; confirm no console errors;
   - confirm the build route table showed `○ (Static)` for everything;
   - `curl -sI https://<worker>.workers.dev/` and assert the security header set is present on **HTML** (not just on `/_next/static/*`);
   - request `/product/does-not-exist` and confirm a static 404 with no server render (proves `dynamicParams = false`);
   - request `/dev/tokens` and `/dev/components` and confirm **404** — neither route should exist;
   - watch the Cloudflare dashboard for 1102 CPU errors.

   **Correct the request-count check.** The earlier draft asked to confirm "the Worker-request count staying low relative to page views (proving assets bypass the Worker)" — unachievable by construction, since the Worker serves the HTML for every page navigation, so Worker requests ≈ page views by design and the check can only ever "fail". The measurable statement is: **static asset requests do not appear in Worker request counts.** Compare Worker invocations against total requests including assets.

9. **Record the free-tier verdict.** Write the measured numbers into `docs/deployment.md`: gzip bundle size and headroom, asset file count, observed Worker requests per page view, and confirmation that the plan is Free with $0 due.

10. **Documentation.** `docs/deployment.md` (deploy runbook, rollback via `wrangler rollback`, secrets, free-tier limits with measured numbers, what changes when real images arrive). Update `README.md` with the live URL, scripts, architecture summary, and a pointer to the design system as the brand source of truth.

11. **Commit** as `chore: production hardening and ci pipeline`.

## Success Criteria

- [ ] **Measured gzip Worker size recorded, under 3,145,728 bytes, with stated headroom**
- [ ] Production build shows `○ (Static)` for all 11 routes plus every product/series slug, with `dynamicParams = false` on both dynamic routes
- [ ] `/dev/tokens` and `/dev/components` return 404 on the live URL — the routes do not exist
- [ ] Security headers verified on an HTML response by curling the deployed URL, with `img-src 'self' data:` present so SVG placeholders render
- [ ] HTML edge-cache policy applied; Cloudflare rate-limiting rule active; a Worker request-count notification is configured
- [ ] Live `*.workers.dev` URL serves the full site with no console errors
- [ ] Lighthouse ≥ 90 on Performance, Accessibility, Best Practices, SEO for `/`
- [ ] Colour contrast passes WCAG AA across the pastel palette
- [ ] `prefers-reduced-motion` disables the lift/pop/shrink animations **and both infinite animations** (`hcgFloat`, `hcgTwinkle`)
- [ ] `sitemap.xml` includes all static routes and every product/series slug
- [ ] `robots.txt` resolves and references the sitemap
- [ ] OG/Twitter cards render correctly in a validator
- [ ] CI passes on push and **fails on a deliberately oversized bundle** (proven by lowering the threshold for one run)
- [ ] CI uses `npm ci`, SHA-pinned actions, a top-level read-only `permissions` block, no `pull_request_target`, and an isolated deploy job with environment protection; a secret scan runs before deploy
- [ ] A preview environment exists and PRs deploy to it
- [ ] Deploy on `main` publishes successfully and is gated on a passing post-deploy smoke request
- [ ] `wrangler rollback` has been executed once against the live Worker and the result recorded
- [ ] Cart/wishlist persistence verified on the live site
- [ ] No HTTP 1102 CPU errors in the Cloudflare dashboard after smoke traffic
- [ ] `docs/deployment.md` records the measured free-tier numbers
- [ ] **Cloudflare billing confirms $0/month on the Free plan**

## Risk Assessment

- **Final bundle exceeds 3 MiB gzip (Risk R1, last chance to catch it).** *Signal:* step 6's gate fails. *Response:* audit for `design/` leakage, trim dependencies, drop `next/og` for a static OG image, `optimizePackageImports`. If still over, **stop and hand the decision to the user** (Validation Decision V3) — Workers Paid at $5/mo for 10 MiB, or `output: 'export'` static-only, which this site can actually tolerate since nothing is server-dynamic. Phase 02's early gate makes arriving here surprised unlikely.
- **10 ms CPU exceeded on real traffic (Risk R5).** *Signal:* HTTP 1102 in the dashboard. *Response:* confirm the route really is prerendered and the Worker is not re-rendering; verify `staticAssetsIncrementalCache` is active. If a route genuinely needs more CPU, it is the wrong route for the free tier.
- **Pastel palette fails contrast.** Muted ink on cream is a plausible AA failure, and the palette is the brand. *Signal:* the contrast audit. *Response:* fix by *usage* — promote `--color-ink-body`/`--color-ink-strong` for small text and reserve `--color-ink-muted` for large text or decorative use — rather than changing the brand colours. A token change would ripple through the whole design system.
- **CI secrets not provisioned.** The two repository secrets are a human prerequisite exactly like `wrangler login` (Risk R6), and the earlier draft flagged nothing. *Signal:* the deploy job fails on a missing secret. *Response:* raise it before this phase starts; everything except the deploy job runs without them.
- **CI secrets misconfigured or over-scoped.** *Signal:* deploy step fails, or a token has more rights than it needs. *Response:* scope the token to Workers Scripts:Edit only; never a global API key; verify with a dry run before enabling deploy on `main`.
- **Open Question 1 (product imagery) still unanswered at launch.** *Signal:* the site ships with placeholder art. *Response:* `unoptimized: true` and `<ProductImage>` mean adding real photos later is a data change plus one config flip — but this should be raised with the user before calling the site launched, not after.
