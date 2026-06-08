---
tags:
  - houzs
  - module
  - sales
updated: 2026-04-30
---

# Sales

> [!summary]
> Dedicated income-capture module for sales reps. Each entry is **UDF-driven** — admins configure which fields exist; reps fill them in. AutoCount push exists as a stub today (`AUTOCOUNT_WRITES_DISABLED = true`); entries pile up in `submitted` waiting on it.

## Why a dedicated module

Sales reps used to record income against [[Projects]] and PO Creditors directly. That conflated:

- **Projects** — operational deliverables
- **Sales orders** — AutoCount-shaped invoicing entities
- **What the sales rep wants to track** — leads, opportunities, soft commitments

A standalone Sales module gives reps a place to capture without being constrained by AutoCount's schema, while keeping a clean push path when ready.

## Data model

```
sales_entries
├── id
├── created_by             ← scope key for non-managers
├── customer_name           (free text — denormalised by design)
├── amount, currency
├── status                  (draft → submitted → pushed | void)
├── pushed_doc_no           (filled when AutoCount succeeds)
├── created_at, updated_at
└── (UDF values via udf_values table — see [[UDF Pattern]])
```

> [!info] Why customer_name is free text
> Reps often capture a deal before the customer exists in AutoCount. Linking to a creditor is a downstream concern, handled at push time.

## Status workflow

```mermaid
stateDiagram-v2
    [*] --> draft: POST /entries
    draft --> submitted: POST /entries/:id/submit
    submitted --> pushed: AutoCount accepts
    submitted --> void: POST /entries/:id/void
    draft --> void
```

The `pushed` transition is gated by the `AUTOCOUNT_WRITES_DISABLED` flag. While disabled, `POST /entries/:id/push` returns `501 Not Implemented`.

## Permissions

| Permission       | Who                                   |
| ---------------- | ------------------------------------- |
| `sales.read`     | Sales Person, Admin, Owner            |
| `sales.write`    | Sales Person, Admin, Owner            |
| `sales.manage`   | Admin, Owner — bypasses scope filter  |

Without `sales.manage`, the list endpoint scopes to `created_by = self.id`. No PIC walk here — sales entries are personal.

## UDF (custom fields)

Admins configure entry fields in the Sales settings panel. Field types: text, number, date, dropdown, currency. The form renders dynamically; submission posts to `udf_values` keyed by entry id.

See [[UDF Pattern]] for the underlying mechanic.

## Open items

- 🔌 Wire up the AutoCount push (currently stub)
- 📊 Add a sales dashboard (per-rep totals, pipeline view)
- 🔁 Optional: bidirectional sync — pulling AutoCount invoices back

See [[Roadmap]] · [[Suppliers vs Creditors|the suppliers/creditors note]].


---

## Concrete reference

### Real schema (`041_sales_entries.sql`)

```sql
CREATE TABLE sales_entries (
  id                 INTEGER PRIMARY KEY AUTOINCREMENT,
  project_id         INTEGER REFERENCES projects(id) ON DELETE SET NULL,
  customer_name      TEXT NOT NULL,
  customer_code      TEXT,                            -- AutoCount customer code
  amount             REAL NOT NULL,
  currency           TEXT NOT NULL DEFAULT 'MYR',
  occurred_at        TEXT NOT NULL,                   -- ISO yyyy-mm-dd
  notes              TEXT,
  status             TEXT NOT NULL DEFAULT 'draft',   -- draft | submitted | pushed | void
  autocount_doc_no   TEXT,                            -- populated on push
  autocount_doc_type TEXT,                            -- 'SO' | 'INV'
  pushed_at          TEXT,
  push_error         TEXT,
  created_by         INTEGER NOT NULL REFERENCES users(id),
  created_at         TEXT DEFAULT (datetime('now')),
  updated_at         TEXT DEFAULT (datetime('now')),
  archived_at        TEXT
);
```

Indexes: `(created_by, occurred_at DESC)`, `(project_id, occurred_at DESC)`, `(status)`, `(occurred_at DESC)`.

> [!note] No `udf_values` table dedicated to sales
> Custom fields reuse the existing UDF mechanism with `table_name = 'sales_entries'`. See [[UDF Pattern]].

### 9 endpoints (`routes/sales.ts`)

