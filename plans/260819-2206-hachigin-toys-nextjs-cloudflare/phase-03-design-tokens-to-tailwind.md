---
phase: 3
title: "Design tokens → Tailwind v4 @theme"
status: todo
priority: P1
effort: "3-4h"
dependencies: [1, 2]
---

# Phase 3: Design tokens → Tailwind v4 `@theme`

## Overview

Port all 122 design tokens from `design/tokens/*.css` into a Tailwind v4 `@theme` block so they generate real utilities, and load Fredoka/Nunito through `next/font/google` instead of the render-blocking Google Fonts `@import`. This is the phase where the user's "watch Next.js compatibility" concern is actually paid off: **three DS token names collide with Tailwind v4 namespaces and will silently emit broken utilities if ported verbatim.**

## Requirements

**Functional**
- [ ] Every token in `design/tokens/*.css` is reachable from the app — as a Tailwind utility where a namespace exists, as a `var()` where none does
- [ ] Fredoka (display) + Nunito (body) self-hosted via `next/font/google`, wired through `@theme inline`
- [ ] A token specimen is verifiable against `design/guidelines/*.html` served locally — **no `/dev/*` route is added to the app** (user decision; a `(dev)` route group strips the URL segment, not the build, so such a page would deploy publicly)

**Non-functional**
- [ ] Zero hardcoded hex values outside the token layer
- [ ] No external font request at runtime (removes `fonts.googleapis.com` from the critical path)
- [ ] No broken/nonsense utilities generated from mis-namespaced tokens

## Architecture

Tailwind v4 is CSS-first: `@theme { --color-foo: … }` both defines the variable **and generates the utilities** (`bg-foo`, `text-foo`, `border-foo`). Plain `:root` defines the variable only. So a token's *name* determines whether it becomes a utility, and a wrongly-named token produces a broken one.

### Namespace collisions — the three real ones

| DS token | Naive port | What breaks | Fix |
|---|---|---|---|
| `--text-strong` / `--text-body` / `--text-muted` / `--text-on-primary` (colors) | `@theme { --text-strong: … }` | `--text-*` is Tailwind's **font-size** namespace. This emits a `text-strong` *font-size* utility whose value is a color. Silently broken. | Rename to `--color-ink-strong`, `--color-ink-body`, `--color-ink-muted`, `--color-ink-on-primary` → `text-ink-strong` |
| `--container-max: 1200px` | `@theme { --container-max: … }` | `--container-*` is the **max-width** namespace. Emits `max-w-max`, which **collides with Tailwind's built-in `max-w-max` (`max-width: max-content`)**. | Rename to `--container-site` → `max-w-site` |
| `--surface-secret: linear-gradient(…)` | `@theme { --color-surface-secret: … }` | A gradient in the color namespace emits `bg-`/`text-`/`border-`/`fill-` utilities; the non-`bg` ones are invalid CSS. | Keep in plain `:root`, apply via `background: var(--surface-secret)` |

### Namespace mapping (full)

