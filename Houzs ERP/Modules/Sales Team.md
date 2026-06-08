---
tags:
  - houzs
  - module
  - sales
  - sales-team
updated: 2026-05-21
---

# Sales Team

> [!summary]
> Retail-rep org chart at `/sales-team`, **separate** from the workspace `/team`. `sales_reps` is independent of `users`; an optional `user_id` link covers reps who also have a workspace login. Boss runs ~43 retail reps across AKEMI / ZANOTTI / ERGOTEX / DUNLOPILLO / MY SOFA FACTORY / AKEMI C&C with a Director → Manager → Executive → Sales Person ladder. Most reps don't log into the system — they're people whose orders we record.

## Why not extend `users`?

Boss's words: *"don't merge the two."* A workspace user is a system identity; a sales rep is a commercial role. Conflating them would mean (a) every retail rep needs a login they'll never use, (b) terminating a rep would orphan their workspace identity, (c) the org-chart shape and the workspace-permission shape would fight each other. The optional 1:1 `sales_reps.user_id → users.id` (UNIQUE, nullable) covers the small overlap.

## Data model (mig 067 + 068)

```
sales_positions
├── id, slug, name, level (int: 10/15/20/25/30), sort_order, active

sales_commission_tiers
├── id, slug, name, rate (real %), active

sales_reps
├── id, code (UNIQUE, "SR-NNN")
├── name, phone, email
├── position_id     → sales_positions
├── upline_id       → sales_reps (nullable, ON DELETE SET NULL)
├── user_id         → users      (nullable, UNIQUE)
├── status          ('active' | 'inactive')
├── is_admin        (0/1) — module-scoped admin, NOT workspace admin
├── commission_rate (real %)         — override
├── commission_min_rate              — mig 068, floor for the per-rep tier table
├── commission_tier_id               → sales_commission_tiers (legacy default)
├── nric                              — mig 068
├── upline_secondary_id              — mig 068, dotted-line reporting
├── joined_on, notes, archived_at, archived_by

sales_rep_brands               (junction)
├── PRIMARY KEY (rep_id, brand)  — FK-by-name to project_brands.name

sales_rep_commission_tiers     (mig 068)
├── id, rep_id, threshold, rate
├── Per-rep override tier ladder; falls back to commission_rate when empty.

sales_team_activity            (audit log, mirrors project_activity)
├── id, rep_id, action, from_value, to_value, note, user_id, created_at
```

Positions seeded at mig 067 + mig 069: **Sales Director (10) · Manager (15) · Sales Executive (20) · Sales Person (25) · Sub-Executive (30)**. The 5-tier ladder grew the 3-tier mockup so the boss's 4-tier reality (Director → Manager → Executive → Sales Person) fits with Sub-Executive kept for backward compat.

## Permission keys (new)

| Key                  | Verb   | What it grants                                                              |
| -------------------- | ------ | --------------------------------------------------------------------------- |
| `sales_team.read`    | read   | View the org chart and rep detail. Default for any logged-in user.          |
| `sales_team.manage`  | manage | Full CRUD: register members, edit position / upline / brands, toggle admin, soft-delete. |

The per-rep `is_admin` flag is **separate** from the workspace `roles` system. It gates "can edit anyone in their subtree" inside the Sales Team module only. A user can be a workspace admin (`*`) without being a sales-team admin, and vice versa.

**Permission count** is now **43 keys** + `*`. (41 → 43: `sales_team.read`, `sales_team.manage`.)

## Backend routes (`backend/src/routes/sales-team.ts`)

