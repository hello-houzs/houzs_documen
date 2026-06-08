---
tags: [hookka, module, settings, audit]
updated: 2026-04-27
---

# Settings & Audit

> [!summary]
> Admin surface for users, roles, invitations, and the audit log. Permission catalogue is flat (see [[Auth & ACL]]); roles are bags of permissions per organisation. The audit log is append-only.

## Sub-modules

| Sub-module     | Path                       | Permission                                       |
| -------------- | -------------------------- | ------------------------------------------------ |
| Users          | `/settings/users`          | `auth.users.read` / `auth.users.write`           |
| Roles          | `/settings/roles`          | `settings.roles.read` / `settings.roles.write`   |
| Invitations    | `/settings/invitations`    | `auth.users.invite`                              |
| Audit log      | `/settings/audit`          | `settings.audit.read`                            |
| Organisation   | `/settings/organisation`   | OWNER only                                       |

## Users

`backend/src/routes/users.ts`. Standard CRUD plus:

| Method | Path                              | Notes                              |
| ------ | --------------------------------- | ---------------------------------- |
| POST   | `/api/users`                      | Create user (admin form)           |
| POST   | `/api/users/:id/reset-password`   | Force-reset (admin)                |
| POST   | `/api/users/:id/disable`          | Soft-disable                       |

Users are catalogue-level. Per-org membership is in `organisation_members(user_id, organisation_id, role_id)`.

## Roles

A role is `(organisation_id, name, permission_set)`. `permission_set` is a JSON array of permission strings.

`DEFAULT_ROLE_PERMISSIONS` in `backend/src/services/permissions.ts` ships built-in bundles — OWNER, OPS_LEAD, SALES, STORE, WORKER, DRIVER. New tenants seed with these.

The `/settings/roles` UI lets admins:
- Clone a built-in role and tweak it.
- Create a brand-new role from scratch.
- Toggle individual permissions per role.

> [!warning]
> Editing a role's permission set affects every active session immediately on next bootstrap. There is no draft-and-apply — changes are live.

## Invitations

`backend/src/routes/invitations.ts`. Sends an email via `services/email.ts`.

```sql
invitations (
  id              TEXT PRIMARY KEY,
  organisation_id TEXT NOT NULL,
  email           TEXT NOT NULL,
  role_id         TEXT NOT NULL,
  token           TEXT NOT NULL UNIQUE,
  expires_at      TEXT NOT NULL,
  invited_by      TEXT NOT NULL,
  accepted_at     TEXT,
  created_at      TEXT NOT NULL
);
```

Lifecycle:

```
INVITED  -->  ACCEPTED  (token redeemed, user created or attached)
         -->  EXPIRED   (after 7 days; cleaned by cron)
         -->  REVOKED   (admin clicks revoke)
```

Acceptance hits `/api/auth/invite-accept` — public route, only the token authenticates the call.

## Audit log

`audit_events` is append-only. Every mutation route writes one row.

```sql
audit_events (
  id              TEXT PRIMARY KEY,
  organisation_id TEXT NOT NULL,
  actor_user_id   TEXT,
  action          TEXT NOT NULL,
  entity          TEXT NOT NULL,
  entity_id       TEXT,
  before_json     TEXT,
  after_json      TEXT,
  diff_sen        INTEGER,
  notes           TEXT,
  created_at      TEXT NOT NULL
);
```

### Coverage shipped

| Group     | Coverage                                                              |
| --------- | --------------------------------------------------------------------- |
| Group 1   | Sales order lifecycle: create, confirm, cancel, meta, revert, delete  |
| Group 2   | User, role, and invitation events                                     |
| Group 3   | Pricing changes (price_book cell, divan / leg / special-order edits)  |
| Group 4   | Production state changes: card start, complete, block; WO cancel      |
| Slice A/B | Customer and product master-data edits                                |

Future coverage on the [[Roadmap]] — currently pending: fabric / material edits, BOM edits, fleet, delivery.

### UI

`/settings/audit`:
- Filter by date range, actor, action, entity.
- Each row click → modal with before / after JSON diff.
- CSV export for compliance asks.

The audit log is a useful debugging aid. "Why did this SO's total drop by RM 200?" → filter by `entity_id = <so_id>` and scan the diffs.

## Permission catalogue (excerpt)

Full list in `backend/src/services/permissions.ts`. Examples:

```
auth.users.read         auth.users.write       auth.users.invite
sales_orders.read       sales_orders.write     sales_orders.confirm
production.read         production.write       production.print_cards
bom.read                bom.write
pricing.read            pricing.write
delivery.read           delivery.write         delivery.sign
settings.audit.read     settings.roles.read    settings.roles.write
```

### Wildcards

OWNER role has the wildcard `*` — bypasses every check including driver-only redirect logic.

## Organisation settings

`/settings/organisation` (OWNER only):
- Org name, registration number, address.
- Logo upload (R2).
- Invoice numbering scheme.
- Default tax rate (placeholder; tax math not yet wired).

## Files

- `backend/src/routes/users.ts`
- `backend/src/routes/invitations.ts`
- `backend/src/routes/settings.ts`
- `backend/src/services/permissions.ts`
- `backend/src/services/email.ts`
- `frontend/src/pages/settings/Users.tsx`
- `frontend/src/pages/settings/Roles.tsx`
- `frontend/src/pages/settings/Invitations.tsx`
- `frontend/src/pages/settings/Audit.tsx`

See also: [[Auth & ACL]] · [[Multi-Org Isolation]] · [[Roadmap]]
