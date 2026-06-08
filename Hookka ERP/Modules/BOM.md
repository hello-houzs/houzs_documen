---
tags: [hookka, module, bom]
updated: 2026-04-27
---

# BOM

> [!summary]
> Bill of Materials editor + resolver. Each BOM is a product-code pattern with a list of material lines. Lines support `{token}` placeholders that resolve at SO confirm time — see [[BOM Tokens]] for the resolver. The editor at `/bom` shows live-resolved values for a sample context as you type.

## Routes

| Method | Path                              | Permission        | Notes                                       |
| ------ | --------------------------------- | ----------------- | ------------------------------------------- |
| GET    | `/api/bom`                        | `bom.read`        | List patterns                               |
| GET    | `/api/bom/:id`                    | `bom.read`        | Detail with lines                           |
| POST   | `/api/bom`                        | `bom.write`       | Create pattern                              |
| PATCH  | `/api/bom/:id`                    | `bom.write`       | Edit pattern                                |
| POST   | `/api/bom/:id/lines`              | `bom.write`       | Add line                                    |
| PATCH  | `/api/bom/:id/lines/:lineId`      | `bom.write`       | Edit line                                   |
| DELETE | `/api/bom/:id/lines/:lineId`      | `bom.write`       | Delete line                                 |
| GET    | `/api/bom/resolve`                | `bom.read`        | Preview resolution for a context            |

## Storage

```sql
boms (
  id                    TEXT PRIMARY KEY,
  product_code_pattern  TEXT NOT NULL,    -- '5531-{divanInch}-DIVAN'
  description           TEXT,
  is_active             INTEGER NOT NULL DEFAULT 1,
  created_at, updated_at, deleted_at
);

bom_lines (
  id            TEXT PRIMARY KEY,
  bom_id        TEXT NOT NULL,
  material_code TEXT NOT NULL,
  qty_template  TEXT NOT NULL,           -- '{divanInch} * 2.5'
  unit          TEXT NOT NULL,           -- 'inch', 'm', 'piece', 'kg', …
  notes         TEXT,
  sort_order    INTEGER,
  created_at, updated_at
);
```

> [!info]
> BOMs are **shared across organisations** — they're catalogue data. There's no `organisation_id` here.

## UI

### `/bom` — list

Table: pattern, description, lines count, active toggle. Click → detail.

### `/bom/:id` — editor

```
Pattern:  [ 5531-{divanInch}-DIVAN ]
Description: [ Bedframe 5531 divan template ]
[ ✓ Active ]

Lines:
┌─────────────────────┬──────────────────────┬───────┬────────────────┐
│ Material            │ Qty template         │ Unit  │ Resolved (12)  │
├─────────────────────┼──────────────────────┼───────┼────────────────┤
│ WOOD_DIVAN          │ {divanInch}          │ inch  │ 12             │
│ WEBBING             │ {divanInch} * 2.5    │ inch  │ 30             │
│ FABRIC              │ {quantity} * 1.6     │ m     │ 1.6            │
└─────────────────────┴──────────────────────┴───────┴────────────────┘

Sample context: divanInch=12 · legInch=6 · quantity=1
[ Edit context ]
```

The right column shows live-resolved values for the sample context. Catches token typos before save.

## Pattern matching

A line item with `product_code = "5531-12-DIVAN"` matches the pattern `"5531-{divanInch}-DIVAN"` and binds `{divanInch}` to `12`.

```ts
// backend/src/services/bom-resolver.ts
function matchPattern(pattern: string, code: string): Record<string,string> | null {
  // '5531-{divanInch}-DIVAN' becomes /^5531-(?<divanInch>[^-]+)-DIVAN$/
  const re = new RegExp(
    "^" + pattern.replace(/\{(\w+)\}/g, "(?<$1>[^-]+)") + "$"
  );
  return code.match(re)?.groups ?? null;
}
```

The first matching active BOM is used. Order matters when multiple patterns could match — sort by specificity (fewer tokens = more specific).

## Resolver

See [[BOM Tokens]] for the full resolver, token list, and safety guarantees.

## When BOMs run

| Surface                       | Purpose                                                          |
| ----------------------------- | ---------------------------------------------------------------- |
| SO line edit (live)           | Preview resolved BOM as user changes dimensions                  |
| SO confirm                    | Generate `stock_movements` for material reservation              |
| Inventory consume (packing)   | Convert reserves → consumed                                      |
| Production plan reprint       | Re-resolve for sticker / paperwork                               |

## Failure modes

- **No matching pattern** → SO confirm fails with `400 BOM_NOT_FOUND`. Fix: add a pattern or fix the SKU.
- **Unknown token** → caught by resolver. Fix: edit the template or add the token to the resolver context (rare — usually means a custom field is being introduced).
- **Unsafe expression** → caught by regex gate. Fix: rewrite as digit-arithmetic only.

## Legacy reference

Token grammar + matcher logic ported from `../hookka-erp/src/lib/db/bom.ts`. Identical semantics; D1-friendly storage.

## Files

- `backend/src/routes/bom.ts`
- `backend/src/services/bom-resolver.ts`
- `frontend/src/pages/bom/BomList.tsx`
- `frontend/src/pages/bom/BomEditor.tsx`

See also: [[BOM Tokens]] · [[Confirm-to-Job-Cards Pipeline]] · [[Fabrics & Materials]]
