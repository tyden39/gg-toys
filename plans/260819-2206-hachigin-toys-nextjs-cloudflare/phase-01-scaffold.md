---
phase: 1
title: "Scaffold & repo hygiene"
status: todo
priority: P1
effort: "2-3h"
dependencies: []
---

# Phase 1: Scaffold & repo hygiene

## Overview

Create the Next.js 16.3.1 App Router + TypeScript + Tailwind v4 project **in place** at the repo root, alongside the existing untracked `design/` reference folder, and establish repo hygiene (gitignore, node version pin, lint/format, strict TS) before any application code is written.

## Requirements

**Functional**
- [ ] Next.js **16.3.1** App Router project running locally via `npm run dev`
- [ ] TypeScript strict mode, `src/` directory layout, `@/*` path alias
- [ ] Tailwind CSS **4.3.3** wired through `@tailwindcss/postcss`
- [ ] `design/` preserved untouched as a read-only reference; **not** deleted, **not** served

**Non-functional**
- [ ] `npm` as the sole package manager — exactly one lockfile in the repo
- [ ] Node version pinned to the local 22.21.1 (Next 16 requires ≥ 20.9)
- [ ] `npm run build` passes clean from the first commit

## Architecture

The repo currently holds `README.md` (tracked) + `design/` (untracked). Scaffolding into a subdirectory would force a nested-project layout and complicate Cloudflare's `main`/`assets` paths, so the app is scaffolded **at the repo root**.

`create-next-app` refuses to scaffold into a non-empty directory. The workaround is to scaffold into a temp directory and move the contents up — cleaner and more predictable than fighting the CLI.

`design/` stays in the repo as the porting reference for Phases 03/04/07/08. It is excluded from the TypeScript program and from Next's build so its 10 copies of the 1911-line `support.js` never reach the bundle (this matters directly for the 3 MiB budget in Risk R1).

Target layout after this phase:

```
gg-toys/
├── design/              # untouched reference (excluded from build + tsconfig)
├── plans/
├── public/
├── src/
│   └── app/
│       ├── layout.tsx
│       ├── page.tsx
│       └── globals.css
├── eslint.config.mjs
├── next.config.ts
├── postcss.config.mjs
├── tsconfig.json
├── package.json
├── .nvmrc
├── .gitignore
└── README.md
```

## Related Code Files

- Create: `package.json`, `tsconfig.json`, `next.config.ts`, `postcss.config.mjs`, `eslint.config.mjs`
- Create: `src/app/layout.tsx`, `src/app/page.tsx`, `src/app/globals.css`
- Create: `.gitignore`, `.nvmrc`
- Modify: `README.md` (project overview, prerequisites, scripts)
- Untouched: `design/**` (read-only reference)

## Implementation Steps

1. **Scaffold into a sibling dir outside the repo, then move in.**
   ```bash
   cd /Users/ducnguyen/gg
   npx create-next-app@16.3.1 gg-toys-scaffold \
     --typescript --tailwind --eslint --app --src-dir \
     --import-alias "@/*" --use-npm --turbopack --yes
   ```
   Three corrections over the original draft, all load-bearing:
   - The target directory must **not** start with `.` — `create-next-app` validates the basename as an npm package name and rejects dot-prefixed names. It also must not sit inside the repo, so a partially-moved scaffold cannot be masked by an ignore rule.
   - `--no-turbopack-arg` is **not a real flag**. The real pair is `--turbopack` / `--webpack`.
   - **Choose the bundler deliberately, not by accident.** Risk R4 names "Turbopack chunk-loading with OpenNext" as a known failure mode whose documented fallback is `next build --webpack`. Turbopack is Next 16's default and the right starting point; if Phase 02's preview shows the chunk-loading bug, switch the *build* to `--webpack` rather than re-scaffolding. The previous draft's fallback text answered this question the opposite way from its own flag.

   Then move everything (including dotfiles) from `../gg-toys-scaffold/` into the repo root, **not** overwriting `README.md`, and remove the temp dir. Verify `package.json` reports `next@16.3.1`, `react@19.2.x`, `tailwindcss@4.3.x`.

2. **Pin Node.** Write `.nvmrc` containing `22.21.1`. Add to `package.json`:
   ```json
   "engines": { "node": ">=20.9.0" }
   ```

3. **Harden `tsconfig.json`.** Confirm `"strict": true`, then add:
   ```jsonc
   {
     "compilerOptions": {
       "noUncheckedIndexedAccess": true,
       "noImplicitOverride": true
     },
     "exclude": ["node_modules", ".next", ".open-next", "design"]
   }
   ```
   Excluding `design` keeps its `.jsx`/`.d.ts` files and its `support.js` out of the TypeScript program. **It does not stop the bundler** — `exclude` governs type-checking only. The only thing keeping `design/` out of the Worker bundle is that no source file imports it, and that is verified empirically by Phase 02's size measurement rather than asserted here.

