---
tags:
  - houzs
  - module
  - finance
  - petty-cash
updated: 2026-04-30
---

# Petty Cash

> [!summary]
> Single-float operational ledger for the office cash drawer. Each entry is a signed `direction` (`'in'` / `'out'`) with a positive `amount_cents`. Optional R2-backed receipt photo per entry. Running balance is computed at read time, not denormalised. Three permission tiers: read · post · manage.

## Where it lives

```
backend/
├── src/db/migrations/060_petty_cash.sql      # 1 table + 4 indexes
├── src/db/schema.ts                          # Drizzle defs
├── src/services/permissions.ts               # +3 keys
└── src/routes/pettyCash.ts        ~430 LOC   # 8 endpoints under /api/petty-cash

frontend/
└── src/pages/PettyCash.tsx        ~640 LOC   # PageHeader + 3 stat cards + filter strip + ledger + AddEntryModal
```

## The single-float model

There is one global float. No per-user / per-department / per-brand floats in v1 — see [[Decisions#Petty cash — single float, signed direction, positive amount]] for the rationale.

| Column                | Type    | Notes                                                                                                              |
| --------------------- | ------- | ------------------------------------------------------------------------------------------------------------------ |
| `id`                  | INTEGER | PK                                                                                                                 |
| `direction`           | TEXT    | `CHECK (direction IN ('in','out'))` — categorical, drives filter UX                                                |
| `amount_cents`        | INTEGER | NOT NULL, always positive (`CHECK (amount_cents > 0)`)                                                             |
| `category`            | TEXT    | Free-text. Autocomplete sourced from `GET /categories` (most-used first)                                           |
| `counterparty`        | TEXT    | Nullable. "Who paid us" / "Who we paid"                                                                            |
| `note`                | TEXT    | Nullable freeform                                                                                                  |
| `receipt_r2_key`      | TEXT    | Nullable. R2 key, prefix `petty-cash/{entry_id}/{ts}-{filename}`                                                   |
| `posted_by`           | INTEGER | FK `users(id)`. Used by the 24 h grace-window edit gate                                                            |
| `occurred_on`         | TEXT    | YYYY-MM-DD. The accounting date (may differ from `created_at` for back-dated entries)                              |
| `created_at`          | TEXT    | `datetime('now')`                                                                                                  |
| `updated_at`          | TEXT    | `datetime('now')`                                                                                                  |
| `archived_at`         | TEXT    | Nullable. Soft-archive sentinel — manager-only                                                                     |

### Indexes

```sql
CREATE INDEX idx_petty_cash_occurred_on ON petty_cash_entries(occurred_on DESC, archived_at);
CREATE INDEX idx_petty_cash_direction   ON petty_cash_entries(direction, archived_at);
CREATE INDEX idx_petty_cash_category    ON petty_cash_entries(category, archived_at);
CREATE INDEX idx_petty_cash_posted_by   ON petty_cash_entries(posted_by);
```

`occurred_on DESC` is the dominant sort (newest first on the ledger), and the trailing `archived_at` lets every list query short-circuit on `archived_at IS NULL` without a separate index.

## Running balance — computed at read time

```sql
SELECT
  SUM(CASE WHEN direction = 'in' THEN amount_cents ELSE -amount_cents END) AS balance_cents,
  SUM(CASE WHEN direction = 'in' THEN amount_cents ELSE 0 END)             AS total_in,
  SUM(CASE WHEN direction = 'in' THEN 0 ELSE amount_cents END)             AS total_out
FROM petty_cash_entries
WHERE archived_at IS NULL
```

`GET /api/petty-cash` returns this aggregate alongside the filtered rows. The same query, scoped by the current filter (`from`, `to`, `direction`, `category`), produces `filtered_in` / `filtered_out` so the stat cards reflect what's on screen, not the global float.

No denormalised balance column on `users` or anywhere else — the ledger is the source of truth, and at SMB scale a SUM over a few thousand rows is microseconds.

## Endpoints (`/api/petty-cash`)

| Method   | Path                          | Gate                | Notes                                                                  |
| -------- | ----------------------------- | ------------------- | ---------------------------------------------------------------------- |
| `GET`    | `/`                           | `petty_cash.read`   | `?from=YYYY-MM-DD&to=YYYY-MM-DD&direction=in\|out&category=…` returns `{ rows, summary }` |
| `GET`    | `/categories`                 | `petty_cash.read`   | Distinct categories from active entries, ordered by usage frequency    |
| `POST`   | `/`                           | `petty_cash.post`   | `{ direction, amount_cents, category?, counterparty?, note?, occurred_on? }` |
| `PATCH`  | `/:id`                        | grace OR `manage`   | Self-edit allowed if `posted_by = self.id` AND `occurred_on >= today-1d`. Otherwise requires `petty_cash.manage` |
| `DELETE` | `/:id`                        | `petty_cash.manage` | Soft-archive — sets `archived_at`. Hard delete is not exposed          |
| `PUT`    | `/:id/receipt`                | grace OR `manage`   | Raw binary upload, 10 MB cap, image MIME allowlist. Same gate as PATCH |
| `GET`    | `/:id/receipt`                | `petty_cash.read`   | Streams via `r2.get`. Cache: 5 min                                     |
| `DELETE` | `/:id/receipt`                | grace OR `manage`   | Clears `receipt_r2_key` on the row; R2 object is left as orphan         |

### The 24 h grace window

`PATCH /:id` and the receipt routes run a guard before the gate-permission check:

```ts
const canSelfEdit =
  row.posted_by === user.id &&
  row.occurred_on >= dayjs().subtract(1, "day").format("YYYY-MM-DD");

if (!canSelfEdit && !hasPermission(user.permissions, "petty_cash.manage")) {
  return c.json({ error: "Edit window expired — ask a manager" }, 403);
}
```

The 403 surfaces via the global toast pipeline ([[Decisions#403 toasts surface globally]]).

## Page UX (`pages/PettyCash.tsx`)

### Layout

```
PageHeader                       [Refresh]  [+ New Entry]
─────────────────────────────────────────────────────────
[ Cash on hand: RM ###.## ]
[ Inflow (filtered): RM ### ]   [ Outflow (filtered): RM ### ]

Filter strip
[ from ────── to ] [ direction: All / In / Out ] [ category ▼ ]

Ledger
  ┌────────────────────────────────────────────────────────┐
  │ EntryRowItem  [↑green/↓red]  Counterparty   RM amount │
  │               Category · YYYY-MM-DD · posted_by_name  │
  │               note (line-clamp) · [receipt] [archive] │
  └────────────────────────────────────────────────────────┘
```

### Stat cards

Three `StatCard`s side-by-side at `sm+`, stacked at `xs`:

1. **Cash on hand** — global `summary.balance_cents`. Always shows the float, regardless of filter.
2. **Inflow (filtered)** — `summary.filtered_in`. Reflects the current filter window.
3. **Outflow (filtered)** — `summary.filtered_out`. Reflects the current filter window.

Cash-on-hand uses the `synced` token when positive, `err` when somehow negative (which shouldn't happen at SMB scale — it would mean the float is overdrawn).

### Filter strip

`useStickyFilters("filters:petty-cash", ["from","to","direction","category"])` so personal filter prefs persist across navigations. URL is canonical; localStorage is the soft cache. Same pattern as the rest of the codebase.

The category dropdown is sourced from `GET /categories` and populated as a `<datalist>` so users can also type a brand-new category — autocomplete grows organically.

### Add Entry modal

- In/Out toggle at the top — large brass pills, the active side fills with `bg-accent`.
- RM amount input — two-decimal numeric with auto-format. Stored as cents.
- Date input — defaults to today; back-dating supported.
- Category — `<datalist>` autocomplete from `GET /categories`.
- Payee/payer field — free text.
- Note — multi-line.
- Receipt photo — optional `<input type="file" accept="image/*">`. Uploaded via `PUT /:id/receipt` after the create succeeds (two-step so the row exists before the R2 key is bound).

### Per-row actions

- **Receipt button** — `Download`-style chip. Click → `api.fetchBlobUrl('/api/petty-cash/:id/receipt')` + an invisible `<a download>` (same auth-aware blob URL pattern used for awards / idea attachments).
- **Archive button** — `Trash2` icon. Visible only with `petty_cash.manage`. Confirms before posting `DELETE /:id`.

### Edit affordance

A row with `posted_by = self.id` AND `occurred_on >= today-1d` shows an inline pencil icon that opens the same modal pre-filled. Past the grace window the icon is hidden for non-managers; managers always see it.

## Permissions

| Key                  | Scope                                                                                   |
| -------------------- | --------------------------------------------------------------------------------------- |
| `petty_cash.read`    | View ledger + balance card. Required to see the page at all.                            |
| `petty_cash.post`    | Create entries. Edit own entries within the 24 h grace window.                          |
| `petty_cash.manage`  | Edit any entry past the grace window. Soft-archive entries. Receipt management on others' entries. |

See [[Auth & ACL#Petty cash permissions (mig 060)]].

## Future surface (not built)

- Multi-float support (per-department / per-brand / per-user reimbursement floats). One migration: add `float_id` (nullable, default 1) + a `floats` lookup table.
- Categorical reporting (top-N category drift, monthly trend chart). Sits naturally on the existing data — purely a frontend addition.
- Reconciliation flow — mark a slice of entries as "verified against bank deposit". Would add a `reconciled_at` column.
- AutoCount push (treat entries as miscellaneous expense lines). Aligns with the same sync infrastructure that handles SO/PO/DO push.

## See also

- [[Decisions#Petty cash — single float, signed direction, positive amount]]
- [[Auth & ACL#Petty cash permissions (mig 060)]]
- [[Architecture#Migrations applied (60 total, latest = `060_petty_cash.sql`)]]
