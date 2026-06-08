---
tags: [hookka, module, masters, inventory]
updated: 2026-04-27
---

# Fabrics & Materials

> [!summary]
> Two related catalogues. **Fabrics** carry a pricing tier (`A`, `B`, `C`, …) that drives [[Bedframe Pricing|bedframe base prices]]. **Materials** are everything else consumed by [[BOM]] templates — wood, foam, webbing, dacron, fasteners. Stock movements (`RESERVE` at SO confirm, `CONSUME` at packing) live in `stock_movements`.

## Fabrics

### Routes

| Method | Path                          | Permission        | Notes                                |
| ------ | ----------------------------- | ----------------- | ------------------------------------ |
| GET    | `/api/fabrics`                | `fabrics.read`    | List                                 |
| GET    | `/api/fabrics/:id`            | `fabrics.read`    | Detail                               |
| POST   | `/api/fabrics`                | `fabrics.write`   | Create                               |
| PATCH  | `/api/fabrics/:id`            | `fabrics.write`   | Edit                                 |
| DELETE | `/api/fabrics/:id`            | `fabrics.write`   | Soft-delete                          |

### Storage

```sql
fabrics (
  id            TEXT PRIMARY KEY,
  code          TEXT NOT NULL UNIQUE,   -- 'FAB_007'
  name          TEXT NOT NULL,
  tier          TEXT NOT NULL,          -- 'A' | 'B' | 'C' | 'D' | 'E'
  colour        TEXT,
  width_inch    INTEGER,
  supplier_id   TEXT,
  cost_sen      INTEGER,                -- our buy price per metre
  image_url     TEXT,
  is_active     INTEGER NOT NULL DEFAULT 1,
  created_at, updated_at, deleted_at
);
```

### Tier matters

The fabric's `tier` × the SKU's `pricing_column` (in the [[Pricing|price book]]) yields the bedframe **base price**. Picking the right tier on a fabric is consequential — promoting `FAB_007` from B to C raises every existing SO line that uses it (on next pricing recalc).

### UI

- `/fabrics` — list with image thumb, code, name, tier badge, supplier.
- `/fabrics/:id` — detail with stock-movement history.

## Materials

### Routes

| Method | Path                          | Permission         | Notes                                |
| ------ | ----------------------------- | ------------------ | ------------------------------------ |
| GET    | `/api/materials`              | `materials.read`   | List                                 |
| GET    | `/api/materials/:id`          | `materials.read`   | Detail                               |
| POST   | `/api/materials`              | `materials.write`  | Create                               |
| PATCH  | `/api/materials/:id`          | `materials.write`  | Edit                                 |
| DELETE | `/api/materials/:id`          | `materials.write`  | Soft-delete                          |

### Storage

```sql
materials (
  id            TEXT PRIMARY KEY,
  code          TEXT NOT NULL UNIQUE,   -- 'WOOD_DIVAN', 'WEBBING', 'FOAM_PU', …
  name          TEXT NOT NULL,
  unit          TEXT NOT NULL,          -- 'inch', 'm', 'piece', 'kg'
  category      TEXT,                   -- 'WOOD', 'FOAM', 'FABRIC', 'HARDWARE', …
  cost_sen      INTEGER,
  reorder_level REAL,
  is_active     INTEGER NOT NULL DEFAULT 1,
  created_at, updated_at, deleted_at
);
```

### Material codes referenced by BOMs

The `bom_lines.material_code` column references `materials.code`. Common codes seen in templates:

```
WOOD_DIVAN     WOOD_FRAME    WOOD_HB
WEBBING        DACRON        FOAM_PU       FOAM_HD
FABRIC         THREAD        ZIPPER
HW_NAIL        HW_BOLT       HW_LEG_M8
```

If a BOM references a code that doesn't exist, SO confirm fails with `400 MATERIAL_NOT_FOUND`.

## Stock movements

```sql
stock_movements (
  id                  TEXT PRIMARY KEY,
  organisation_id     TEXT NOT NULL,         -- per-org stock
  item_type           TEXT NOT NULL,         -- 'FABRIC' | 'MATERIAL'
  item_id             TEXT NOT NULL,
  movement_type       TEXT NOT NULL,         -- 'RECEIVE' | 'RESERVE' | 'CONSUME' | 'ADJUST'
  qty                 REAL NOT NULL,         -- can be negative for adjustments
  unit                TEXT NOT NULL,
  ref_type            TEXT,                  -- 'SALES_ORDER' | 'PURCHASE' | 'MANUAL'
  ref_id              TEXT,
  notes               TEXT,
  created_by          TEXT NOT NULL,
  created_at          TEXT NOT NULL
);
```

Movements are **append-only** — adjustments are negative `ADJUST` rows, never deletes. Current stock = sum of movements per `(item_type, item_id)`.

```sql
-- current stock for a material in an org
SELECT SUM(qty) AS on_hand
FROM stock_movements
WHERE organisation_id = ?
  AND item_type = 'MATERIAL'
  AND item_id = ?
  AND movement_type IN ('RECEIVE','CONSUME','RESERVE','ADJUST');
```

> [!note]
> `RESERVE` and `CONSUME` are tracked separately. **On-hand** = `RECEIVE - CONSUME ± ADJUST`. **Available** = `on-hand - RESERVE`. The dashboard shows both.

### When movements happen

| Trigger                      | Movement type     |
| ---------------------------- | ----------------- |
| Goods received from supplier | `RECEIVE`         |
| SO confirm                   | `RESERVE`         |
| SO cancel / revert-to-DRAFT  | `RESERVE` reversal (negative qty) |
| Packing dept finishes a piece| `CONSUME` + reverse the `RESERVE` |
| Stocktake adjustment         | `ADJUST`          |

## UI

- `/fabrics` and `/materials` — catalogue.
- `/inventory` (Phase 6 placeholder) — will surface on-hand vs reserved per item, with movement history.

## Files

- `backend/src/routes/fabrics.ts`
- `backend/src/routes/materials.ts`
- `frontend/src/pages/fabrics/FabricList.tsx`
- `frontend/src/pages/fabrics/FabricDetail.tsx`
- `frontend/src/pages/materials/MaterialList.tsx`
- `frontend/src/pages/materials/MaterialDetail.tsx`

See also: [[BOM]] · [[Bedframe Pricing]] · [[Confirm-to-Job-Cards Pipeline]]
