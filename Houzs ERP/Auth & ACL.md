---
tags:
  - houzs
  - auth
  - security
updated: 2026-05-15
---

# Auth & ACL

> [!summary]
> Cookie sessions; permissions are flat strings (e.g. `projects.read`); roles bundle permissions; departments and managers add an orthogonal layer that scopes *which rows* a user can see.

## The three layers

```
┌──────────────────────────────────────────────────────────┐
│  Layer 1 · Permissions     →  CAN you do this verb?      │
│  Layer 2 · Scope (PIC)     →  WHICH rows can you see?    │
│  Layer 3 · Access level    →  full vs limited rendering  │
└──────────────────────────────────────────────────────────┘
```

### 1. Permissions (verbs)

Defined in `backend/src/services/permissions.ts`. Examples:

- `projects.read`, `projects.write`
- `sales.read`, `sales.write`, `sales.manage`
- `users.read`, `roles.read`
- `trips.read.all`, `trips.read.own` ← own-suffix is the driver pattern
- `*` ← root, granted to owners

The frontend mirrors this with `useAuth().can("projects.read")`. Routes are guarded server-side; the SPA hides nav items client-side as a UX nicety (`Guard` component in `App.tsx`).

### 2. Scope (PIC)

Some users have `scope_to_pic = 1` on their role. For them, the project list is filtered to:

```sql
COALESCE(p.pic_id, p.created_by) IN (self.id, self.manager_id)
```

That's a **one-hop** scope: you see your own projects + your direct manager's. See [[PIC Scoping]] for the rationale.

### 3. Access level

Per-project, the backend returns `_access: { level, is_pic, scoped }`:

- `level = "full"` → render everything (finance lines, etc.)
- `level = "limited"` → hide cost columns, lock certain edits

The SPA reads `_access` once per detail load and gates UI accordingly.

## AuthUser shape

```ts
interface AuthUser {
  id: number;
  email: string;
  name: string | null;
  role_id: number;
  role_name: string;
  department_id: number | null;
  manager_id: number | null;       // for PIC scope walk
  scope_to_pic: 0 | 1;              // role-level flag
  permissions: string[];
}
```

Loaded by `getUserBySession()` in `services/auth.ts`. Cached into the request context for the lifetime of the request.

## Role examples

| Role           | Key permissions                                   | Scoped? |
| -------------- | ------------------------------------------------- | :-----: |
| Owner          | `*`                                               |   no    |
| Admin          | most reads + writes, `users.write`, `roles.write` |   no    |
| Sales Person   | `projects.read/write`, `sales.read/write`         |   yes   |
| Driver         | `trips.read.own`                                  |   yes   |

> [!warning] Migration footgun
> Migration `042_sales_person_role.sql` uses `INSERT OR IGNORE`. If the role already exists, the seeded permissions are silently skipped. We've already corrected the live row by hand — if the role ever needs amending, write an explicit `UPDATE` migration.

## Cross-references

- [[PIC Scoping]] — the deep dive on the scope mechanic
- [[Team & Org Chart]] — where `manager_id` is set
- [[Decisions]] — why the org chart drives ACL instead of a separate ACL table


---

## Full permission catalogue

Source: `backend/src/services/permissions.ts`. Every key is `<resource>.<verb>`. The wildcard `*` overrides everything.

### Operational tabs

| Key                       | Verb   | What it grants                                                    |
| ------------------------- | ------ | ----------------------------------------------------------------- |
| `sales_orders.read`       | read   | View Sales Orders tab + dashboard                                 |
| `sales_orders.write`      | write  | Modify status / expiry / push to AutoCount                        |
| `delivery_orders.read`    | read   | View Delivery Orders tab + dashboard                              |
| `delivery_orders.write`   | write  | Modify scheduling fields                                          |
| `purchase_orders.read`    | read   | View Purchase Orders tab                                          |
| `purchase_orders.write`   | write  | Edit supplier dates / push to AutoCount                           |
| `service_cases.read`      | read   | View ASSR tab                                                     |
| `service_cases.write`     | write  | Create and update ASSR cases                                      |
| `service_cases.manage`    | manage | Triage, assign, schedule logistics for ASSR                       |
| `balance.read`            | read   | View Balance Collection                                           |
| `overdue.read`            | read   | View Overdue history                                              |
| `overdue.write`           | write  | Trigger overdue auto-extend job                                   |
| `logs.read`               | read   | View activity log                                                 |

