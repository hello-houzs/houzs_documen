---
tags: [hookka, module, masters]
updated: 2026-04-27
---

# Customers & Products

> [!summary]
> Master-data modules. **Customers** are per-organisation; HOOKKA's customer list is distinct from OHANA's. **Products** are catalogue-level (shared across orgs) and grouped into the four categories: **Bedframe (BF)**, **Sofa (SF)**, **Accessory**, **Custom Order**. Only the first two enter production.

## Customers

### Routes

| Method | Path                            | Permission         | Notes                                    |
| ------ | ------------------------------- | ------------------ | ---------------------------------------- |
| GET    | `/api/customers`                | `customers.read`   | List, scoped by org                      |
| GET    | `/api/customers/:id`            | `customers.read`   | Detail                                   |
| POST   | `/api/customers`                | `customers.write`  | Create                                   |
| PATCH  | `/api/customers/:id`            | `customers.write`  | Edit                                     |
| DELETE | `/api/customers/:id`            | `customers.write`  | Soft-delete                              |

### Storage

```sql
customers (
  id                 TEXT PRIMARY KEY,
  organisation_id    TEXT NOT NULL,           -- per-org, see [[Multi-Org Isolation]]
  code               TEXT NOT NULL,           -- 'HOUZS', 'CARRESS', …
  name               TEXT NOT NULL,
  contact_person     TEXT,
  phone              TEXT,
  email              TEXT,
  billing_address    TEXT,
  shipping_address   TEXT,
  payment_terms_days INTEGER,
  notes              TEXT,
  created_at, updated_at, deleted_at
);
```

### Notable customers (OHANA org)

| Code            | Name                       | Notes                          |
| --------------- | -------------------------- | ------------------------------ |
| `HOUZS_CENTURY` | HOUZS CENTURY              | Largest external customer      |
| `CARRESS`       | Carress                    | B2B retail                     |
| `THE_CONTS`     | The Conts                  | B2B retail                     |

These exist only inside OHANA's org. HOOKKA's customer list is its own (and may include OHANA itself for internal-transfer SOs).

### UI

- `/customers` — list with code, name, phone, last-order date.
- `/customers/:id` — detail with order history (lazy-loaded).

## Products

### Routes

| Method | Path                            | Permission         | Notes                                    |
| ------ | ------------------------------- | ------------------ | ---------------------------------------- |
| GET    | `/api/products`                 | `products.read`    | List, filterable by category             |
| GET    | `/api/products/:id`             | `products.read`    | Detail                                   |
| POST   | `/api/products`                 | `products.write`   | Create                                   |
| PATCH  | `/api/products/:id`             | `products.write`   | Edit                                     |
| DELETE | `/api/products/:id`             | `products.write`   | Soft-delete                              |

### Storage

```sql
products (
  id                  TEXT PRIMARY KEY,
  code                TEXT NOT NULL UNIQUE,   -- '5531', '5531-LHF', '5531-CNR', …
  name                TEXT NOT NULL,
  category            TEXT NOT NULL,          -- 'BF' | 'SF' | 'ACCESSORY' | 'CUSTOM'
  pricing_column      TEXT,                   -- 'BASE_5531' for BF
  is_active           INTEGER NOT NULL DEFAULT 1,
  default_modules_json TEXT,                  -- ['LHF','CNR','RHF'] for sofa families
  description         TEXT,
  image_url           TEXT,                   -- R2 path
  created_at, updated_at, deleted_at
);
```

Products are **catalogue-level** — no `organisation_id`. Both HOOKKA and OHANA see the same products.

### The four categories

| Category    | Production?            | Pricing                         | Modules?           |
| ----------- | ---------------------- | ------------------------------- | ------------------ |
| `BF`        | ✅ All 8 depts         | [[Bedframe Pricing]] engine     | Always [DIVAN, HB] |
| `SF`        | ✅ All 8 depts         | Flat unit price (engine on roadmap) | LHF + CNR + RHF or similar |
| `ACCESSORY` | ❌ Stock-only          | Flat unit price                 | None               |
| `CUSTOM`    | ⚙ Configurable subset  | Free-form clerk-typed price     | One per line       |

> [!note]
> **Divan is a component, not a category.** A bedframe SO line auto-fans into `[DIVAN, HB]` modules at confirm time. There's no "Divan" SKU you sell separately.

### UI

- `/products` — list filtered by category.
- `/products/:id` — detail; image upload uses `ImageUpload.tsx` → R2 via `/api/files`.
- `/products/new?category=BF` — create form, category-aware (BF asks for pricing column, SF asks for default modules, etc).

## Files

### Customers
- `backend/src/routes/customers.ts`
- `backend/src/services/customers.ts`
- `frontend/src/pages/customers/CustomerList.tsx`
- `frontend/src/pages/customers/CustomerDetail.tsx`

### Products
- `backend/src/routes/products.ts`
- `backend/src/services/products.ts`
- `frontend/src/pages/products/ProductList.tsx`
- `frontend/src/pages/products/ProductDetail.tsx`

See also: [[Two Companies One System]] · [[Sales Orders]] · [[Bedframe Pricing]] · [[BOM]]
