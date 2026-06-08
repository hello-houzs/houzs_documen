---
tags: [hookka, concept, production, sofa, bug-fix]
updated: 2026-04-27
---

# Multi-Module Sofa Lines

> [!summary]
> A sofa SO line is one row in `sales_order_items`, but its production fan-out is **multiple work orders** — one per module (LHF, CNR, RHF, etc.). The modules are **peers**, not "primary + extras". The display rule everywhere is: **`wo.sku_part ?? wo.product_code ?? "—"`**. This was a bug for a while.

## What "module" means

A 3-seater L-shape sofa might consist of:
- **LHF** (left-hand-facing arm + seat)
- **CNR** (corner)
- **RHF** (right-hand-facing arm + seat)

Each module:
- Has its own SKU suffix on the parent product code (e.g. `5531-LHF`, `5531-CNR`, `5531-RHF`).
- Goes through its own production chain (8 depts).
- Has its own job cards, stickers, dept progress.
- Has its own physical existence on the shop floor.

Modules are not subcomponents — they're side-by-side products that happen to share an SO line and a billing total.

## How they're stored

```sql
sales_order_items (
  id TEXT PRIMARY KEY,
  sales_order_id TEXT NOT NULL,
  product_id TEXT,                    -- the line's PRIMARY product (e.g. LHF)
  product_code TEXT,                  -- denormalised for fast joins
  modules_json TEXT,                  -- ['LHF','CNR','RHF']  ← the canonical list
  additional_product_codes TEXT,      -- legacy / sticker heuristics, not used by confirm
  …
)

work_orders (
  id TEXT PRIMARY KEY,
  sales_order_item_id TEXT NOT NULL,  -- FK to the line
  sku_part TEXT NOT NULL,             -- '5531-CNR' (per-module resolved at confirm time)
  module_role TEXT,                   -- 'LHF' | 'CNR' | 'RHF' | 'CUSTOM' …
  …
)
```

The `confirm` flow generates one WO per entry in `modules_json`, and resolves `sku_part` per module via [[BOM Tokens|token resolution]].

## The display bug (fixed in `7e53ecf`)

Before the fix, the production tracker displayed the SO line's **primary** module's code three times — `LHF, LHF, LHF` — instead of `LHF, CNR, RHF`.

### Root cause

The tracker query was:

```sql
SELECT wo.*, p.code AS product_code
FROM work_orders wo
LEFT JOIN sales_order_items soi ON soi.id = wo.sales_order_item_id
LEFT JOIN products p ON p.id = soi.product_id
WHERE wo.organisation_id = ?
```

`soi.product_id` is the SO line's **primary** module (LHF). All three WOs for the line shared the same `soi`, so the join returned the same `product_code` for every WO.

### The fix

`work_orders.sku_part` was already populated correctly at confirm time. The frontend just needed to prefer it.

```tsx
// every variant chip + base-model derivation in production UI
const code = wo.sku_part ?? wo.product_code ?? "—";
```

Files updated:
- `frontend/src/pages/production/ProductionOverview.tsx`
- `frontend/src/pages/production/ProductionPlanDetail.tsx`
- `frontend/src/pages/production/JobCardStickers.tsx`
- `frontend/src/pages/worker/WorkerCard.tsx`

For single-module products (bedframe, single-piece sofa, custom), `sku_part === product_code`, so the change is invisible.

For multi-module, each WO now displays its own variant suffix everywhere.

## Why not just fix the join

Considered: change the SQL to join differently for multi-module rows. Rejected because:
- The fallback chain (`sku_part ?? product_code`) is shorter and more obvious.
- `product_code` is still useful as the SO line's "parent reference" — e.g. the dept-tab card list still shows it as the product column.
- A backend rename (e.g. echoing `module_code`) would change the response shape.

## Sticker concern

Job-card stickers are physically printed and pinned. Old stickers printed before the fix show the wrong variant. **They're not auto-corrected** — only freshly re-printed sheets pick up the fix. Operations should reprint affected sheets when convenient.

## What `additional_product_codes` is for

Legacy seed data. Used only by sticker-generation heuristics on SOs (the bulk-print path used to read it). The confirm flow ignores it entirely; the canonical module list is `modules_json`.

When extending: don't add new logic that reads `additional_product_codes`. Treat it as deprecated.

## Helper functions

```ts
// frontend/src/pages/sales/types.ts
export function variantSuffixOf(code: string): string {
  // '5531-CNR' → 'CNR'; '5531-12-DIVAN' → 'DIVAN'
  const idx = code.lastIndexOf("-");
  return idx === -1 ? "" : code.slice(idx + 1);
}

// inverse — keeps everything up to the last '-'
export function baseModelOf(code: string): string {
  const idx = code.lastIndexOf("-");
  return idx === -1 ? code : code.slice(0, idx);
}
```

Both consume the chosen `sku_part ?? product_code` string.

See also: [[Production]] · [[Confirm-to-Job-Cards Pipeline]] · [[BOM Tokens]] · [[Decisions#ADR-006]]