| DS tokens | Destination | Utilities gained | Note |
|---|---|---|---|
| `--pink-*`, `--sky-*`, `--butter-*`, `--mint-*`, `--grape-*`, `--coral-*`, `--cream-*`, `--ink-*`, `--line-200`, `--white`, `--hcg-orange`, `--hcg-blue` | `@theme` as `--color-<name>` | `bg-pink-400`, `text-ink-900`, … | Brand `pink`/`sky` **intentionally override** Tailwind's defaults |
| `--color-primary*`, `--color-secondary*`, `--color-accent` | `@theme` — already correctly namespaced | `bg-primary`, `text-accent` | No rename needed |
| `--surface-app`, `--surface-card`, `--surface-sunken` | `@theme` as `--color-surface-*` | `bg-surface-app` | |
| `--text-*` (4 colors) | `@theme` as `--color-ink-*` | `text-ink-strong` | **Collision fix** |
| `--border-soft`, `--border-focus` | `@theme` as `--color-line-soft`, `--color-line-focus` | `border-line-soft` | Avoids the awkward `border-border-*` |
| `--badge-*` (6), `--state-*` (3) | `@theme` as `--color-badge-*`, `--color-state-*` | `bg-badge-secret` | |
| `--font-display`, `--font-body` | `@theme inline` | `font-display`, `font-body` | **Already correct namespace**; `inline` required for `next/font` |
| `--fs-*` (8) | `@theme` as `--text-*` | `text-display`, `text-h1`, `text-body` | Namespace is free once colors move to `--color-ink-*` |
| `--fw-*` (5) | `@theme` as `--font-weight-*` | `font-semibold` | Values match Tailwind defaults exactly |
| `--lh-*` (3) | `@theme` as `--leading-*` | `leading-tight` (1.1, overrides default 1.25) | Intentional override |
| `--ls-*` (2) | `@theme` as `--tracking-*` | `tracking-tight`, `tracking-caps` | |
| `--sp-1..20` | **nothing — Tailwind's default `--spacing` already matches** | `p-4` = 16px, `gap-6` = 24px | See below — do *not* override |
| `--radius-*` (6) | `@theme` — already correct | `rounded-xl` (28px), `rounded-pill` | Overrides Tailwind defaults, intentional |
| `--shadow-*` (8) | `@theme` — already correct | `shadow-lg`, `shadow-pink`, `shadow-inset` | |
| `--ease-bounce`, `--ease-soft` | `@theme` — already correct | `ease-bounce`, `ease-soft` | |
| `--dur-fast/med/slow`, `--ring-focus`, `--container-pad`, `--surface-secret` | plain `:root` | none — used via `var()` | No v4 namespace exists for these |
| **The 9 prototype breakpoints** (430, 520, 560, 720, 820, 860, 900, 1000px) | `@theme` as `--breakpoint-*` | `hcg-sm:`, `hcg-md:`, … | **New — see "Breakpoints" below.** Tailwind's 640/768/1024/1280 do not match any of them |
| **3 `@keyframes`** — `hcgFloat`, `hcgTwinkle`, `hcgShim` | `@theme` as `--animate-*` + the `@keyframes` blocks | `animate-float`, `animate-twinkle`, `animate-shim` | **New.** Two are `infinite`; Phase 10's reduced-motion work must cover them |

**The spacing scale maps perfectly — and needs no override.** Tailwind v4 derives all spacing from one `--spacing` base (`p-4` = `calc(--spacing * 4)`), whose **default is `0.25rem`** = 4px at a 16px root. The DS scale is `--sp-1:4px … --sp-20:80px`, a pure 4px multiple series, so Tailwind's numeric scale is *already* identical: `--sp-6` (24px) is exactly `p-6`.

Do **not** set `--spacing: 4px`. It changes nothing about the computed values at default root font size, and it converts the entire spacing scale from `rem` to `px` — which stops the layout responding to the user's browser font-size preference. That is an accessibility regression against Phase 10's WCAG-AA and Lighthouse-Accessibility criteria, bought for no gain. (Note the corollary: a success criterion asserting "`p-6` computes to 24px" cannot distinguish the override from the default and proves nothing either way. It has been replaced below.)

### Breakpoints — the prototypes do not use Tailwind's

The `.dc.html` helmet CSS uses **21 `@media` blocks across nine desktop-first `max-width` breakpoints**: 430, 520, 560, 720, 820, 860, 900 and 1000px. Tailwind v4 is mobile-first `min-width` at 640/768/1024/1280. Nothing maps.

Two of these are load-bearing and easy to get wrong:

- **The header switches to the burger at 820px in seven templates** (`product`, `shop`, `storefront`, `cart`, `series`, `wishlist`, `blind-boxes`) **and at 860px in the three that carry the mobile drawer** (`about`, `account`, `contact`). Phase 06 ports the header from `about/` because it is the only complete variant — which silently moves the threshold 40px on seven screens unless it is handled deliberately.
- **The product grid steps 4→2 columns at 1000px**, not at Tailwind's `lg` (1024px).

Per the user's decision, define the DS breakpoints rather than snapping to Tailwind's:

```css
@theme {
  --breakpoint-hcg-xs: 430px;
  --breakpoint-hcg-sm: 520px;
  --breakpoint-hcg-smd: 560px;
  --breakpoint-hcg-md: 720px;
  --breakpoint-hcg-nav: 820px;   /* burger threshold, 7 screens */
  --breakpoint-hcg-navd: 860px;  /* burger threshold, drawer variants */
  --breakpoint-hcg-lg: 900px;
  --breakpoint-hcg-xl: 1000px;   /* grid 4 -> 2 */
}
```

Utilities are mobile-first, so a desktop-first `@media(max-width:820px){…}` becomes the `hcg-nav:` variant applied to the *desktop* state, with the mobile state as the base. Record that inversion once, here, so ten screens do not each re-derive it. If a single burger threshold across the whole site is preferred, pick one of 820/860 explicitly and note the delta — but do not let it be decided by which template the header happened to be ported from.

### Fonts

`design/tokens/fonts.css` pulls Fredoka + Nunito from `fonts.googleapis.com` via CSS `@import` — a render-blocking third-party round trip on every page. Replaced by `next/font/google`, which self-hosts the files and eliminates layout shift. Because `next/font` emits a generated variable name, `--font-display: var(--font-fredoka)` **must** be inside `@theme inline` — in a plain `@theme` the value resolves at definition site, `--font-fredoka` is undefined there, and it silently falls back to the system stack. This is the single most common Next + Tailwind v4 breakage.

## Related Code Files

- Create: `src/styles/theme.css` (the `@theme` block — all namespaced tokens)
- Create: `src/styles/tokens.css` (plain `:root` — non-namespaced tokens **and the legacy-alias block**)
- Create: `scripts/check-dangling-tokens.mjs` (fails on any `var(--x)` the token layer does not declare)
- Create: `src/lib/fonts.ts` (`next/font/google` setup)
- Modify: `src/app/globals.css` (import order)
- Modify: `src/app/layout.tsx` (apply font variables to `<html>`)
- Reference only: `design/tokens/*.css`, `design/guidelines/*.html`

## Implementation Steps

1. **Set up fonts** in `src/lib/fonts.ts`:
   ```ts
   import { Fredoka, Nunito } from "next/font/google";

   export const fredoka = Fredoka({
     subsets: ["latin"],
     weight: ["400", "500", "600", "700"],
     variable: "--font-fredoka",
     display: "swap",
   });

   export const nunito = Nunito({
     subsets: ["latin"],
     weight: ["400", "600", "700", "800"],
     style: ["normal", "italic"],
     variable: "--font-nunito",
     display: "swap",
   });
   ```
   Weights come straight from `design/tokens/fonts.css` (Fredoka 400-700, Nunito 400/600/700/800 + italic 600).

2. **Apply in `src/app/layout.tsx`** — put both variables on `<html>`:
   ```tsx
   <html lang="en" className={`${fredoka.variable} ${nunito.variable}`}>
   ```

3. **Write `src/styles/theme.css`** — the `@theme` block, following the mapping table above. Structure:
   ```css
   @theme {
     /* brand anchors */
     --color-hcg-orange: #EE7A3A;
     --color-hcg-blue:   #3E6FC0;

     /* pink ramp (primary) — overrides Tailwind's default pink */
     --color-pink-50:  #FFF0F5;
     /* … through --color-pink-600 … */

     /* semantic */
     --color-primary: var(--color-pink-400);
     --color-ink-strong: var(--color-ink-900);
     --color-line-soft:  var(--color-line-200);

     /* type scale */
     --text-display: 3.25rem;
     --text-h1: 2.5rem;

     /* NOTE: no --spacing override. Tailwind's default 0.25rem already
        equals the DS 4px step at a 16px root, and overriding it with px
        breaks user font-size scaling. */

     /* radii, shadows, easings keep their DS names verbatim */
     --radius-xl: 28px;
     --radius-pill: 999px;
     --shadow-pink: 0 12px 28px rgba(251,106,157,.28);
     --ease-bounce: cubic-bezier(.34,1.56,.64,1);

     --container-site: 1200px;
   }

   @theme inline {
     --font-display: var(--font-fredoka), 'Baloo 2', system-ui, sans-serif;
     --font-body:    var(--font-nunito), system-ui, sans-serif;
   }
   ```

