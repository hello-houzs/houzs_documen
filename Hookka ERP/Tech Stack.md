---
tags: [hookka, infrastructure, stack]
updated: 2026-04-27
---

# Tech Stack

> [!summary]
> All-in on Cloudflare. Workers for compute, D1 for the database, R2 for blobs, Pages for the SPA. Same skeleton as the [[Houzs ERP/Tech Stack|sibling Houzs ERP]] — divergences are deliberate (light theme, integer-sen money, multi-org tenancy, manufacturing domain model).

## At a glance

| Layer        | Tech                                          | Why this fit                                                       |
| ------------ | --------------------------------------------- | ------------------------------------------------------------------ |
| Backend      | **Cloudflare Workers** + **Hono 4.x**         | Sub-ms cold starts; Hono routing is ergonomic and tiny             |
| Database     | **Cloudflare D1** (SQLite)                    | Zero-ops SQL, fits an SMB ERP, migrations as plain `.sql`          |
| File storage | **Cloudflare R2** (binding `FILES`)           | Product images, signature captures, generated PDFs                 |
| Cache        | **Cloudflare KV** (binding `CACHE`)           | Short-lived bootstrap payloads                                     |
| Frontend     | **React 18 + Vite 5 + TypeScript + Tailwind 3.4** | Fast HMR, type safety, custom design tokens                    |
| Routing      | **React Router 6** (SPA, no SSR)              | URL-driven view state                                              |
| Auth         | `Authorization: Bearer <token>` + `sessions`  | Internal tool — no third-party IdP                                 |
| Passwords    | **bcryptjs**                                  | Pure-JS bcrypt, runs inside Workers                                |
| Validation   | **Zod**                                       | One schema, both ends                                              |
| Forms        | Bare `useState` + inline validation           | No `react-hook-form`                                               |
| Icons        | **Lucide React**                              | Consistent stroke, tree-shakeable                                  |
| Fonts        | **Manrope** (sans) + **JetBrains Mono** (codes) | Free Acumin near-match per [[Brand & Aesthetic]]                 |
| PWA          | **vite-plugin-pwa 1.2** + Workbox             | See [[PWA & Offline]]                                              |

## Backend conventions

- **No ORM.** Raw SQL through `env.DB.prepare(...)`. Reusable queries live in `backend/src/services/*.ts`; route handlers stay thin.
- **Explicit row types.** `.first<{...}>()` and `.all<{...}>()` generics — no `any`.
- **Atomic multi-table writes.** `env.DB.batch([...])`, not serial `run()` calls. Especially important in the [[Confirm-to-Job-Cards Pipeline]].
- **Permission gate per route.** `requirePermission("resource.action")` or `requireAnyPermission([...])`. Catalogue in `backend/src/services/permissions.ts`.
- **Response envelope.** `{ ok: true, data, meta? }` or `{ ok: false, error: { code, message, details? } }` via `~/lib/response.ts`.

## Frontend conventions

- **URL is state.** Filters, tabs, modes in `useSearchParams`.
- **Components own their data.** Pages fetch via `useQuery`; children stay dumb.
- **Tailwind with custom tokens.** `dept.fabCut`, `dept.fabSew`, …, `raisin-900`, `taupe-400`, `stone-50` etc. in `tailwind.config.js`.
- **Compact data density.** `2xs` 10px → `base` 13px. Tables, not cards. See [[Brand & Aesthetic]].
- **No shadcn/ui, no react-hook-form, no TanStack Query.**

## What's deliberately not here

- ❌ Next.js, Server Actions, Server Components — the legacy `../hookka-erp/` had these; we left them behind
- ❌ Prisma — D1 is too small to benefit from an ORM
- ❌ NextAuth — Bearer + `sessions` table is enough
- ❌ PostgreSQL — D1 is the only DB
- ❌ shadcn/ui — owned design tokens; component primitives in `frontend/src/components`
- ❌ TanStack Query — bespoke `useQuery` hook is sufficient
- ❌ WebSockets — not needed for current cadence

## Deploy targets

The backend ships to **two** wrangler envs — see [[Decisions#Dual wrangler env deploy]].

```bash
# default env (used by dev preview)
npx wrangler deploy

# production env (Pages points at this one)
npx wrangler deploy --env production
```

Pages frontend deploy:

```bash
npx wrangler pages deploy frontend/dist --project-name=hookka-erp
```

See also: [[Architecture]] · [[Database Conventions]] · [[PWA & Offline]] · [[Decisions]]
