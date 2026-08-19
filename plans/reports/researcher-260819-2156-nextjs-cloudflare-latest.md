# Next.js + Cloudflare state of the art — Aug 2026

All version numbers verified live 2026-08-19 via npm registry + official docs. WebFetch summaries occasionally hallucinate dates/details from relative-time strings — where noted, cross-checked against a second source.

## 1. Next.js latest

- **Current stable: 16.3.1** (16.3.0 announced Aug 3 2026, 16.3.1 patch since). Verified via `registry.npmjs.org/next/latest` (version field `16.3.1`) and https://nextjs.org/blog/next-16-3 (publishedAt "August 3rd 2026", page `lastUpdated: 2026-08-18`).
- **React pairing**: peerDeps `"^18.2.0 || 19.0.0-rc-... || ^19.0.0"` (npm registry). Upgrade guide says App Router "uses the latest React Canary release, which includes ... React 19.2 features" — https://nextjs.org/docs/app/guides/upgrading/version-16. Latest `react` on npm = **19.2.8**.
- **Major changes since Next 15 → 16** (source: https://nextjs.org/docs/app/guides/upgrading/version-16, lastUpdated 2026-08-18):
  - **Turbopack is default** for both `next dev` and `next build` (no more `--turbopack` flag needed). `--webpack` flag to opt out. Custom webpack config + `next build` now **fails by default** unless you pass `--webpack`.
  - **Cache Components** (formerly PPR): opt-in via `cacheComponents: true` in `next.config.ts` (replaces removed `experimental.dynamicIO`/`experimental.useCache`/`experimental_ppr`). Nothing cached by default — must use `"use cache"` explicitly. 16.3 adds `partialPrefetching: true` for "Instant Navigations."
  - **Async Request APIs fully enforced**: sync access to `cookies()`, `headers()`, `draftMode()`, `params`, `searchParams` is **removed** (Next 15 had temporary sync compat). Codemod: `npx @next/codemod@canary next-async-request-api .`
  - **`middleware` → `proxy`** rename: rename `middleware.ts` → `proxy.ts`, export `proxy` not `middleware`. **`edge` runtime not supported in `proxy`** — proxy always runs `nodejs` runtime (fixed, non-configurable). Keep old `middleware.ts` if you need edge runtime.
  - **`next.config.ts`**: `turbopack` promoted from `experimental.turbopack` to top-level `turbopack`. `reactCompiler` promoted to stable top-level option (still opt-in, not default).
  - **Removed**: AMP support, `next lint` command (use ESLint CLI/Biome directly), `serverRuntimeConfig`/`publicRuntimeConfig`, `unstable_rootParams` (use `next/root-params`), `devIndicators.appIsrStatus`/`buildActivity`/`buildActivityPosition`, `experimental.dynamicIO`/`experimental.useCache`.
  - Min **Node.js 20.9+** (18 unsupported), min **TypeScript 5.1.0**, `next/image` defaults changed (`minimumCacheTTL` 60s→4h, `imageSizes` drops 16px, `qualities` default `[75]` only, `images.domains` deprecated → use `remotePatterns`).
  - `revalidateTag` now requires 2nd arg (`cacheLife` profile); new `updateTag()` API for read-your-writes.
  - Upgrade codemod: `npx @next/codemod@canary upgrade latest`.
  - Official blog: https://nextjs.org/blog/next-16-3 ; upgrade guide: https://nextjs.org/docs/app/guides/upgrading/version-16

## 2. Cloudflare deployment options — comparison & recommendation

| Option | Status Aug 2026 | Notes |
|---|---|---|
| `@opennextjs/cloudflare` (Workers) | **Actively maintained, recommended** | v1.20.2 latest (npm). Supports latest Next 16.3.1 (peerDep `"next": ">=15.5.21 <16 \|\| >=16.2.11"` — registry.npmjs.org). |
| `@cloudflare/next-on-pages` | **Deprecated, repo archived 2025-09-29** | README: "The next-on-pages package is deprecated, if you want to deploy a Next.js application on Cloudflare, please use the OpenNext Cloudflare adapter instead." — https://github.com/cloudflare/next-on-pages. Do not use for new projects. |
| Cloudflare Pages | Still works, not the growth path | Cloudflare docs (via WebSearch of developers.cloudflare.com): "If you are starting a new project, use Workers instead of Pages. Pages continues to work, but new features and optimizations are focused on Workers." Migration guide exists: https://developers.cloudflare.com/workers/static-assets/migration-guides/migrate-from-pages/ |
| Workers Static Assets | **Cloudflare's recommended path for new full-stack apps** | https://developers.cloudflare.com/workers/static-assets/ — unified static+dynamic deployment model, this is what `@opennextjs/cloudflare` targets (`assets` binding in wrangler.jsonc). |
| Static export (`output: 'export'`) | Viable only for **purely static** sites | Confirmed pattern (multiple 2026 sources, cross-referenced): works with Workers static assets directly (no Worker code needed) via `wrangler.jsonc` `assets.directory` pointing at `./out`, `images.unoptimized: true` required (no Image Optimization API without a server). **The moment you need API routes / server components / middleware / cart-checkout logic, you must drop `output: 'export'`** — `@opennextjs/cloudflare` explicitly does not work with static export (it expects a full `.next/` server build). Official Cloudflare Next.js guide (developers.cloudflare.com/workers/framework-guides/web-apps/nextjs/) doesn't even mention static export as a path — it's Workers+OpenNext by default.

**Recommendation for a content/e-commerce site with future cart/checkout/product API**: build on **`@opennextjs/cloudflare` deploying to Workers (static assets + Worker)** from day one, even though the initial site is mostly static. Reasons: (a) OpenNext handles both static and dynamic routes in one deploy target so there's no migration cliff when checkout/cart ships; (b) `next-on-pages`/Pages is the deprecated/legacy path; (c) pure static export would require a rewrite (adapter swap + re-plumbing data fetching) the moment dynamic routes are needed, which is against DRY/KISS for a site that has dynamic requirements on the roadmap.

## 3. Exact scaffold commands (official sources)

**A. C3 (create-cloudflare) — recommended for new projects**
```
npm create cloudflare@latest -- my-next-app --framework=next
```
Source: https://developers.cloudflare.com/workers/framework-guides/web-apps/nextjs/ ("Scaffold Command" section — this is the primary documented invocation; also confirmed via WebSearch cross-reference). pnpm/yarn variants:
```
pnpm create cloudflare@latest my-next-app --framework=next
yarn create cloudflare my-next-app --framework=next
```
This uses a Next.js starter template wired to `@opennextjs/cloudflare` under the hood (OpenNext adapter + `wrangler.jsonc` + scripts pre-configured).

**B. Manual: `create-next-app` then add OpenNext adapter** (official "existing app" flow, https://opennext.js.org/cloudflare/get-started):
1. `npx create-next-app@latest` (standard Next.js scaffold)
2. `npm install @opennextjs/cloudflare@latest`
3. `npm install --save-dev wrangler@latest` — **note: docs state you must use Wrangler ≥ 3.99.0**, but current `wrangler` on npm is 4.124.0 (peerDep in `@opennextjs/cloudflare` requires `"wrangler": "^4.86.0"` — registry.npmjs.org), so installing `@latest` satisfies both.
4. Create `wrangler.jsonc`:
```jsonc
{
  "$schema": "./node_modules/wrangler/config-schema.json",
  "main": ".open-next/worker.js",
  "name": "my-app",
  // Set this to today's date
  "compatibility_date": "2026-08-19",
  "compatibility_flags": ["nodejs_compat"],
  "assets": {
    "directory": ".open-next/assets",
    "binding": "ASSETS"
  }
}
```
(verbatim from https://developers.cloudflare.com/workers/framework-guides/web-apps/nextjs/, date substituted to today per doc's own comment instruction)

5. Create `open-next.config.ts`:
```ts
import { defineCloudflareConfig } from "@opennextjs/cloudflare";
export default defineCloudflareConfig();
```
(minimal form, same source; add `incrementalCache: r2IncrementalCache` for ISR — see §6)

6. `package.json` scripts (verbatim, same source):
```json
"preview": "opennextjs-cloudflare build && opennextjs-cloudflare preview",
"deploy": "opennextjs-cloudflare build && opennextjs-cloudflare deploy",
"cf-typegen": "wrangler types --env-interface CloudflareEnv cloudflare-env.d.ts"
```
7. Additional per https://opennext.js.org/cloudflare/get-started: create `.dev.vars` (`NEXTJS_ENV=development`), add `public/_headers` for static asset caching, remove any `export const runtime = "edge"`, add `.open-next` to `.gitignore`, call `initOpenNextCloudflareForDev()` in `next.config.ts` so `next dev` gets binding access.

Both paths converge on the same wrangler.jsonc/open-next.config.ts shape — C3 just automates step B.

## 4. Wrangler

- **Current major: v4** — exact latest `4.124.0` (registry.npmjs.org/wrangler/latest, `engines.node >= 22.0.0`).
- **`compatibility_date`**: use today's date, `2026-08-19` (docs literally say "Set this to today's date" — developers.cloudflare.com Next.js guide). Minimum accepted for OpenNext features is `2024-09-23`; troubleshooting doc notes bumping to `2025-05-05`+ fixes a `FinalizationRegistry undefined` error (https://opennext.js.org/cloudflare/troubleshooting).
- **Required flag**: `"compatibility_flags": ["nodejs_compat"]` (confirmed in 2 independent official-doc fetches).
- **`wrangler dev` vs `next dev`**: `next dev` runs the normal Node.js Next.js dev server (fast HMR, Turbopack) but Cloudflare bindings are only available if you call `initOpenNextCloudflareForDev()`. `opennextjs-cloudflare preview` (which wraps `wrangler dev`) builds the OpenNext output and runs it in the **actual `workerd` runtime** — this is what production behaves like, used to catch Workers-runtime-specific bugs (missing Node APIs, bundling issues) before deploy. Cloudflare's own guidance: use `preview` specifically because "production runs on Cloudflare Workers' `workerd` runtime, not Node.js." Source: https://developers.cloudflare.com/workers/framework-guides/web-apps/nextjs/, https://opennext.js.org/cloudflare/get-started.

## 5. Tailwind CSS

- **Current stable: 4.3.3** (registry.npmjs.org/tailwindcss/latest).
- Integration with Next.js 16 (v4 CSS-first config), source https://tailwindcss.com/docs/installation/framework-guides/nextjs:
  - Install: `npm install tailwindcss @tailwindcss/postcss postcss`
  - PostCSS plugin package: **`@tailwindcss/postcss`**
  - `postcss.config.mjs`:
    ```js
    const config = { plugins: { "@tailwindcss/postcss": {} } };
    export default config;
    ```
  - CSS-first config in `globals.css`: `@import "tailwindcss";`
  - `@theme` directive for design tokens: not shown in the fetched install page (v4's `@theme {}` block is documented separately at tailwindcss.com/docs/theme — not fetched this session; **treat as unverified in this pass**, though it is a well-established v4 mechanism from the framework's own architecture).
- **`create-next-app` still prompts for Tailwind**: confirmed, https://nextjs.org/docs/app/api-reference/cli/create-next-app (lastUpdated 2026-08-10): prompt "Would you like to use Tailwind CSS? No / Yes", flag `--tailwind` (**default: yes**), and the "recommended defaults" fast-path explicitly includes "Tailwind CSS". create-next-app installs whatever `tailwindcss@latest` resolves to at scaffold time (i.e., 4.3.3 today).

## 6. Cloudflare bindings for e-commerce (D1, KV, R2, Analytics Engine)

`wrangler.jsonc` syntax (developers.cloudflare.com, cross-checked):
```jsonc
{
  "d1_databases": [{ "binding": "DB", "database_name": "production", "database_id": "<ID>" }],
  "kv_namespaces": [{ "binding": "CACHE", "id": "<NAMESPACE_ID>" }],
  "r2_buckets": [{ "binding": "BUCKET", "bucket_name": "my-storage" }],
  "analytics_engine_datasets": [{ "binding": "<BINDING_NAME>", "dataset": "<DATASET_NAME>" }]
}
```
(Analytics Engine confirmed via https://developers.cloudflare.com/analytics/analytics-engine/get-started/; D1/KV/R2 via https://developers.cloudflare.com/workers/wrangler/configuration/)

Access from Next.js server component / route handler via OpenNext's `getCloudflareContext()` (https://opennext.js.org/cloudflare/bindings):
```ts
import { getCloudflareContext } from "@opennextjs/cloudflare";

export async function GET(request: Request) {
  const kv = getCloudflareContext().env.MY_KV_NAMESPACE;
  await kv.put("foo", "bar");
  return new Response(await kv.get("foo"));
}
```
- **Works in `next dev`**: yes — docs state bindings are accessible in both `next dev` and local preview, by default emulated locally. Requires the `initOpenNextCloudflareForDev()` setup step from §3.
- Generate typed env: `npx wrangler types --env-interface CloudflareEnv` → `worker-configuration.d.ts` (or via the `cf-typegen` script above → `cloudflare-env.d.ts`).
- Caveat from docs: during SSG, secrets/local-dev binding values may leak into statically generated output — be careful with bindings during build-time static generation.
- Analytics Engine's `writeDataPoint()` is fire-and-forget (no `await`), useful for order/checkout event tracking without adding request latency.

## 7. Known gotchas / limitations (Workers runtime, Aug 2026)

Source: https://opennext.js.org/cloudflare/known-issues, https://opennext.js.org/cloudflare/troubleshooting, https://developers.cloudflare.com/workers/platform/limits/, cross-checked with WebSearch summaries of the OpenNext docs/blog.

- **Worker bundle size**: **3 MB gzip on Free plan, 10 MB gzip on Paid plan** (official limits page). This is the compressed `.open-next/worker.js` output — large dependency trees (e.g. heavy ORMs) can blow this on Free.
- **CPU time**: 10ms/request Free; 30s default (configurable to 5min) Paid. Memory: 128MB/isolate on both tiers (not a paid upgrade).
- **`sharp` unavailable**: Workers runtime doesn't support the native `sharp` binary. Next's built-in Image Optimization must be replaced: either (a) Cloudflare Images binding (`images: { binding: "IMAGES" }` in wrangler.jsonc, supports PNG/JPEG/WEBP/AVIF/GIF/SVG, unsupported formats pass through unoptimized) or (b) a custom loader hitting Cloudflare's `/cdn-cgi/image/` transform endpoint, or (c) `images.unoptimized: true` to disable optimization entirely. `minimumCacheTTL` and `dangerouslyAllowLocalIP` image options are **not supported** under OpenNext.
- **`middleware`/edge runtime**: since Next 16 removed edge-runtime support from the renamed `proxy.ts` (always `nodejs` runtime — see §1), and OpenNext explicitly instructs removing any `export const runtime = "edge"` in route files during setup — Workers deployment is inherently Node-compat-flag-based, not Next's "edge runtime" concept.
- **ISR / on-demand revalidation**: fully supported via `revalidateTag`/`revalidatePath`, backed by a "tag cache" component (D1 or Durable Objects). Three incremental-cache backends:
  - **R2** (recommended, S3-compatible, cost-effective; can layer `withRegionalCache` for speed)
  - **Workers KV** (fast/globally distributed but eventually-consistent — not recommended for correctness-sensitive ISR)
  - **Workers Static Assets** (read-only, build-time only, **no revalidation support** — fine only for pure SSG)
- **Known build warning**: Durable-Object-backed caching (`DOQueueHandler`/`DOShardedTagCache`) prints an "internal Durable Objects... will not work in local development" warning at build time — documented as safe to ignore (only affects local dev, works in prod).
- **DB clients / connections**: don't create long-lived DB clients at module scope — Workers isolates reuse across requests can cause "I/O on different requests" errors; instantiate DB clients per-request inside handlers.
- **Cold starts**: much improved — Cloudflare's Q1 2026 platform figures cite <3ms P99 Workers cold start (down from ~12ms two years prior) (unverified beyond WebSearch summary, not fetched from a primary Cloudflare blog post this session — treat as directionally correct, not a hard citation). OpenNext itself also reduced route preloading to shave ~100ms off medium-app startup (unverified — same caveat).
- **Turbopack + OpenNext**: "failed chunk loading" is a known issue; fix is upgrading `@opennextjs/cloudflare` (for Turbopack build support) or falling back to Webpack build.

## 8. Package manager recommendation

- No single package manager is mandated; npm, pnpm, yarn, and bun are all documented as working (install commands shown for all four in official Next.js and OpenNext docs).
- **pnpm has known friction** with `@opennextjs/cloudflare`'s bundling/static analysis due to its symlink-based `node_modules`:
  - GitHub issues: `wrangler dev` fails only with pnpm ("Dynamic require of middleware-manifest.json", cloudflare/workers-sdk#10236); pnpm symlink compatibility bug (opennextjs-cloudflare#414); pnpm-related permission errors copying files during build.
  - Workaround if using pnpm: add `.npmrc` with `shamefully-hoist=true` and `node-linker=hoisted`.
  - This is community-issue-tracker evidence (GitHub issues), not an official "don't use pnpm" doc statement — treat severity as moderate, not a hard blocker, but it's real friction.
- **Recommendation**: use **npm** (matches the primary C3/`create-next-app`/OpenNext doc examples 1:1, zero symlink-related bundling gotchas) unless there's a strong existing pnpm-monorepo reason — in which case budget time for the `.npmrc` hoisting workaround and expect occasional `wrangler dev` friction.
- Keep only one lockfile — OpenNext docs/community guidance: remove unused `package-lock.json`/`yarn.lock`/`pnpm-lock.yaml`/`bun.lockb` to avoid bundler confusion.

## Unresolved / could not verify live this session

- Tailwind v4 `@theme {}` directive syntax specifics — not fetched from tailwindcss.com/docs/theme directly this session (flagged in §5).
- Exact Cloudflare Q1 2026 cold-start benchmark numbers (<3ms P99) — sourced only via WebSearch summary of a third-party/blog aggregation, not fetched directly from a Cloudflare primary blog post. Flag as **unverified**, directionally plausible.
- Whether C3's `--framework=next` template pins a specific `@opennextjs/cloudflare` version or always resolves `@latest` — not directly inspected (would require actually running the scaffold command).
- Cloudflare Images pricing specifics for e-commerce-scale product image volume — not researched (out of scope of version/command verification ask).

---
Status: DONE
Summary: Next.js 16.3.1 (React 19.2.x) is current stable; `@opennextjs/cloudflare` v1.20.2 on Workers (via `npm create cloudflare@latest -- <name> --framework=next`) is the clear, actively-maintained recommended deploy path — `next-on-pages` is deprecated/archived and Cloudflare itself steers new projects to Workers over Pages. Recommend building the e-commerce site on OpenNext+Workers from day one rather than static export, since cart/checkout/product-API needs will otherwise force an adapter migration later.
Concerns: Two items above (Tailwind `@theme`, cold-start benchmark) could not be fetched from a primary source this session and are flagged unverified rather than asserted as fact.