| Method | Path                         | Permission        | Notes                                   |
| ------ | ---------------------------- | ----------------- | --------------------------------------- |
| GET    | `/entries`                   | `sales.read`      | Scoped by `created_by` for non-managers |
| GET    | `/entries/:id`               | `sales.read`      |                                         |
| POST   | `/entries`                   | `sales.write`     | Creates a draft                         |
| PATCH  | `/entries/:id`               | `sales.write`     | Updates own drafts                      |
| POST   | `/entries/:id/submit`        | `sales.write`     | draft → submitted                       |
| POST   | `/entries/:id/unsubmit`      | `sales.manage`    | submitted → draft (manager only)        |
| POST   | `/entries/:id/void`          | `sales.manage`    | → void                                  |
| DELETE | `/entries/:id`               | `sales.write`     | Soft delete: sets `archived_at`         |
| POST   | `/entries/:id/push`          | `sales.manage`    | **Returns 501** until AutoCount enabled |

### Push stub — actual response

```json
{
  "error": "AutoCount push is not yet enabled. Entries will be pushed once the write surface is unlocked."
}
```

Status `501`. The button exists in the UI so the wiring is in place; flipping `AUTOCOUNT_WRITES_DISABLED` in `services/autocount.ts` is the next step.

### Ownership filter (`buildOwnershipWhere`)

```ts
function buildOwnershipWhere(user: any, canManage: boolean) {
  if (canManage) return { sql: "", binds: [] };
  if (user?.scope_to_pic) return { sql: " AND s.created_by = ? ", binds: [user.id] };
  return { sql: "", binds: [] };
}
```

`canManage` resolves from `permissions.includes("*") || permissions.includes("sales.manage")`. Note this scopes by **creator**, not by [[PIC Scoping|PIC line]] — sales entries are personal, even if linked to a project the PIC owns.

### UDF write helper

```ts
async function writeCustomFields(env, entryId, custom) {
  const defs = await env.DB.prepare(
    `SELECT field_key FROM udf_fields WHERE table_name = 'sales_entries'`
  ).all();
  const allowed = new Set((defs.results ?? []).map(d => d.field_key));
  for (const [key, rawValue] of Object.entries(custom)) {
    if (!allowed.has(key)) continue;
    // upsert into udf_values
  }
}
```

Unknown keys are silently dropped. Admins must declare a UDF field before reps can write to it.


---

## Moved into Project detail (revised)

> [!summary]
> Sales is no longer a top-level sidebar item. Each rep drafts sales **inside the exhibition's detail page** under a "Sales" section. The route at `/sales` still resolves for managers, just hidden from the nav.

### What moved

- `frontend/src/components/Sidebar.tsx` — dropped the `/sales` `HandCoins` item.
- `frontend/src/pages/Sales.tsx` — exported `EntryPanel`, `SalesEntry`, `EntryStatus`, `STATUS_BADGE`. `EntryPanel` got two new optional props:
  - `lockedProjectId?: number`
  - `lockedProjectLabel?: string`

  When set, the project-picker `<select>` is replaced by a read-only label and the saved entry is force-linked to that id.

- `frontend/src/pages/Projects.tsx` — added `ProjectSalesEntriesSection` rendered between `SalesReportsSection` and the checklist. Lists `/api/sales/entries?project_id=<id>`, has its own summary tiles (total, drafts, submitted, pushed) and status filter, opens the locked `EntryPanel` for create / edit.

### Why

- Reps now drive from the exhibition they're working, never the other way around.
- `pic_id` scope on `projects` already hides projects the rep can't access; the in-project list inherits that for free.
- Walk-in sales without a project are still creatable from the global `/sales` page (kept routable, just unlinked from the nav).

### What didn't change

- `sales_entries` schema (still per-row `project_id` nullable FK).
- `routes/sales.ts` endpoints (still all 9 — see Concrete reference above).
- AutoCount push (still `501` until `AUTOCOUNT_WRITES_DISABLED` flips).


---

## Deposit / balance split (mig 051)

> [!summary]
> Event-floor sales are deposit-on-the-day plus balance-after. Migration 051 adds the deposit columns directly on `sales_entries` so the rep can capture both halves at intake. Balance is purely derived (`amount - deposit_amount`) and never persisted.

### New columns on `sales_entries`

| Column                  | Type                            | Purpose                                                                       |
| ----------------------- | ------------------------------- | ----------------------------------------------------------------------------- |
| `ref_no`                | TEXT                            | Receipt / docket number the rep keys in                                       |
| `deposit_amount`        | REAL                            | Cash taken on event day (≤ `amount`)                                          |
| `deposit_payment_type`  | TEXT                            | `cash` / `card` / `epp` / etc. Free text — admin-configurable later if needed |
| `sales_person_id`       | INTEGER REFERENCES `users(id)`  | Who actually closed the sale; defaults to `created_by` but separate column    |

### Why `sales_person_id` is separate from `created_by`

