---
tags:
  - houzs
  - module
  - team
  - org
updated: 2026-05-15
---

# Team & Org Chart

> [!summary]
> One page, four tabs: Members, Roles, Departments, Org Chart. The org chart is a visual tree map with drag-to-assign; it's the source of truth for [[PIC Scoping]] (manager_id) but stays orthogonal to roles and departments.

## Why one page

The pieces that govern *who-can-do-what* are tightly coupled:

- **Roles** carry permissions
- **Departments** are organisational filing
- **Manager** drives row-level scope
- **Members** are the actual people

Splitting them across pages buried the relationship. Putting them in tabs on `/team` makes the connections legible.

## Tabs

### Members

Standard CRUD: name, email, role, department, manager. The manager picker uses a typeahead and rejects cycles client-side; server still enforces in `users.ts` with an `isDescendantOf`-style walk.

### Roles

Permissions are a checkbox grid. The `scope_to_pic` flag lives here too — toggling it is what turns a role into a [[PIC Scoping|scoped]] one.

### Departments

First-class concept added in migration `040_departments.sql`. Each department gets a name + hex colour (normalised server-side). Members reference `department_id` as a nullable FK.

> [!note] Why orthogonal to roles
> A "Sales Person" (role) can sit in a "Field Sales" or "Account Management" department. Filtering, reporting, and assignment use the department; permissions stay role-driven.

### Org chart

Visual tree, not a list. Implemented as `OrgTreeNode` recursing into `OrgCard` children. Features:

- **Drag a card onto another** → reassigns `manager_id`
- **Drop on the top-level zone** → clears `manager_id`
- **Click a card** → opens edit panel
- **Cycle prevention** → `isDescendantOf(target, dragged)` blocks the drop client-side; backend re-checks

The chart depth is currently limited by the **one-hop** scope walk. If the org grows past two levels, the ACL needs a recursive CTE — see [[Roadmap]].

## Migrations involved

| Migration                          | What it added                              |
| ---------------------------------- | ------------------------------------------ |
| `039_org_hierarchy_and_pic.sql`    | `users.manager_id`, `roles.scope_to_pic`   |
| `040_departments.sql`              | `departments` table + `users.department_id`|
| `043_backfill_project_pic.sql`     | `pic_id = created_by` for legacy projects  |

## See also

