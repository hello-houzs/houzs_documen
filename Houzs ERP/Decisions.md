---
tags:
  - houzs
  - decisions
  - adr
updated: 2026-06-08
---

# Decisions

> [!summary]
> Architecture Decision Records — the trade-offs as they were understood at the time. Each entry is short on purpose: the *why* matters more than the prose.

---

## Polling vs WebSocket

**Decision:** Polling. 30 s for the bell, 3 s for project chat.

**Why:**
- ~10 concurrent users; latency is already imperceptible
- Cloudflare Workers' zero-idle pricing makes polling near-free
- WebSockets need Durable Objects, reconnect logic, and per-project instance management
- Browser push covers the "tab in background" gap without sockets

**Reverse trigger:** ~100 concurrent users *or* a feature that needs sub-second multi-user state.

See [[Polling Strategy]].

---

## Org chart drives ACL

**Decision:** Reporting hierarchy (`users.manager_id`) is the source of truth for project scope. No separate ACL table.

**Why:**
- Adding a sales rep is one form (Team page); they automatically get scoped access
- Reorgs are common; an ACL table would drift
- Permissions stay role-driven; *which rows* stays org-driven — orthogonal concerns

**Cost:** One-hop only (see [[PIC Scoping]]). Recursive walks need either a CTE or a denormalised path.

---

## Suppliers vs PO Creditors

**Decision:** Local Suppliers = ASSR/3PL only. Never FK-link to AutoCount PO creditors.

**Why:**
- AutoCount is the system of record for AP creditors
- Operational suppliers (3PL forwarders, service repair vendors) don't belong in AP
- Linking caused write-back conflicts during AutoCount syncs

**Migration evidence:** `/suppliers` and `/creditors` legacy URLs redirect to `/po?view=creditors`; the local suppliers concept was dropped in Phase 3.

---

## Calendar bridging

**Decision:** Per-cell flat grid + `-7px` margin to bridge multi-day projects, with **per-week** lane-packing.

**Why this and not "one bar across the row":**
- A multi-week project on a single bar broke when a week boundary fell mid-project
- The visual restructure into nested week rows was rejected for cluttering the cell layout
- `-7px` keeps the original 42-cell grid intact and visually merges adjacent days

**Trade-off:** Lane-packing must run per week, which means a 10-day project can switch lanes between weeks. Acceptable; nothing else looked right.

---

## Top navbar on desktop, sidebar holds chrome on mobile

**Decision:** Search, bell, profile, breadcrumb, presence move to a sticky top navbar on `lg+`. The sidebar's copies of those are wrapped in `lg:hidden`.

**Why:**
- Desktop users navigate by breadcrumb + search; the sidebar is mostly nav
- Mobile already has a reduced top bar; cramming a navbar in too is overload
- One set of components renders in both places — `direction` and `align` props on `NotificationBell` keep the popover sane in either spot

**Bug found during rollout:** Bell popover hard-coded `bottom-full left-0`, which sits off-screen in the navbar. Added `direction` (`up`/`down`) and `align` (`start`/`end`) props.

---

## No emoji

**Decision:** No emoji in any user-visible text or documentation.

**Why:** User preference, expressed unambiguously. Removed sparkle from the bell empty state and wave from the chat empty state on the same turn.

> [!important] Carry-over rule
> When generating placeholders, empty states, or status copy, lean on type and microcopy — not emoji. This applies to commits, PR titles, and dev tooling too.

---

## See also

[[00 Home]] · [[Roadmap]] · [[Auth & ACL]]


---

## Migration discipline

**Decision:** Migrations are immutable once committed. Number them, name them, never edit after deploy.

**Why:**
- D1 has no automatic migration tracking that would re-run an edited file
- Live databases drift if "fix the migration" becomes the playbook
- Wrong migrations get a *new* migration that corrects them — `043_backfill_project_pic.sql` is an example: it re-applied state that earlier rows missed

**Receipts:**
- 45 migrations in the tree (`000_init.sql` … `045_project_reads.sql`)
- Two corrections of prior migrations: `010_assr_redesign_fix.sql` (typo fix), `043_backfill_project_pic.sql` (data backfill)

---

## Full-table rebuild for SQLite CHECK drops

**Decision:** When a CHECK constraint needs removing, do the rebuild dance: new table → INSERT SELECT → drop old → rename. Carry every column and every index through.

**Why:**
- SQLite has no `ALTER TABLE DROP CONSTRAINT`
- The pattern is documented in SQLite's official migration guide
- Done twice now: `036_drop_legacy_suppliers.sql` (drop FK) and `044_brand_config.sql` (drop CHECK enum)

**Cost:** Each rebuild is ~80 lines of SQL. Worth it; alternatives are worse.

---

## `is_system` flag on roles

**Decision:** Seed the Sales Person role with `is_system = 0`, not `1`.

**Why:** Admins need to be able to amend it from the Roles tab. The footgun in `042_sales_person_role.sql`'s `INSERT OR IGNORE` already proved that the migration won't reseed; admin edits must be the recovery path.

---

## `_access` envelope vs separate endpoint

**Decision:** Bundle access tier into the project detail response (`_access: { level, is_pic, scoped }`) rather than expose a separate `/projects/:id/access` endpoint.

**Why:**
- Single round-trip on detail load
- The frontend reads `_access` *once* and gates whole panels — finance, payment, stock transfers
- A separate endpoint risks UI flashing the full layout briefly before downgrading

---

## Polling SQL is duplicated, on purpose (for now)

**Decision:** Don't extract `COALESCE(p.pic_id, p.created_by) IN (...)` into a service helper yet.

**Why:**
- Bind ordering is fiddly — every consumer has different surrounding clauses
- Two of the five sites compose it with `unread`, `since`, `archived`, etc., in a specific order
- A helper that returns `{ where, binds }` is on the [[Roadmap]]; until it's actually written and tested, leaving five copies is cheaper than maintaining a half-baked abstraction

When the helper lands, it'll have a focused unit test; the existing copies become test cases.


---

## Calendar bars — full revert to span layout

**Decision:** The per-cell pill + `-7px` bridging-margin approach was rejected and replaced (again) with **per-week absolutely-positioned span bars**.

**Why:**
- The bridging-margin trick still showed seams at the cell border under some zoom levels and broke when the project name had to render only in the start cell (later cells used `invisible` placeholders, which broke right-truncate).
- The current approach renders one labelled pill per week segment, so the project name is visible inside the bar end-to-end.
- `MAX_LANES` raised from 2 → 3 because real bars handle the extra lane gracefully without the per-cell visual coupling.

**Cost:** Calendar grid is now 6 week-row grids instead of one flat 42-cell grid. Cell content reserves vertical space for the overlay (`MAX_LANES * LANE_TOTAL`).

This supersedes the earlier "Calendar bridging" entry above; that ADR is left in place as historical record.

---

## Issue / Resolution split on ASSR detail

**Decision:** Combined "Issue & Resolution" `PanelSection` is split into two: **Issue** (Complaint, Issue Category, Priority — set at intake) and **Resolution** (Resolution Method, Creditor, PO No — filled as the case progresses).

**Why:**
- Mirror the user's mental model of the case lifecycle.
- Issue Category is now captured at intake (added to the create form); putting it next to Complaint on the detail page reinforces the "this is what the customer reported" framing.
- Resolution becomes a separate visual zone that fills out post-triage.

**Side effect:** `service_category` retired from the UI (column kept in DB for historical rows). Dashboard "By Category" widget now groups by `issue_category` because intake captures it on every new case.

---

## Trip soft-cancel vs hard-delete

**Decision:** `DELETE /api/trips/:id` stays a soft-cancel (sets `status = 'cancelled'`, preserves stops). A separate `DELETE /api/trips/:id/permanent` does the hard delete, gated to terminal status only.

**Why:**
- Soft-cancel preserves audit history; that's the right default.
- But test data piling up in the History tab needs a real wipe path, not just more cancelled rows.
- Forcing the user to cancel before permanent-delete prevents accidentally nuking a live trip.
- Underlying sales orders return to the Queue automatically because Queue derives from "orders not on a trip" — no manual unlink needed.

**FK strategy:**
- `trip_stops`, `trip_locations`: cascade (already in schema).
- `lorry_incidents.trip_id`: nullable, set NULL on permanent-delete (preserves the incident record).
- `salary_trip_lines.trip_id`: NOT NULL, deleted with the trip. Acceptable for test wipes; if real payroll lands here, this becomes a guard.

---

## Project setup/dismantle as Logistics events

**Decision:** The Logistics Events tab merges manual events with **synthetic** events derived from any project's `setup_start_at` / `dismantle_start_at`. No `events` row gets auto-created when a project schedule is set; the rows materialise on read instead.

**Why:**
- Avoids duplicate-truth pain — the project remains the source of truth for its own schedule.
- Synthetic ids use a string sentinel (`"project-{id}-setup"`) so they never collide with the autoincrement primary key on the `events` table.
- Frontend gates writes (edit / delete) on `source === "manual"` — project rows are read-only at this surface; managed from the project's Logistics Schedule.

**Cost:** `GET /api/events` runs two extra queries (one per phase) on every call. Acceptable at SMB scale; revisit if the events tab needs pagination.

---

## Sales moved into Project detail

**Decision:** The rep-facing Sales log is no longer a top-level sidebar item. It lives **inside each project's detail page**. Walk-in sales without a project still creatable from the (now nav-hidden) `/sales` route.

**Why:**
- Reps drive from the exhibition they're working on, not the other way around.
- Inherits PIC scope automatically — no double-filter needed.
- The `/sales` global page is still accessible for managers (`sales.manage`), just not in the nav.

**Reuse:** `EntryPanel` exported from `pages/Sales.tsx` with new optional `lockedProjectId` / `lockedProjectLabel` props. When set, the project picker becomes a read-only label and the saved entry is force-linked.


---

## Drizzle ORM adopted alongside raw SQL

**Decision:** New backend code uses **Drizzle ORM** (`drizzle-orm/d1`). Raw SQL via `c.env.DB.prepare(...)` stays allowed in legacy paths until each handler is converted route-by-route. Migrations remain hand-written `.sql` files in `src/db/migrations/` — Drizzle-kit is for type generation / schema diffing only, never the migration runner.

**Why the rule changed:**
- Schema reached 49 migrations + 35 route files. Hand-rolled SQL was fine at 10 routes; at 30+, refactoring the auth-user fetch (or any cross-cutting query) meant editing prepared statements scattered across files with no compiler help.
- `drizzle-orm/d1` runs natively in Workers (no proxy, no extra latency). The query builder produces the same `?`-bound text we hand-wrote, so the runtime shape is unchanged.
- Prisma was rejected — needs an external accelerator/proxy for D1, which kills the cold-start advantage.

**Coexistence rules** (locked in `CLAUDE.md`):
- Don't mix the two styles inside a single function — convert the whole handler atomically.
- New routes start in Drizzle.
- Old routes stay raw until they're touched for another reason; the conversion is a separate, focused PR.

**Files added:** `backend/src/db/schema.ts` (typed table defs), `backend/src/db/client.ts` (`getDb(env)` factory, per-request), `backend/drizzle.config.ts`. Schema only mirrors tables touched by converted routes — others added incrementally.

**Receipts:** First two converted handlers landed alongside the rule change — `services/auth.ts::hydrateAuthUser` (auth user enrichment) and `routes/projects.ts::canPicProjectBrand` (brand-on-PIC validation).

---

## System roles unlocked — only Owner + IT Admin

**Decision:** Migration `046_unlock_system_roles.sql` flipped `is_system = 0` on every previously-seeded role except Owner and the new IT Admin. Member, Dispatcher, Driver, Helper, Sales Person, Service Admin, Logistic Admin, Manager, Customer, Supplier — all now editable in the Roles UI.

**Why:** The hard-coded `is_system = 1` on those rows turned every customisation into a backend deploy. Most teams want to retune permissions per-org as their workflows settle. Owner and IT Admin keep the lock so accidental edits can't break access for the people who'd need to fix it.

**Backend behaviour unchanged:** `routes/roles.ts` still refuses PATCH/DELETE on `is_system = 1` rows; the migration just changes which rows carry that flag. IT Admin was seeded with `["*"]` (full access, equivalent to Owner) so the engineering account has a separate identity.

---

## Sales hierarchy — split chat / checklist tick out of `projects.write`

**Decision:** Two new permissions added to the catalogue:

- `projects.chat` — post messages on a project; mark notifications read
- `projects.checklist.tick` — flip the status of (non-gated) checklist items

`POST /:id/notes`, `POST /checklist/:itemId/status`, `POST /checklist/:itemId/review` switched from `requirePermission("projects.write")` to a new `requireAnyPermission([...])` middleware that accepts either the broad write or the narrow verb.

