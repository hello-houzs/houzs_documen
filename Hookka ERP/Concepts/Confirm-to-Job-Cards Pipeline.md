---
tags: [hookka, concept, sales-orders, production, batch]
updated: 2026-04-27
---

# Confirm-to-Job-Cards Pipeline

> [!summary]
> The single most important transaction in the system. ~350 LOC in `backend/src/routes/sales-orders.ts` that turns a DRAFT SO into a real production plan with work orders + job cards in **one D1 batch**. Originally a Next.js Server Action `confirmSalesOrder`; ported faithfully because the *rules* are business-critical (see [[Decisions#ADR-003]]). The shape was refactored for Hono + raw SQL.

## What it produces

For a DRAFT SO with N line items, after `confirm`:

| Entity                    | Count                                                                      |
| ------------------------- | -------------------------------------------------------------------------- |
| `production_plans`        | 1 (per SO)                                                                 |
| `work_orders`             | One per **module** per line — sofas explode into 2-4 modules each          |
| `job_cards`               | One per **piece** × per applicable **department** of each WO               |
| `stock_movements`         | Reservations against fabric + materials per BOM                            |
| `audit_events`            | One `sales_orders.confirmed` event                                         |

For example: an SO with 1 bedframe (qty 5) + 1 sofa-3-seater (qty 2) might generate:
- 1 plan
- (2 modules × 1 line) + (3 modules × 1 line) = **5 work orders**
- ~ (5 pieces × 8 depts) + (2 × 3 modules × 8 depts) = **88 job cards**
- Stock movements proportional to BOM × qty

## The pipeline, end to end

```mermaid
sequenceDiagram
    Client->>Worker: POST /api/sales-orders/:id/confirm
    Worker->>Worker: requirePermission(sales_orders.write)
    Worker->>D1: loadSoForOrg(:id) — fetch SO + items + customer
    Worker->>Worker: validate (customer set, items priced, etc.)
    Worker->>D1: load BOM templates for each line's product
    Worker->>Worker: resolveTokens per module — see [[BOM Tokens]]
    Worker->>Worker: assemble batch[]:<br/>UPDATE so + INSERT plan + INSERT WOs + INSERT cards + INSERT stock_movements
    Worker->>D1: env.DB.batch([…])  ← single transaction
    D1->>Worker: ✓
    Worker->>Worker: emit audit event
    Worker->>Client: { ok: true, data: { plan_id, work_order_count, job_card_count } }
```

## Step 1 — Validation

Before any write:

- SO status === `DRAFT`
- `customer_id` is set
- At least one line item
- Every line item has a `unit_price_sen` set (Bedframes: derived; Custom: free-form)
- Every line item's product is resolvable (still active in catalogue)
- For Bedframes/Sofas: BOM exists for the variant
- Fabric stock is sufficient (or `--allow-stockout` flag is on, which is currently never)

If validation fails, return `400 VALIDATION` with the issue list. Nothing is written.

## Step 2 — Module fan-out

Each line item produces N work orders, one per module:

```ts
function modulesForLine(line: SalesOrderItem): ModuleSpec[] {
  if (line.category === "BF") return [
    { code: line.product_code + "-DIVAN", role: "DIVAN" },
    { code: line.product_code + "-HB",    role: "HB" },
  ];
  if (line.category === "SF") {
    // sofa modules driven by line.modules_json (set during DRAFT)
    return JSON.parse(line.modules_json) as ModuleSpec[];
  }
  if (line.category === "ACCESSORY") return [];        // no production
  if (line.category === "CUSTOM")    return [{ code: line.custom_code, role: "CUSTOM" }];
  return [];
}
```

For a sofa line `5531` with modules `LHF + CNR + RHF`, this returns three peers — see [[Multi-Module Sofa Lines]] for why each is equal.

## Step 3 — Per-module SKU resolution

For each module:

```ts
const ctx = {
  ...lineDimensions,           // divanInch, legInch, height, etc.
  ...customerCtx,              // tier, surcharges
  module: mod.role,
};
const skuPart = resolveTokens(mod.code, ctx);  // e.g. "5531-CNR" or "5531-12-DIVAN"
```

The resolved string is **stored on the work order as `sku_part`**. This is what later UI surfaces (Overview matrix, Plan Detail, Stickers) display — see [[Multi-Module Sofa Lines]].

## Step 4 — Department route

```ts
const depts = deptsForCategory(line.category, line.custom_route_json);
// BF/SF: ["FAB_CUT","FAB_SEW","FOAM_BOND","WOOD_CUT","FRAMING","WEBBING","UPHOLSTERY","PACKING"]
// ACCESSORY: []
// CUSTOM: as specified by clerk
```

See [[Production Departments]] for the canonical list.

## Step 5 — Card generation

Per WO × per dept × per piece:

```ts
for (const dept of depts) {
  for (let i = 0; i < wo.quantity; i++) {
    cards.push({
      id: cuid(),
      organisation_id: orgId,
      work_order_id: wo.id,
      department: dept,
      piece_index: i,
      status: "PENDING",
      created_at: now,
      updated_at: now,
    });
  }
}
```

## Step 6 — Stock movements

For each line × BOM entry, write a `stock_movement` of type `RESERVE` against the SO. The actual `CONSUME` movement happens at packing time.

## Step 7 — The batch

All the above are pushed into one array, then:

```ts
await c.env.DB.batch(statements);
```

D1 wraps this in a single SQLite transaction. If any statement fails, the whole thing rolls back — no partial confirms.

## Why this matters as one transaction

Imagine the alternative — issue them serially:

```ts
// ❌ DON'T
await env.DB.prepare(`UPDATE sales_orders SET status='CONFIRMED' …`).run();
// crash here
await env.DB.prepare(`INSERT INTO production_plans …`).run();
```

The SO is now `CONFIRMED` with no plan. Every list query that joins `production_plans` is broken for that SO. The audit log says "confirmed" but there's nothing to track. There is no idempotent recovery path because there's no marker for "I confirmed but didn't finish" — the `CONFIRMED` status is the marker.

`env.DB.batch([...])` removes the failure mode entirely.

## Reverting a confirm

See [[Sales Order Lifecycle#CONFIRMED → DRAFT — revert-to-draft]]. The revert is the inverse — it cancels the plan + WOs in one batch and flips the SO back to DRAFT.

## Legacy reference

The Next.js handler at `../hookka-erp/src/app/(dashboard)/sales/actions.ts::confirmSalesOrder` is the source of truth for *rules*. The shape (RPC vs Hono + batch) is rewritten; the validation and pricing math is identical.

See also: [[Sales Order Lifecycle]] · [[BOM Tokens]] · [[Multi-Module Sofa Lines]] · [[Production Departments]]