- [[PIC Scoping]] — the ACL that this chart drives
- [[Auth & ACL]] — how permissions and scope compose
- [[Decisions#Org chart drives ACL]]


---

## Concrete reference

### `departments` schema (`040_departments.sql`)

```sql
CREATE TABLE departments (
  id          INTEGER PRIMARY KEY AUTOINCREMENT,
  name        TEXT NOT NULL UNIQUE,
  description TEXT,
  color       TEXT NOT NULL DEFAULT '64748b',   -- 6-char hex, no '#'
  sort_order  INTEGER NOT NULL DEFAULT 0,
  created_at  TEXT DEFAULT (datetime('now'))
);

ALTER TABLE users ADD COLUMN department_id INTEGER
  REFERENCES departments(id) ON DELETE SET NULL;
CREATE INDEX idx_users_department ON users(department_id);
```

Department colour is rendered as:
- A stripe on the [[Architecture|org card]]
- A chip on the member row

### `users` columns relevant to this page

```
id · email · name · role_id · department_id · manager_id · is_disabled
```

`manager_id` is a self-referential FK with `ON DELETE SET NULL` — deleting a manager doesn't cascade-delete reports.

### Cycle prevention

Server side, in `routes/users.ts`:

```ts
// Walk up the proposed manager chain. If we hit the user being edited,
// the assignment would create a cycle.
const mgrRow: { manager_id: number | null } | null = await env.DB
  .prepare(`SELECT manager_id FROM users WHERE id = ?`)
  .bind(proposedManagerId)
  .first();
```

Frontend (`pages/Team.tsx::isDescendantOf`) does the same check before allowing the drop, so the user gets a snappy reject without a round trip.

### The "Sales Person" preset (`042_sales_person_role.sql`)

```sql
INSERT OR IGNORE INTO roles (name, description, permissions, is_system, scope_to_pic)
VALUES (
  'Sales Person',
  'Field sales rep. Logs their own sales and sees only projects where
   they or their manager is the PIC. Finance, logistics, linked trips
   and payment panels stay hidden for them on project pages.',
  '["sales.read","sales.write","projects.read"]',
  0,                                   -- is_system: false (admin can edit)
  1                                    -- scope_to_pic: true
);
```

Note `is_system = 0`. An admin can edit the permissions array on this row from the Roles tab; the migration won't fight back.

### Frontend entry point

`frontend/src/pages/Team.tsx` is 1,423 LOC and hosts:

- `MembersTab` — table with role + department + manager pickers
- `RolesTab` — permission grid + `scope_to_pic` toggle
- `DepartmentsTab` — name + colour swatch + sort_order
- `OrgChartTab` — `OrgTreeNode` + `OrgCard` recursion + `TopLevelDropZone`

The drag handler walks `dataTransfer` for the user id, runs `isDescendantOf` to reject cycles, then PATCHes `users/:id` with `{ manager_id: targetId }`.

### Open questions

- Should the org chart support multi-parent (matrix orgs)? Currently single-manager only — matches reality today.
- Should department membership be plural? Currently single — same answer.

If both stay no, no schema change needed. If either turns yes, both need a join table (`user_departments`, `user_managers`).


---

## Brand-on-person rework (mig 049)

The Members tab grew a per-user brand allow-list editor and the Org Chart tab grew a department filter + brand chips. The dept-level brand-list from the brief mig 048 era is gone.

### Member row Brand button

Each row in MembersTab now has a `<Tag>` icon button (right cluster, between role/dept selects and the disable/remove buttons). Click → `UserBrandsPanel` side panel:

- Pulls canonical brand list from `GET /api/projects/brands?names_only=1`
- Pulls current allow-list from `GET /api/users/:id/brands`
- Toggle chips, save via `PUT /api/users/:id/brands` (replace-set, body `{ brands: string[] }`)
- Backend silent-drops unknown brands (validates against `project_brands.name`)
- Empty-list save explicitly clears the allow-list (scoped users in this row's role then see nothing until brands are added back)

Reuses the same chip-toggle UX as the Roles editor permission picker.

### OrgChart department filter

`OrgChartTab` gained a URL-backed `?dept=<id>` filter. Pill row of departments above the tree:

- "All" pill defaults; one per active department with the dept's hex colour
- Per-pill member-count badge
- Selecting a dept narrows `users` to that dept's members; `manager_id` references that fall outside the filtered set re-root the tree so the lineup is visible end-to-end without orphans
- URL change is `replace`, not `push`, so back-button doesn't bounce through every filter click

### OrgCard brand chips

Each card now renders the user's brand allow-list (from the augmented `/api/users` payload) as small mono-uppercase chips below the role + dept pills:

```tsx
{user.brands && user.brands.length > 0 && (
  <div title={`Brand allow-list: ${user.brands.join(", ")}`}>
    {user.brands.map((b) => (
      <span key={b} className="rounded bg-bg px-1 py-px font-mono text-[8.5px] uppercase">{b}</span>
    ))}
  </div>
)}
```

### `GET /api/users` augmented

The list endpoint now joins brands per row in one round-trip:

```sql
(SELECT GROUP_CONCAT(ub.brand, X'1f')
   FROM user_brands ub
  WHERE ub.user_id = u.id) AS brands_concat
```

Unit-separator `X'1f'` (US) is used so multi-word brands (e.g. `MY SOFA FACTORY`) split unambiguously client-side. The `?brand=<x>` filter param now uses an `EXISTS` against `user_brands` instead of the old dept-level join.

### `TeamMember` shape

```ts
interface TeamMember {
  id: number;
  email: string;
  name: string | null;
  // … existing fields …
  department_id: number | null;
  department_name: string | null;
  department_color: string | null;
  brands: string[];                 // NEW — from user_brands
  // …
}
```

### Migrations involved (refreshed)

| Migration                          | What it added / changed                              |
| ---------------------------------- | ---------------------------------------------------- |
| `046_unlock_system_roles.sql`      | Flipped `is_system = 0` on every role except Owner; seeded IT Admin with `["*"]` |
| `047_sales_hierarchy_roles.sql`    | Sales Director role; widened Sales Person with `projects.chat`     |
| `048_department_brands.sql`        | (Reverted) — dept-scoped brand list, briefly live    |
| `049_user_brands.sql`              | `user_brands(user_id, brand)` — current source of truth |

See [[PIC Scoping#Brand scope (mig 049)]] for the AND-filter shape and [[Auth & ACL#Brand scope on AuthUser (mig 048 → 049)]] for the AuthUser flow.


---

## Hard-delete vs Disable (2026-05-15)

Two distinct destructive actions on the Members table:

| Button | API | Effect |
|---|---|---|
| Disable / Enable (UserX / UserCheck icon) | `PATCH /api/users/:id { status: "disabled" }` | Soft. `status` flag flipped; sessions revoked; row preserved for FK refs. Reversible by clicking Enable. |
| Trash (red icon) | `DELETE /api/users/:id?hard=1` | Hard. Wipes sessions + invitations + audit (project_activity, project_reads) + engagement (point_transactions, user_streak_weeks, award_redemptions), then `DELETE FROM users`. Irreversible. |

The hard-delete path catches FK constraint failures and returns a
400 with a message naming what blocks the delete (trips / sales
entries / etc.). Admin uses Disable for users with real activity.

Backend at
[`backend/src/routes/users.ts::DELETE /:id`](backend/src/routes/users.ts).
Frontend `removeUser()` in
[`frontend/src/pages/Team.tsx`](frontend/src/pages/Team.tsx) sends
`?hard=1` with a stronger confirm copy.

The catch: `?hard=1` also triggers the hard path for never-joined
invitees (same as before — the legacy "if status==='invited'" rule
is unchanged).