Admins sometimes key the entry on behalf of a rep at the event desk. `created_by` is the audit trail (who typed it in); `sales_person_id` is the commercial truth (who gets the credit). Backfill set them equal for legacy rows.

### Backfill behaviour

```sql
UPDATE sales_entries SET deposit_amount = amount WHERE deposit_amount IS NULL;
UPDATE sales_entries SET sales_person_id = created_by WHERE sales_person_id IS NULL;
```

Pre-051 rows had no deposit/balance concept — treat them as fully-deposited so the derived balance is zero.

### Project-level Sales Reports legacy

The legacy `project_sales_reports` upload (R2-attached PDFs uploaded against a project, surfaced via `/api/projects/:id/sales-reports`) was removed from the UI in the same change. The table + R2 attachments stay populated so existing data isn't orphaned. Same pattern as `project_attachments` after the per-task attachment redesign (mig 050).

---

## Customer contact fields (mig 052)

> [!summary]
> Event-floor sales are B2C — the rep needs the buyer's address and phone for the post-event balance chase. AutoCount's `customer_code` is B2B-only and was being dropped from the form. Migration 052 adds two free-text contact fields.

### New columns on `sales_entries`

| Column             | Type | Purpose                       |
| ------------------ | ---- | ----------------------------- |
| `customer_address` | TEXT | Free text for delivery / chase |
| `customer_phone`   | TEXT | Indexed for quick lookup       |

`customer_code` stays in the schema so any pre-052 row that does carry an AutoCount code keeps it; the form just doesn't collect new codes. Reps who need the AutoCount link can still use `pushed_doc_no` after the AutoCount push lifts.

### Why this is on the entry, not on a `customers` table

A walk-in buyer at an event isn't a managed customer — they're a one-off contact for chase purposes. Promoting them to a `customers` row would invent a record AutoCount doesn't know about. Free text on the entry stays denormalised by design (same rationale as `customer_name`).

---

## Updated endpoint count

`backend/src/routes/sales.ts` is now ~960 LOC across 14 handlers (was 9 at the last sync). The deposit + customer-contact fields plus the rep-vs-admin sales_person logic added inline patch routes and a manager-only `/entries/:id/reassign` for swapping `sales_person_id` after the fact.

The `POST /entries/:id/push` AutoCount stub still returns `501 Not Implemented` — same status as the prior sync. See [[Roadmap]].


---

## Sales Order form rewrite (mig 070)

> [!summary]
> The boss's reference app at `houzs-erp-sales.pages.dev` has a much richer SO entry form. We copied the field structure into `EntryPanel` — two-column header grid, line items table, multi-payment table, footer totals. The form posts into the existing `sales_entries` table; mig 070 adds 16 nullable columns + 2 child tables (`sales_entry_items`, `sales_entry_payments`).

### Schema additions (mig 070)

```sql
-- ── Header columns on sales_entries
ALTER TABLE sales_entries ADD COLUMN doc_no TEXT;             -- "SO-NNNNNN", auto-minted
CREATE UNIQUE INDEX idx_sales_entries_doc_no ON sales_entries(doc_no) WHERE doc_no IS NOT NULL;
ALTER TABLE sales_entries ADD COLUMN processing_date TEXT;
ALTER TABLE sales_entries ADD COLUMN delivery_date TEXT;
ALTER TABLE sales_entries ADD COLUMN status_2 TEXT;            -- "MATTRESS/ACC" etc.
ALTER TABLE sales_entries ADD COLUMN customer_address_2 TEXT;
ALTER TABLE sales_entries ADD COLUMN customer_postcode TEXT;
ALTER TABLE sales_entries ADD COLUMN customer_state TEXT;
ALTER TABLE sales_entries ADD COLUMN customer_phone_2 TEXT;
ALTER TABLE sales_entries ADD COLUMN customer_email TEXT;
ALTER TABLE sales_entries ADD COLUMN venue TEXT;
ALTER TABLE sales_entries ADD COLUMN warehouse TEXT;           -- KL / SBH / SG / PG / JB / SWK
ALTER TABLE sales_entries ADD COLUMN branding TEXT;            -- FK-by-name to project_brands
ALTER TABLE sales_entries ADD COLUMN po_doc_no TEXT;
ALTER TABLE sales_entries ADD COLUMN payment_status TEXT;      -- Unchecked / Partial / Paid / Refunded
ALTER TABLE sales_entries ADD COLUMN source TEXT;              -- External / Walk-in / Online / Referral / Event
ALTER TABLE sales_entries ADD COLUMN remarks TEXT;             -- distinct from `notes`

-- ── Line items
CREATE TABLE sales_entry_items (
  id          INTEGER PRIMARY KEY AUTOINCREMENT,
  entry_id    INTEGER NOT NULL REFERENCES sales_entries(id) ON DELETE CASCADE,
  line_no     INTEGER NOT NULL DEFAULT 0,
  item_code   TEXT,
  item_description TEXT,
  remarks     TEXT,
  qty         REAL NOT NULL DEFAULT 1,
  unit_price  REAL NOT NULL DEFAULT 0,
  amount      REAL NOT NULL DEFAULT 0,
  group_tag   TEXT,                          -- "MATTRESS" / "ACC" / etc.
  created_at  TEXT DEFAULT (datetime('now'))
);

-- ── Payments (multi)
CREATE TABLE sales_entry_payments (
  id              INTEGER PRIMARY KEY AUTOINCREMENT,
  entry_id        INTEGER NOT NULL REFERENCES sales_entries(id) ON DELETE CASCADE,
  paid_at         TEXT NOT NULL,
  payment_method  TEXT NOT NULL,            -- cash / card_cc / card_db / epp / cheque / online
  amount          REAL NOT NULL,
  account_sheet   TEXT,
  approval_code   TEXT,
  collected_by    TEXT,                     -- name (not FK) so legacy data still renders
  created_at      TEXT DEFAULT (datetime('now'))
);
```