4. **Write `src/styles/tokens.css`** — plain `:root` for the ones with no namespace, **plus a legacy-alias block that keeps the prototypes' original token names alive**:
   ```css
   :root {
     --surface-secret: linear-gradient(135deg, var(--color-grape-300), var(--color-butter-300));
     --ring-focus: 0 0 0 4px rgba(99,178,238,.40);
     --container-pad: 24px;
     --dur-fast: 140ms;
     --dur-med: 240ms;
     --dur-slow: 420ms;
   }

   /* ---- LEGACY ALIASES — temporary, delete after Phase 08 signs off ----
      The 10 .dc.html prototypes contain 513 var(--x) references using the
      pre-rename names. Phases 07/08 port markup and CSS verbatim first and
      substitute tokens second; without these aliases every ported screen
      renders against undefined custom properties, which is invalid-at-
      computed-value-time: colours fall back to inherit and paddings collapse
      to zero. It fails silently — no build, type or lint error. */
   :root {
     --ink-900: var(--color-ink-900);   /* 90 refs */
     --pink-500: var(--color-pink-500); /* 82 refs */
     --line-200: var(--color-line-200); /* 61 refs */
     --ink-700: var(--color-ink-700);   /* 57 refs */
     --pink-400: var(--color-pink-400); /* 46 refs */
     /* … one alias per original name, all 122 … */
     --text-strong: var(--color-ink-strong);
     --container-max: var(--container-site);
     --sp-1: calc(var(--spacing) * 1);
     --sp-2: calc(var(--spacing) * 2);
     /* … --sp-3 … --sp-20 … */
   }
   ```
   **This is the single change that makes the plan's anti-drift strategy work.** Risk R3's mitigation — "port markup + inline CSS verbatim first, *then* substitute tokens" — is only viable if the verbatim CSS still resolves. Generate the alias list mechanically from `design/tokens/*.css` rather than by hand, so coverage is provable.

   Deleting the block is a Phase 08 exit task: once every screen has been converted to utilities, `scripts/check-dangling-tokens.mjs` must still pass with the aliases removed.

5. **Wire `src/app/globals.css`** in this exact order — `@import "tailwindcss"` must come first:
   ```css
   @import "tailwindcss";
   @import "../styles/theme.css";
   @import "../styles/tokens.css";
   ```
   Then set page defaults on `body`: `background: var(--color-surface-app)`, `color: var(--color-ink-body)`, `font-family: var(--font-body)`, `font-weight: 600` (the DS specifies Nunito 600 as body weight for its friendly, slightly heavy feel).

6. **Verify against the existing specimens — do not build a new one.** `design/guidelines/` already holds 15 specimen pages including `color-pink.html`, `type-scale.html`, `radii.html`, `shadows.html` and `motion.html`. Serve them locally (`npx serve design`) and compare against the app's real surfaces.

   A `/dev/tokens` route is explicitly **not** created (user decision). A `(dev)` route group strips the segment from the URL but does not exclude the route from the build, so such a page would be publicly reachable at `/dev/tokens` on the deployed site, crawlable under Phase 10's allow-all `robots.txt`, and counted against the Worker bundle budget while every route-count criterion in the plan says "10 screens".

   If a scratch specimen genuinely helps during this phase, build it outside `src/app/` (or delete it before the phase commits) — it must not exist in the route tree at Phase 10.

7. **Verify token parity.** Count `--` declarations in `design/tokens/*.css` and reconcile every one against either `theme.css`, `tokens.css`, or the "intentionally dropped" list (`--sp-1..20`, superseded by `--spacing: 4px`). Record the reconciliation so Phase 04 can trust the token layer.