### Trips & planner

| Key                | Verb   | What it grants                                            |
| ------------------ | ------ | --------------------------------------------------------- |
| `trips.read.own`   | read   | Driver: see trips assigned to me                          |
| `trips.read.all`   | read   | Dispatcher: see every trip                                |
| `trips.write`      | write  | Start/stop, mark stops, upload POD, send GPS pings        |
| `trips.manage`     | manage | Create, assign, cancel; edit any trip                     |
| `planner.run`      | manage | Generate and confirm trip proposals                       |

### Fleet

| Key             | Verb   | What it grants                                  |
| --------------- | ------ | ----------------------------------------------- |
| `fleet.read`    | read   | Drivers, helpers, lorries, compliance           |
| `fleet.manage`  | manage | Edit profiles, maintenance, incidents, salary   |
| `fleet.salary`  | read   | Driver/helper self-service salary view          |

### Projects

| Key                  | Verb   | What it grants                                          |
| -------------------- | ------ | ------------------------------------------------------- |
| `projects.read`      | read   | View tab + open detail pages                            |
| `projects.write`     | write  | Create/update projects, checklist items, finance        |
| `projects.approve`   | manage | Tick gated checklist items (e.g. 3D final approval)     |
| `projects.manage`    | manage | Archive, change stage, edit templates, backfill CSV     |

### Sales (rep-facing log)

| Key             | Verb   | What it grants                                                                |
| --------------- | ------ | ----------------------------------------------------------------------------- |
| `sales.read`    | read   | View Sales tab; scoped users see only their own entries                       |
| `sales.write`   | write  | Create + edit own draft entries, submit for review                            |
| `sales.manage`  | manage | Edit any entry, configure fields, void entries, push to AutoCount             |

### System

| Key                | Verb   | What it grants                                  |
| ------------------ | ------ | ----------------------------------------------- |
| `sync.run`         | write  | Trigger Sync / Sync All / Retry Errors          |
| `udf.manage`       | manage | Add or remove user-defined fields on tables     |
| `settings.manage`  | manage | Edit connection and sync configuration          |

### Team & roles

| Key             | Verb   | What it grants                              |
| --------------- | ------ | ------------------------------------------- |
| `users.read`    | read   | See team members + pending invitations      |
| `users.manage`  | manage | Invite, change role, disable, remove        |
| `roles.read`    | read   | See list of roles + their permissions       |
| `roles.manage`  | manage | Create, edit, delete custom roles           |

**Total: 36 keys** + the `*` wildcard.

## Real `AuthUser` shape

From `backend/src/services/auth.ts`, loaded by `getUserBySession()`:

```ts
interface AuthUser {
  id: number;
  email: string;
  name: string | null;
  role_id: number;
  role_name: string;
  department_id: number | null;
  manager_id: number | null;
  scope_to_pic: 0 | 1;
  permissions: string[];
}
```

## Real Sales Person seed (`042_sales_person_role.sql`)

```sql
INSERT OR IGNORE INTO roles (name, description, permissions, is_system, scope_to_pic)
VALUES (
  'Sales Person',
  'Field sales rep. Logs their own sales and sees only projects where
   they or their manager is the PIC...',
  '["sales.read","sales.write","projects.read"]',
  0,
  1
);
```

`projects.write` was added by hand on prod after the migration ran — without it, sales reps couldn't post chat or tick checklist boxes. This is the [[Decisions|migration footgun]] this whole vault keeps coming back to.


---

## Sales hierarchy permissions (mig 047)

The catalogue grew two narrower verbs split out of `projects.write` so a Sales Director can chat + tick checklist on assigned projects without inheriting the configuration keys.

| Key                           | Verb   | What it grants                                                              |
| ----------------------------- | ------ | --------------------------------------------------------------------------- |
| `projects.chat`               | write  | Post messages and mark notifications read on projects you can see           |
| `projects.checklist.tick`     | write  | Flip the status of (non-gated) checklist items, without editing project config |

