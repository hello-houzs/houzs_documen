---
tags: [hookka, concept, pricing, bedframe]
updated: 2026-04-27
---

# Bedframe Pricing

> [!summary]
> Bedframe price is the sum of **five additive components**: base, divan, leg, height surcharge, special-order surcharges. The base is `fabric tier × SKU pricing column`. **HB-only orders halve the base price** (only the headboard is being made, so the divan side is free). Engine lives in `backend/src/services/pricing.ts`. All math in **integer sen** — see [[Sen Integer Money]].

## The formula

```
total_sen =
    base_sen          // tier × pricing column, halved if HB-only
  + divan_sen         // lookup by divan inch
  + leg_sen           // lookup by leg inch
  + height_sen        // RM 40/inch outside [20, 24]
  + Σ special_sen     // sum of price_special_order matches
```

## Components

### 1. Base price

```
base_sen = fabric.tier_column[sku_pricing_column] × 100
```

Each fabric has a `tier` (`A`, `B`, `C`, `D`, …). Each bedframe SKU has a `pricing_column` (e.g. `BASE_5531`). The `price_book` table cross-references them:

```sql
price_book (
  sku_pricing_column TEXT,    -- e.g. 'BASE_5531'
  fabric_tier        TEXT,    -- e.g. 'B'
  price_sen          INTEGER  -- the cell value
)
```

A 5531 in tier-B fabric = lookup `BASE_5531 × B` → `price_sen`.

> [!important]
> **HB-only orders** (when `line.modules_json === ["HB"]`) **halve this**: `base_sen = price / 2`. Rationale: only the headboard is being produced; the divan side isn't built or charged.

### 2. Divan price

```sql
price_divan (
  divan_inch INTEGER,    -- 6, 8, 10, 12, 14, …
  price_sen  INTEGER
)
```

Direct lookup. Each line picks its `divan_inch` (default 12).

### 3. Leg price

```sql
price_leg (
  leg_inch  INTEGER,
  price_sen INTEGER
)
```

Same shape as divan.

### 4. Height surcharge

```ts
function heightSurchargeSen(heightInch: number): number {
  if (heightInch >= 20 && heightInch <= 24) return 0;        // standard band
  const distance = heightInch < 20
    ? 20 - heightInch
    : heightInch - 24;
  return distance * 4000;                                    // RM 40 = 4000 sen, per inch
}
```

> [!example]
> A 28" frame → `(28 − 24) × 4000 = 16000 sen` = RM 160 surcharge.
> A 19" frame → `(20 − 19) × 4000 = 4000 sen` = RM 40 surcharge.
> A 22" frame → 0.

### 5. Special-order surcharges

```sql
price_special_order (
  code        TEXT,      -- 'EXTRA_DRAWER', 'CUSTOM_PIPING', …
  price_sen   INTEGER,
  description TEXT
)
```

Each line can attach zero or more special-order codes. Total = sum of matched rows.

## Full worked example

A 5531 bedframe, fabric tier B, divan 12", leg 6", height 26", with `EXTRA_DRAWER`:

```
base   = price_book[BASE_5531 × B] = 80000  → RM 800.00
divan  = price_divan[12]            = 12000  → RM 120.00
leg    = price_leg[6]               =  4000  → RM  40.00
height = (26 − 24) × 4000           =  8000  → RM  80.00
special= price_special_order[EXTRA_DRAWER] = 5000 → RM 50.00
       ─────────────────────────────────────────────────
total  = 109000 sen                          → RM 1,090.00
```

If the same line was HB-only, base halves to 40000 → total 69000 → RM 690.00.

## Where the engine runs

| Path                                       | What happens                                         |
| ------------------------------------------ | ---------------------------------------------------- |
| `backend/src/services/pricing.ts`          | The pure function `priceBedframe(line, ctx)`         |
| Sales order line edit (DRAFT)              | Recompute on every dimension/fabric change           |
| Sales order confirm                        | Re-validate that stored prices still match formula   |
| Pricing page (`/pricing`)                  | Admin maintains the lookup tables                    |

## Per-line override

The clerk can manually override the computed price (for e.g. a customer-specific deal). Stored in `sales_order_items.unit_price_override_sen`. When set, the engine still computes the formula price for display alongside the override (so the audit trail shows what the standard would have been).

## What's NOT in this engine

- **Sofa pricing** — sofas are a separate, simpler model (component prices summed, no tier × column matrix). Custom sofa pricing is on the roadmap.
- **Accessory pricing** — flat `unit_price_sen` per product, no rules.
- **OHANA markup** — the 65% markup on internal-transfer SOs is applied at the SO header level, not in the bedframe engine. See [[Two Companies One System]].
- **Tax** — VAT/SST is not in this system yet (planned for accounting integration).

## Legacy reference

Faithful port of `../hookka-erp/src/lib/pricing.ts`. The math is identical; only the storage format (sen vs Decimal) and the lookup mechanism (D1 vs Prisma) changed.

See also: [[Pricing]] · [[Sen Integer Money]] · [[Fabrics & Materials]]