| Method | Path                                        | Auth                                |
| ------ | ------------------------------------------- | ----------------------------------- |
| GET    | `/api/sales-team/reps`                      | `sales_team.read`                   |
| POST   | `/api/sales-team/reps`                      | `sales_team.manage` or subtree admin |
| GET    | `/api/sales-team/reps/:id`                  | `sales_team.read` (own subtree if not admin) |
| PATCH  | `/api/sales-team/reps/:id`                  | `sales_team.manage` or subtree admin |
| DELETE | `/api/sales-team/reps/:id`                  | `sales_team.manage` — soft delete   |
| PUT    | `/api/sales-team/reps/:id/admin`            | `sales_team.manage`                  |
| PUT    | `/api/sales-team/reps/:id/brands`           | `sales_team.manage` or subtree admin |
| PUT    | `/api/sales-team/reps/:id/commission-tiers` | `sales_team.manage`                  |
| GET    | `/api/sales-team/positions`                 | `sales_team.read`                   |
| GET / POST / PATCH / DELETE | `/api/sales-team/lookups/positions[/:id]` | `sales_team.manage` |
| GET / POST / PATCH / DELETE | `/api/sales-team/lookups/commission-tiers[/:id]` | `sales_team.manage` |
| GET    | `/api/sales-team/reps/:id/activity`         | `sales_team.read`                   |

### Code generator

`nextSalesRepCode(env)` in `services/salesTeam.ts` — mirrors `nextProjectCode`. Format `SR-NNN` zero-padded, scoped to all-time max so deletes don't free up codes.

### Cycle check

`wouldCreateUplineCycle(env, repId, proposedUplineId)` walks upward from the proposed upline and rejects with 400 if it reaches the rep being edited. Prevents a director→manager→director loop.

## Frontend

| Surface | File |
|---|---|
| Main page (List + Org Chart toggle) | `pages/SalesTeam.tsx` |
| Rep detail (Overview / Downline / Performance / Audit) | `pages/SalesTeamDetail.tsx` |
| Maintenance (Positions + Commission Tiers + Brand defaults) | `pages/SalesTeamMaintenance.tsx` |
| Sidebar entry | `components/Sidebar.tsx` — under **People** group, gated by `sales_team.read` |
| Edit modal (Profile & Brands + Commission tabs) | `components/SalesRepEditPanel.tsx` |
| Generic tree views | `components/HierarchyTree.tsx` (indented list) + `OrgChartView.tsx` (top-down cards) |

`HierarchyTree` + `OrgChartView` are deliberately **data-source-agnostic** — they take a flat list + `getParentId` callback so the workspace `/team` page can adopt the same renderer in a follow-up slice.

### Position pill colours (`pages/SalesTeam.tsx`)

| Level | Position       | Pill          |
|-------|----------------|---------------|
| 10    | Sales Director | `amber-100`   |
| 15    | Manager        | `rose-50`     |
| 20    | Sales Executive | `blue-50`    |
| 25    | Sales Person   | `emerald-50`  |
| 30    | Sub-Executive  | `purple-50`   |

## Test seed (mig 069)

27-rep test hierarchy spanning all six brands:

```
SR-101  Test Director              (admin · all 6 brands)
 ├─ SR-102 Test Manager 1          (AKEMI · ZANOTTI · ERGOTEX)
 │    ├─ SR-104..SR-106 Executives (one brand each)
 │    │     └─ 3 Sales Persons each (inherit exec's brand)
 └─ SR-103 Test Manager 2          (DUNLOPILLO · MY SOFA FACTORY · AKEMI C&C)
      ├─ SR-107..SR-109 Executives
      │     └─ 3 Sales Persons each
```

Idempotent — `DELETE FROM sales_reps WHERE code IN (...)` at the top of the migration wipes the prior placeholder set (mig 067's SR-001..SR-012 + this seed's SR-101..SR-127) so re-runs land cleanly.

## Plug-ins (downstream module touch-points)

| Where | Behaviour |
|---|---|
| `sales_entries.sales_rep_id` (mig 067) | New nullable FK so the `/sales` salesperson picker can point at a real rep. Legacy `sales_person_id` (→ users) stays for back-compat display. |
| Project create form | When a brand is selected, suggested PIC list defaults to reps assigned to that brand via `sales_rep_brands`. |
| Brand list source | `GET /api/projects/brands?full=1` — same source as Projects, no separate `sales_team_brands` table. |
| Audit feed | `sales_team_activity` mirrors `project_activity` shape — same renderer / cursor pattern. |