**Why:** A Sales Director needed to tick checklist items and chat on assigned projects without gaining the keys to PATCH project name / dates / venue / finance. A Sales Rep needed to chat on their director's projects but their role only had `projects.read`. Splitting the verbs lets the Director role hold `[projects.read, projects.chat, projects.checklist.tick, sales.*]` and the Rep role hold `[projects.read, projects.chat, sales.*]`, both keyed off `scope_to_pic = 1`.

**Per-item `required_perm` runtime check (`projects.approve`)** stays as-is — the new narrow permissions don't bypass it.

**Migration:** `047_sales_hierarchy_roles.sql` seeds the **Sales Director** role and widens the existing Sales Person role with `projects.chat`. Both `is_system = 0`, both `scope_to_pic = 1`.

---

## Brand scope on the person, with manager-inheritance

**Decision:** Each scoped user carries a brand allow-list via `user_brands(user_id, brand)` (mig 049). The effective `brand_scope` on `AuthUser` is `SELECT brand FROM user_brands WHERE user_id IN (self.id, manager_id)` deduped — same one-hop UNION pattern that already drives `pic_ids`.

**Why:** Sales departments often have directors covering different brand subsets (one runs AKEMI, another runs ZANOTTI). Anchoring brands on the *department* (the original mig 048 design) created false coupling — every brand split forced an org chart split. Anchoring on the user means a director sets brands once at their level, reps inherit through `manager_id`, and a rep can still hold extra brands for specialisation.

**Reverted:** `department_brands` table from mig 048 was created and immediately superseded by `user_brands` in mig 049. Mig 048 lived for ~one session. No data loss — the dept-level list was never populated in production.

**Project list query** now AND-clauses `(p.brand IS NOT NULL AND p.brand IN (...))` next to the existing PIC clause. Empty `brand_scope` short-circuits to `1 = 0` (zero results) — admins must configure brands explicitly. Unbranded projects are deliberately invisible to scoped users; setting the brand makes them appear.

**PIC validation** on `POST /api/projects` and `PATCH /api/projects/:id` rejects (403) if the picked user doesn't carry the project's brand on their *own* row (manager inheritance does NOT extend PIC eligibility — PIC is a direct claim).

`projectAcl.ts::getProjectScope(user)` returns `{ pic_ids, brands }`; `getProjectPicScope` kept as a thin shim. `canSeeProject` now also checks brand membership.

---

## Brand palette is admin-driven, not hardcoded

**Decision:** Removed the hardcoded `BRAND_COLORS` (Tailwind classes) and `BRAND_DOT_HEX` maps from `frontend/src/pages/Projects.tsx`. Removed the hardcoded `ALLOWED_BRANDS` Set in `routes/projects.ts` CSV import.

**Replaced with:**
- Frontend: `useBrandPalette()` hook reads `/api/projects/brands?full=1` (returns `{name, color, sort_order, active}` rows) and exposes `brandHex(map, brand)` + `brandStyle(map, brand, alpha)`. Calendar bars now use inline styles via `color-mix(in srgb, ...)` so any admin-chosen hex applies without a Tailwind safelist.
- Backend: CSV import queries `project_brands` via Drizzle on each call.

**Why:** Newly-added brands in Project Maintenance (`project_brands` table from mig 044) silently fell back to neutral grey on the calendar and were rejected by CSV import. Code was tracking a list the admin already controls in the DB.

**Cost:** A single extra `SELECT name, color FROM project_brands` per page load. Negligible — the table is single-digit rows.

---

## 403 toasts surface globally

**Decision:** Any 403 from `c.env.DB`-backed routes is surfaced as a single toast via a global `onForbidden` listener in `frontend/src/api/client.ts`, wired to `useToast` inside `ToastProvider`. Same-message toasts within a 1.5s window are deduped so a page that also catches the error and toasts manually doesn't double-fire.

**Why:** Permission-gate failures used to surface as raw `403: Forbidden …` `Error.message` strings or got swallowed silently by call sites. With brand-scoped PIC validation and the chat/checklist permission split, the number of legitimate 403s grew. A consistent toast pipeline beats per-page handling.

**Body shape parsed:** `{"error": "..."}` from the Hono `c.json({ error }, 403)` pattern. Falls back to `"You don't have permission to do that"` when the body is empty or unparseable.


---

## Tasklist redesign (mig 050)

**Decision:** The project Checklist is rebranded as "Tasklist" in the UI and gets three structural changes in one migration:

1. **Sections** — per-project + on the template. Tasks group into user-defined stages.
2. **Per-task attachments** — replaces the project-level Attachments panel.
3. **`requires_review` flag** on template items — admins mark which task types need management approval. On project create, it translates to `required_perm = 'projects.approve'` on the cloned task, hooking the existing review pipeline (mig 024).

**Why not a deeper rebrand:**
- "checklist" stays in the table names, route paths, and types. Rename costs a deploy worth of churn for zero behavioural win.
- The frontend is the only surface where the user-visible label changes.

**Why the percent bar got replaced:**
- A single number doesn't say *where* the project is. Stage chips show "Pre-event ✓ Setup ▶ Live ○ Teardown ○" — admins read where the work clusters at a glance.
- Existing percent calc still ships in the API as `progress_pct` for the calendar / list-page chips.

**Why the project-level Attachments panel went away:**
- Files were unmoored from the work they belonged to ("which task is this floor plan for?"). Per-task attachments tie every file to a specific step.
- Old `project_attachments` rows aren't migrated — the table just stops being surfaced.

---

## Per-project Gantt as a milestone view (Phase A)

**Decision:** v1 plots **diamonds on `due_date`**, not bars. No `start_date` on tasks today.

**Why:**
- Schema-only data (`due_date`, `status`, `section_id`, `required_perm`) is enough for a useful first cut.
- Adding `start_date` is a schema bump (mig 052 in the May plan) — punt it to Phase B once admins confirm milestones alone give them what they need.
- The Gantt component's layout already reserves room for bar variants, so Phase B is a render swap, not a redesign.

**Why URL-state for the toggle:**
- A Sales Director sharing a Gantt link to a single project should land directly in Gantt mode. `?tasklist_view=gantt` keeps the toggle bookmarkable / shareable, matching the URL-as-state convention everywhere else in this codebase.

---

## Generic `RowActionsMenu` + `ColorPicker` shared primitives

**Decision:** Two cross-cutting UI components extracted to `frontend/src/components/`:

- `RowActionsMenu.tsx` — generic ellipsis menu (`MoreVertical` trigger + popover with `MenuItem[]`). Replaces inline action clusters in 6+ places.
- `ColorPicker.tsx` — native HTML5 `<input type="color">` + hex text input + optional preset swatches. Replaces the limited 8-swatch grids in `BrandManager` and `DepartmentEditor`.

**Why now:**
- The fifth time `MoreVertical → menu` was being inlined (per-task attachments), the duplication crossed the threshold. Extracting earlier would have been speculative; extracting later would have been a regret.
- The brand colour palette had grown to "users want to add new brands but only get the same 8 colours" — turning the swatch grid into a real picker unblocks Project Maintenance for arbitrary brand colours without code edits.

**Coexistence rule:** Components in `components/` are imported by both the project SPA (`pages/...`) and the shared layout. Don't add new "private to one page" copies once the shared primitive exists.

---

## Drag-and-drop sections in the template editor

