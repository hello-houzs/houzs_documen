---
tags: [hookka, concept, multi-tenancy, business]
updated: 2026-04-27
---

# Two Companies One System

> [!summary]
> Hookka ERP serves **two distinct legal entities** with one codebase, one database, one deployment. **HOOKKA INDUSTRIES** manufactures. **OHANA MARKETING** is the B2B trading arm. They share customers, products, and BOMs at the catalogue level but keep **independent accounting**. The mechanism is `organisation_id` — see [[Multi-Org Isolation]] for the implementation pattern.

## The two entities

### HOOKKA INDUSTRIES SDN BHD

- Malaysian furniture manufacturer.
- Produces **bedframes** and **sofas** end-to-end through 8 production departments — see [[Production Departments]].
- Customers: a mix of B2C (sometimes) and B2B (mostly).
- Owns the BOM, pricing, fabric stock, and the workforce.

### OHANA MARKETING

- B2B trading entity. **Buys from HOOKKA at a 65% markup** and resells to external customers.
- No production. Acts as a sales / distribution layer.
- Customers: HOUZS CENTURY, Carress, The Conts (and others over time).
- Independent P&L from HOOKKA.

```mermaid
flowchart LR
    Factory[HOOKKA<br/>manufacturing]
    Trading[OHANA<br/>trading + 65% markup]
    Customers[External customers<br/>HOUZS CENTURY · Carress · The Conts · …]

    Factory -- internal SO --> Trading
    Trading -- external SO --> Customers
    Factory -- direct SO --> Customers
```

> [!note]
> Both flows coexist. HOOKKA can sell directly to a customer or sell to OHANA who resells. The two paths use the same SO module — the difference is which org the SO is scoped to.

## What's shared, what's split

| Dimension                      | Shared | Split |
| ------------------------------ | :----: | :---: |
| User accounts                  |   ✅   |       |
| Permission catalogue           |   ✅   |       |
| Product catalogue (definitions)|   ✅   |       |
| Fabric + material catalogue    |   ✅   |       |
| BOM templates                  |   ✅   |       |
| Pricing rules                  |   ✅   |       |
| Customers                      |        |  ✅   |
| Sales orders                   |        |  ✅   |
| Production plans / WOs         |        |  ✅ *  |
| Stock movements                |        |  ✅   |
| Audit log                      |        |  ✅   |
| Accounting (P&L, AR, AP)       |        |  ✅   |

\* Production is HOOKKA-only in practice — OHANA places SOs against HOOKKA production via the internal-transfer flow.

## Org switcher

Users can be members of **either or both** orgs with different roles per org. The Topbar org switcher flips `sessions.current_organisation_id`; every list query is then scoped to that.

```ts
// AuthedUser shape (from middleware)
{
  id: "usr_…",
  current_organisation_id: "org_hookka",      // active org
  organisations: [
    { id: "org_hookka", role_id: "OPS_LEAD" },
    { id: "org_ohana",  role_id: "SALES" },
  ],
  permissions: Set { "sales_orders.read", "sales_orders.write", … }, // for current org only
}
```

## Why one tenant, not two databases

Considered and rejected:
- Separate D1 instances per org. Reason rejected: cross-org reporting (e.g. consolidated revenue) becomes a federated query nightmare.
- Schema per org. Reason rejected: SQLite has no schemas. Workaround would be table-name prefixes — too invasive.

`organisation_id` everywhere is the simplest pattern that holds.

## What this means for new features

When adding a new transactional table, the default is:

```sql
CREATE TABLE foo (
  id TEXT PRIMARY KEY,
  organisation_id TEXT NOT NULL,
  -- … your fields …
  created_at TEXT NOT NULL,
  updated_at TEXT NOT NULL,
  deleted_at TEXT
);

CREATE INDEX idx_foo_org ON foo(organisation_id) WHERE deleted_at IS NULL;
```

And every list query starts with:

```sql
SELECT * FROM foo
WHERE organisation_id = ? AND deleted_at IS NULL
```

If you find yourself writing a query that *doesn't* scope by org — stop and check whether the table is genuinely shared (catalogue-level) or whether you're about to leak data across tenants.

See also: [[Multi-Org Isolation]] · [[Auth & ACL]] · [[Sales Order Lifecycle]]