## Out of scope (intentional)

- **Commission calculation engine** — we capture `commission_rate`, per-rep tier ladders, and `commission_min_rate`. Actual payroll computation is downstream work.
- **Two-way AutoCount sync** — pull-only is sufficient. The new module is the source of truth; AutoCount stays free-text on legacy SO records.
- **Photo upload** — uses the existing initials-avatar fallback (`Avatar.tsx` handles missing `profile_pic_r2_key`).

See [[Auth & ACL#Sales Team permissions (mig 067)]] · [[Decisions#Sales Team is a separate table, not an extension of users]] · [[Architecture]].


## Auto-sync with [[Team & Org Chart|Team Members]] (2026-05-21)

The Sales Team roster is now derived from `users.department_id`. The
authoritative way to register a sales rep is via **Team → Members**
(set department to Sales). The Sales Team page's "Register Member"
button navigates straight to `/team?view=members`; the legacy
standalone-create flow on `POST /api/sales-team/reps` is unchanged
but de-emphasised.

### Three paths converge on the same end state

| Trigger | Effect |
|---|---|
| PATCH user → `department_id` = Sales | `syncSalesRepFromUser` creates or unarchives the linked `sales_reps` row |
| PATCH user → `department_id` != Sales | Same hook archives the rep row (FK-safe, keeps history) |
| First `GET /api/sales-team/reps` after deploy | `autoBackfillSalesReps` sweeps every Sales-department user with no rep row and runs the sync for each |

Both helpers live in `backend/src/services/salesTeam.ts`. `autoBackfillSalesReps`
is cheap when there's no drift — one `LEFT JOIN ... WHERE r.id IS NULL`;
only does writes when missing rows are found.

### Identity rules

- `sales_reps.user_id` is the **1:1** link (UNIQUE).
- Code is auto-generated via `nextSalesRepCode` (`SR-NNN`, sequence
  picks up after the highest existing code).
- Name + email seed from the user row at creation.
- Position / upline / brands / commission stay editable in the Sales
  Team page — auto-sync never overwrites them.
- An archive cycle (department flip out then back to Sales) preserves
  all sales attributes; the rep row is reused, not recreated.

### Activity trail

Every auto-action is logged to `sales_team_activity` with notes:

- "Auto-created from Team (department set to Sales)"
- "Auto-restored from Team (department set to Sales)"
- "Auto-archived from Team (department removed from Sales)"

### Disabled-user edge case

Currently the sync does NOT filter by `users.status` — a disabled user
in the Sales department still gets a rep row. If this turns out to be
wrong in practice, add `AND u.status = 'active'` to both the PATCH hook
and `autoBackfillSalesReps`.

---

## Demo seed removed (mig 079)

[backend/src/db/migrations/079_clean_sales_team_demo.sql](../../backend/src/db/migrations/079_clean_sales_team_demo.sql) deletes
the dev-phase placeholder reps that mig 067 (12 rows) and mig 069 (27
rows of test hierarchy) had seeded with `@example.my` emails.

Target filter: `email LIKE '%@example.my' OR code IN (SR-001..SR-012,
SR-101..SR-127)`. FK cascade clears `sales_rep_brands` and
`sales_team_activity`; `sales_entries.sales_rep_id ON DELETE SET NULL`
keeps historical sales rows intact (only the rep pointer nulls out).

Kept intentionally:

- `sales_positions` rows seeded by mig 069 (`manager`, `sales_person`)
  — real position taxonomy, not demo
- `sales_commission_tiers.standard_5` — same reasoning
- `users` table is untouched (no migration ever seeded demo users)

See [[Decisions#Demo seed data does NOT belong in numbered migrations]].
