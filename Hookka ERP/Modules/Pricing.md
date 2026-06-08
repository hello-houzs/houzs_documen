---
tags: [hookka, module, pricing]
updated: 2026-04-27
---

# Pricing

> [!summary]
> Admin surface for the four pricing tables that drive [[Bedframe Pricing]]: **price_book** (tier × column matrix), **price_divan** (by inch), **price_leg** (by inch), **price_special_order** (named surcharges). Pricing is shared across orgs (catalogue-level) — there's no per-org override yet.

## Routes

| Method | Path                                  | Permission        | Notes                                  |
| ------ | ------------------------------------- | ----------------- | -------------------------------------- |
| GET    | `/api/pricing/book`                   | `pricing.read`    | Tier × column matrix                   |
| POST   | `/api/pricing/book/cell`              | `pricing.write`   | Set one cell `(column, tier) → sen`    |
| GET    | `/api/pricing/divan`                  | `pricing.read`    | Divan inch lookup                      |
| POST   | `/api/pricing/divan`                  | `pricing.write`   | Set inch → sen                         |
| DELETE | `/api/pricing/divan/:inch`            | `pricing.write`   | Remove inch                            |
| GET    | `/api/pricing/leg`                    | `pricing.read`    | Leg inch lookup                        |
| POST   | `/api/pricing/leg`                    | `pricing.write`   | Set inch → sen                         |
| GET    | `/api/pricing/special-orders`         | `pricing.read`    | Special-order codes                    |
| POST   | `/api/pricing/special-orders`         | `pricing.write`   | Create / update                        |

## Storage

```sql
price_book (
  sku_pricing_column TEXT NOT NULL,
  fabric_tier        TEXT NOT NULL,
  price_sen          INTEGER NOT NULL,
  updated_at         TEXT NOT NULL,
  PRIMARY KEY (sku_pricing_column, fabric_tier)
);

price_divan (
  divan_inch INTEGER PRIMARY KEY,
  price_sen  INTEGER NOT NULL,
  updated_at TEXT NOT NULL
);

price_leg (
  leg_inch  INTEGER PRIMARY KEY,
  price_sen INTEGER NOT NULL,
  updated_at TEXT NOT NULL
);

price_special_order (
  code        TEXT PRIMARY KEY,
  description TEXT,
  price_sen   INTEGER NOT NULL,
  updated_at  TEXT NOT NULL
);
```

All prices are integer sen — see [[Sen Integer Money]].

## UI surfaces

### `/pricing/book`

A grid: rows = SKU pricing columns (`BASE_5531`, `BASE_5532`, …), columns = fabric tiers (`A`, `B`, `C`, …). Cells are editable; save-on-blur.

### `/pricing/divan` and `/pricing/leg`

Plain table: `inch | price | actions`. Add row, edit row, delete row.

### `/pricing/special-orders`

Plain table: `code | description | price | actions`.

## How it ties to SO entry

When a clerk adds a bedframe line:

1. Pick product → pulls its `pricing_column`.
2. Pick fabric → pulls its `tier`.
3. `priceBedframe(line)` looks up:
   - `price_book[(pricing_column, tier)]` → base
   - `price_divan[divan_inch]` → divan
   - `price_leg[leg_inch]` → leg
   - height surcharge formula
   - `price_special_order[selected codes]` → special

Sum → `unit_price_sen`. Live preview as the user adjusts.

If any lookup misses, the line shows a validation error. The clerk can still save a DRAFT (with override), but `confirm` will block until pricing is complete.

## Engine

The actual math lives in `backend/src/services/pricing.ts`. Full breakdown: [[Bedframe Pricing]].

## What's planned but not built

- **Per-customer overrides** — e.g. HOUZS gets 10% off all `BASE_*` columns. Stored as a multiplier per (customer, column). On the [[Roadmap]].
- **Time-based price changes** — track when a price was last raised; stamp SOs with the price-version they used.
- **Sofa pricing rules** — currently flat `unit_price_sen` per product. A pricing-table-driven sofa engine is on the roadmap.

## Permission model

`pricing.read` is broad (most office roles). `pricing.write` is OWNER-tier only — pricing changes have material P&L impact and audit trail consequences.

## Files

- `backend/src/routes/pricing.ts`
- `backend/src/services/pricing.ts`
- `frontend/src/pages/pricing/PriceBook.tsx`
- `frontend/src/pages/pricing/PriceDivan.tsx`
- `frontend/src/pages/pricing/PriceLeg.tsx`
- `frontend/src/pages/pricing/SpecialOrders.tsx`

See also: [[Bedframe Pricing]] · [[Sen Integer Money]] · [[Fabrics & Materials]]
