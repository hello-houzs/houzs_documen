---
tags: [hookka, concept, money, conventions]
updated: 2026-04-27
---

# Sen Integer Money

> [!summary]
> Money is stored as **integer sen** everywhere. 1 RM = 100 sen. The total of every receipt, every BOM cost, every pricing rule, every refund — `INTEGER` in the database, `number` in TypeScript. Floats are **only** allowed at the display boundary, via `formatRM()`.

## The rule, in one line

```
RM 1,234.56  →  123456 sen  (INTEGER)
```

## Why

SQLite has no `DECIMAL` type. The two alternatives:

| Approach          | Verdict                                                              |
| ----------------- | -------------------------------------------------------------------- |
| `REAL` (floats)   | ❌ Drift compounds across pricing rules. Comparisons break randomly. |
| `TEXT` (string)   | ❌ Every read needs a parse + every write needs serialisation. SQL math impossible. |
| `INTEGER` in sen  | ✅ Exact. SUM/AVG work. Multiplications are deterministic.           |

[[Bedframe Pricing]] alone has 5 multiplicative components — the float-drift compounds visibly even on test data.

## The boundaries

```
                ┌──────────────┐
   user input →─┤ parse to sen ├─→ sen everywhere ──┐
                └──────────────┘                    │
                                                    ▼
                                       ┌──────────────────┐
                            display ←──┤ formatRM(sen)    │
                                       └──────────────────┘
```

### Parsing user input

```ts
// frontend/src/lib/utils.ts
export function parseRM(input: string): number | null {
  // Accept "1234.56", "1,234.56", "RM 1,234.56", "RM1234"
  const cleaned = input.replace(/[^\d.]/g, "");
  if (!cleaned) return null;
  const rm = parseFloat(cleaned);
  if (!Number.isFinite(rm) || rm < 0) return null;
  return Math.round(rm * 100);   // sen
}
```

`Math.round` not `Math.floor` — `1234.565 → 123457` not `123456`.

### Display

```ts
// frontend/src/lib/utils.ts
export function formatRM(sen: number | null | undefined): string {
  if (sen == null) return "—";
  const rm = sen / 100;
  return new Intl.NumberFormat("en-MY", {
    style: "currency",
    currency: "MYR",
    minimumFractionDigits: 2,
  }).format(rm);
}
```

Output: `RM 1,234.56`. The thousand separator and the trailing two decimals are non-negotiable.

## Schema column convention

Every monetary column ends with `_sen`:

```sql
sales_order_items (
  id TEXT PRIMARY KEY,
  unit_price_sen          INTEGER NOT NULL,
  unit_price_override_sen INTEGER,
  line_total_sen          INTEGER NOT NULL,
  …
)

price_book (
  …
  price_sen INTEGER NOT NULL
)

stock_movements (
  …
  unit_cost_sen INTEGER
)
```

> [!tip]
> If you see a money column without the `_sen` suffix, it's either legacy (rename it) or it's not actually money (rare — e.g. a percentage stored as basis points uses `_bps`).

## Math without surprises

```ts
// ✅ exact
const total_sen = unit_sen * quantity;
const grand_sen = items.reduce((acc, it) => acc + it.line_total_sen, 0);

// ✅ proportional discount, rounded once
const discount_sen = Math.round(total_sen * 0.15);  // 15% off

// ❌ never
const total = unit / 100 * quantity * 100;          // float drift
```

## Edge cases

- **Splitting a total into N lines** — round each line, take the residual on the last:
  ```ts
  const each_sen = Math.floor(total_sen / N);
  const lines = Array.from({length: N - 1}, () => each_sen);
  lines.push(total_sen - each_sen * (N - 1));   // absorbs the cents leftover
  ```
- **Tax** — not yet in the system. When added, store the gross + the tax separately, both in sen.
- **Foreign currency** — out of scope. Everything is MYR.

## Where this leaks (and shouldn't)

- ❌ `console.log("RM", price / 100)` in handler logs — use `formatRM()` even in logs.
- ❌ JSON API responses with `price: 12.34` — should be `price_sen: 1234`.
- ❌ CSV exports with floats — use `formatRM()` or keep sen.

## Audit-friendly

Because everything is integer, equality checks are reliable. Audit log entries can include `before_sen` / `after_sen` and a `diff_sen` field that's exact:

```sql
-- find SOs whose price changed by more than RM 100
SELECT * FROM audit_events
WHERE entity = 'sales_orders'
  AND ABS(diff_sen) > 10000;
```

See also: [[Database Conventions]] · [[Bedframe Pricing]] · [[Pricing]]