**Decision:** Sections in the Project Maintenance template editor are drop zones. Drag a row from one section to another to change its `section_id`; cross-section row-on-row drop also works (row inherits target's section).

**Why:**
- Earlier UI had a per-row section dropdown column. With 5–10 items per template, that's 5–10 dropdowns visually competing for attention. The drop zone approach reads as "stages contain tasks", matching the project detail's grouped layout.
- HTML5 drag-and-drop is native, no library, ~80 LOC of handlers.

**Cost:** the template editor row layout dropped one column (no more section select), making rows visually lighter. The "Mgmt review" toggle + delete are now the trailing controls inside a `RowActionsMenu`.

---

## Brand-inheritance UNION extends `brand_scope`

**Decision:** A scoped user's `brand_scope` is the **UNION** of their own `user_brands` rows + their direct manager's. Same one-hop pattern that drives `pic_ids`.

**Why:**
- A Sales Rep typically has zero brands of their own — the director carries the team's brand list.
- Without inheritance, every rep would need duplicated brand entries; admins would maintain it twice and drift would happen.
- The UNION lets a rep also have specialised brands of their own (additive over the manager's set) without losing the inherited baseline.

**Reverse trigger:** if a future requirement needs reps to *not* see what their manager sees, this rule needs revisiting. Today nobody has asked.

See [[Concepts/PIC Scoping#Brand scope (mig 049)]].


---

## Project stage flow collapsed 7 → 5 (mig 053)

**Decision:** The stage enum dropped from `draft / planning / build / live / teardown / closed / cancelled` (7) to `draft / setup / live / dismantle / completed` (5). The `cancelled` value was folded into `completed` for now; ops can ask for it back later in a fresh migration.

**Why:**
- `planning` and `build` collapsed into a single `setup` because nobody was using the boundary in practice — both were "pre-event work happening".
- `teardown` renamed to `dismantle` to match the project's existing `dismantle_start_at` / `dismantle_end_at` columns + the matching trip type.
- `closed` renamed to `completed` for plain-English consistency with the rest of the UI.
- `cancelled` was rare in production; folded into `completed` to keep the enum tight. The carry-back path is a one-line CASE in a future migration if it comes up.

**Remap during the rebuild:**
```
planning  → setup
build     → setup
teardown  → dismantle
closed    → completed
cancelled → completed
draft, live → unchanged
```

**Mechanic:** Same full-table rebuild dance as `044_brand_config.sql` — only way to change a CHECK enum in SQLite. Every column + every index from `044` carried through. There's also a `DROP TABLE IF EXISTS projects_rebuild` self-heal step at the top: future db:migrate cycles re-run `044` first, whose INSERT fails once the new stage values exist; without the drop, the half-built `projects_rebuild` from `044`'s aborted run would block `053`'s CREATE.

**Cost:** Calendar / chip / dropdown components had to update their `STAGE_ORDER` arrays. Project Maintenance settings rewritten to match.

---

## Tasklist auto-shift via per-task `due_offset_days` (mig 054)

**Decision:** When a project's `start_date` moves, every task's `due_date` is **re-derived** from `project.start_date + due_offset_days`, not delta-shifted by the difference. The offset itself is the source of truth, persisted on `project_checklist.due_offset_days` and seeded from the template's `due_offset_days` column.

**Why this and not "shift due_dates by delta":**
- The earlier delta-shift approach drifted: tasks created mid-project had their offset recomputed on the fly, so the next start_date edit shifted them by an inconsistent baseline.
- The template (Project Maintenance) already owns `due_offset_days` — the canonical answer to "how many days after project start should this happen". Persisting that value on the per-project task means the project's tasklist stays in lockstep with the configured policy even after multiple reschedules.
- New / edited tasks compute their offset from the current `project.start_date` at write time (`addChecklistItem`, `patchChecklistItem`). Existing rows were backfilled via `julianday(due_date) - julianday(project.start_date)`.

**Behaviour today (`patchProject`):**
- `start_date` change → calls `redateChecklistFromOffsets`, which re-derives every task's `due_date` for the new start. Returns `{ ok, shifted_tasks, delta_days }` so the UI can toast how many tasks shifted.
- Date-range validation: rejects (400) if `end_date < start_date`. Stops a single dropdown error from cascading into a project with broken bounds.

**Cost:** A second column on `project_checklist`. Worth it — the recompute is now deterministic and the math doesn't depend on caller-side arithmetic.

---

## Logistics inner sub-tabs use `?sub=`, not `?tab=`

**Decision:** The Logistics outer wrapper (`pages/Logistics.tsx`) owns the `?tab=` query key — values `trips` or `fleet`. Each child page (`pages/Trips.tsx`, `pages/Fleet.tsx`) puts *its* sub-tab on `?sub=` instead. Both children also whitelist-guard the raw URL value so unknown sub-tabs fall back to the default tab.

**Why:**
- Both layers used to share `?tab=`. Clicking the outer Fleet button wrote `?tab=fleet`; the inner Fleet page then read the same `?tab=` and cast `"fleet"` to `FleetTab` (`drivers|helpers|lorries|compliance`), which is undefined. The next line accessed `TAB_HEADER[tab].title` and threw — producing a blank screen and a `Cannot read properties of undefined (reading 'title')` in prod.
- Renaming the inner key restores a clean separation. `Logistics.tsx::setTab` already cleared `?sub=` on outer-tab switch (line 47), confirming the intended convention; the children just hadn't adopted it.
- The whitelist guard is belt-and-suspenders. Even if a deep link or stale URL leaks the wrong sub-key, the page defaults instead of crashing.

**Localstorage migration:** `useStickyFilters` now also runs `pluck()` on the **restored** value, not just the saved one. Pre-rename entries (e.g. `filters:fleet = "tab=helpers"`) get their non-allow-listed keys dropped silently on first mount post-deploy. Self-healing — no manual data-fix needed.

**Deep-link audit:** internal links updated:
- `Projects.tsx` events href → `/logistics?tab=trips&sub=events`
- `LorryDetail.tsx` "Lorries" breadcrumb → `&sub=lorries`
- `StaffDetail.tsx` "Drivers"/"Helpers" breadcrumb → `&sub=${user_type === "driver" ? "drivers" : "helpers"}`

The legacy redirects in `App.tsx` (`/trips → /logistics?tab=trips`, `/fleet → /logistics?tab=fleet`) keep working because they only target the outer tab.

**Reverse trigger:** if a third Logistics-level sibling is added (beyond Trips and Fleet), reconsider the naming — `outer` / `inner` would be clearer than `tab` / `sub` at that point.


---

## Houzs Points two-pool model

**Decision:** Two separate pools per user — `points_balance` (earned, accumulating, future award-shop spend, never sendable to peers) and `gifting_balance` (monthly allowance, non-accumulating, only sendable to peers). All movement goes through an append-only `point_transactions` ledger; the two columns on `users` are caches that `services/points.ts` is the only writer for.

**Why two pools and not one:**
- Bonusly-style P2P recognition only works when the budget is "use-it-or-lose-it". A single pool tempts hoarding — the user who ignores the system carries a bigger gift war chest than the active one.
- Spendable balance has to feel earned. If gifts went into the same pool as the future award-shop currency, peer-to-peer would be a quasi-printing-press for self-spend.
- The pools collapse cleanly to two `pool` enum values on the ledger (`'earned'` / `'gifting'`), so the SQL stays one table.

**Why a ledger and not just balance writes:** the activity tab, leaderboard period filter (week / month / all), streak rollup, and admin audits all need historical movements. Two cached columns cover the hot read path; the ledger covers everything else. Consistent with the rest of the codebase — `project_activity`, `project_reads`, `sales_entries` are all ledger-shaped.

**Reverse trigger:** if redemptions ever cancel mid-flight more than ~5 % of the time, the cached balances will drift unless every cancel posts a `redeem_refund` row. The ledger has been the canonical source from day one, so a `RECALC` admin endpoint is a one-query backfill if it comes up.

See [[Modules/Engagement]] · [[Roadmap]] (Phase 2, Phase 3 are drafted but not built).

---

## No permission gates on user-facing gamification

**Decision:** `gamify.read` / `gamify.send` were spec'd in the original plan and dropped during implementation. Every authenticated user can: view the leaderboard, view their own transactions and streak, send a gift. Admin endpoints (`PATCH /settings`, `POST /admin/*`) still check `hasPermission(user.permissions, "*")`.

**Why:** explicit user instruction — *"all these no need permission it will be available for all roles, okay proceed"*. The system is engagement infrastructure; gating it behind permissions makes it less likely to land. The Sales Director / Sales Person / Driver / Helper personas all benefit from being on the same leaderboard, and there is no row-level data exposure beyond name + department + point totals (already visible on the Team page).

**Reverse trigger:** if a customer-facing role ever lands inside the auth shell (currently they don't), this needs revisiting — they should not see the company leaderboard. The wildcard-based admin gate already covers the more sensitive surfaces.

---

## Streak metric is weekly, not daily

**Decision:** Engagement streaks are measured in **ISO weeks** (`YYYY-WW`), not days. A user "qualifies" a week when they accumulate `>= streak_weekly_threshold` ledger rows with `reason IN ('gift_received', 'upvote_received')` in that week. `users.current_streak` = consecutive qualified weeks ending at the current week. The visible heatmap is 26 weeks (half a year), not 365 days.

**Why weekly:**
- The triggering events are bursty by nature — gift waves around peer-recognition prompts, upvote spikes on a popular post. Daily granularity penalises uneven engagement that is otherwise positive.
- A daily grid of 365 squares is misleading when the metric only updates a couple of times a week. 26 weekly squares match the actual cadence and still show meaningful pattern.
- ISO week is timezone-flexible enough at SMB scale (one office) without needing per-user TZ tracking.

**Why a count threshold instead of "any qualifying activity":**
- A single received gift per week would leave streaks essentially uncapped — every active user would carry a 50-week streak. The threshold (default 5) makes the streak meaningful: it represents *consistent* recognition, not occasional.
- The threshold is in `gamify_settings` so HR can tune it as the system matures without a deploy.

**Cost:** the rollup batches per user per night. A 200-user company with two years of data is ~20k cells across 100 weeks — trivial. Even 10× growth fits comfortably in a single SQLite query.

---

## Cron piggyback for engagement balances

**Decision:** `points_balance`, `gifting_balance`, and `current_streak` ride the existing 30 s `/api/notifications` bell poll. No second poller, no separate `/api/gamify/me` hit on page load. The fields are added to the JSON returned by the bell route; `useNotifications` exposes them through context.

**Why:**
- The numbers move slowly (a gift here and there during the day; streak refreshes once nightly). Polling them at the bell's cadence is plenty fresh.
- The single extra `SELECT points_balance, gifting_balance, current_streak FROM users WHERE id = ?` in `routes/notifications.ts` is dwarfed by the existing notification feed query — no measurable cost.
- The topbar chip would otherwise need a second polling hook just to show two numbers. The pattern is the same one we use for `unread_by_project` (also piggybacked on the bell). See [[Polling Strategy]].

**Cost:** the topbar shows stale numbers for at most 30 s after a gift is sent. The send action calls `useNotifications().reload()` after success, so the sender's chip refreshes instantly; only the recipient's chip waits for the next poll tick. Acceptable.


---

## Award shop — `cost_points` snapshots on the redemption row

**Decision:** When a user redeems an award, the `cost_points` is copied onto the `award_redemptions` row, not referenced by FK to the `awards.cost_points` column.

**Why:**
- Admins will retune prices over time. A user who redeemed a $50 voucher at 200 points before the admin raised it to 300 should still see "200 points" on their history row, not the current price.
- Cancellation refunds use the snapshot to post the correct `redeem_refund` amount — a price change between redeem and cancel doesn't refund more than was actually spent.
- It's also the audit trail: pairing the snapshot with `ledger_tx_id` on the row makes the chain `award → redemption → ledger` traversable in either direction.

**Cost:** four bytes per redemption row. Negligible.

---

## Stock decrement is race-checked, then refunded if lost

**Decision:** Award redemption flow is:

1. `services/points.ts::spend(...)` — debits points (idempotent against caller; rejects on insufficient balance).
2. `UPDATE awards SET stock = stock - 1 WHERE id = ? AND stock > 0` — atomic decrement.
3. If `meta.changes === 0`, two redemptions raced past the pre-check. Refund via `points.award(..., reason='redeem_refund', ...)` and return 409 to the user.

**Why:**
- The pre-check (`stock > 0` in JS) and the decrement aren't a single transaction; D1 doesn't expose row-level locks, so we have to rely on the `WHERE stock > 0` to be atomic.
- Doing the spend first means a winning racer who's also out of points fails before any stock is touched. The losing racer (had points, lost the stock race) gets a refund and a clear error — no permanent debit for an unfulfillable redemption.
- Cancellation later in the lifecycle uses the same `redeem_refund` reason, so the audit reads consistently regardless of which race lost.

**Reverse trigger:** if redemption volume goes >100/min and refund-from-race becomes common, switch to a Durable Object queue that serialises redeems per award. Not a problem at SMB scale.

---

## Two idea-box surfaces, polymorphic votes

**Decision:** Innovations and suggestions are separate tables (different status enums, different body requirements, different reward magnitudes). Votes share a single `votes` table with a `target_type` discriminator (`'innovation' | 'suggestion'`) and a unique `(target_type, target_id, user_id)` index.

**Why two tables, not one with a `kind` column:**
- The status flows are genuinely different — innovations have a 5-stage pipeline (review → accepted → in_progress → shipped → declined); suggestions have a 3-stage flow (review → approved → declined). Forcing them into one table either over-stages suggestions or under-stages innovations.
- The body requirements are different — innovations need a body + tags, suggestions accept just a title. CHECK constraints would have to encode "if kind=innovation then body NOT NULL" which SQLite can express but reads awkwardly.
- Reward magnitudes are settings-driven (`points.innovation_shipped` vs `points.suggestion_approved`), so admins can retune without code edits — but the *trigger event* lives in different decision handlers, which is cleaner with separate tables.

**Why one votes table:**
- Voting mechanics are identical (one per user per post, upvote-only, awards `points.upvote_received` to author).
- Streak rollup in `services/points.ts::recomputeWeeklyStreaks` already counts `reason IN ('upvote_received', 'gift_received')` — so any vote on either surface naturally feeds the same streak metric.
- The polymorphic shape means a future Phase 4 surface (e.g. "feedback" or "nominations") can reuse the same votes table by adding a new `target_type` value.

---

## Idea-box vote toggle does NOT refund upvote points

**Decision:** `DELETE /api/{kind}s/:id/vote` removes the user's vote row but does NOT post a balancing ledger entry to claw back the `upvote_received` points the post author received.

**Why:**
- Without this rule, vote-revote-vote becomes a way to spam ledger churn for the same recipient — every toggle would write two ledger rows (one credit, one debit).
- The streak-counting query reads ledger rows in the `gift_received` / `upvote_received` reasons. Refunding via a balancing row would also distort the streak metric: a user with many toggles would log many qualifying weeks even though they don't represent steady recognition.
- The vote row itself is removed from `votes`, so the visible count drops. The lost upvote stays as an audit trail of "this used to be voted on" without the user-visible reward changing.

**Cost:** if a vote was wrongly cast (e.g. by accident), the user can untoggle but the recipient keeps the small upvote credit. At 5 points per upvote (default) and weekly-streak granularity, it doesn't move any leaderboard meaningfully. Acceptable.

---

## Award-shop image route returns the bytes; frontend uses blob URL

**Decision:** `GET /api/awards/:id/image` reads the R2 object and streams it through the worker (`r2.get(key)` → `new Response(obj.body)`). The frontend `<AwardImage>` component fetches via `api.fetchBlobUrl(...)` and renders an `<img>` from a `URL.createObjectURL(blob)`.

**Why this and not a presigned URL:**
- Award images are behind the auth shell — every request to `/api/*` carries a bearer token. A presigned URL would require either making the R2 bucket public (leaks images to anyone with the key) or running a separate signing endpoint.
- Streaming through the worker keeps the same auth surface as the rest of the API: the bearer token is the only access path. The trade-off is bandwidth, but award images are small and the cache header (`max-age=300`) fronts repeated views.
- Same pattern already used for POD photos and ASSR signatures — `fetchBlobUrl` is the codebase's standard way to render auth-protected binaries in `<img>`.

**Cost:** worker pulls the R2 bytes on each cache miss. R2 → worker is free intra-network; worker → browser counts against egress.


---

## Sidebar grouping by department (2026-04-30)

**Decision:** `NAV_TABS` (`frontend/src/components/Sidebar.tsx`) regrouped from a flat list into 8 department-shaped groups: Workspace · Sales · Operations · Service · Projects · Finance · People · Engagement · Settings. The Engagement group already existed (Phase 3); the rest of the sidebar was restructured to match.

**Why:**
- The flat list grew past 12 leaves once Petty Cash + Innovations + Suggestions + Award Shop landed. Mental cost of locating an item by scanning was getting real.
- Groups make permission-driven hiding cleaner: a user without any Finance permission sees no Finance group at all, instead of a Finance row that quietly disappears.
- Mobile MenuModal mirrors the same tree, so the work is paid once across both shells.

**Cost:** the user has to expand a group on first use. Acceptable — and the most-used pages (Workspace, Settings) are at the top level, not inside a group.

**Reverse trigger:** if a user reports the click-to-expand is friction, persist last-opened-group state to `localStorage` (the existing `useStickyFilters` pattern would generalise). Not implemented today — too speculative.

---

## Mobile tab rail composition (2026-04-30)

**Decision:** The mobile bottom rail's four side slots changed from `[Home][Logistic][Menu*][ASSR][Profile]` to `[Home][Points][Menu*][Shop][Profile]`. The raised `Menu*` centre slot is unchanged.

**Why:**
- Logistics and ASSR were always thin on mobile (no real action surface — they're list-of-status pages best operated from desktop). Their rail spots cost a slot each for almost no value.
- Engagement (Houzs Points balance, gift sending, shop redemption) and avatar self-management are *the* mobile personal-surface moments. Promoting them halves the taps to the most-used screens.
- Logistics and ASSR remain reachable in two taps via the Menu sheet; nothing got hidden, just resorted.

**Profile slot extension:** the slot now renders `<Avatar size={28} ring={isActive}>` instead of the generic `CircleUser` icon. Free signal — a glance at the rail confirms which user is logged in.

**Reverse trigger:** if a logistics-heavy mobile workflow (driver assignments?) ever lands on the operator side, this might shift back. Driver users have their own `DriverLayout` which is already separate from this rail.

---

## Idea attachments — polymorphic, not per-surface

**Decision:** Innovations and suggestions share a single `idea_attachments` table with a `target_type` discriminator (`'innovation' | 'suggestion'`). Same shape as the `votes` table from mig 057.

**Why:**
- The mechanic is identical (upload, list, download, archive) for both surfaces. Two tables would duplicate the route file, the component, and the SELECTs for no behavioural win.
- The shared `<IdeaAttachments target=… targetId=…>` component is parameterised by `target_type`, so both surfaces render identically.
- A future Phase-4 surface (polls, nominations, RFCs) can reuse the same table by adding a new `target_type` value — same future-proofing argument as `votes`.

**Cost:** queries always filter on both `target_type` and `target_id`. The composite index `(target_type, target_id, archived_at)` covers it cleanly.

**Reverse trigger:** if one surface ever needs a column the other doesn't (e.g. innovation attachments need a `linked_brand`?), this splits. Today they don't.

See [[Modules/Engagement#Idea attachments (mig 059)]].

---

## Petty cash — single float, signed direction, positive amount

**Decision:** v1 of the petty cash module ships as a **single global float** (no per-user / per-department / per-brand floats). Each row carries `direction CHECK ('in','out')` and `amount_cents INTEGER NOT NULL` — always positive. The running balance is computed at read time as `SUM(CASE WHEN direction='in' THEN amount_cents ELSE -amount_cents END)`.

**Why one float:**
- The user described petty cash as "the cash drawer in the office". One drawer, one balance. Multi-float was speculative.
- A multi-float design would also have needed transfer entries between floats; the math gets fiddly fast.
- Splitting later is one migration: add `float_id` (nullable, default 1), backfill, add a `floats` table. Not splitting now keeps the module tight.

**Why signed direction + positive amount:**
- A single signed `amount_cents` would have been smaller, but it makes filter UX worse — "show me all outflows" wants a categorical filter, not a comparison.
- The CHECK constraint catches direction typos at write time; positive-amount invariant catches sign-flip bugs in callers.
- Aggregation (in / out totals on the stat cards) is one CASE expression, no per-side branching.

**Why categories are free-text + autocomplete-from-history (no enum):**
- Category usage drifts month to month. Hard-coding rejects cases the user hasn't anticipated.
- The `GET /categories` endpoint runs `SELECT DISTINCT category FROM petty_cash_entries WHERE archived_at IS NULL ORDER BY count DESC` so the autocomplete always reflects what's actually in use.
- If a future requirement needs reporting consistency (top-N category drift, etc.), tightening to an enum is one migration.

**Why receipts on R2, not a base64 column:**
- Receipts are the audit artefact — they get viewed when something looks wrong, not on every row render. R2 + on-demand stream is the right shape.
- Same `POD_BUCKET` binding as POD photos and idea attachments. R2 key prefix `petty-cash/{entry_id}/{ts}-{filename}`.

**Why the 24-hour grace window for self-edits:**
- Typo correction is the dominant edit case. Without grace, every typo needs manager intervention.
- 24 h is long enough to catch the typo before the day's reconciliation; short enough that the audit trail can't be quietly rewritten weeks later.
- Past the window, only `petty_cash.manage` (managers / admins) can edit. The 403 is surfaced via the global toast pipeline.

See [[Modules/Petty Cash]].

---

## Global pull-to-refresh = F5, not soft refetch

**Decision:** The mobile pull-to-refresh gesture is mounted **once** in `Layout.tsx` and its default action is `window.location.reload()` — a hard browser refresh, semantically equivalent to F5. The component's `onRefresh` is still optional, but no caller passes one anymore; the per-page wrappers added on the engagement pages were removed when the global wrapper landed.

**Why F5 and not `useQuery.reload()` per page:**
- The user's framing was unambiguous — *"hoping more like refresh like F5 and want to implement to the whole webapp"*. The previous per-page implementation was clever (a soft refetch of one endpoint per surface) but didn't match that mental model.
- F5 also fetches the SPA shell, picks up new bundle hashes, and reloads contexts — features the user didn't explicitly ask for but benefits from. (Cache-only refetches stay stale on a code change.)
- The cost is one extra round-trip on the static SPA bundle. Negligible — the bundle is cached.

**Why one wrapper, not per-page:**
- Per-page wrappers double-handled touch events on overlapping containers; less surface area = fewer regressions.
- The single mount lives around the centred max-width div inside `Layout.tsx`. Login screens and the driver shell are outside Layout and intentionally don't get the gesture.

**Sensitivity tuning** (after the user reported "a bit too sensitive"): added a 14 px dead-zone, reduced resistance to 0.55 throughout the pull (was 1:1 up to threshold, eased only past), raised threshold to 80 px (was 70), and raised max pull to 130 px (was 110). Also added a textual label so users see what's happening before committing to the gesture.

**Reverse trigger:** if a future page genuinely needs a soft refetch (e.g. a long-form document the user is editing, where an F5 would lose state), wrap it in a *nested* `<PullToRefresh onRefresh={...}>` — the inner instance handles the gesture and the outer one no-ops. None of today's pages need this.

See [[Architecture#Pull-to-refresh — global, F5 semantics]].


---

## Idea-box edit window — status-gated, not permission-gated

**Decision:** Owners can `PATCH` their own innovation / suggestion only while `status = 'review'`. Past that, only `*` (admin) can edit. The check is against the row's status, not a new permission key.

**Why:**
- The rule is intrinsic to the workflow, not a role concept. A user who can submit can amend their own draft; once an admin has *decided* on the post, the content is frozen so the decision doesn't refer to a row that no longer exists in the form they read.
- A new permission key would have implied admins want to *grant* edit-after-decision to specific roles. Nobody asked for that, and the wildcard already covers admin overrides.
- Keeps the engagement surface free of role-ladder design — every authed user can submit, vote, edit-while-review with no perm strings.

**Reverse trigger:** if a "department lead can amend their team's submissions" requirement ever lands, this becomes a permission check (`engagement.idea.edit`?) and the status-gate stays.

---

## Idea-box vote dedup — code-level pre-check, not unique index

**Decision:** Stop the upvote-toggle ledger spam by adding a one-row pre-check on `point_transactions` before calling `awardPoints` in both vote handlers. Don't add a UNIQUE index on `(reason, ref_type, ref_id, counterparty_user_id)`.

**Why code-level, not a constraint:**
- The ledger is append-only and audit-shaped. A unique index would reject a legitimate write at the storage layer; the handler then has to catch and ignore the conflict to keep the user-facing flow smooth. A pre-check expresses the intent in one place and leaves the table free of behavioural constraints.
- A new unique index also means a migration. The behavioural fix is deployable as a backend-only change without touching schema.
- Other ledger reasons (`gift_received`, `redeem`, `admin_adjust`, …) deliberately allow repeats. A column-shape constraint would force every future `reason` to declare its dedup policy, or the index gets crowded with reason-specific exceptions.

**Mechanic:** `SELECT 1 FROM point_transactions WHERE reason='upvote_received' AND ref_type=? AND ref_id=? AND counterparty_user_id=? LIMIT 1`. If present, skip the credit. The vote row itself still toggles (insert / delete) so the visible vote count moves; the ledger just records the first upvote per (voter, target) pair.

**Side effect:** `services/points.ts::award()` opts grew a `counterparty_user_id` field. Previously only `transfer()` (gift sends) carried the counterparty link; now upvote awards do too, which surfaces the voter's name on the activity tab. Pre-fix rows have NULL counterparty — no backfill (audit trail stays honest about what was recorded at the time).

**Reverse trigger:** if a future ledger reason needs the same dedup shape and we're writing the same pre-check three times, generalise to `awardOnce(env, opts)` that does both the SELECT and the INSERT inside one helper. Today it's two callsites — too few to abstract.

---

## Idea-box composer — modal panel, not inline aside

**Decision:** The submit form for innovations / suggestions moved from a right-side aside (visible-by-default on `lg+`) into a Panel-based right-side modal triggered from the page header.

**Why:**
- The aside was load-bearing on desktop but invisible on mobile (collapsed below the list). Two surfaces, one mental model — confusing.
- A modal also serves *edit* mode cleanly. The aside form was create-only; making it dual-mode would have meant a state-driven shape inside an always-visible panel, which reads as noisy when nobody's editing.
- The header action button is also where every other primary CTA in the app lives (Petty Cash, Shop, Settings). Consistency.

**Cost:** one click to open vs. zero. Acceptable — the engagement page is browse-first, post-second.

**Pattern:** `registerPostTrigger?: (open: () => void) => void` on the child component. Parent stores the callback in a ref, wires it to the header button, and gates the button on a `ready` state until the child registers. Generalisable; the same shape can lift any "primary action" out of its inline location.

---

## Idea-box list — card grid, not single-column rows

**Decision:** `pages/Innovations` + `pages/Suggestions` render as a CSS grid: `grid-cols-1 sm:grid-cols-2 xl:grid-cols-3`. Replaces the earlier `space-y-2` single-column list.

**Why:**
- Mobile single-column was right; desktop single-column wasted ~70 % of the viewport on whitespace.
- Cards hold their own context (header avatar + name, status pill, body, tag chips, footer rail). Each card is parseable in isolation — the grid layout doesn't break the reading.
- Default `align-items: stretch` equalises heights so the footer (upvote pill, attachment count, expand) lines up across the row. No per-card height workaround needed.

**Cost:** the row's expanded view (full body, voters strip, attachments, admin decision panel, edit composer) is a per-card disclosure now, not an in-row expansion. Acceptable — most reads are scan-not-deep-read.

**Reverse trigger:** if a Phase-4 surface needs the long-form reading flow (RFCs?), revert *that* page to single-column. The grid is per-page, not in `IdeaList`'s contract — `IdeaList` accepts any wrapper.


---

## Floating bottom tab rail

**Decision:** `MobileTabBar` is a floating pill — `fixed left-3 right-3 bottom-[calc(safe-area+0.5rem)] rounded-2xl border shadow-slab` — not a sticky-to-bottom-edge bar with a top border. The raised centre disc still protrudes above the pill.

**Why:**
- The user explicitly asked for it: *"can you make the bottom navbar float and not sticking to the bottom"*.
- A floating pill matches the visual language of the existing FAB and reads as a designed iOS-feeling surface rather than "Android-style sticky tabs glued to the device edge".
- Removed the brass top-edge hairline (`from-transparent via-accent/45`) — the shadow + rounded silhouette already separate the pill from the canvas; the hairline was redundant.
- The active-tab indicator (`top-0 inset-x-5 h-[2px]`) survives because `inset-x-5` is past the rounded-2xl arc; visually clean.

**Cost:** `theme(spacing.24)` (= 96 px) FAB bottom inset to clear the floating rail's effective height (rail bottom 8 + safe + h-14 = 64 + safe; FAB at 96 + safe gives ~32 px breathing). Was 80 + safe.

**Reverse trigger:** if a future role (driver, kiosk) needs an edge-glued rail for landscape stability, fork `MobileTabBar` rather than parameterising — the brass / cream design is opinionated.

---

## 44x44 touch-target floor

**Decision:** Every close / back / kebab button in the mobile shell is at least 44×44 px hit area. Universal floor; no per-component opt-out.

**Why:**
- Apple HIG / Material both pin 44×44 / 48×48 as the minimum tappable surface. Below that, the user reaches for the right pixel and lands on a neighbour.
- Sweep was cheap: wrapping `<X size={14}>` in `inline-flex h-11 w-11 items-center justify-center` adds visual weight on desktop too, but desktop has hover so the larger hit area is unambiguous instead of bloated.
- Surfaces with a desktop counterpart (FloatingChatWidget header, GlobalSearch palette) include a `sm:h-9 sm:w-9` shrink — desktop visual stays compact, mobile stays at 44.
- Negative-margin (`-mr-2 / -ml-2`) absorbs the extra width into existing header padding so the chrome doesn't grow.

**Reverse trigger:** none. Tap-target accessibility is a baseline, not a choice. If a button looks weirdly large in some context, fix the surrounding layout.

---

## iOS input zoom — global !important rule

**Decision:** A single `@media (max-width: 639px) { input, textarea, select { font-size: 16px !important; } }` rule in `index.css` covers every form input.

**Why `!important`:**
- Tailwind's `text-[13px]` is a class-selector utility. My element-selector media-query rule has lower CSS specificity. Tailwind wins → iOS still zooms.
- `@layer base` won't help — Tailwind's utilities are also layered, and same-layer + class-vs-element loses on the element side.
- `!important` is the smallest-blast-radius fix. Pushed scoped to the media query so it never fires on `sm+`, where text-[13px] should still render at 13 px (mouse precision, no auto-zoom risk).

**Why not per-component:**
- 30+ form pages, each with multiple inputs. Per-component `text-base sm:text-[13px]` is ~hundreds of edits and easy to miss. One global rule suffices.

**Reverse trigger:** if a specific input genuinely needs <16 px on mobile (e.g. a tabular numeric grid), it can override with its own `!important` or scope-narrow class. Not seen yet.

---

## `PageHeader` primaryAction + secondaryActions split

**Decision:** `Layout.tsx::PageHeader` accepts three optional action props side-by-side: `actions: ReactNode` (legacy), `primaryAction: ReactNode`, `secondaryActions: MenuItem[]`. On `<sm` the secondaries collapse into a `RowActionsMenu` kebab; on `sm+` they render as inline buttons.

**Why this shape and not a single `actions: MenuItem[]`:**
- Pages have heterogeneous action shapes — some need a status badge or filter pill that isn't button-shaped at all (`actions` ReactNode covers these).
- Forcing every page to refactor its inline JSX into MenuItem format is invasive churn for marginal payoff. The new shape is opt-in: existing pages keep working unchanged.
- Pages that benefit (Projects, Sales: 1 primary + 1 conditional secondary) thread the split now. Pages with a single action just rename `actions=` to `primaryAction=`.

**Why not also a `tertiary`:**
- A header with a primary, a secondary row, and a tertiary group is too much chrome above the fold. Forcing tertiary → kebab keeps the visual budget tight on mobile.

**Reverse trigger:** if a page genuinely needs 4+ secondary actions, that's a sign the page should grow a tab or filter strip, not stack more buttons.

---

## PullToRefresh guard via refcount context

**Decision:** `PullToRefresh.tsx` exposes a `PullToRefreshGuardProvider` + `usePullToRefreshBlock(active: boolean)` context pair. Pages with unsaved state register a block; the gesture still recognises but `handleEnd` skips refresh and toasts "You have unsaved changes."

**Why a context, not a prop on `<PullToRefresh>`:**
- `PullToRefresh` is mounted once in `Layout.tsx`; pages don't have a handle on it. A per-page prop would require lifting state through an N-deep component tree.
- Refcount semantics let multiple panels (e.g. nested forms, side-by-side modals) all hold a block independently — no coordination needed.
- API is symmetric with the existing `useDialog` and `useToast` patterns: a hook reads from a provider mounted in `Layout.tsx`. Consistent with the codebase.

**Why a refcount and not a single boolean:**
- Multiple components might independently want to block. With one boolean, two consumers fight (last-writer-wins). Refcount is the right primitive.

**Reverse trigger:** if a future page needs *replacement* of the default F5 behaviour (not just blocking), add a separate `usePullToRefreshOverride(fn)` API alongside. The block pattern doesn't conflict.

---

## prefers-reduced-motion as a single global rule

**Decision:** `index.css` adds one `@media (prefers-reduced-motion: reduce)` rule that disables every named keyframe (`.animate-rise / -fade-in / -shimmer / -toast-in / -modal-in / .skeleton`) and clamps every transition + animation duration to ~instant via `*, *::before, *::after`.

**Why one rule, not per-component:**
- 20+ components have hover-scale, press-scale, animate-rise, transition-all, etc. Per-component overrides would require touching every one and easily miss new components.
- A wildcard transition-duration override is the W3C-recommended canonical pattern (echoed in shadcn/ui, Material UI, etc.). It's safe because nothing breaks when a transition is fast — only its perceived speed changes.

**One exception**: `PullToRefresh` reads `matchMedia('(prefers-reduced-motion: reduce)')` directly because its inline `transform: translateY(...)` is a static value, not a transition — the global `transition-duration` clamp doesn't reach it. Component-local handling is the right surface for that case.

**Reverse trigger:** none. Reduced-motion is a user accessibility preference, not a design choice. If a specific animation is load-bearing for comprehension (e.g. progress bar fill), it can opt back in via inline style or `@media (prefers-reduced-motion: no-preference)` scoping.

---

## DetailLayout sticky chrome offset under MobileTopBar

**Decision:** `DetailLayout`'s sticky back-row was `top-0 ... lg:top-12`; now `top-14 ... lg:top-12`. The mobile back-row docks below `MobileTopBar` (h-14, sticky `top-0 z-20`) instead of stacking under it on scroll.

**Why this and not a z-index war:**
- Both bars sit in the same scroll container. Equal `z-20` plus equal `top-0` means whichever paints later wins — fragile and dependent on DOM order.
- Pushing the lower bar's `top` past the upper bar's height is the canonical CSS approach. No z-fighting, no stacking-context drama.
- 14 (= 56 px) matches `MobileTopBar.h-14` exactly. If MobileTopBar's height ever changes, this constant moves with it — there's no contract to enforce because both are in `Layout.tsx` and `DetailLayout.tsx` lives downstream.

**ReadOnlyBanner caveat:** when the read-only banner is showing, the order is MobileTopBar (top-0 h-14) → ReadOnlyBanner (top-14 z-10) → DetailLayout chrome (top-14 z-20). DetailLayout overlaps the banner under that scenario. Acceptable — the banner's job is to be visible above the page content; the back-row is page chrome that just needs to clear MobileTopBar.

**Reverse trigger:** if a future page introduces a third sticky bar between TopBar and DetailLayout chrome, this becomes a CSS variable (`--mobile-chrome-offset`) so all three stay in lockstep. Today there's nothing to coordinate.


---

## Idea soft-delete vs hard-delete

**Decision:** `DELETE /api/innovations/:id` and `/api/suggestions/:id` soft-archive via `archived_at` (mig 062). The R2 attachment bytes are preserved — only the row drops out of list / detail SELECTs.

**Why:**
- Admins occasionally need to recover a post that was deleted in haste (especially during decision triage).
- The same audit-shape rationale that drove `idea_attachments.archived_at` and `idea_comments.archived_at` applies to the parent rows — append-only is the easier shape to reason about under spam / harassment / mistake-recovery scenarios.
- Hard-delete would also have to cascade to attachments, comments, and the points ledger entries that reference `ref_id`. The polymorphic ledger (`point_transactions`) doesn't have FKs into `innovations` / `suggestions`, so a hard delete would leave dangling `ref_id` references — not destructive, but messy.

**Cost:** old rows accumulate. R2 storage is the dominant cost; a future janitor cron can purge `archived_at < now() - 90 days` if it becomes a real number. Today the volume is too small to bother.

---

## Admin cannot edit other users' posts

**Decision:** `PATCH /api/innovations/:id` and `/api/suggestions/:id` are owner-only-while-`review`. The previous "admin override" path was removed. Admin review continues to live in [[Modules/Engagement|Gamification Admin]] tabs (`/gamification/admin?sub=innovations` / `?sub=suggestions`), where the admin sets status via `POST /:id/decision` rather than mutating the post body.

**Why:**
- A clear separation between *authoring* (owner) and *reviewing* (admin) keeps the audit trail honest. If an admin can rewrite the body of a post they're about to approve, the points award is no longer attributable to the original idea.
- Admin had this power as a quality-of-life feature (typo fixes for non-native speakers). The review console can ship a separate "request edit" affordance later if it becomes necessary; for now the simpler model wins.

**Reverse trigger:** if review back-and-forth between admin and submitter becomes painful enough to warrant a "suggested edit" flow, this decision revisits.

---

## Photo on idea-box posts is optional, image-only

**Decision:** `<PhotoPicker>` (in `SubmitPanel` inside `IdeaList.tsx`) accepts at most one image; submission does not require an image; the backend rejects non-image MIME types or extensions outside the allow-list (`png / jpg / jpeg / webp / heic / gif`).

**Why optional:**
- An interim shape made the photo mandatory; in practice many suggestions ("rename this column", "the export breaks on commas") don't have a useful image to attach. Making it required just produced screenshot-of-text noise.
- Frontend submit drops the "A photo is required" gate; backend keeps the MIME filter as defence-in-depth.

**Why image-only:**
- The cover image renders inline on the card and detail page. Allowing PDFs / videos / audio would mean a heterogeneous gallery (chip + viewer) which is a different module. Keeping the surface to "one optional cover image" matches the X-style social-post mental model.
- Reverse trigger: if engineering pitches start needing decks / mocks / videos, build a separate `<IdeaAttachments>` strip back into the detail page that supports the wider type-set; don't widen the cover slot.

---

## Permission lookups via Set, not array

**Decision:** Both ends of the wire hydrate permissions into a `Set<string>` once per session. `can(perm)` / `canAny(perms)` / `canAll(perms)` on the frontend and `requirePermission(perm)` / `requireAnyPermission(perms)` middleware on the backend are O(1) lookups.

**Why:**
- The catalogue is 42 keys. `Array.includes()` is O(N), called many times per render in heavy pages (`Projects.tsx` has 8 call sites). A 7,000-LOC component re-checking 8 perms on every paint was real wasted work.
- The Set is built from `state.user?.permissions` (frontend) or hydrated alongside `permissions: string[]` on `AuthUser` (backend). Stable until login / role-edit, so the cost is one allocation per session-touch, not per render.
- `AuthContextValue.value` is now `useMemo`-wrapped — every `useAuth()` consumer used to re-render on unrelated `AuthProvider` state ticks (status poll, etc.) because the value object was a fresh literal each render.

**Why both shapes coexist on `AuthUser`:**
- `permissions: string[]` stays for serialisation (the wire format) and for test fixtures that build a fake `AuthUser` without going through `hydrateAuthUser`.
- `permissions_set: Set<string>` is the runtime fast-path. Middleware reads `user.permissions_set ?? user.permissions` so a fixture without the Set still passes the gate via the array.
- `hasPermission(granted, required)` accepts either shape with a runtime branch on `Array.isArray(granted)`.

**`<Gate>` primitive** — opt-in render wrapper exposing the same three checks declaratively. Existing inline `{can("X") && <Foo />}` patterns continue to work; no rewrite required.

**Reverse trigger:** if the catalogue grows past ~200 keys, consider compile-time literal-union types for `Permission` so `can("typo.key")` becomes a TS error instead of a silent `false`. Not worth it at 42.

---

## DataTable mobile view toggle

**Decision:** Each `DataTable` instance gets a mobile-only `mobileView: "cards" | "table"` toggle persisted per `tableId` in `localStorage` (key `dt:mview:${tableId}`). Default `"cards"`. Cards are the recommended shape for mobile reading; table view is opt-in for users who want to see all columns at once and accept horizontal scrolling.

**Why a toggle and not a single best shape:**
- Operators who already know the column set on desktop occasionally want to confirm a specific value (a date, a customer name) without learning a new card layout. The table view they know wins for them, even with the horizontal scroll.
- Cards win for casual scanning and one-cell-at-a-time consumption.
- Per-table persistence means a user can prefer cards for Sales (broad scan) and table for PO (precise lookup) without one global flag fighting the other.

**Cost:** one extra toolbar button on `<sm` and a tiny localStorage write. No backend change.

**Hierarchy upgrade on the card itself** (shipped in the same commit, applies regardless of toggle): brass left rail, display-weight title, fixed-width label column for value-ladder alignment, `tabular-nums` on right-aligned cells, chevron-right when `onRowClick` is set.

---

## Streak metric: distinct counterparties + per-author daily upvote cap + admin_adjust acted_by

Three points-system hardening fixes that ship together:

**1. Streak qualifies on `COUNT(DISTINCT counterparty_user_id)`**, not raw row count. One persistent voter upvoting 100 of an author's posts no longer single-handedly qualifies the author's streak. The threshold meaning shifts from "N events" to "N distinct people", which is what the streak should represent.

**2. Per-author daily cap on `upvote_received` credits.** Both `routes/innovations.ts` and `routes/suggestions.ts` vote handlers gate the points credit on a rolling-24h count from `point_transactions` (default cap 20 = 100 pts/day max from upvotes). The vote row itself still inserts; only the points award is gated. Cap is settings-driven: `points.upvote_daily_cap_per_author`.

**3. `adminAdjust` records `acted_by` in `counterparty_user_id`.** Admin adjustments now surface "Adjusted by <admin name>" in the activity feed automatically because the existing transaction-list query already joins `counterparty_user_id` to `users`. No new column or table needed.

**Why:**
- The audit found three open vectors: streak farming via a single voter, uncapped per-author upvote earning (vote on 200 posts → 1,000 pts), and admin-adjust rows with no actor id. All three are simple fixes that close real abuse paths without changing the user-facing UX.
- Out of scope for the same pass: gift loops between two colluding users (the monthly gifting reset is the existing soft brake) and worker-level rate limiting (per-day cap removes the points-earning incentive — raw vote spam without rewards is just noise).

See [[Modules/Engagement#Streak rollover]] and [[Auth & ACL#Admin audit].


---

## Plus Jakarta Sans replaces JetBrains Mono

**Decision:** `font-mono` alias in `tailwind.config.js` now points to **Plus Jakarta Sans** instead of JetBrains Mono. Manrope retains its body / display role. Numeric alignment (the only thing the monospace bought us) is preserved via a CSS rule that emits `font-variant-numeric: tabular-nums` on every `.font-mono` element.

**Why:**
- The owner / boss flagged JetBrains Mono on the small uppercase eyebrows and numeric chips as feeling too "code-editor-y" for the brand. The labels and numbers carry a lot of the perceived character of the SPA — the eye lingers on them more than on body copy.
- Plus Jakarta Sans was the user's pick. It's geometric, modern, well-supported on Google Fonts, and supports `tabular-nums` via OpenType `tnum`.
- Replacing the family without renaming the alias avoids touching 440 JSX call sites. The `font-mono` className keeps reading as "data / labels / numbers" intent — the actual family is a config detail.

**Why not single-font (Jakarta everywhere, drop Manrope):**
- Manrope is the brand-anchored body face per the brand book. Dropping it is a bigger decision than swapping a secondary face.
- Two-font systems (one body, one data) match every other ERP in the segment and give the eye predictable typographic regions.

**Caveat known at the time of decision:**
- Manrope and Plus Jakarta Sans are both geometric sans-serifs. At small sizes they read similarly. The visual contrast on labels comes from surrounding treatment (10 px, uppercase, `tracking-brand` 0.18em letter-spacing), not the letterforms. If the boss sees the eyebrows and feels they don't pop enough vs body, the follow-up moves are: (a) drop Manrope entirely → single Jakarta system, or (b) replace the display face with something more characterful (a serif headline, a more idiosyncratic sans). Both are different conversations.

**Reverse trigger:** if Jakarta proves too samey vs Manrope at small sizes, swap one of them rather than living with the visual mush.

---

## Migration tracker over re-run-and-swallow

**Decision:** `npm run db:migrate` reads a `_migrations(name TEXT PRIMARY KEY, applied_at TEXT)` tracker table on remote D1 and only executes `.sql` files not already in it. The previous runner iterated every file and swallowed the errors that came back from already-applied migrations.

**Why:**
- The old runner spent 3–5 minutes per invocation hitting wrangler 62 times — every command except the very last one was guaranteed to fail because the schema state was already past it. That's pure latency tax.
- Catching `execSync` errors and printing "skipped — likely already applied" is also dangerous: a *real* failure (corrupt SQL, permission issue, network flake) gets silently lumped in with "already applied", and we wouldn't know.
- A tracker table is the standard pattern. Drizzle Kit, knex, Prisma, Sequelize all do this. The runtime dependency is one extra `SELECT` per invocation.

**Why one tracker table per environment, not one global tracker:**
- Local D1 (via `--local`) and remote D1 are physically separate databases. The tracker lives in whichever DB the wrangler command targets. Today only remote is wired; local could grow its own tracker if we add `db:migrate:local`.

**Why baseline mode (`--baseline`):**
- The first run after this change deploys, the tracker doesn't exist yet. If we just ran the new runner, it would correctly try to apply all 62 files (the tracker is empty), and they'd fail because the schema is already past them. The baseline command short-circuits this: create the tracker + insert all current filenames, **without** executing any SQL. Used once. Future runs only see new files.

**Cost:** one extra DB write per migration applied (the INSERT into the tracker). Negligible.

**Reverse trigger:** none. The old runner's "swallow all errors" pattern hides real failures and wastes time. There's no scenario where it's preferable.


---

## Per-page access model preferred over flat permission keys (2026-05-15)

The flat `<resource>.<verb>` permission catalogue (52 keys + `*`) is
hard to reason about as the surface grows. The new model
([[Auth & ACL#Per-page access model (mig 073)]]) gates UI **by page**
with three levels per (role, page): `none / partial / full`.
"Partial" means something specific per page (Sales: own entries only;
Projects: limited finance view + PIC scope; Petty Cash: no post
button; etc.) — defined in the catalogue, enforced in each page's
component.

### Why

- An admin can describe a role as "what they can see" rather than
  reading a checklist of 30 permission keys
- Hierarchical sub-pages (Projects' list / calendar / finances /
  maintenance) cascade from the parent — admin says "partial on
  Projects" and gets fine-grained per-tab knobs without configuring
  each sub-page
- Backfill rules in [`pageAccess.ts`](backend/src/services/pageAccess.ts)
  translate existing role JSON so the migration is seamless

### Coexistence

`requirePermission` and `requirePageAccess` both run. Phase 2 migrates
remaining surfaces route-by-route; legacy verb keys stay alive in
`permissions.ts` until every consumer is on `requirePageAccess`.

---

## Tasklist sections are the new "stages" (2026-05-15)

The legacy `projects.stage` enum (`draft / setup / live / dismantle /
completed / cancelled`) was the canonical source of progress
information. Today it's replaced — in the **project list view** — by
the project's **active tasklist section** (the lowest-`sort_order`
section with at least one open task).

### Why

The stage enum drifted from how the team actually works. Real
workflow is:

```
Contract → 3D Approval → Operation → Closeout
→ Booth Layout & Setup → Setup & Dismantle Document
→ Expo Map – Competitor Research
```

…driven by the checklist template in Project Maintenance. Sections
already exist (mig 050); using them as stages keeps the source of
truth in one place and reflects admin-side template edits without
schema changes.

### What stayed

- `projects.stage` column remains in the DB so the next-stage
  transition button in the project detail header still works
- StatusDot on the stage-progress strip still reads `STAGE_LABEL[stage]`
- `/calendar/events` server side still selects `p.stage` for
  back-compat — front-end no longer reads it for filtering

---

## Project codes derive from identity fields (2026-05-15)

`PRJ-YYYY-NNN` (opaque counter) → `YYYY-MM-{ORGANIZER|SOLO}-{STATE}-{VENUE}-{BRAND}`.

### Why

- A reader of a code instantly knows the project's organizer, venue,
  brand, and month — no DB lookup needed
- Mirrors the canonical name format from mig 071
- Disambiguation via `-N` suffix keeps codes unique even when two
  projects share every field

### Trade-offs accepted

- Codes can be long (e.g. `2026-04-SYELIN-EV-PLAN-MKTG-PERAK-AEON-KINTA-CITY-AKEMI`)
- Required fields (state, venue, brand) — `createProject` throws if
  any is missing. Block-on-create rather than silent fallback
- One-shot backfill rewrites legacy codes; external systems
  referencing `PRJ-2026-001` etc. become broken links

---

## CI/CD via GitHub Actions, prod-only (2026-05-15)

Two workflows: `ci.yml` (PR gate) and `deploy.yml` (main push →
Cloudflare).

### Why GitHub Actions

Already where the repo lives; no separate vendor. Cloudflare's own
Workers Builds was an alternative but less mature for multi-step
flows (the deploy job re-runs typecheck/tests before pushing).

### Why prod-only

No staging environment yet. Single Cloudflare account, single D1,
single R2. Adding `[env.staging]` to `wrangler.toml` is a future
slice — needs separate seed data and additional secrets. For now,
PR review is the staging gate.

### Why manual D1 migrations

`db:migrate` runs against remote D1; CI never touches it. Migrations
are immutable-after-deploy; coupling them to code deploys would
double the blast radius of a bad migration.

---

## Forbidden page renders inline (URL preserved) (2026-05-15)

Old behaviour: failed `<Guard perm="...">` and `<PageGuard>` checks
silent-redirected to `/`. Users were confused — clicked a nav item,
landed somewhere else, with no explanation.

New behaviour: render
[`Forbidden`](frontend/src/pages/Forbidden.tsx) **inline** at the
same URL. Shows the page key that was rejected (in a muted mono
chip), "Contact an administrator" copy, Go-back + Dashboard buttons.

URL preservation matters: if the admin grants the role page-access
after seeing the screenshot, the user just refreshes — no
re-navigation needed.

---

## SW v3 cache bump after page-access rollout (2026-05-15)

`frontend/public/sw.js` VERSION bumped `houzs-erp-v2` → `v3`. The
service worker's `activate` handler purges any cache key not starting
with `VERSION`, so the bump itself flushes everything. Used here to
recover iPhone Safari clients that were stuck on a stale CSS bundle
post-deploy (screen rendered with no Tailwind classes — JS loaded,
CSS missing or wrong).

Used as a tool: any time a deploy creates a class of stale clients
that won't self-recover, bump `VERSION` to force them to re-fetch
everything on next navigation.

---

## DELETE /api/users/:id?hard=1 (2026-05-15)

The Trash button on the Team page now does what it says ("Delete
permanently") rather than silently soft-deleting. `?hard=1` triggers
a true `DELETE FROM users` with best-effort cleanup of audit /
engagement tables that lack ON DELETE CASCADE.

When a FK reference blocks the delete (active trips, sales entries,
projects PIC'd to the user), the API returns a clear 400 explaining
what's in the way. Admin uses **Disable** instead for users with
real activity.

### Why

The old Remove button promised "This cannot be undone" but actually
just disabled. Two soft-delete paths through the same UI was
confusing. Now: Disable button = soft. Trash button = hard. Each
does what its label says.



---

## 2026-05-15 — ASSR/QMS v3.1 batch decisions

### 9-stage ASSR workflow replaces 6-stage

The legacy 6-stage flow collapsed inspection into "action" and bundled every pickup / handover / ready / delivery move into a single "logistics" stage. Lead-time governance is impossible at that granularity. v3.1 expands to **9 stages** so each step gets its own SLA target snapshot, its own alert thresholds, and its own ownership.

**Stage CHECK constraint widened via full table recreate** (same pattern as mig 036 for `projects`). D1 doesn't support `ALTER TABLE … DROP CONSTRAINT` and `PRAGMA writable_schema` is disabled. The recreate cost was a ~120-line migration listing 57 columns, but the alternative (parallel `stage_v2` column) would have left the codebase reading two columns indefinitely.

Old → new stage values rewritten in the same migration, including `assr_activity.from_value` / `to_value` for `action='stage_change'` rows so the timeline doesn't show stale labels.

See [[Modules/ASSR#v3.1 — 9-stage workflow (mig 074)]].

### Per-stage lifecycle table (`assr_stage_history`)

One row per (case, stage entry). The open row has `exited_at IS NULL`. Captures `entered_at`, `target_days` snapshot at entry, `status`, `skipped` + reason, `alerts_fired` bit-mask, `snoozes_applied`.

Alternative considered: derive the same data from `assr_activity` on read by walking `stage_change` events. Rejected — every dashboard tile would do an O(N) scan of the activity log; the join from `assr_cases` to the open history row is a constant-time lookup via `idx_assr_stage_history_open(assr_id, exited_at)`.

### Lead Time Portal — Normal / Peak / Custom profiles with append-only amendments

Stage targets were tribal knowledge — hardcoded `SLA_HOURS_BY_PRIORITY` map + per-priority `sla_hours` column. Not seasonal, not amendable with audit, not per-stage. v3.1 (proposal §10) gives managers a UI to switch active profile (Normal ↔ Peak ↔ Custom) and amend any target with a required reason ≥10 chars. Every change is captured in `assr_lead_time_amendments`.

**Exactly one profile is active** — enforced at the route layer, not via a partial UNIQUE index. The route's PATCH `/profiles/:id/activate` runs `UPDATE … SET is_active = 0` followed by `UPDATE … SET is_active = 1 WHERE id = ?` in a `db.batch([…])` call so they execute atomically.

**Effective date is "new cases only"** — proposal §10 explicit rule. In-flight cases keep their stamped `lead_time_profile_id` + `stage_target_days` through profile amendments. Lets ops switch to Peak mid-Hari-Raya without disturbing the SLA on already-open cases.

### Alert engine — bit-mask idempotency

`assr_stage_history.alerts_fired` is a bit-mask: 1=entered, 2=half-time, 4=approaching, 8=breach. The scanner runs every 30 minutes via the existing cron slot; on each pass it OR-s in the bits it just fired. Re-running the scanner only sends what hasn't been sent — idempotent.

Alternative considered: separate `alerts_sent (assr_id, stage, event)` table. Rejected — the bit-mask is one column, no JOIN needed, and the 4 events are a stable enum (won't grow). Manager-override sets `alerts_fired = 15` to short-circuit all four events.

### Append-only `assr_activity` — corrections reference prior entry

`assr_activity` already only INSERTs. v3.1 (mig 077) makes the intent explicit by surfacing two columns:

- `is_correction INTEGER NOT NULL DEFAULT 0` — 1 for correction rows
- `references_entry_id INTEGER` — FK to the prior entry being corrected

The "correct a note" endpoint (`POST /:id/notes/:noteId/correct`) writes a NEW activity row with both fields set. The original stays visible in the timeline; the UI threads the correction underneath.

Rejected alternative: edit-in-place + soft-delete the original. Audit value is in seeing BOTH versions; soft-delete hides the original behind a flag the manager has to remember to flip.

### Supplier portal — mirror of customer portal token model

Supplier portal (proposal §6.3) needed token-scoped access to a single (case, supplier). Two reasonable patterns:

- **A. Supplier-as-user**: add `supplier_users` table, manage credentials, supplier logs in
- **B. Token-scoped**: same model as customer portal — token in URL, no login

Chose **B**. Supplier rep workflow is "click link from WhatsApp, see job, update status". Adding a credential lifecycle (provision, password reset, deactivate when supplier rotates staff) is real work. Tokens get revoked when a supplier rotates staff or the case closes — same admin power, less ceremony.

Token is idempotent on (assr_id, creditor_code) — re-clicking "Generate Supplier Link" returns the same active token. Re-issue is explicit via revoke + generate.

### Print artifacts deferred — Lim screenshots = portal pages

The screenshots Mr Lim shared (AFTER-SALES SERVICE REQUEST + SUPPLIER SERVICE REQUEST) are **on-screen portal pages**, NOT print outputs. Easy to confuse — the supplier screenshot has a "Print Supplier Template" button at the bottom, suggesting the layout could ALSO be the print. v3.1 implements them as portal pages first.

The three printable PDF variants (Customer / Supplier / Office) per proposal §12 stay on the roadmap. The existing `/api/assr/print/:id` HTML endpoint continues to serve Office print until the boss shares the print-specific layouts. Decoupling layout from print buys us time without blocking the dashboard or portal work.

### `StatCard.tone` gains "warning"

Existing tones: `default | success | error`. v3.1 dashboard introduced "Pending Review" + "Aging > 3 days" tiles where >0 is attention-worthy but NOT an error. Adding `warning` (`text-amber-700`) matches the existing in-flight badge palette across the app. Two-line change with no migration burden.

### Catch-all `/:id` routes constrained to digits

Hono's `RegExpRouter` (default) is order-sensitive — `app.get("/:id")` declared early swallows any later literal route. `/api/assr/metrics` was returning 400 because `/:id` matched with `id="metrics"`, `parseInt` returned NaN, the handler 400'd.

Fix: constrain the catch-all to digits using Hono's regex param syntax:

```ts
app.get("/:id{[0-9]+}", ...)
app.patch("/:id{[0-9]+}", ...)
```

Alternative considered: re-declare `/metrics` BEFORE `/:id`. Rejected — requires physically moving ~110 lines of route code AND any future literal route under `/api/assr` would need the same dance. The regex constraint is one keystroke per route and protects all future literals.

### Avg-duration metrics clamped to < 365 days

Legacy `assr_cases` rows have anomalous `created_at` (year ~758 AD level — likely AutoCount imports where `closed_at` came from `DocDate` while `created_at` was row-insertion). Naive `AVG(julianday(closed_at) - julianday(created_at))` blew up to 463,343 days when even one outlier matched the filter.

Fix: filter to `julianday(closed_at) > julianday(created_at) AND (julianday(closed_at) - julianday(created_at)) < 365`. Applied to both the legacy `/metrics` headline `avg_resolution_hours` AND the new `/summary` `avg_e2e_days`. Same defensive bound on `creditor_performance.avg_resolution_hours`.

Worth a one-off data cleanup against these rows — see [[Roadmap]] — but not gating.


---

## Demo seed data does NOT belong in numbered migrations

**Date**: 2026-05-21
**Context**: Mig 067 (12 placeholder sales reps with `@example.my`
emails) and mig 069 (a 27-rep test hierarchy) seeded demo data via
numbered migrations. Mig 079 then had to delete them.

**Decision**: Numbered migrations are for **schema changes +
production-required data only** — lookup tables, default roles /
permissions, canonical enum rows. Demo / sample / test rows go in a
one-shot `backend/scripts/seed-*.mjs` script run manually against the
local D1. Precedent: existing `backend/scripts/backfill-project-codes.mjs`.

**Why**: Numbered migrations run in prod. Every new environment now
pays a seed-then-cleanup cost forever (mig 067 inserts 12 rows, mig 069
deletes them and inserts 27, mig 079 deletes those 27 again). Wasteful
and harmless once but ugly forever.

**Captured in**: `CLAUDE.md` under "Coding conventions specific to
this repo" so future Claude sessions see the rule on every load.

---

## Period filters fall back to `created_at`

**Date**: 2026-05-21
**Context**: `/api/assr/metrics` and `/api/assr/summary` filter on
`complained_date >= date('now', '-N days')`. Rows where
`complained_date IS NULL` (legacy imports + manual SQL inserts) were
silently excluded from every window, making 30 / 90 / 180 / 365 day
filters return identical numbers for tenants whose data had gaps.

**Decision**: Use `COALESCE(complained_date, created_at) >= date('now',
'-N days')` everywhere a period filter is applied. `created_at` is
always populated by the schema default, so the fallback is safe.

**Scope**: `/metrics` headline + `ncr` + `issue_categories` +
`resolutions` + `repeat_items` + `repeat_customers` + `creditor_perf`
+ `avg_per_month`; the `/metrics/drill` endpoint's `total_period` /
`closed_period` / `breach_period` / `qa_passed` / `customer_cases` /
`item_cases` cases; `/summary` pulse + funnel + Avg E2E.

Monthly trend also uses the COALESCE pattern + a `HAVING month IS NOT
NULL` guard so malformed date strings don't break the chart.

---

## Page width — full-bleed with growing gutters

**Date**: 2026-05-21
**Context**: Layout's main scroll container, the read-only banner, and
DetailLayout's sticky header all capped at `max-w-[1400px]`. At zoomed-
out viewports (>=1600 px) every page got ~250 px of empty gutter each
side; tables truncated mid-content. User wanted dynamic full-bleed.

**Decision**: Drop the cap entirely from all three sites. Replace with
responsive padding that grows on wide displays:

```
w-full px-4 sm:px-6 lg:px-10 xl:px-12 2xl:px-16
```

Form-heavy pages (Settings, Profile, IdeaDetail) keep their inner
`max-w-*` so readability isn't sacrificed for breadth.

**Why**: Dashboard / table / list content benefits from breathing room
on wide displays; forms don't. Encoding the distinction at the page
level (inner cap) instead of the layout level (outer cap) lets each
page opt into the right behaviour.

---

## Lead Time Portal — schedule profile activation

**Date**: 2026-05-21
**Context**: Public holiday rushes (Hari Raya, CNY) need a Peak profile
swap, but doing it manually on the morning of D-day is error-prone.

**Decision**: Add scheduling — `PATCH /api/assr/portal/profiles/:id/
activate` accepts `{ scheduled_for: ISO, reason? }`. The cron worker
`runScheduledLeadTimeActivations` in the existing `*/30` slot picks
pending rows whose `scheduled_for` has passed and runs them. New
tables: `assr_lead_time_scheduled_activations` (queue) and
`assr_lead_time_activations` (history of actual flips).

**Granularity**: 30 minutes. A schedule set for 08:00 MYT fires on
the next tick after 08:00 — anywhere from 08:00 to 08:30. Acceptable
for "swap at the start of the day" use cases. The schedule modal
notes this explicitly.

**Not bound to MYT**: The picker uses `<input type="datetime-local">`
which is interpreted in the user's local TZ, then converted to ISO
UTC before sending. So managers in different TZs would see different
default values for "tomorrow 00:00", but the stored timestamp is
unambiguous.

---

## PnL drill rows navigate to detail routes

**Date**: 2026-05-21
**Context**: `PnlCalendar` `BucketDetailPanel` linked drill rows to
`?focus=X` URLs (e.g. `/projects?focus=42`). The list page's
`useFocusFromUrl` would then redirect to the detail panel. User-
visible: a flash of the list view before the detail appeared.

**Decision**: Switch every drill row to a direct detail route via
`useNavigate`: `/orders/:docNo` · `/po/:docNo` · `/assr/:id` ·
`/projects/:id`. Sales orders, previously not clickable, are now
clickable too.

**Side effect**: The whole row is the tap target (was a tiny
`ExternalLink` icon). The panel closes before `navigate` fires so the
back button returns to where the panel was opened, not into a closed
panel.

---

## Sales Team auto-syncs from Team Members

**Date**: 2026-05-21
**Context**: `sales_reps` was a separate table from `users` with an
optional `user_id` 1:1 link. Most reps had no login. The boss wanted
real management via Team (set department=Sales) with Sales Team as a
view of those users + sales-specific attributes.

**Decision**: Three convergent paths to the same end state:

1. **Forward (PATCH hook)** — `routes/users.ts` PATCH calls
   `syncSalesRepFromUser` whenever `department_id` is in the body.
2. **Backfill on read** — `routes/sales-team.ts` `GET /reps` calls
   `autoBackfillSalesReps` at the top. Cheap drift check; only does
   write work when there's a gap.
3. **Identity** — `sales_reps.user_id` is the 1:1 link; code, name,
   email seed from the user; position / upline / brands / commission
   stay editable from Sales Team.

**Disabled users**: Not currently filtered out — both paths sync on
department, not status. Easy to add `AND u.status = 'active'` if it
becomes a real problem.

**Standalone reps without user_id** (created via the legacy POST
form) still survive — the cleanup migration (mig 079) only targeted
demo-marker rows, and the sync only manages user-linked rows.

See [[Modules/Sales Team#Auto-sync with Team Members (2026-05-21)]].

---

## `uniqueProjectCode` — swap LIKE for substr

**Date**: 2026-05-21
**Context**: `uniqueProjectCode` in `backend/src/services/projects.ts`
did `SELECT code FROM projects WHERE code = ? OR code LIKE 'base-%'`.
Even with a single `%` wildcard, D1's pattern-complexity guard was
observed to reject the query with "LIKE or GLOB pattern too complex"
during project creation.

**Decision**: Replace LIKE with `substr` prefix comparison:

```sql
SELECT code FROM projects
 WHERE code = ?1
    OR (length(code) > ?2 AND substr(code, 1, ?2) = ?3)
```

Same semantics (exact match OR starts-with-`base-`), no LIKE involved,
still indexable on the `code` column.

**Generalisable**: For prefix matches against generated codes, prefer
`substr(col, 1, ?) = ?` over `col LIKE ? || '-%'`. The LIKE form is
nominally readable but D1's complexity heuristic can reject patterns
that vanilla SQLite would accept.


---

## 2026-05-21 (afternoon) — Verification card, priority lead time, and the rest of the ASSR TODO

A cluster of decisions landed in the same session. Grouped here for
context.

### Verification card owns the Under Verification → Pending Solution gate (mig 081)

Three alternatives were considered for the auto-stage row that
previously had \"page opened\" as its predicate:

1. **Page-opened** — passive read, breaks the gate semantics. Anyone
   bumping the URL would flip the stage. Rejected.
2. **First save in Resolution card** — inverts the flow; Resolution is
   the *next* stage's work product. Rejected.
3. **Time-based (e.g. 24h after entry)** — verification isn't a
   waiting period (5 min for clear-cut, 3 days for waiting on
   customer). Rejected.
4. **Bare manual button** — works, but breaks the field-complete
   pattern every other row in the matrix uses.

**Chosen**: a structured Verification card capturing the QA's actual
decision (`accepted` / `rejected` / `needs_more_info` + root cause).
When `accepted + root_cause_set + stage='under_verification'`, a modal
prompts the advance. `rejected` short-circuits to Completed via a
second modal. `needs_more_info` is a hold. Same predicate-modal-confirm
shape as rows 3-7, so the matrix stays consistent.

See [[ASSR#Verification card (mig 081)]].

### Priority replaces profile as the source of truth for stage lead time (mig 082)

Mig 075 made stage targets a single global profile (Normal / Peak /
Custom). Operationally we wanted Urgent cases to compress every
internal stage and Low-priority cases to extend them, which the
single-profile model couldn't express without manual amendments.

**Chosen**: per-priority × per-stage targets in
`assr_priority_stage_targets`, seeded with sensible defaults (Urgent
12d e2e → Low 30d e2e). The lookup at case creation / stage
transition prefers priority targets, falling back to the active
profile and then to a hardcoded default. The legacy profile system
stays in the database as a soft fallback (never fires when the
priority seed is intact) but its UI is stripped — the Lead Time
Portal page now shows only the priorities × stages matrix.

Snapshot semantics preserved from mig 075: `stage_target_days` is
stamped at stage entry, so editing a priority's targets only affects
future stages. Historic SLAs stay frozen.

See [[ASSR#Priority-driven stage targets (mig 082)]].

### Drop the dashboard from the Service Cases list

The list page had 4 stat cards (Pending Review / SLA Breached /
Completed / Aging) and 2 breakdown panels (By Location / By Category)
at the top. All of these duplicated what Quality Metrics shows in
richer form (with drill-down side panels, period filter, trend chart).

**Chosen**: remove the dashboard entirely from the list. List page is
just filters + table now, matching the Projects list pattern. Quality
Metrics is the single source for breakdowns. Drops one
`/api/assr/summary` round-trip per list view.

The SLA-breach signal — the one alarm someone might want without
clicking into Metrics — is still on the table via the breach column
and the deadline chip on each row.

### Auth middleware: alias `userId` on the context, don't rewrite the readers

Every ASSR route reads `c.get(\"userId\")`, but `middleware/auth.ts`
was only setting `c.set(\"user\", user)`. The `?? 0` fallback wrote
`0` to audit columns on every authenticated request. Mig 081's new
`verified_by` FK then started rejecting these writes outright.

**Chosen**: single-line fix in the middleware — `c.set(\"userId\", user.id)`
after the user load — plus a `userId: number | null` entry on the
typed `ContextVariableMap`. Retroactively fixes audit stamps in 15+
callsites without rewriting any of them. The alternative (touch all
the callers to read `c.get(\"user\").id`) is correct but mechanical
busywork that earns nothing.

### Hide Completed: backend negation, not client-side filter

A client-side filter (drop rows where `stage='completed'` from the
list response) would break pagination — `per_page=50` could yield 30
rows because 20 got filtered out.

**Chosen**: backend `exclude_stage` (Service Cases) / `exclude_done`
(Projects) query params. Server applies the negation in the same
WHERE, pagination stays honest. Disabled at the frontend when the
matching positive filter (`stage=completed` pill / `section=__done`)
is active so the two can't fight.

Projects' negation reuses the same `SECTION_DONE_PREDICATE` constant
the positive filter uses — single source of truth.

### Lead Time pill on case detail header

Small follow-up to make priority-driven SLA visible at a glance.
Considered: a full \"Lead Time\" PanelSection (overkill — same data
is already in the progress tracker). A row in the existing Spec strip
(case detail has no spec strip — that's a Projects pattern).

**Chosen**: a colored chip in the existing stage/priority/resolution
header flex row, between the priority dot and the resolution badge.
Reuses the same rounded-pill styling already used for the resolution
badge. Tone keyed off elapsed/target ratio matching the progress
tracker. Hidden on completed cases.


---

## 2026-06-05 — Project module ADR cluster

A wide release across the Projects module landed in late May / early
June. The decisions below underpin migs 083-088 plus the
non-migration UX rebuilds.

### Per-phase helper crew on `projects` (mig 083)

Setup + dismantle phases each get one driver + two helpers +
outsourced flag, mirroring `trips.helper_1_id` / `helper_2_id` /
`helper_outsourced`. Rationale: a trip linked to a project must be
able to inherit the planned crew via COALESCE; without the project
carrying the crew, the trip would have to start from blank slots.
Same shape across both tables also lets the Driver App show the
"who else is on this phase with me" brief without a join hop.

### Crew-uploaded phase photos live in their own table (mig 084)

`project_phase_photos` is separate from `project_attachments` because
the access model differs. `project_attachments` is "managers may
upload, `projects.write` gates it"; phase photos are "any user
crewed on this phase may upload, no permission key". Folding the two
together would have meant ACL branches inside the upload endpoint
based on category — clearer to keep the tables apart.

### Tasklist absorbs the boss's hardcoded document slots (mig 085)

The PMS template hardcodes named document slots per section (Booth
Layout, Work Permit, Floorplan, Setup Image). Rather than build a
parallel `project_documents` table, mig 085 extended
`project_checklist` with two display knobs (`role_label` +
`display_mode`) so the existing tasklist UI covers every document
slot use case. `role_label` is purely display ("BD" / "DRIVER" /
"SALES PIC"); gating still lives on `required_perm` so a chip change
never accidentally moves a task between users.

### `crew_visible` is opt-in default-0 (mig 086)

Drivers + helpers couldn't see any tasklist task. Mig 086 adds the
flag; default 0 means nothing leaks until admin explicitly flips
the row in Project Maintenance (template) or per-project. Reading
on the driver side is gated by `getUserPhasesOnProject` returning
non-empty, then by `crew_visible = 1`. Drivers can only download
attachments — no edit affordance.

### Sales attendees pick from `sales_reps`, not `users` (mig 087)

`pic_id` points at a `users` row (the project owner). Sales
attendees come from `sales_reps` because not every rep has a
workspace login. Junction is keyed `(project_id, sales_rep_id)`.
The picker uses a new project-scoped endpoint gated on
`projects.write` returning only `id / code / name` — reusing the
existing `/api/sales-team/reps` would have hit `sales_team.read`
which most project roles don't carry, AND leaked phone/email/NRIC.

### Project status is independent from stage (mig 088)

`status` (`confirmed / pending / cancelled`) is the boss-facing
lifecycle indicator + the new calendar tint. `stage` continues to
drive the section tracker (mig 050) and internal workflow. Reasons
to keep them separate:

- The boss thinks in confirm/pending/cancel terms; the team thinks
  in section-progress terms. Coupling them would have forced one
  side to translate.
- A cancelled project still has a stage (it was *somewhere* in the
  flow when cancelled); a pending project may not have any stage
  progress yet.
- Brand colours on the calendar were noise — the boss never used
  the colour to recognise a project, just the name. Switching the
  palette to a 3-colour status tint conveys actually-decision-useful
  info at a glance.

Existing rows backfill to `confirmed` (assumption: they're in the
books). New rows default `pending`.

### Documents-mode toggle removed, not finished

The mig 085 `display_mode='documents'` toggle added a column-header
strip without changing row layout. The boss saw the headers but no
columns. Choice was either to finish the table layout (refactor
`ChecklistRow` to a grid matching the parent's column tracks) or
remove the half-feature. Boss picked remove. DB columns stay
(append-only); future re-implementation can pick up the same flag.

### Project code hidden from rendering

The long machine-generated code (`2026-04-HOMEDEC-KL-KLCC-AKEMI`)
was rendered on ~20 surfaces. The project *name* already carries
state + brand + organizer + venue per mig 071, so the code is
read-noise the team doesn't reference day-to-day. Sweep hides the
render across list / detail / calendar / driver app / notifications
/ chat widget / events tab / inbox subtitle / sales picker.

Data layer untouched: tooltips, iCal `Project: ${p.code}`, PDF tab
title, server-side search-by-code, and every `project_code` type
field stay so the code remains grep-able when someone needs it.

---

## 2026-06-05 — Calendar week starts Monday + mobile horizontal scroll

Two independent calendar fixes that landed together:

### Week starts on Monday

Calendar grid was Sunday-anchored. Boss + team think in Mon-Sun
weeks. Same `(d.getUTCDay() + 6) % 7` formula applied in four
places — week-anchor normaliser, mode-switch snap-to-current-week,
month-grid first-cell offset, and the weekday header label array.

URL `?week=YYYY-MM-DD` values from old bookmarks pointing at a
Sunday auto-shift back to the matching Monday on load — no broken
state.

### Mobile horizontal scroll

Cramming 7 days into a phone-width viewport made each day cell
~50px wide and project pills truncated to illegible. Wrapped the
calendar in `overflow-x-auto lg:overflow-visible` with an inner
`min-w-[1024px] lg:min-w-0`. Below the `lg` breakpoint the calendar
scrolls horizontally; each day cell stays ~146px wide. Desktop
behaviour identical to before.

`lg:` (1024px) not `md:` (768px) because iPad portrait at 768px
still has too little room.

---

## 2026-06-05 — Day modal portals into document.body

`CalendarDayModal` is `position: fixed inset-0` but was rendered
inside the calendar's transformed grid. The CSS spec scopes `fixed`
to the nearest transformed ancestor, so long calendars pushed the
modal off-viewport — user had to scroll to find it. Wrapped the
return in `createPortal(..., document.body)`, same pattern
`MediaLightbox` already uses.

---

## 2026-06-05 — Tasklist row UX

- **N/A button removed.** Default tasklist doesn't need three
  hide-this-task buttons (N/A + Block + Del). Block + Del are
  sufficient; the N/A state continues to load on legacy rows and
  still subtracts from progress.
- **Assigned-to dropdown removed.** Tasks now carry only
  `role_label` (display owner chip) and `required_perm` (completion
  gate). `owner_user_id` stays writable from the backend; we just
  removed the UI for setting it. Reduces clutter in the expanded
  section to just review actions + comments.
- **Icon-with-caption layout.** Each action button stacks icon +
  small uppercase caption (`REVIEW`, `BLOCK`, `CREW`, `DEL`). The
  icons alone weren't intuitive — `MinusCircle` for N/A was easy
  to misread as "remove".
- **Add Task form inside its section.** Single shared form at the
  bottom of the tasklist felt disconnected when clicking a section
  high on the page. Form now renders inside the section loop,
  gated on `addInSectionId === sectionId`.
- **Attachments as a small table.** Card-style chips replaced with
  a four-column table (Name | Uploaded by | Date | _). Image
  thumbnails preserved in the Name cell. Click filename to
  download, trash icon to delete.

---

## 2026-06-05 — ASSR Timeline redesign

Activity PanelSection became a Timeline card with header
("+ Add Note" button), filter pills below, ring-marker rows
anchored to a vertical guide line.

### Note rows skip the bold title

`action === 'note'` and `action === 'customer_comment'` rows
intentionally don't render a title. The CATEGORY pill on the "by"
row already says "Customer-visible" vs "Internal"; bolding the
same fact above the body felt redundant. Body text gets stronger
styling so it absorbs the headline role.

All other action types keep their bold title because they have no
body text to anchor the row meaning.

---

## 2026-06-05 — Customer-visible notes flow through to portal

`POST /api/assr/:id/notes` already accepted `category='customer'`
(mig 064). The customer portal `/api/portal/case` filter was
incomplete — it surfaced customer's own posts + stage_change +
created + survey_submitted, but no path for staff customer-category
notes. Filter widened to also include
`action === 'note' && category === 'customer'`, labelled
"Note from Houzs". Internal (`purchasing`) notes stay hidden — the
visibility model is the same as before, just no longer accidentally
blocking the customer flow.

---

## 2026-06-05 — GMT+8 timezone sweep

The shared formatters in `frontend/src/lib/utils.ts` already
parsed bare SQLite timestamps as UTC (`parseDate` appends `Z`) and
rendered in `APP_TZ = "Asia/Kuala_Lumpur"`. The decision was to
**replace every remaining naive-local renderer** (`.slice(0, 16).replace("T", " ")`,
`d.getHours()`-based helpers) with the shared `formatDateTime` /
`formatTimestamp`.

Reasoning: a customer browsing the portal from any timezone should
see Malaysia time, because that's the time the office staff work
in. Server stores UTC; display layer converts. Local helpers in
individual files were silently parsing unzoned SQLite strings as
the browser's local time, then formatting in the browser's local
zone — two layers of mismatch that happened to cancel out only when
the user was in UTC.

See [[Architecture#GMT+8 timezone — global sweep (2026-06-05)]] for
the call-site list.


---

## 2026-06-08 — API base URL never collapses to same-origin in prod

`frontend/src/api/client.ts` and `frontend/src/portal/portalApi.ts`
both resolved their base as `VITE_API_URL || ""`. When a deployed
build shipped with `VITE_API_URL` unset, the empty base sent every
call **same-origin to the Cloudflare Pages host** instead of the
Worker. Pages' SPA fallback (`/* /index.html 200`) answers any
unmatched path with `index.html`, so:

- a JSON `GET` returned HTML and `res.json()` threw
  `Unexpected token '<', "<!doctype "...` — the customer portal
  rendered its "Unavailable" error state
- a `POST` to a static asset returned **405**, surfacing as the
  intermittent sign-in failure

**Decision:** a shared resolver `frontend/src/lib/apiBase.ts` exports
`API_BASE_URL`, which **never falls back to `""` in a production
build** — it uses the known Worker origin
(`https://autocount-sync-api.houzs-erp.workers.dev`) when
`VITE_API_URL` is missing. Dev still resolves to `""` (Vite proxy /
local `.env`); an explicit `VITE_API_URL` always wins.

**Why a code fallback and not just the CI var:** `VITE_API_URL` is
injected from a GitHub Actions *variable* (`vars.VITE_API_URL` in
`deploy.yml`) and is gitignored locally, so a misconfigured run can
silently ship a same-origin bundle. The fallback makes the frontend
resilient to that; setting the Actions variable remains the
first-line config. See [[Architecture]] for the Pages + Worker
two-origin topology.

---

## 2026-06-08 — Project calendar fits the viewport on mobile (reverts the scroll)

Reverses the 2026-06-05 "mobile horizontal scroll" decision above.
The `overflow-x-auto` wrapper + inner `min-w-[1024px]` made the
month grid scroll sideways on phones; the team preferred the seven
day columns **shrink to fit** the viewport instead. Both classes
were removed, so the grid always fills its container at every width
(the desktop `lg:min-w-0` behaviour was already this).

**Trade-off accepted:** narrow cells truncate project pills more on
phones — the same readability concern the scroll originally solved —
but "fits on screen, no sideways scroll" won. Only the office
[[Projects]] calendar (`ProjectsCalendarView`) changed; the new
driver-app calendar was built fit-to-width from the start.