### `nextSalesEntryDocNo`

`backend/src/services/salesEntries.ts` — mirrors `nextProjectCode`. Format `SO-NNNNNN` (6-digit zero-padded, all-time max scan). Minted in the POST handler if the client doesn't supply one.

### Replace-all semantics for items + payments

The form posts the full lists on every save. Backend `replaceItems` / `replacePayments` do `DELETE FROM ... WHERE entry_id = ?` then bulk-insert in a transaction. Same pattern as the `sales_rep_brands` PUT route. Avoids per-line diffing complexity.

### Backward compat — `deposit_amount` mirror

The legacy single-deposit columns (`deposit_amount` + `deposit_payment_type`) stay on `sales_entries`. When payments are submitted via the new form, the POST/PATCH handlers auto-populate `deposit_amount` = SUM of payment amounts and `deposit_payment_type` = first payment's method. The list view's "Deposit" column keeps rendering for new rows without a UI rewrite.

### Payment-method enum widened

`PAYMENT_TYPES` set in `routes/sales.ts` widened from 4 to 6:

```
cash · card_cc · card_db · epp · cheque · online
```

Frontend `PAYMENT_TYPE_LABEL` map and the `<select>` options updated to match.

### Frontend (`pages/Sales.tsx::EntryPanel`)

| Surface | Pattern |
|---|---|
| Width | 1100 px (was 480 px) |
| Header bar | Doc no + status pill + "External · just now" + close X |
| Layout | Two-column grid (left = customer/venue/warehouse, right = salesperson/branding/debtor code) |
| Items section | Editable rows, "+ Add Line", auto-recompute amount = qty × unit_price |
| Payments section | Editable rows, "+ Add Payment", supports the 6 methods above |
| Footer | Live "N line(s) · Total · Paid · Balance" + Update Details / Cancel / Sales Order |
| "Sales Order" button | Placeholder — toasts "AutoCount push lands in a follow-up slice" |

`Panel.title` + `Panel.subtitle` were widened from `string` to `ReactNode` so the header can host JSX (`<Panel title={<div>…</div>}>`); the `aria-label` falls back to `undefined` when title isn't a string.

### Static option lists (V1)

Status / Source / State / Warehouse / Payment Status are hardcoded option arrays in `Sales.tsx` for V1 (Malaysian states + Singapore for the State picker). Promote to `LookupManager`-driven tables if the boss wants them editable later.

### Out of scope (this slice)

- Real AutoCount push for the "Sales Order" button — stubbed with a toast. Gated behind the not-yet-built middleware `/SalesOrder/create` endpoint.
- Item-code autocomplete (free text for now).
- Customer code autocomplete from the AutoCount creditor list.

See [[Decisions#Sales Order form schema additions (mig 070)]].

---

## DataTable card-view alignment fix (2026-05-12)

The mobile card view was flipping cells between left and right edges of the value column depending on each column's `align` setting — money columns hugged the right, dates / labels hugged the left, creating a zig-zag. Fix in `components/DataTable.tsx`:

- Always left-align values in card view (both `stack` and `grid-2` layouts).
- `align: "right"` columns still get `tabular-nums font-semibold` so numeric digits line up column-to-column, but the cell itself stays at the left edge of its grid track.
- `align: "center"` is dropped in card view too — center alignment in a single value column adds no information.

Desktop table alignment is untouched.
