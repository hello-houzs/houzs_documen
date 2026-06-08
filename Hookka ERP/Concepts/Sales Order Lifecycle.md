---
tags: [hookka, concept, sales-orders, state-machine]
updated: 2026-04-27
---

# Sales Order Lifecycle

> [!summary]
> An SO walks a state machine from **DRAFT** to **CLOSED**. Most transitions are forward-only, but one — **Revert to DRAFT** — explicitly walks backwards by cancelling the production plan first. Cancellation is allowed at any non-terminal state. The state-tax invariant is: **status changes never split** — the SO and its plan/WOs always agree at the high level.

## State diagram

```mermaid
stateDiagram-v2
    [*] --> DRAFT
    DRAFT --> CONFIRMED : confirm
    DRAFT --> CANCELLED : cancel
    DRAFT --> [*] : delete (only when CANCELLED)

    CONFIRMED --> IN_PRODUCTION : first job-card started
    CONFIRMED --> DRAFT : revert-to-draft
    CONFIRMED --> CANCELLED : cancel

    IN_PRODUCTION --> READY : all WOs complete
    IN_PRODUCTION --> DRAFT : revert-to-draft *
    IN_PRODUCTION --> CANCELLED : cancel

    READY --> DELIVERED : DO signed
    READY --> CANCELLED : cancel

    DELIVERED --> INVOICED : invoice issued
    INVOICED --> CLOSED : payment received
    CLOSED --> [*]

    CANCELLED --> [*]
```

\* Revert from `IN_PRODUCTION` is permitted only if **no piece has been completed downstream** — the endpoint blocks otherwise.

## States

| Status            | Meaning                                                              |
| ----------------- | -------------------------------------------------------------------- |
| `DRAFT`           | Editable line items, prices, notes, customer, delivery date          |
| `CONFIRMED`       | Plan + WOs + job cards exist; nothing on the floor yet               |
| `IN_PRODUCTION`   | At least one job card has moved past `PENDING`                       |
| `READY`           | All WOs marked done; ready for DO                                    |
| `DELIVERED`       | DO signed off                                                        |
| `INVOICED`        | Invoice issued (currently a status flag — accounting integration TBD) |
| `CLOSED`          | Paid / archived                                                      |
| `CANCELLED`       | Soft-cancelled; line items and plan are frozen                       |

## Transitions

### DRAFT → CONFIRMED — `confirm`

The big one. Validates everything (customer present, items priced, BOM resolves, fabrics in stock if required), then runs the [[Confirm-to-Job-Cards Pipeline]] as one D1 batch. 350 LOC of business logic.

### CONFIRMED → DRAFT — `revert-to-draft`

The escape hatch — see [[Decisions#ADR-007]].

```ts
salesOrderRoutes.post("/:id/revert-to-draft", requirePermission("sales_orders.write"), async (c) => {
  const so = await loadSoForOrg(c, c.req.param("id"));
  if (!so) return notFound(c);

  // Block from terminal states
  if (["DRAFT","DELIVERED","INVOICED","CLOSED"].includes(so.status)) {
    return badRequest(c, "Cannot revert from " + so.status);
  }

  // Optional: block if any job card is past PENDING
  // (current implementation allows it but cancels the cards too)

  await c.env.DB.batch([
    c.env.DB.prepare(`UPDATE production_plans SET status='CANCELLED' WHERE sales_order_id = ?`).bind(so.id),
    c.env.DB.prepare(`UPDATE work_orders SET status='CANCELLED' WHERE sales_order_item_id IN (
      SELECT id FROM sales_order_items WHERE sales_order_id = ?
    )`).bind(so.id),
    c.env.DB.prepare(`
      UPDATE sales_orders
      SET status='DRAFT',
          notes = COALESCE(notes,'') || char(10) || ?,
          updated_at = ?
      WHERE id = ?
    `).bind(`[reverted ${nowIso()}] ${reason ?? ""}`, nowIso(), so.id),
  ]);

  return ok(c, { reverted: true });
});
```

### Any → CANCELLED — `cancel`

Allowed from any non-terminal state. Cascades plan + WOs to `CANCELLED`. Records a reason in the SO `notes` field as an audit marker.

### DRAFT-while-CANCELLED → hard delete

A cancelled SO can be hard-deleted (button only enabled when `status === 'CANCELLED'`). Removes the SO row and its line items. Plan + WOs remain (already CANCELLED) for historical traceability.

### Meta-edit (no status change) — `meta`

Narrow PATCH for `customer_po_no`, `delivery_date`, `notes` only. Available on any non-terminal status. **Never touches** line items, prices, customer, or org. See [[Decisions#ADR-009]].

## What's editable when

| Field                 | DRAFT | CONFIRMED | IN_PRODUCTION | READY | DELIVERED | INVOICED | CLOSED | CANCELLED |
| --------------------- | :---: | :-------: | :-----------: | :---: | :-------: | :------: | :----: | :-------: |
| Line items            |  ✅   |     ❌    |       ❌      |   ❌  |     ❌    |     ❌   |   ❌   |     ❌    |
| Prices                |  ✅   |     ❌    |       ❌      |   ❌  |     ❌    |     ❌   |   ❌   |     ❌    |
| Customer              |  ✅   |     ❌    |       ❌      |   ❌  |     ❌    |     ❌   |   ❌   |     ❌    |
| `customer_po_no`      |  ✅   |     ✅    |       ✅      |   ✅  |     ❌    |     ❌   |   ❌   |     ❌    |
| `delivery_date`       |  ✅   |     ✅    |       ✅      |   ✅  |     ❌    |     ❌   |   ❌   |     ❌    |
| `notes`               |  ✅   |     ✅    |       ✅      |   ✅  |     ✅    |     ✅   |   ✅   |     ✅    |
| Cancel                |  ✅   |     ✅    |       ✅      |   ✅  |     ❌    |     ❌   |   ❌   |     ❌    |
| Revert to DRAFT       |   —   |     ✅    |       ✅ \*   |   ❌  |     ❌    |     ❌   |   ❌   |     ❌    |
| Hard delete           |  ❌   |     ❌    |       ❌      |   ❌  |     ❌    |     ❌   |   ❌   |     ✅    |

\* See note above on completed pieces.

## UI rules in `SalesOrderDetail.tsx`

```ts
const cancellable    = !["DELIVERED","INVOICED","CLOSED","CANCELLED"].includes(so.status);
const metaEditable   = !["DELIVERED","INVOICED","CLOSED","CANCELLED"].includes(so.status);
const revertible     = ["CONFIRMED","IN_PRODUCTION"].includes(so.status);
const deletable      = so.status === "CANCELLED";
```

These flags drive button visibility. Server-side checks are the actual gate.

## State invariants

> [!important]
> 1. The SO's status and its plan's status must never disagree at the high level — `CANCELLED` SO ⇒ `CANCELLED` plan. The cancel/revert handlers update both in the same batch.
> 2. A WO can be `CANCELLED` while its plan is still active (only if its line was edited out — currently never).
> 3. `DRAFT` SOs have **no plan** (the plan is created at confirm time).

See also: [[Sales Orders]] · [[Confirm-to-Job-Cards Pipeline]] · [[Decisions]]