8. **Confirm no broken utilities, and no dangling references.** Grep the generated CSS for the collision cases — there must be no `text-strong` font-size rule and no redefinition of `max-w-max`.

   Then write `scripts/check-dangling-tokens.mjs`: collect every `var(--x)` used in `src/**` and every `--x` declared in `theme.css` + `tokens.css`, and exit non-zero on any use with no declaration. Wire it into `npm run lint` (or CI in Phase 10). This is the automated guard that catches the silent-failure mode the legacy aliases exist to prevent, and the thing that makes deleting those aliases safe later.

9. **Commit** as `feat: port design tokens to tailwind v4 theme`.

## Success Criteria

- [ ] Every token in `design/tokens/*.css` is accounted for: ported, renamed per the mapping table, or explicitly dropped with a reason
- [ ] The app's token surfaces visually match `design/guidelines/*.html` served locally
- [ ] **No `/dev/*` route exists in `src/app/`**
- [ ] Utilities work: `bg-primary`, `text-ink-strong`, `rounded-xl`, `shadow-pink`, `ease-bounce`, `font-display`, `max-w-site`, `text-h1`
- [ ] `p-6` computes to 24px **and** the computed value is `rem`-derived — increasing the browser's default font size scales the layout (proves no px `--spacing` override was introduced)
- [ ] The nine `--breakpoint-hcg-*` values exist and generate variants; the burger threshold is a single documented number, not an accident of which template the header came from
- [ ] `scripts/check-dangling-tokens.mjs` exists and passes; the legacy-alias block is present and marked for deletion after Phase 08
- [ ] The 3 prototype `@keyframes` are registered as `--animate-*` and reachable
- [ ] Fonts are self-hosted — the network panel shows **no** request to `fonts.googleapis.com` or `fonts.gstatic.com`
- [ ] `font-display` resolves to Fredoka in the browser (proves `@theme inline` is correct — a plain `@theme` would fall back to system-ui)
- [ ] No `tailwind.config.js` exists
- [ ] Generated CSS contains no `text-strong` font-size rule and no `max-w-max` override
- [ ] `npm run build` clean

## Risk Assessment

- **`@theme inline` omitted for fonts.** The highest-probability failure in this phase, and it fails *silently* — text renders in system-ui and looks approximately fine. *Signal:* computed `font-family` on a heading is `system-ui`, not Fredoka. *Response:* explicit success criterion above; check in DevTools, not by eyeballing.
- **Overriding Tailwind's default `pink`/`sky` confuses later work.** Someone writes `bg-pink-500` expecting Tailwind's pink and gets the brand pink. *Signal:* unexpected colors in review. *Response:* this is intentional and documented here; `design/guidelines/color-pink.html` is the reference. Consider `--color-*: initial` to purge all defaults if drift becomes a real problem — deferred, since it would also remove useful neutrals.
- **The rename orphans the prototypes' 513 `var()` references — the highest-impact failure in this phase.** Renaming `--ink-900` → `--color-ink-900` and deleting `--sp-*` breaks every verbatim-ported style block in Phases 07/08, silently: undefined custom properties are invalid-at-computed-value-time, so colours fall back to `inherit` and paddings collapse to zero, with no build, type or lint error. The side-by-side harness then shows total divergence on every screen and cannot separate layout mistakes from token mistakes. *Signal:* a ported screen renders black-on-white with no spacing. *Response:* the legacy-alias block in step 4 plus `check-dangling-tokens.mjs` in step 8; aliases live until Phase 08 signs off.
- **Token drift** — `design/tokens/` and `theme.css` diverge over time. *Signal:* a color in the app doesn't match the design system. *Response:* `design/` is frozen reference; `theme.css` becomes the single source of truth after this phase. Step 7's reconciliation is the one-time handoff. State this in the README.
- **Spacing assumed to need an override.** The DS scale is verified pure-4px-multiples (4,8,12,16,20,24,32,40,48,64,80) and Tailwind's default `--spacing: 0.25rem` already produces exactly those values at a 16px root, so `p-N` is exact with no configuration. *Signal:* someone "fixes" spacing by setting `--spacing: 4px`, converting the scale to px and breaking font-size scaling. *Response:* the mapping table and success criteria above forbid it; a source value off the scale should become an arbitrary value (`p-[13px]`), never a scale change.
