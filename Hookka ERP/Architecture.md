---
tags: [hookka, architecture]
updated: 2026-04-27
---

# Architecture

> [!summary]
> Single Hono Worker behind a single SPA. The Worker handles auth, permission gates, raw-SQL access, and R2-signed URLs. The SPA renders one shell with role-aware routing. State that needs to survive a refresh lives in the URL, the database, or the service-worker cache — never in component memory alone. The frontend is also installable as a PWA — see [[PWA & Offline]].

## High-level diagram

```mermaid
flowchart LR
    Browser[React SPA<br/>Cloudflare Pages<br/>+ Service Worker] -->|fetch /api/*| Worker[Cloudflare Worker<br/>Hono 4.x]
    Worker -->|prepared SQL| D1[(D1 / SQLite<br/>29 tables)]
    Worker -->|presigned URLs| R2[(R2 bucket<br/>FILES)]
    Worker -->|short-lived cache| KV[(KV<br/>CACHE)]
    Worker -.->|cron schedule| Cron[scheduled handler]
    Browser -. NetworkFirst, 4s timeout .-> Worker
```

## Backend layout

```
backend/
├── src/
│   ├── index.ts              # Hono entry + cron scheduled handler
│   ├── types.ts              # Env, AuthedUser, ApiResponse
│   ├── middleware/
│   │   └── auth.ts           # Bearer → user + perms on c.ctx
│   ├── routes/               # One Hono sub-app per domain
│   │   ├── auth.ts           # login, bootstrap, logout, invite-accept
│   │   ├── users.ts
│   │   ├── invitations.ts
│   │   ├── customers.ts
│   │   ├── products.ts
│   │   ├── fabrics.ts
│   │   ├── materials.ts
│   │   ├── pricing.ts
│   │   ├── bom.ts
│   │   ├── sales-orders.ts   # Confirm flow + cancel/meta/revert
│   │   ├── production.ts     # Plans, WOs, job cards, dept tracker
│   │   ├── delivery-orders.ts
│   │   ├── fleet.ts
│   │   ├── files.ts          # R2 upload/download
│   │   └── settings.ts
│   ├── services/             # Stateless business logic
│   │   ├── permissions.ts    # Flat catalogue + DEFAULT_ROLE_PERMISSIONS
│   │   ├── bom-resolver.ts   # {token} → resolved value
│   │   ├── pricing.ts        # Bedframe rule engine
│   │   ├── customers.ts
│   │   ├── products.ts
│   │   └── email.ts          # Invitations
│   ├── lib/
│   │   ├── id.ts             # cuid()
│   │   ├── response.ts       # ok() / err()
│   │   └── r2.ts             # Signed URL helper
│   └── db/
│       └── schema.sql        # 29 tables, canonical DDL
└── wrangler.toml             # DB + R2 + KV bindings, dual envs
```

## Frontend layout

```
frontend/
├── index.html                # iOS standalone meta tags + PWA manifest link
├── vite.config.ts            # VitePWA plugin + Workbox runtime caching
├── pwa-assets.config.ts      # Brand-padded icon generation
└── src/
    ├── main.tsx              # Router + providers + PwaUpdatePrompt
    ├── App.tsx               # Route table
    ├── api/client.ts         # tokenStore + request() + 401 broadcast
    ├── auth/AuthContext.tsx  # login, logout, bootstrap, can()
    ├── components/
    │   ├── Layout.tsx
    │   ├── Sidebar.tsx       # Permission-gated nav registry
    │   ├── MobileTopBar.tsx
    │   ├── PageHeader.tsx
    │   ├── Toast.tsx
    │   ├── Pagination.tsx
    │   ├── ImageUpload.tsx
    │   ├── SignaturePad.tsx
    │   ├── CameraQrScanner.tsx
    │   ├── PwaUpdatePrompt.tsx  # SW update + offline indicator
    │   └── brand/Logo.tsx
    ├── hooks/
    │   ├── useQuery.ts
    │   ├── useServerSort.ts
    │   └── useToast.ts
    ├── pages/                # One file per route (lazy-loaded default exports)
    │   ├── Login.tsx
    │   ├── Dashboard.tsx
    │   ├── sales/            # SO list + detail (cancel/meta/revert)
    │   ├── production/       # Overview, plan detail, job-card stickers
    │   ├── worker/           # Per-piece stepper
    │   ├── customers/
    │   ├── products/
    │   ├── fabrics/
    │   ├── materials/
    │   ├── pricing/
    │   ├── bom/
    │   ├── delivery/
    │   └── settings/         # Users, Roles, Audit, Invitations
    ├── lib/
    │   ├── utils.ts          # formatRM(), formatDate dd/mm/yyyy
    │   ├── pdf-sales.ts
    │   └── pdf-delivery.ts
    └── types.ts
```

## Cross-cutting patterns

### Multi-org scoping

Almost every transactional table carries `organisation_id`. The middleware loads the user's current org onto the request; every list query filters by it. See [[Multi-Org Isolation]].

### URL-driven view state

Filters, tabs, status pickers — all in `useSearchParams`. localStorage is for personal preferences only.

### Permission gate fragment

Repeated on every mutation route:

```ts
salesOrderRoutes.post(
  "/:id/confirm",
  requirePermission("sales_orders.write"),
  async (c) => { /* … */ }
);
```

Client-side `can("sales_orders.write")` only hides UI — server-side checks are the actual gate.

### Atomic SO confirm

The 350-LOC confirm flow assembles **plan + work_orders + job_cards + stock movements** as one `env.DB.batch([...])`. See [[Confirm-to-Job-Cards Pipeline]].

### PWA shell

Service worker precaches the bundle (~93 entries, ~1.8 MB). API calls are NetworkFirst with a 4s timeout falling back to the runtime cache, so the production tracker still renders on the shop floor when wifi drops. See [[PWA & Offline]].

See also: [[Tech Stack]] · [[Auth & ACL]] · [[Database Conventions]] · [[Sales Order Lifecycle]]
