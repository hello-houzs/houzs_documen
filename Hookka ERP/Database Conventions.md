---
tags: [hookka, database, sql, conventions]
updated: 2026-04-27
---

# Database Conventions

> [!summary]
> SQLite has no enums, no `Decimal`, no `Date`. The legacy app was Prisma + PostgreSQL — when porting any model, walk through this translation table before writing DDL. Canonical schema is `backend/src/db/schema.sql` (29 tables).

## Prisma → SQLite translation

| Prisma                         | SQLite equivalent                                       |
| ------------------------------ | ------------------------------------------------------- |
| `@id @default(cuid())`         | `id TEXT PRIMARY KEY` (cuid generated in app code)      |
| `enum X { A B C }`             | `TEXT CHECK (col IN ('A','B','C'))`                     |
| `Decimal @db.Decimal(10,4)`    | `INTEGER` in sen (preferred) or `REAL`                  |
| `DateTime`                     | `TEXT` ISO-8601 UTC: `YYYY-MM-DDTHH:MM:SS.sssZ`         |
| `String[]` (array)             | `TEXT` JSON-encoded                                     |
| `Json`                         | `TEXT` JSON-encoded                                     |
| `@default(now())`              | App passes `new Date().toISOString()`                   |
| `@updatedAt`                   | App updates on every mutation                           |
| `Boolean`                      | `INTEGER CHECK (col IN (0,1))`                          |

## Naming rules

- **Tables**: `snake_case` plural. Matches the legacy Prisma `@@map` directives so the schemas line up 1-to-1.
- **Primary keys**: `TEXT` cuid via `~/lib/id.ts::cuid()`. Never `INTEGER` autoincrement.
- **Foreign keys**: `<entity>_id` (e.g. `customer_id`).
- **Timestamps**: `created_at`, `updated_at`, `deleted_at` — all `TEXT NULL` ISO strings, UTC.
- **Soft deletes**: `deleted_at TEXT NULL` on transactional tables. Hard delete is reserved for cancelled drafts and admin cleanup.
- **Multi-org isolation**: `organisation_id TEXT NOT NULL` on every scoped table. See [[Multi-Org Isolation]].

## Money is integer sen

> [!important]
> 1 RM = 100 sen. Store **integer sen**. Only divide by 100 at display time via `formatRM()`.

```ts
// ✅ correct
const total_sen = 12345600;          // RM 123,456.00
formatRM(total_sen);                 // "RM 123,456.00"

// ❌ wrong — REAL drift
const total = 123456.789;            // floating-point loss waiting to bite
```

Why this matters in detail: [[Sen Integer Money]].

## Dates are ISO strings

API and DB both speak `YYYY-MM-DDTHH:MM:SS.sssZ` (UTC). The frontend converts to **MYT (UTC+8)** for display via `formatDate()` (`dd/mm/yyyy`) and `formatDateTime()`.

> [!warning]
> Never store local-time strings without the `Z`. Don't pass `Date` objects across the API boundary — always ISO strings.

## Atomic multi-table writes

Use `env.DB.batch([...])`, not serial `prepare().run()` calls. The whole batch is one D1 transaction.

```ts
// ✅ atomic
await env.DB.batch([
  env.DB.prepare(`UPDATE sales_orders SET status='CONFIRMED' WHERE id=?`).bind(soId),
  env.DB.prepare(`INSERT INTO production_plans (…) VALUES (…)`).bind(…),
  env.DB.prepare(`INSERT INTO work_orders (…) VALUES (…)`).bind(…),
]);

// ❌ not atomic — partial failure leaves the DB inconsistent
await env.DB.prepare(`UPDATE sales_orders …`).run();
await env.DB.prepare(`INSERT INTO production_plans …`).run();
```

The [[Confirm-to-Job-Cards Pipeline]] is the most extreme case — it can issue 50+ statements in a single batch.

## Explicit row types — no `any`

```ts
// ✅
const so = await env.DB
  .prepare(`SELECT * FROM sales_orders WHERE id = ?`)
  .bind(id)
  .first<{ id: string; status: string; notes: string | null }>();

// ❌
const so = await env.DB.prepare(`…`).first(); // any
```

If a query joins a column you forgot in the type, TypeScript still passes — but the runtime field will be silently `undefined`. Add the column to the type *and* the SELECT.

## Schema migrations

There's no migration tool — `schema.sql` is the canonical source of truth. To extend:

1. Edit `backend/src/db/schema.sql`.
2. For local dev: `npx wrangler d1 execute hookka-erp --local --file=./src/db/schema.sql` (drops + recreates if you wrap with `DROP TABLE IF EXISTS`, otherwise hand-write the ALTER).
3. For prod: hand-write a migration script and run with `--remote`.

> [!tip]
> The legacy `../hookka-erp/prisma/schema.prisma` is still useful as a model reference. When extending Hookka, mirror the Prisma model and translate per the table above.

## What's deliberately not enforced at the DB layer

- **No `FOREIGN KEY` constraints** on most relations. Reasoning: D1 has FK enforcement off by default, and the app code is the authoritative validator.
- **No triggers.** State transitions happen in `services/*.ts` so they're greppable.
- **No views.** All projection lives in route handlers.

See also: [[Sen Integer Money]] · [[Multi-Org Isolation]] · [[Confirm-to-Job-Cards Pipeline]]