**New middleware** `requireAnyPermission(perms[])` in `backend/src/middleware/auth.ts` lets a route accept any of a set of keys — used on `POST /:id/notes`, `POST /checklist/:itemId/status`, `POST /checklist/:itemId/review`. Per-item `required_perm` (e.g. `projects.approve`) still gates approval-style actions on top of the broader gate.

**Permission count** is now **38 keys** + `*`.

**New seeded role:** **Sales Director** — `["projects.read","projects.chat","projects.checklist.tick","sales.read","sales.write"]`, `is_system = 0`, `scope_to_pic = 1`. Sales Person was widened with `projects.chat` in the same migration.

## System role state (mig 046)

Migration `046_unlock_system_roles.sql` flipped `is_system = 0` on every seeded role except Owner and the new IT Admin. The route-level lock in `routes/roles.ts` is unchanged; only Owner / IT Admin still refuse PATCH/DELETE.

| Role           | `is_system` | Notes                                                |
| -------------- | :---------: | ---------------------------------------------------- |
| Owner          |      1      | Full access (`*`)                                    |
| IT Admin       |      1      | Engineering account, full access (`*`), seeded by 046 |
| All others     |      0      | Editable in the Roles UI                             |

## Brand scope on AuthUser (mig 048 → 049)

`AuthUser` gained two fields and a UNION-derived brand allow-list:

```ts
interface AuthUser {
  // …
  manager_id: number | null;
  scope_to_pic: boolean;
  department_id: number | null;          // from users.department_id
  brand_scope: string[] | null;          // null when role isn't scoped
}
```

**Source:** `services/auth.ts::hydrateAuthUser` runs `SELECT brand FROM user_brands WHERE user_id IN (self.id, manager_id)` and dedups. Empty array means the user is scoped but neither they nor their manager carries a brand — they see zero projects.

**Why UNION:** mirrors the `pic_ids` one-hop rule. Lets a director set brands once and have direct reports inherit; reps can still hold extra brands directly for specialisation.

**Was briefly dept-scoped in mig 048** (`department_brands(department_id, brand)`) — superseded by `user_brands` in mig 049 for the same session, no production data loss.

## `requireAnyPermission` shape

```ts
export function requireAnyPermission(perms: string[]): MiddlewareHandler<{ Bindings: Env }> {
  return async (c, next) => {
    const user = c.get("user");
    if (!user) return c.json({ error: "Unauthorized" }, 401);
    if (!perms.some((p) => hasPermission(user.permissions, p))) {
      return c.json({ error: `Forbidden: requires one of ${perms.join(", ")}` }, 403);
    }
    await next();
  };
}
```

`hasPermission` short-circuits on `*`, so admins (Owner / IT Admin) bypass every gate.

## Sales Director seed (`047_sales_hierarchy_roles.sql`)

```sql
INSERT OR IGNORE INTO roles (name, description, permissions, is_system, scope_to_pic)
VALUES (
  'Sales Director',
  'Sales PIC. Owns projects assigned to them as PIC: can chat, tick checklist
   items, and log sales entries. Cannot edit project configuration, finance,
   or archive. Their direct reports inherit visibility of any project they PIC.',
  '["projects.read","projects.chat","projects.checklist.tick","sales.read","sales.write"]',
  0,
  1
);

UPDATE roles
   SET permissions = json_insert(permissions, '$[#]', 'projects.chat')
 WHERE name = 'Sales Person'
   AND json_type(permissions) = 'array'
   AND NOT EXISTS (
     SELECT 1 FROM json_each(roles.permissions) WHERE json_each.value = 'projects.chat'
   );
```

`json_insert` widens existing rows without rewriting, so admin tweaks survive.

