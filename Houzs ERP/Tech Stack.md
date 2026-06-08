---
tags:
  - houzs
  - infrastructure
  - stack
updated: 2026-04-28
---

# Tech Stack

> [!summary]
> All-in on Cloudflare. Workers for compute, D1 for the database, R2 for blobs, Pages for the SPA. The stack rewards small Hono routes, JSON-shaped responses, and migrations that ship as plain `.sql` files.

## At a glance

| Layer        | Tech                                          | Why this fit                                                               |
| ------------ | --------------------------------------------- | -------------------------------------------------------------------------- |
| Backend      | **Cloudflare Workers** + **Hono**             | Cold start measured in ms; Hono routing is ergonomic and tiny              |
| Database     | **Cloudflare D1** (SQLite)                    | Zero-ops SQL, scales to the size of an SMB ERP, migrations are just `.sql` |
| File storage | **Cloudflare R2**                             | S3-compatible without egress fees                                          |
| Frontend     | **React 18 + Vite + TypeScript + Tailwind 3** | Fast HMR, type safety where it matters, utility CSS                        |
| Hosting      | **Cloudflare Pages** (SPA)                    | Same provider as the API, simple deploy                                    |
| Routing      | **React Router 6**                            | URL-driven view state; deep links survive reloads                          |
| Auth         | Cookie session, server-side                   | No third-party identity provider — internal tool                           |

## Backend conventions

- **Routes are thin.** Each `routes/*.ts` file binds a noun to handlers; the work happens in `services/`.
- **DB access is raw SQL.** No ORM. SQLite-flavoured, prepared statements via `env.DB.prepare(...)`.
- **Migrations are append-only.** Numbered `NNN_description.sql`, never edited after deploy. Full-table rebuilds when SQLite forces our hand (e.g. dropping a CHECK constraint).
- **One-file = one-route group.** If `routes/projects.ts` grows past ~1k LOC, splitting is overdue.

## Frontend conventions

- **URL is state.** Filters, tabs, and modes live in `useSearchParams`; localStorage is fallback only.
- **Components own their data.** Page-level components fetch via `useQuery`-style hooks; children stay dumb.
- **Tailwind first.** No CSS modules, no styled-components. Design tokens live in `tailwind.config`.
- **`Layout` mounts global chrome.** [[Notifications & Chat|NotificationsProvider]], `BreadcrumbsProvider`, `BrowserPushSink`, sidebar/topnav.

## What's deliberately not here

- ❌ ORM — SQL is short and the schema is small enough to read directly
- ❌ Redux/Zustand — Router state + React Context covers it
- ❌ WebSockets — see [[Polling Strategy]] for the trade-off
- ❌ Microservices — one Worker, organised by route folder

See also: [[Architecture]] · [[Decisions]]


---

## Concrete reference

### Repo numbers (2026-04-27)

| Metric                                    | Value           |
| ----------------------------------------- | --------------: |
| Backend route files                       | 35              |
| D1 migrations applied                     | 45              |
| Total `app.<verb>(...)` route handlers    | several hundred |
| Handlers in `routes/projects.ts` alone    | 74              |
| Handlers in `routes/sales.ts`             | 9               |
| Frontend page files                       | 33              |
| Frontend component files                  | 34              |
| Largest frontend file                     | `Projects.tsx` (6,230 LOC) |
| Largest backend file                      | `routes/projects.ts` (2,278 LOC) |

### Cloudflare bindings (`wrangler.toml`)

- `DB` — D1 database binding, used as `c.env.DB.prepare(...)` everywhere
- `R2` — R2 bucket binding (project finance uploads, payment proofs, POD photos)
- Worker secrets: AutoCount creds, mail provider key, session signing key

### Hono setup

`backend/src/index.ts` mounts route apps under `/api/*`:

```ts
app.route("/api/auth", authRoutes);
app.route("/api/projects", projectRoutes);
app.route("/api/notifications", notificationRoutes);
app.route("/api/sales", salesRoutes);
// …35 in total
```

A single `requirePermission("...")` middleware in `backend/src/middleware/auth.ts` is the verb-check gate. Row-level scope is each route's responsibility (see [[PIC Scoping]] for the duplicated SQL fragment).

### Frontend providers (top-down)

```
<GlobalSearchProvider>          ← Cmd+K palette
  <NotificationsProvider>       ← polls /api/notifications every 30s
    <BreadcrumbsProvider>       ← page → TopNavbar bridge
      <BrowserPushSink />       ← invisible; fires native banners
      <Layout>                  ← Sidebar + TopNavbar + main outlet
        <Routes>...</Routes>
      </Layout>
    </BreadcrumbsProvider>
  </NotificationsProvider>
</GlobalSearchProvider>
```

`AuthContext` wraps all of this one level higher in `main.tsx`.

### State persistence layers

| Layer            | Survives                                | Used for                                       |
| ---------------- | --------------------------------------- | ---------------------------------------------- |
| URL `?query=...` | reload, bookmark, share-link            | filters, tabs, modes, deep links               |
| `localStorage`   | reload only                             | personal preferences (column choices, etc.)    |
| React Context    | route changes within the session        | session, notifications, breadcrumbs, presence  |
| In-component     | nothing (lost on unmount)               | scratch state (input drafts, dropdown open/close) |
| D1               | forever                                 | everything that matters                        |

Server-side state is the source of truth. Memory state is a cache; URL state is a contract.


---

## Drizzle ORM adopted (2026-04-28)

The "no ORM" rule in earlier versions of `CLAUDE.md` has been replaced. Backend now uses **Drizzle ORM** (`drizzle-orm@^0.45`, `drizzle-kit@^0.31`) for new code, with raw SQL still allowed in legacy paths until each handler is converted.

| Concern               | Choice                                                                              |
| --------------------- | ----------------------------------------------------------------------------------- |
| ORM                   | Drizzle (`drizzle-orm/d1`)                                                          |
| Migrations            | Hand-written `.sql` (unchanged) — Drizzle-kit is for type-gen / diff only           |
| Schema definitions    | `backend/src/db/schema.ts` — typed mirror of the live D1 tables                     |
| Client                | `backend/src/db/client.ts` exports `getDb(env)`; per-request, no module cache       |
| Coexistence rule      | Don't mix Drizzle + raw SQL inside one handler — convert atomically                 |

Reasons Prisma was rejected: needs an external proxy/accelerator to talk to D1, defeating Workers' cold-start latency. Drizzle ships a native D1 dialect; the SQL it produces is the same kind of `?`-bound prepared text we wrote by hand.

`backend/src/db/schema.ts` only mirrors tables touched by converted handlers — others get added when their route is converted. Today: `users`, `roles`, `departments`, `projects`, `project_brands`, `user_brands`. The legacy `schema.sql` file (raw initial schema dump) and the numbered `migrations/` files remain authoritative for shape changes.

See [[Decisions#Drizzle ORM adopted alongside raw SQL]] for the full rationale.

## What's deliberately not here (refreshed)

- ❌ Drizzle-kit as the migration runner — see migration discipline note in [[Decisions]]
- ❌ Redux/Zustand
- ❌ WebSockets — see [[Polling Strategy]]
- ❌ Microservices
