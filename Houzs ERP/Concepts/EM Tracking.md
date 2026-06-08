---
tags: [houzs, concept, logistics, em]
updated: 2026-04-27
---

# EM Tracking — East Malaysia Order Pipeline

> [!abstract] Idea in one sentence
> East Malaysia (EM) orders go through a **7-step milestone pipeline** that mirrors the physical reality of shipping across the South China Sea — not just the AutoCount document state.

## Why a separate pipeline

A West Malaysia delivery is essentially a same-day (or next-day) lorry trip. An East Malaysia order crosses sea freight, a port handover, and a different last-mile carrier. Treating them with the same status enum lost information that ops actually needed.

## The 7 steps

```
┌──────────────────────────────────────────────────────────────────┐
│                                                                  │
│   1 · DO Ready          ← delivery order generated              │
│   2 · Picked            ← items consolidated for shipment       │
│   3 · Sea-freighted     ← handed to forwarder                   │
│   4 · In transit        ← sea leg                               │
│   5 · Arrived port      ← landed at EM port                     │
│   6 · Last-mile         ← local delivery carrier                │
│   7 · Delivery confirmed ← signed POD                            │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

Each step has its own timestamp + actor. Skipping is allowed; rolling back is not (corrections happen via a void + new shipment).

## Why this pairs with [[Projects]]

EM orders are usually attached to a project. The project's calendar entry shows the **target arrival**, while the EM pipeline shows the **actual progression**. Variance between the two is the surface ops watches.

## Cost rules

The 3% logistics budget rule is enforced at step 3 (handing off to forwarder). If the projected freight cost exceeds 3% of order value, a manager approval gate fires before the shipment moves to step 4.

## Vendor side

Step 3 onward references a 3PL forwarder profile — see the project-memory note on vendor management for the rating, pricing, and contract structure.

## See also

- [[Logistics & Fleet]] — the West Malaysia counterpart
- [[Projects]] — where the EM pipeline surfaces in the UI


---

## Concrete reference

### Where it fits in `delivery_orders`

The 7-step pipeline is not a separate table — milestones are columns on `delivery_orders` (filled in only for EM rows). Each step has a paired `*_at` timestamp and `*_by` actor.

```
delivery_orders (relevant EM columns, conceptual)
├── do_ready_at, do_ready_by
├── picked_at, picked_by
├── sea_freighted_at, sea_freighted_by
├── in_transit_at, in_transit_by
├── arrived_port_at, arrived_port_by
├── last_mile_at, last_mile_by
└── delivery_confirmed_at, delivery_confirmed_by
```

Rolling back a step is not allowed by the UI; corrections go through a void + new shipment row.

### Vendor side (3PL forwarder)

Step 3 (sea-freighted) requires a vendor profile from `suppliers` — Local Suppliers in this system are exclusively 3PL/ASSR (see [[Decisions#Suppliers vs PO Creditors]]). The forwarder profile carries:

- Rating
- Pricing tiers (per CBM / per kg)
- Contract end date
- Document attachments (R2)

### 3% budget rule — where it fires

The freight-cost gate runs at the step-3 → step-4 transition. If projected freight > 3% of order value:

- A manager-approval banner shows on the DO
- The transition is blocked until a user with `delivery_orders.write` (and managerial scope) approves
- The decision is logged

This matches the 3% logistics budget rule applied across both regions — see the project-memory note on logistics costing for the full breakdown.

### Variance against [[Projects]]

The project's calendar entry shows the **target arrival**. The DO's `delivery_confirmed_at` shows the **actual**. The variance widget on the project detail page computes:

```
variance_days = days_between(target_arrival, delivery_confirmed_at)
```

Coloured red if late by >2 days, amber if 1–2 days, green otherwise. Ops watches this number to flag carriers that are systematically late.
