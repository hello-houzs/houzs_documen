---
tags: [hookka, concept, bom, templates]
updated: 2026-04-27
---

# BOM Tokens

> [!summary]
> A Bill of Materials entry can carry `{token}` placeholders in its **qty** or **unit** field. At sales-order confirm time, tokens are resolved against the line's variant context (divan inch, leg inch, fabric, etc.) to produce real numbers. This lets one BOM template cover an entire SKU family — e.g. `5531-X-DIVAN` for any divan size.

## Why templates

Without tokens, every (SKU, divan size, leg size) combination would need its own BOM row. For the 5531 family alone:

```
5531-6-DIVAN   →  6"  divan timber, 6"  webbing length, …
5531-8-DIVAN   →  8"  divan timber, 8"  webbing length, …
5531-10-DIVAN  → 10"  divan timber, …
5531-12-DIVAN  → 12"  divan timber, …
…
```

Each row would diverge by a single dimension. With tokens:

```
5531-{divanInch}-DIVAN  → {divanInch}"  divan timber, {divanInch}"  webbing, …
```

One template, all sizes.

## How a token looks in storage

```sql
boms (
  id TEXT PRIMARY KEY,
  product_code_pattern TEXT,    -- '5531-{divanInch}-DIVAN'
  …
)

bom_lines (
  id TEXT PRIMARY KEY,
  bom_id TEXT NOT NULL,
  material_code TEXT,
  qty_template TEXT,            -- '{divanInch} * 2.5'
  unit TEXT,                    -- 'inch' or 'm' or 'piece'
  notes TEXT,
  …
)
```

The `qty_template` can be:
- A literal number — `"5"` resolves to `5`.
- A token — `"{divanInch}"` resolves to e.g. `12`.
- An expression — `"{divanInch} * 2.5"` resolves to `30`.

## Available tokens

Pulled from the SO line's variant context at confirm time:

| Token              | From                                              | Example value |
| ------------------ | ------------------------------------------------- | ------------- |
| `{divanInch}`      | `line.divan_inch`                                 | `12`          |
| `{legInch}`        | `line.leg_inch`                                   | `6`           |
| `{heightInch}`     | `line.height_inch`                                | `22`          |
| `{moduleRole}`     | `module.role` ('LHF', 'CNR', …)                   | `"CNR"`       |
| `{fabricCode}`     | `line.fabric_id` → `fabrics.code`                 | `"FAB_007"`   |
| `{fabricTier}`     | `line.fabric.tier`                                | `"B"`         |
| `{quantity}`       | `line.quantity`                                   | `2`           |
| `{customerCode}`   | `customer.code`                                   | `"HOUZS"`     |

The full set is enumerated in `backend/src/services/bom-resolver.ts`.

## Resolution

```ts
// backend/src/services/bom-resolver.ts
export function resolveTokens(template: string, ctx: ResolverContext): string {
  return template.replace(/\{(\w+)\}/g, (match, key) => {
    if (!(key in ctx)) throw new BomResolverError(`Unknown token: {${key}}`);
    return String(ctx[key]);
  });
}

export function evalQty(template: string, ctx: ResolverContext): number {
  const resolved = resolveTokens(template, ctx);
  // Safe expression: digits, +, -, *, /, ., parens, whitespace only
  if (!/^[\d+\-*/.\s()]+$/.test(resolved)) {
    throw new BomResolverError(`Unsafe expression: ${template}`);
  }
  // eslint-disable-next-line no-new-func
  return new Function(`return (${resolved})`)();
}
```

The expression evaluator is **regex-gated** — only digits and arithmetic operators allowed. Token resolution happens *before* the regex check, so a token's value also has to satisfy it.

## Where resolution happens

1. **At confirm time** — see [[Confirm-to-Job-Cards Pipeline#Step 3]]. Each module's BOM template is matched (`product_code_pattern` regex), each `bom_line.qty_template` is resolved against the line context, and the resolved row is written into `stock_movements` for material reservation.

2. **At preview time** — the SO line UI calls `/api/bom/resolve?line=…` to render the resolved BOM as the user edits dimensions. Same resolver, just non-mutating.

## Example end-to-end

SO line: bedframe 5531, divan 12", leg 6", fabric `FAB_007` (tier B), qty 2, module LHF.

BOM template `5531-{divanInch}-DIVAN`:

| material_code | qty_template      | unit  |
| ------------- | ----------------- | ----- |
| WOOD_DIVAN    | `{divanInch}`     | inch  |
| WEBBING       | `{divanInch} * 2.5` | inch |
| FABRIC        | `{quantity} * 1.6`| m     |

Resolved:

| material_code | qty (number) | unit  |
| ------------- | ------------ | ----- |
| WOOD_DIVAN    | 12           | inch  |
| WEBBING       | 30           | inch  |
| FABRIC        | 3.2          | m     |

## Failure modes

- **Unknown token** → `BomResolverError`. Caught at confirm time; the SO confirm fails with `400 BOM_RESOLVE` and the user sees the offending template.
- **Unsafe expression** → also caught. Indicates someone hand-edited a BOM with a non-arithmetic template (rare).
- **Pattern doesn't match any BOM** → `400 BOM_NOT_FOUND`. Usually means an admin needs to add a BOM template.

## Editor

`/bom` in the SPA. The editor shows resolved values for a sample context as you type, so admins can sanity-check templates before saving.

## Legacy reference

Logic ported from `../hookka-erp/src/lib/db/bom.ts`. The token grammar is identical. The expression evaluator is the same regex-gated `Function` pattern.

See also: [[BOM]] · [[Confirm-to-Job-Cards Pipeline]] · [[Multi-Module Sofa Lines]]
