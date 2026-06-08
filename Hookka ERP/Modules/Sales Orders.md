---
tags: [hookka, module, sales-orders]
updated: 2026-04-27
---

# Sales Orders

> [!summary]
> Sales orders are the system's central transactional record. A clerk drafts an SO with line items, prices, customer, delivery date. Confirming it triggers the [[Confirm-to-Job-Cards Pipeline]] — plan + work orders + job cards. Post-confirm, the SO supports **Cancel**, **Meta-edit**, and **Revert to DRAFT** as three distinct operations. Lifecycle in [[Sales Order Lifecycle]].

## Routes

| Method | Path                                       | Permission                       | Notes                                              |
| ------ | ------------------------------------------ | -------------------------------- | -------------------------------------------------- |
| GET    | `/api/sales-orders`                        | `sales_orders.read`              | List, filtered by org + status                     |
| GET    | `/api/sales-orders/:id`                    | `sales_orders.read`              | Detail with items, customer, plan summary          |
| POST   | `/api/sales-orders`                        | `sales_orders.write`             | Create DRAFT                                       |
| PATCH  | `/api/sales-orders/:id`                    | `sales_orders.write`             | Edit DRAFT (line items, prices, customer)          |
| POST   | `/api/sales-orders/:id/confirm`            | `sales_orders.write`             | DRAFT → CONFIRMED, runs the pipeline               |
| POST   | `/api/sales-orders/:id/cancel`             | `sales_orders.write`             | Soft-cancel; cascades plan + WOs                   |
| POST   | `/api/sales-orders/:id/meta`               | `sales_orders.write`             | Narrow patch: PO no, delivery date, notes          |
| POST   | `/api/sales-orders/:id/revert-to-draft`    | `sales_orders.write`             | Cancel plan/WOs, flip SO back to DRAFT             |
| DELETE | `/api/sales-orders/:id`                    | `sales_orders.write`             | Hard delete; only allowed when status=CANCELLED    |

## Storage

```sql
sales_orders (
  id                       TEXT PRIMARY KEY,
  organisation_id          TEXT NOT NULL,
  code                     TEXT NOT NULL,        -- 'SO-2026-0017'
  status                   TEXT NOT NULL,        -- DRAFT, CONFIRMED, …, CANCELLED
  customer_id              TEXT,
  customer_po_no           TEXT,
  delivery_date            TEXT,
  total_sen                INTEGER NOT NULL DEFAULT 0,
  notes                    TEXT,
  created_by               TEXT NOT NULL,
  created_at               TEXT NOT NULL,
  updated_at               TEXT NOT NULL,
  deleted_at               TEXT
);

sales_order_items (
  id                          TEXT PRIMARY KEY,
  organisation_id             TEXT NOT NULL,
  sales_order_id              TEXT NOT NULL,
  product_id                  TEXT,                -- primary product (LHF for multi-module sofa)
  product_code                TEXT,                -- denormalised
  category                    TEXT,                -- 'BF' | 'SF' | 'ACCESSORY' | 'CUSTOM'
  modules_json                TEXT,                -- '["LHF","CNR","RHF"]' for sofa
  custom_route_json           TEXT,                -- dept route for CUSTOM lines
  fabric_id                   TEXT,
  divan_inch INTEGER, leg_inch INTEGER, height_inch INTEGER,
  quantity                    INTEGER NOT NULL,
  unit_price_sen              INTEGER NOT NULL,
  unit_price_override_sen     INTEGER,
  line_total_sen              INTEGER NOT NULL,
  notes                       TEXT,
  created_at, updated_at, deleted_at
);
```

## UI surfaces

### `/sales` — list

- Filter chips for status (default: not CLOSED).
- Table: code, customer, delivery date, status pill, total, actions.
- Click row → detail.

### `/sales/:id` — detail

- Read-only header: code, customer, status, total, PO no, delivery date.
- Item table: product, modules, fabric, dimensions, qty, unit price, line total.
- Action buttons (state-aware):
  - DRAFT: **Edit**, **Confirm**, **Cancel**, **Delete (when CANCELLED)**.
  - CONFIRMED / IN_PRODUCTION: **Update meta**, **Cancel**, **Revert to DRAFT**.
  - READY: **Update meta**, **Cancel**, **Generate DO**.
  - DELIVERED / INVOICED / CLOSED: read-only.
- Right rail: plan summary (linked to `/production/:planId`).

### `/sales/new` — create

- Customer picker (filtered by org).
- Add line item flow:
  1. Pick category (BF/SF/Accessory/Custom).
  2. Pick product (and module config for sofa).
  3. Pick fabric (BF/SF only).
  4. Set dimensions (BF only).
  5. Set qty.
  6. Computed price renders live; override allowed.
- Save → DRAFT.

### `/sales/:id/edit` (DRAFT only)

Same form as create, pre-filled.

## The three post-DRAFT operations

### Cancel

- Soft-cancels the SO + cascades plan + WOs to CANCELLED.
- Appends an audit marker to `notes`: `[cancelled <iso>] <reason>`.
- Allowed in: CONFIRMED, IN_PRODUCTION, READY (anywhere non-terminal).
- Endpoint: `POST /api/sales-orders/:id/cancel { reason }`.

### Meta-edit

- Narrow patch: `customer_po_no`, `delivery_date`, `notes`.
- **Never** touches line items, prices, customer.
- Allowed in: any non-terminal status.
- Endpoint: `POST /api/sales-orders/:id/meta { customerPoNo, deliveryDate, notes }`.
- UI: `MetaEditDialog` modal in `SalesOrderDetail.tsx`.

### Revert to DRAFT

- Cancels the plan + WOs + flips the SO back to DRAFT.
- Re-enables full line-item editing.
- Allowed in: CONFIRMED, IN_PRODUCTION (with the no-completed-pieces caveat).
- Endpoint: `POST /api/sales-orders/:id/revert-to-draft { reason }`.
- See [[Decisions#ADR-007]].

## Confirm flow

The big one. See [[Confirm-to-Job-Cards Pipeline]].

## PDF rendering

`frontend/src/lib/pdf-sales.ts` renders the SO as a printable PDF (jsPDF). Fields: company header, customer block, line table, totals, terms. Triggered from the detail page "Print" button.

## Files

- `backend/src/routes/sales-orders.ts` — routes + cancel/meta/revert handlers.
- `backend/src/services/pricing.ts` — line-price computation.
- `frontend/src/pages/sales/SalesOrderList.tsx`
- `frontend/src/pages/sales/SalesOrderDetail.tsx` — host of the three buttons + meta dialog.
- `frontend/src/pages/sales/SalesOrderEdit.tsx` (DRAFT-only).

See also: [[Sales Order Lifecycle]] · [[Confirm-to-Job-Cards Pipeline]] · [[Pricing]] · [[BOM]]