4. **Confirm Tailwind v4 wiring.** `postcss.config.mjs` must be exactly:
   ```js
   const config = { plugins: { "@tailwindcss/postcss": {} } };
   export default config;
   ```
   `src/app/globals.css` must start with `@import "tailwindcss";`. There must be **no `tailwind.config.js`** — v4 is CSS-first. Delete it if the scaffold emitted one.

5. **Lint setup.** `next lint` was **removed in Next 16** — do not add a script for it. Wire ESLint's own CLI instead:
   ```json
   "lint": "eslint .",
   "lint:fix": "eslint . --fix",
   "typecheck": "tsc --noEmit"
   ```
   Confirm `eslint.config.mjs` (flat config) ignores `design/`, `.next/`, `.open-next/`.

6. **`.gitignore`** — must cover: `node_modules/`, `.next/`, `.open-next/`, `out/`, `.env*` (except `.env.example`), **`.dev.vars*` with a `!.dev.vars.example` negation**, `.wrangler/`, `*.log`, `.DS_Store`, plus **`design/`**. Keep Next's default for `next-env.d.ts` (generated but conventionally committed).

   **The `.dev.vars` glob is not cosmetic.** Wrangler reads environment-scoped secret files — `.dev.vars.production`, `.dev.vars.staging`, `.dev.vars.<env>` — and a bare `.dev.vars` entry matches none of them. This repo has a live GitHub remote, so an unmatched file holding a Cloudflare token is one `git add -A` away from being pushed. The `.env*` clause immediately above already applies exactly this reasoning to the Node side; apply it consistently.

   **`design/` is ignored** (plan.md Open Question 5, resolved by default). It is a read-once porting reference holding 10 copies of a 1911-line interpreter that calls `new Function(...)` on downloaded code, a duplicate token tree under `design/project/_ds/hachigin/`, and two byte-identical copies of a dead 924-line bundle — roughly 100 files of third-party code with an eval surface, in a repo that pushes to GitHub and is checked out by CI. Record where the reference lives in `docs/` so the porting phases can find it. **If the user wants it committed instead, strip `support.js`, `_ds_bundle.js` and `ds-base.js` first, and say so before step 9 commits.**

7. **Baseline `next.config.ts`.** Keep minimal for now; Phase 02 adds the OpenNext dev hook and Phase 10 adds image config.
   ```ts
   import type { NextConfig } from "next";
   const nextConfig: NextConfig = {};
   export default nextConfig;
   ```

8. **Rewrite `README.md`** — what the project is, prerequisites (Node 22, npm, a Cloudflare account), the script table, and a pointer to `design/readme.md` as the brand source of truth.

9. **Verify and commit.** Run `npm run typecheck`, `npm run lint`, `npm run build`, `npm run dev` (confirm the page serves on :3000). Commit as `chore: scaffold next.js 16 app router project`.

## Success Criteria

- [ ] `npm run dev` serves the default page at `http://localhost:3000`
- [ ] `npm run build` completes with zero errors and zero warnings
- [ ] `npm run typecheck` and `npm run lint` both exit 0
- [ ] `package.json` shows `next@16.3.1`, `react@19.2.x`, `tailwindcss@4.3.x`
- [ ] Exactly one lockfile (`package-lock.json`) exists in the repo
- [ ] No `tailwind.config.js` exists; `globals.css` opens with `@import "tailwindcss";`
- [ ] `design/` is intact on disk, ignored by git, and excluded in `tsconfig.json`
- [ ] The ignore rule matches `.dev.vars.production`, not just `.dev.vars` — verify with `git check-ignore -v .dev.vars.production`
- [ ] `.nvmrc` reads `22.21.1`
- [ ] Work is committed on a feature branch, not directly on `main`

## Risk Assessment

- **`create-next-app` template drift** — the interactive prompts change between releases, so a flag may be renamed or dropped. *Signal:* the command errors on an unknown flag, or prompts interactively despite `--yes`. *Response:* drop to the interactive prompts and answer: TypeScript yes, ESLint yes, Tailwind yes, `src/` yes, App Router yes, Turbopack yes, import alias `@/*`. Then verify the resulting versions match the table above.
- **Moving dotfiles out of the temp dir silently misses files** — `mv .next-scaffold/* .` skips dotfiles in most shells. *Signal:* missing `.gitignore` or `eslint.config.mjs` after the move. *Response:* move with an explicit dotglob pass and diff the temp dir against the root before deleting it.
- **`design/` accidentally swept into the build** — 10 copies of a 1911-line `support.js` plus a 924-line bundle would inflate the Worker. *Signal:* build output or bundle analysis references `design/`. *Response:* the `tsconfig` exclude plus ESLint ignore handle this; re-verify in Phase 02's size measurement.