See [[PIC Scoping#Brand scope (mig 049)]] for the SQL filter shape, and [[Decisions#Sales hierarchy — split chat / checklist tick out of projects.write]] for the rationale.


---

## Engagement endpoints — open by design

The `/api/gamify/*` endpoints are an exception to the "every route gates a permission" rule. Per [[Decisions#No permission gates on user-facing gamification]]:

| Surface                                         | Gate                                  |
| ----------------------------------------------- | ------------------------------------- |
| `GET /api/gamify/me`                            | `requireAuth` only                    |
| `GET /api/gamify/leaderboard`                   | `requireAuth` only                    |
| `GET /api/gamify/transactions`                  | `requireAuth` only                    |
| `GET /api/gamify/streak`                        | `requireAuth` only                    |
| `POST /api/gamify/gift`                         | `requireAuth` only                    |
| `GET /api/gamify/recipients`                    | `requireAuth` only                    |
| `GET /api/gamify/departments`                   | `requireAuth` only                    |
| `GET /api/gamify/settings`                      | `requireAuth` only (read-open)        |
| `PATCH /api/gamify/settings`                    | `hasPermission(user.permissions, "*")`|
| `POST /api/gamify/admin/adjust`                 | `hasPermission(user.permissions, "*")`|
| `POST /api/gamify/admin/recompute-streaks`      | `hasPermission(user.permissions, "*")`|
| `POST /api/gamify/admin/reset-gifting`          | `hasPermission(user.permissions, "*")`|
| `POST /api/gamify/admin/refresh-leaderboards`   | `hasPermission(user.permissions, "*")`|

There are **no `gamify.*` keys** in the catalogue. The original plan had `gamify.read` / `gamify.send` / `gamify.admin` but they were dropped — admin gating now reuses the `*` wildcard already held by Owner and IT Admin.

**Permission count is unchanged at 38 keys** (mig 047's two narrower `projects.chat` / `projects.checklist.tick` keys remain the latest additions).

## `AuthUser` shape — engagement extension (mig 055)

Three new fields hydrated by `services/auth.ts::getUserBySession`:

```ts
interface AuthUser {
  // ...existing fields...
  points_balance?: number;     // earned, accumulating
  gifting_balance?: number;    // monthly allowance
  current_streak?: number;     // consecutive qualified weeks
}
```

All three default to `0` when a row is missing them (which happens during migration windows). Read-only on the auth user — only `services/points.ts` writes them, always within a transaction that also appends to `point_transactions`.


---

## Petty cash permissions (mig 060)

The catalogue grew three petty-cash keys for the new Finance module:

| Key                  | Verb   | What it grants                                                              |
| -------------------- | ------ | --------------------------------------------------------------------------- |
| `petty_cash.read`    | read   | View the ledger and balance card. List + detail endpoints.                  |
| `petty_cash.post`    | write  | Create new in / out entries. Edit own entry within a 24 h grace window.     |
| `petty_cash.manage`  | manage | Edit any entry past the grace window. Soft-archive entries. Manage receipts on others' entries. |

`hasPermission(*)` (Owner / IT Admin) bypasses every gate as usual.

**Permission count** is now **41 keys** + `*`. (38 → 41: `petty_cash.read`, `petty_cash.post`, `petty_cash.manage`.)

**Why three keys, not one:**
- **Read** is wide — finance reviewers and managers need visibility into operational spend without write access.
- **Post** is narrower — only people who actually handle the float should be able to log entries. The 24 h grace window for self-edits is in `routes/pettyCash.ts` directly (`occurred_on >= datetime('now','-1 day')` AND `posted_by = self.id`), not the permission system.
- **Manage** is the audit-correction power. Past the grace window, fixes need a manager so the ledger doesn't drift quietly.

No catalogue entries for the Houzs Points engagement surface — those endpoints stay open per [[Decisions#No permission gates on user-facing gamification]]. Petty cash is in a different category: it's actual money, so the gate is real.

See [[Modules/Petty Cash]].


---

## Permission lookups via Set (2026-05-04)

> [!summary]
> Both ends of the wire hydrate the user's permission list into a `Set<string>` once per session. `can(perm)` / `requirePermission(perm)` are O(1) Set lookups instead of O(N) array scans.

### Frontend (`auth/AuthContext.tsx`)

`AuthProvider` builds `permSet = useMemo(() => new Set(state.user?.permissions ?? []), [state.user?.permissions])` and exposes three checks on the context value:

| API               | Shape                                      | Notes                                                     |
| ----------------- | ------------------------------------------ | --------------------------------------------------------- |
| `can(perm)`       | `(perm: string) => boolean`                | `permSet.has("*") || permSet.has(perm)` — replaces array `.includes()` chain |
| `canAny(perms)`   | `(perms: readonly string[]) => boolean`    | Short-circuit Set.has loop. Replaces inline `can(a) || can(b) || …` chains |
| `canAll(perms)`   | `(perms: readonly string[]) => boolean`    | Every-key Set.has loop                                    |

The provider's `value` object is now `useMemo`-wrapped — every `useAuth()` consumer used to re-render whenever `AuthProvider`'s status poll fired because the value was a fresh object literal each render.

### Backend (`services/auth.ts`)

`AuthUser` gained `permissions_set: Set<string>` alongside the existing `permissions: string[]`. Hydrated once per session lookup in `hydrateAuthUser()`. The wire shape (returned by `GET /api/auth/me`) keeps emitting `permissions: string[]` only — the Set is a runtime mirror, not part of the contract.

`services/permissions.ts::hasPermission` now accepts `ReadonlyArray<string> | ReadonlySet<string>`:

```ts
if (Array.isArray(granted)) {
  return granted.includes("*") || granted.includes(required);
}
const set = granted as ReadonlySet<string>;
return set.has("*") || set.has(required);
```

`middleware/auth.ts::requirePermission` and `requireAnyPermission` read `user.permissions_set ?? user.permissions` so test fixtures that build a fake `AuthUser` without going through `hydrateAuthUser` still work via the array fallback.

### `<Gate>` primitive (frontend)

`components/Gate.tsx` — opt-in declarative wrapper:

```tsx
<Gate perm="projects.write">…</Gate>
<Gate anyPerm={["projects.write", "projects.chat"]}>…</Gate>
<Gate allPerm={["users.manage", "roles.manage"]} fallback={<NotAuthorised />}>…</Gate>
```

Voluntary adoption — existing `{can("X") && <Foo />}` patterns continue to work.

See [[Decisions#Permission lookups via Set, not array]].


---

## Per-page access model (mig 073)

A parallel auth layer that gates the SPA at the **page** level rather
than the permission-verb level. Each (role, page) pairing carries one
of three levels — `none` / `partial` / `full` — and that's the source
of truth the frontend reads to decide which routes / nav items / sub-
tabs render.

### Schema

```sql
-- 073_role_page_access.sql
CREATE TABLE role_page_access (
  role_id    INTEGER NOT NULL REFERENCES roles(id) ON DELETE CASCADE,
  page_key   TEXT    NOT NULL,
  level      TEXT    NOT NULL CHECK (level IN ('none','partial','full')),
  created_at TEXT    DEFAULT (datetime('now')),
  updated_at TEXT    DEFAULT (datetime('now')),
  PRIMARY KEY (role_id, page_key)
);
CREATE INDEX idx_role_page_access_role ON role_page_access(role_id);
```

### Catalogue + cascade

[`backend/src/services/pageAccess.ts`](backend/src/services/pageAccess.ts)
exports `PAGES[]` — a flat list with optional `parent` field so
sub-pages cascade from a parent. Today's parents:

| Parent | Sub-pages |
|---|---|
| `projects` | `projects.list`, `projects.calendar`, `projects.finances`, `projects.maintenance` |
| `team` | `team.members`, `team.roles`, `team.org_chart`, `team.departments` |
| `logistics` | `logistics.trips`, `logistics.fleet` |
| `service_cases` | `service_cases.cases`, `.by_creditor`, `.metrics`, `.pnl`, `.settings` |
| `orders` | `orders.sales_orders`, `.balance`, `.overdue`, `.pnl` |

Cascade rule applied at hydration time in
[`loadPageAccessForRole`](backend/src/services/pageAccess.ts):

- Parent `full`  → all sub-pages forced full
- Parent `none`  → all sub-pages forced none
- Parent `partial` → each sub-page uses its own row (or backfill)

### `requirePageAccess` middleware

Lives in [`backend/src/middleware/auth.ts`](backend/src/middleware/auth.ts).
Parallel to `requirePermission` — does not replace it. `*` wildcard
short-circuits to full. Stores the resolved level in `c.var.access_level`
so handlers can branch on it without re-checking.

```ts
app.get("/entries", requirePageAccess("sales"), async (c) => {
  const level = c.get("access_level"); // 'partial' | 'full'
  if (level === "partial") { /* own-only scope */ }
});

app.post("/entries/:id/push",
  requirePageAccess("sales", "full"),
  handler); // full required
```

### Sales pilot

`backend/src/routes/sales.ts` migrated all nine gates to
`requirePageAccess`. Other modules stay on legacy `requirePermission`
keys until each is migrated route-by-route. Most of `routes/projects.ts`
read endpoints are also migrated (per sub-page: `projects.list` /
`projects.calendar` / `projects.finances`); writes stay on the legacy
`projects.write` / `projects.manage` keys for now.

### Admin UI — Roles editor "Page access" section

[`frontend/src/pages/Roles.tsx`](frontend/src/pages/Roles.tsx) renders
a hierarchical matrix in the role-edit panel. Top-level pages get a
`None / Partial / Full` radio set. When parent is partial, child rows
become editable; parent `full` / `none` disables child radios with an
"inherits X from parent" badge.

### Backfill

`backend/scripts/backfill-role-page-access.mjs` — one-shot translation
from each role's existing `permissions` JSON into the matrix. Mirror
of the catalogue's backfill rules. Idempotent.

### Frontend pieces

| File | Role |
|---|---|
| `frontend/src/types.ts` | `AccessLevel`, `PageDef`, `RolePageAccess` types |
| `frontend/src/auth/AuthContext.tsx` | `pageAccess(page)` on context |
| `frontend/src/auth/PageGuard.tsx` | `<PageGuard page="..." minLevel="...">` route guard + `usePageAccess` hook |
| `frontend/src/components/Sidebar.tsx` | `NavTab.pageAccess` / `pageAccessFull` fields drive nav visibility |

### Permission count

Catalogue: **52 keys** + `*` wildcard (added `sales_team.read` /
`sales_team.manage`). Page-access matrix has **13 top-level keys + 19
sub-pages = 32 page entries** per role.



---

## ASSR v3.1 — supplier portal middleware + alert email purposes

### Supplier portal token-auth (mig 078)

Mirror of the customer portal pattern (see [[Modules/ASSR#v3.1 — Customer + Supplier portals]]). New middleware `backend/src/middleware/supplierTrack.ts` resolves a bearer token to a (case, creditor_code) scope and stores it in `c.var.supplierScope`. Mounted on `/api/supplier-portal/*` BEFORE the global `auth` middleware so the supplier portal stays unauthenticated-by-design but token-scoped.

Identical security guarantees to `caseTrack`:
- Token = scope; one token grants access to one case only
- No `DASHBOARD_API_KEY` override — service keys cannot grant portal access
- Tokens are revocable via `revoked_at`; expiry via `expires_at` (30-day default)

### Email purposes — five new ASSR alert types (mig 076)

`EmailPurpose` union in `services/email.ts` gained:

| Purpose | Toggle key | Fires when |
|---|---|---|
| `assr_alert_stage_entered` | `email.assr_alert_stage_entered` | (reserved — no email today) |
| `assr_alert_half_time` | `email.assr_alert_half_time` | elapsed_pct ≥ 50% |
| `assr_alert_approaching_breach` | `email.assr_alert_approaching_breach` | elapsed_pct ≥ 80% |
| `assr_alert_breach` | `email.assr_alert_breach` | elapsed_pct ≥ 100% |
| `assr_daily_digest` | `email.assr_daily_digest` | 02:00 UTC daily cron |

Each has its own toggle key in `system_settings` so admins can mute one tier without disabling the others. `email.enabled` master kill-switch still applies.

**No new permission keys** — alerts ride on the existing `service_cases.read` / `.write` / `.manage` model. Permission catalogue total still at **52 keys** + `*` wildcard.
