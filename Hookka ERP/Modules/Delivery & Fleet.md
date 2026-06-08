---
tags: [hookka, module, delivery, logistics]
updated: 2026-04-27
---

# Delivery & Fleet

> [!summary]
> When a plan reaches `READY`, ops generates a **Delivery Order** (DO). The DO carries the items, addresses, and signature panel. Customer signs on a phone via `SignaturePad`. PDF rendered from the signed DO. Fleet (lorries, drivers) is a placeholder for assignment + trip logging — minimal scope today.

## Delivery Orders

### Routes

| Method | Path                                           | Permission         | Notes                                  |
| ------ | ---------------------------------------------- | ------------------ | -------------------------------------- |
| GET    | `/api/delivery-orders`                         | `delivery.read`    | List                                   |
| GET    | `/api/delivery-orders/:id`                     | `delivery.read`    | Detail with items + signatures         |
| POST   | `/api/delivery-orders`                         | `delivery.write`   | Generate from a READY plan / SO        |
| PATCH  | `/api/delivery-orders/:id`                     | `delivery.write`   | Edit (pre-signing only)                |
| POST   | `/api/delivery-orders/:id/sign`                | `delivery.sign`    | Capture customer signature             |
| POST   | `/api/delivery-orders/:id/cancel`              | `delivery.write`   | Cancel pre-signing                     |

### Storage

```sql
delivery_orders (
  id                TEXT PRIMARY KEY,
  organisation_id   TEXT NOT NULL,
  code              TEXT NOT NULL,
  sales_order_id    TEXT NOT NULL,
  status            TEXT NOT NULL,
  delivery_address  TEXT NOT NULL,
  driver_user_id    TEXT,
  vehicle_id        TEXT,
  scheduled_at      TEXT,
  signed_at         TEXT,
  signed_by_name    TEXT,
  signature_url     TEXT,
  pdf_url           TEXT,
  notes             TEXT,
  created_at, updated_at, deleted_at
);

delivery_order_items (
  id                TEXT PRIMARY KEY,
  delivery_order_id TEXT NOT NULL,
  sales_order_item_id TEXT NOT NULL,
  product_code      TEXT,
  variant_suffix    TEXT,
  quantity          INTEGER NOT NULL,
  notes             TEXT
);
```

### Generation

From a READY SO, ops clicks Generate DO. The handler:

1. Validates: SO status === READY, no existing active DO.
2. Pulls all SO items and their resolved variants (uses `sku_part` from work orders — see [[Multi-Module Sofa Lines]]).
3. Inserts `delivery_orders` and `delivery_order_items`.
4. Returns the DO ID.

### Signing flow

Customer-facing — runs on the driver's phone or tablet. The `SignaturePad` component is canvas-based. On submit:

1. Canvas → PNG → R2 upload via `/api/files`.
2. POST to `/api/delivery-orders/:id/sign` with the signature URL and signer name.
3. Backend stamps `signed_at`, `signed_by_name`, `signature_url`, status → SIGNED.
4. Backend triggers PDF render (frontend lib `pdf-delivery.ts` produces it and uploads via `/api/files`).
5. Cascades the parent SO status → DELIVERED.

The PDF is a frontend render (jsPDF) because Workers do not have a heavy PDF lib that fits in the size budget. The frontend renders, uploads, then the backend stores the URL.

### Public tracker

`/track/:code` is unauthenticated. Customers can paste a tracking code (printed on the DO) and see status and ETA. Implemented in `PublicTrack.tsx` which fetches `/api/track/:code` (separate route, also unauthenticated).

## Fleet

Minimal Phase 6 surface. Today:

```sql
vehicles (
  id, organisation_id, plate_no, capacity, type, is_active,
  created_at, updated_at
);
```

A drivers view joins users with role DRIVER.

### Routes

| Method | Path                  | Permission                          | Notes              |
| ------ | --------------------- | ----------------------------------- | ------------------ |
| GET    | `/api/fleet/vehicles` | `delivery.read` or `fleet.read`     | List               |
| POST   | `/api/fleet/vehicles` | `delivery.write` or `fleet.write`   | Create             |

A trips table plus driver assignment plus trip log is on the [[Roadmap]] — not yet built.

## PDF rendering

`frontend/src/lib/pdf-delivery.ts` produces the printable DO with:

- Company header (org-aware: HOOKKA vs OHANA letterhead).
- Customer block (delivery address).
- Item table with variant suffixes.
- Signature image embedded.
- Terms and signature line (the human-signed image goes here).
- Footer with the tracker QR linking to `/track/:code`.

## Files

- `backend/src/routes/delivery-orders.ts`
- `backend/src/routes/fleet.ts`
- `frontend/src/components/SignaturePad.tsx`
- `frontend/src/lib/pdf-delivery.ts`
- `frontend/src/pages/delivery/DeliveryOrderList.tsx`
- `frontend/src/pages/delivery/DeliveryOrderDetail.tsx`
- `frontend/src/pages/delivery/SignDeliveryOrder.tsx`
- `frontend/src/pages/PublicTrack.tsx`

See also: [[Sales Order Lifecycle]] · [[Production]] · [[Multi-Module Sofa Lines]]
