---
tags: [hookka, concept, multi-tenancy, security]
updated: 2026-04-27
---

# Multi-Org Isolation

> [!summary]
> The mechanism behind [[Two Companies One System]]. Every transactional table carries `organisation_id`; every list query filters by the user's `current_organisation_id`. The middleware loads it from the session. Mutation routes also assert the row belongs to the current org before acting on it.

## The contract

> [!important]
> If a user can read it, the row must match `current_organisation_id`. If a user can write it, the existing row must match `current_organisation_id` *and* the write must not change the field.

## Where `organisation_id` lives

**Has it** (transactional, scoped):
- `sales_orders`, `sales_order_items`
- `production_plans`, `work_orders`, `job_cards`
- `delivery_orders`, `delivery_signatures`
- `customers`
- `stock_movements`
- `audit_events`
- `invitations` (the **inviting** org)

**Doesn't have it** (catalogue, shared across orgs):
- `users` — a single human can be a member of multiple orgs
- `roles`, `permissions` — the catalogue is global
- `products`, `fabrics`, `materials`, `boms`, `pricing_*` — shared definitions
- `organisations` itself — meta table

**Many-to-many bridge**:
- `organisation_members(user_id, organisation_id, role_id)` — defines membership + role per org

## The standard scoped read

```ts
const orgId = c.get("user").current_organisation_id;

const rows = await c.env.DB
  .prepare(`
    SELECT *
    FROM sales_orders
    WHERE organisation_id = ?
      AND deleted_at IS NULL
    ORDER BY created_at DESC
    LIMIT ?
  `)
  .bind(orgId, limit)
  .all<SalesOrderRow>();
```

## The standard scoped mutation

Two checks: gate the row, then mutate. Inside one batch.

```ts
const so = await loadSoForOrg(c, soId);
if (!so) return notFound(c);                        // either doesn't exist or wrong org

await c.env.DB.batch([
  c.env.DB.prepare(`UPDATE sales_orders SET status='CANCELLED' WHERE id = ?`).bind(soId),
  c.env.DB.prepare(`UPDATE production_plans SET status='CANCELLED' WHERE sales_order_id = ?`).bind(soId),
  c.env.DB.prepare(`UPDATE work_orders SET status='CANCELLED' WHERE sales_order_item_id IN (
    SELECT id FROM sales_order_items WHERE sales_order_id = ?
  )`).bind(soId),
]);
```

`loadSoForOrg` is the canonical helper:

```ts
async function loadSoForOrg(c, id) {
  const orgId = c.get("user").current_organisation_id;
  return await c.env.DB
    .prepare(`SELECT … FROM sales_orders WHERE id = ? AND organisation_id = ? AND deleted_at IS NULL`)
    .bind(id, orgId)
    .first<SalesOrderRow>();
}
```

> [!tip]
> Whenever you write a new mutation route, write the `loadXForOrg` helper alongside it. The cost is one function; the payoff is that you can never forget the org check.

## The standard scoped switch

Org switching is one endpoint:

```ts
authRoutes.post("/switch-org", async (c) => {
  const { organisation_id } = await c.req.json();
  const user = c.get("user");

  const isMember = user.organisations.some(o => o.id === organisation_id);
  if (!isMember) return forbidden(c);

  await c.env.DB
    .prepare(`UPDATE sessions SET current_organisation_id = ? WHERE token = ?`)
    .bind(organisation_id, user.session_token)
    .run();

  return ok(c, { switched_to: organisation_id });
});
```

The frontend then refreshes the bootstrap payload — `organisations[]`, `permissions`, etc.

## Indexes

Every scoped table has a partial index on `(organisation_id) WHERE deleted_at IS NULL`. List queries hit this directly.

```sql
CREATE INDEX idx_sales_orders_org_active
  ON sales_orders(organisation_id)
  WHERE deleted_at IS NULL;
```

## Cross-org operations

There are exactly two:

1. **HOOKKA → OHANA internal transfer SO** — OHANA places an SO scoped to *its* org against a HOOKKA product, with the cost line at HOOKKA's price + 65% markup. The SO row is OHANA's. The eventual production plan, when triggered, writes a HOOKKA-scoped row in `production_plans`. The bridge is the `internal_transfer_id` field.
2. **Reporting / consolidated dashboards** — only available to OWNER-tier users via a special permission `analytics.cross_org`. Bypasses the standard scope filter; explicitly logged in `audit_events`.

Anything else that *appears* cross-org is a bug.

## Things that are easy to get wrong

- **Joining a scoped table to a shared one without re-asserting the org** — e.g. `JOIN products` is fine (shared), but joining to `customers` requires re-checking customer's `organisation_id` matches the SO's.
- **Trusting URL-supplied IDs** — `GET /api/sales-orders/:id` must reload the row with the org filter, not just return it. The route is gated by perm + by org.
- **Cron handlers** — they don't have a session. They must enumerate orgs and run per-org, or be cross-org by design with explicit logic.

See also: [[Two Companies One System]] · [[Auth & ACL]] · [[Database Conventions]]
