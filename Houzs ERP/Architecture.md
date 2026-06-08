---
tags:
  - houzs
  - architecture
updated: 2026-06-05
---

# Architecture

> [!summary]
> Single Worker behind a single SPA. The Worker handles auth, ACL, and database access; the SPA renders a single shell with role-aware routing. State that needs to survive a refresh lives in the URL or the database — never in component memory alone.

## High-level diagram

```mermaid
flowchart LR
    Browser[React SPA<br/>Cloudflare Pages] -->|fetch /api/*| Worker[Cloudflare Worker<br/>Hono]
    Worker -->|prepared SQL| D1[(D1 / SQLite)]
    Worker -->|presigned URLs| R2[(R2 buckets)]
    Worker -.->|future| AutoCount[AutoCount<br/>accounting system]
    Browser -. polls 30s .-> Worker
    Browser -. polls 3s in active project .-> Worker
```

## Backend layout

```
backend/
├── src/
│   ├── index.ts             # Hono app, route mounting, CORS, session middleware
│   ├── routes/
│   │   ├── projects.ts      # CRUD, calendar, finance, brands, event-types, activity, read
│   │   ├── sales.ts         # Sales entries, UDF write-through, status workflow
│   │   ├── notifications.ts # Feed, unread counts, read receipts
│   │   ├── departments.ts   # Department CRUD with hex colour normalisation
│   │   ├── users.ts         # User CRUD, manager linkage, cycle prevention
│   │   ├── trips.ts         # Logistics trips
│   │   ├── orders.ts        # Sales orders (AutoCount-shaped)
│   │   └── …
│   ├── services/
│   │   ├── auth.ts          # Session lookup, AuthUser shape
│   │   ├── permissions.ts   # Permission catalogue + role helpers
│   │   ├── projectAcl.ts    # PIC scope + access level — see [[PIC Scoping]]
│   │   └── customFields.ts  # UDF read/write helper
│   └── db/
│       └── migrations/      # 000_init.sql … 045_project_reads.sql
└── wrangler.toml            # D1 + R2 bindings
```

## Frontend layout

```
frontend/src/
├── App.tsx                  # Routes, providers, driver-only auto-redirect
├── auth/AuthContext.tsx     # session + can(perm) helper
├── components/
│   ├── Layout.tsx           # Sidebar + TopNavbar + main outlet
│   ├── TopNavbar.tsx        # Desktop: breadcrumb + search + presence + bell + profile
│   ├── Sidebar.tsx          # Mobile-first nav, lg:hidden chrome wrapped
│   ├── DetailLayout.tsx     # Pushes breadcrumbs to context
│   ├── NotificationBell.tsx # Popover with unread-only feed
│   ├── PresenceIndicator.tsx# Compact navbar version
│   ├── PresencePanel.tsx    # Sidebar version with hover popover
│   └── BrowserPushSink.tsx  # Invisible — fires native banners
├── hooks/
│   ├── useNotifications.tsx # Provider + 30s poll, pause on hidden
│   ├── useBreadcrumbs.tsx   # Page → navbar bridge
│   └── usePresence.tsx      # Active-now feed
└── pages/
    ├── Projects.tsx         # ⚠️ ~5k LOC — split candidate (see [[Roadmap]])
    ├── Sales.tsx
    ├── Team.tsx             # Members + Roles + Departments + Org Chart
    └── …
```

## Cross-cutting patterns

### URL-driven view state

Filters, tabs, modes — all in `useSearchParams`. When something matters enough to share via link, it goes in the URL. localStorage is a fallback for personal preferences only.

### Reading vs writing breadcrumbs

`DetailLayout` calls `useSetBreadcrumbs([...])` so the [[Notifications & Chat|TopNavbar]] can render them. List pages don't bother — `TopNavbar` falls back to a route-derived label.

### Polling layer

A small polling hook is the closest thing to "realtime" — see [[Polling Strategy]]. The hook respects `document.visibilityState` so a hidden tab is silent.

### ACL fragment

Repeated everywhere a SQL list of projects is built:

```sql
COALESCE(p.pic_id, p.created_by) IN (?, ?)  -- [self_id, manager_id]
```

This is duplicated across `list`, `calendar`, `finance/by-project`, `finance/lines`. Extracting it to a shared helper is on the [[Roadmap]].

See also: [[Tech Stack]] · [[Auth & ACL]] · [[PIC Scoping]]


---

## Concrete reference

### File sizes today (2026-04-27)

| File                                            | LOC    | Notes                                      |
| ----------------------------------------------- | -----: | ------------------------------------------ |
| `frontend/src/pages/Projects.tsx`               |  6,230 | Split candidate — biggest blast radius     |
| `backend/src/routes/projects.ts`                |  2,278 | 74 route handlers in one file              |
| `frontend/src/pages/Team.tsx`                   |  1,423 | Members + Roles + Departments + Org Chart  |
| `frontend/src/pages/Sales.tsx`                  |    908 | UDF-driven entry form                      |
| `backend/src/services/projectAcl.ts`            |     62 | The whole scoping mechanic — small on purpose |
| `backend/src/services/permissions.ts`           |     93 | Permission catalogue                       |

### Backend route folders (35 files in `routes/`)

```
assr · assr_print · auth · balance · creditors · delivery · departments
events · finance · fleet · inbox · logs · lorries · maps · notifications
orders · overdue · planner · po · portal · presence · projects
projects_print · roles · sales · search · settings · stockItems · survey
sync · track · trips · udf · users · warehouses
```

### Migrations applied (45 total, latest = `045_project_reads.sql`)

Notable recent ones:

| Migration                         | What it added                                          |
| --------------------------------- | ------------------------------------------------------ |
| `039_org_hierarchy_and_pic.sql`   | `users.manager_id`, `projects.pic_id`, `roles.scope_to_pic` |
| `040_departments.sql`             | `departments` table + `users.department_id`           |
| `041_sales_entries.sql`           | `sales_entries` with status workflow                   |
| `042_sales_person_role.sql`       | Sales Person role preset                               |
| `043_backfill_project_pic.sql`    | `pic_id = created_by` for legacy rows                  |
| `044_brand_config.sql`            | `project_brands` table + `projects` rebuild            |
| `045_project_reads.sql`           | Per-user × per-project last-read timestamp             |

### `projects` columns (current shape after `044_brand_config.sql`)

```
id · code · name · stage · start_date · end_date · organizer · state · venue
venue_address · brand · event_type_id · booth_no · size_sqm · notion_url
notes · created_by · created_at · updated_at · archived_at · archived_by
setup_start_at · setup_end_at · dismantle_start_at · dismantle_end_at
setup_driver_user_id · setup_lorry_id · dismantle_driver_user_id
dismantle_lorry_id · banner_message · banner_tone · payment_status
payment_proof_r2_key · payment_proof_file_name · payment_notes
payment_updated_at · payment_updated_by · pic_id
```

37 columns. `state` is still in the schema (legacy) but ignored by the UI — the venue carries the canonical state.

### Stage CHECK (still enforced at DB)

```sql
stage IN ('draft','planning','build','live','teardown','closed','cancelled')
```

The brand CHECK was removed in `044_brand_config.sql`. Brand validation now happens in the app layer + `project_brands` lookup.


---

## Mobile shell (added)

> [!summary]
> The mobile experience is a fixed bottom-tab rail with five slots and a centre-raised "Menu" button that opens a bottom-sheet modal. Combined with auto-card-view tables on the same breakpoint, lists stop forcing horizontal scroll and the sidebar drawer becomes desktop-primary.

### Bottom tab rail (`frontend/src/components/MobileTabBar.tsx`)

```
[ Home ] [ Logistic ] [ Menu* ] [ ASSR ] [ Profile ]
```

- The middle `Menu` slot is a raised brass disc — `-translate-y-3`, `h-14 w-14`, `border-2 border-surface bg-accent`, blurred glow halo behind it. Distinct visual so it reads as the "all-things" affordance, not just another tab.
- The four side tabs auto-balance around the centre: a permission-filtered tab disappearing doesn't break the layout — the remaining tabs split evenly so the raised disc stays middle.
- iOS safe-area honoured (`pb-[env(safe-area-inset-bottom)]`).
- Brass hairline `before:absolute …gradient-to-r…via-accent/45` above the rail echoes the [[Modules/Projects|PageHeader]] eyebrow motif.

### Menu modal

Bottom-sheet via `createPortal`, `animate-rise`. Two-column grid of permission-filtered destinations:

- Projects · Sales Orders · Delivery · Purchase Orders · Inbox (with unread badge from `useNotifications`) · Team · Settings

Each tile has an icon plate, label, optional description; hover state inverts the plate to filled brass.

### Card-view tables (`components/DataTable.tsx`)

Below `sm` breakpoint the real `<table>` is `hidden` and the same rows render as **stacked cards**:

- First visible column → card title (14 px semibold)
- Remaining columns → `<dl>` of mono-cap labels + values
- Inherits `onRowClick`, `getRowClassName`, column `align` / `className`
- Loading / error / empty states each have card-shaped variants
- Keyboard-accessible (Enter / Space) when clickable

### Compact mobile PageHeader

`mb-4 pb-3` (vs `mb-6 pb-5` on desktop), 19 px title (vs 22 → 28), tighter eyebrow + actions.

### Pill / tab strip overflow fix

The shared `TabStrip` and `FilterPills` (used by 7 + 8 pages respectively) and the ad-hoc tab strips in `pages/Logistics.tsx` and `pages/DriverProfile.tsx` now scroll horizontally inside their own container instead of pushing the page wider:

```
no-scrollbar -mx-4 flex … overflow-x-auto px-4 sm:mx-0 sm:px-0 [&>*]:shrink-0
```

Bottom border lifted to outer wrapper so the rule spans full width while tabs scroll past it.

### FAB clearance

`FloatingChatWidget` lifts above the new tab rail on mobile:

```
bottom-[calc(theme(spacing.20)+env(safe-area-inset-bottom))] lg:bottom-5
h-12 w-12 lg:h-14 lg:w-14
```

Panel uses the same calc so it docks over the FAB instead of being clipped under the rail.

---

## File sizes refreshed (2026-04-28)

| File                                                   | LOC    | Notes                                                    |
| ------------------------------------------------------ | -----: | -------------------------------------------------------- |
| `frontend/src/pages/Projects.tsx`                      |  6,303 | Still split candidate; in-project Sales section + Phase chip + Trip CRUD touches netted slight growth |
| `frontend/src/pages/Trips.tsx`                         |  1,238 | New `EditTripPanel` + per-row CRUD added                 |
| `frontend/src/components/ProjectChat.tsx`              |    451 | New — extracted from Projects.tsx                        |
| `frontend/src/components/FloatingChatWidget.tsx`       |    395 | New — FAB + bottom-sheet panel                           |
| `frontend/src/components/MobileTabBar.tsx`             |    343 | New — bottom rail + Menu modal                           |
| `backend/src/routes/projects.ts`                       |  2,310 | +1 endpoint: PUT checklist reorder                       |
| `backend/src/routes/trips.ts`                          |    408 | +2 endpoints: hard delete + bulk clear history           |
| `backend/src/routes/assr.ts`                           |  1,138 | issue_category at intake; summary now groups by it       |
| `backend/src/routes/events.ts`                         |    276 | Merges synthetic project events into the feed            |

---

## Endpoints added since the last sync

| Endpoint                                                                | Purpose                                                  |
| ----------------------------------------------------------------------- | -------------------------------------------------------- |
| `PUT  /api/projects/checklist-templates/:id/items/reorder`              | Drag/arrow-driven reorder; renumbers `seq` in 10s        |
| `DELETE /api/trips/:id/permanent`                                       | Hard delete (terminal status only); cascades fleet FKs   |
| `DELETE /api/trips/history/clear`                                       | Bulk hard delete; optional `?warehouse=` scope           |
| `GET  /api/events`                                                      | Now merges project setup/dismantle synthetic rows        |
| `GET  /api/notifications`                                               | Now joins `project_start_date` + `project_end_date`      |
| `POST /api/assr`                                                        | Now accepts optional `issue_category`                    |

No new migrations since `045_project_reads.sql` — current schema head holds.


---

## Drizzle scaffold (2026-04-28)

Backend grew an ORM layer alongside the existing raw-SQL paths. New code uses Drizzle; old code stays raw until each handler is converted.

```
backend/
└── src/db/
    ├── schema.ts        # Typed mirror — users, roles, departments, projects,
    │                    # project_brands, user_brands. Added incrementally
    │                    # as routes get converted.
    ├── client.ts        # getDb(env) factory, per-request, no module cache
    └── migrations/      # Hand-written .sql, unchanged. Drizzle-kit is for
                         # type-gen / diff only — never the runner.
```

`drizzle.config.ts` lives at backend root, points at the schema, dialect `sqlite`, driver `d1-http`. Used for `drizzle-kit generate` only.

First handlers converted: `services/auth.ts::hydrateAuthUser` (auth user enrichment + brand scope), `routes/projects.ts::canPicProjectBrand` (brand-on-PIC validation), `routes/projects.ts` CSV import (brand allow-list lookup), `routes/users.ts::PUT /:id/brands` (per-user brand picker save).

See [[Decisions#Drizzle ORM adopted alongside raw SQL]].

## Migrations applied (49 total, latest = `049_user_brands.sql`)

| Migration                          | What it added                                          |
| ---------------------------------- | ------------------------------------------------------ |
| `046_unlock_system_roles.sql`      | `is_system = 0` flip for all roles except Owner; seeded IT Admin |
| `047_sales_hierarchy_roles.sql`    | Sales Director role; widened Sales Person with `projects.chat`   |
| `048_department_brands.sql`        | (Reverted) Dept-level brand allow-list                 |
| `049_user_brands.sql`              | `user_brands(user_id, brand)` — current brand source   |

## File sizes refreshed (2026-05-… running)

| File                                                   | LOC    | Notes                                                    |
| ------------------------------------------------------ | -----: | -------------------------------------------------------- |
| `frontend/src/pages/Projects.tsx`                      |  6,400 | Calendar palette dynamic, PIC picker brand-aware         |
| `frontend/src/pages/Team.tsx`                          |  1,560 | OrgChart dept filter + brand chips + UserBrandsPanel     |
| `backend/src/routes/projects.ts`                       |  2,330 | `canPicProjectBrand` + scope swap                        |
| `backend/src/routes/users.ts`                          |    430 | `?brand=`, `GET/PUT /:id/brands`, brands in list payload |
| `backend/src/services/auth.ts`                         |    180 | Drizzle hydration + brand UNION                          |
| `backend/src/services/projectAcl.ts`                   |    105 | `getProjectScope` + brand check in `canSeeProject`       |

## ExpandableText component

`frontend/src/components/ExpandableText.tsx` — line-clamps to N lines with auto-detect overflow (`ResizeObserver`), shows "Show more / Show less" inline. Click stops propagation so it nests safely inside clickable rows. Single-line truncations on identifiers stay on plain `truncate` + `title` for hover tooltip; multi-line content (complaint summaries, activity feed previews, PO/SO line descriptions) uses ExpandableText.

## DefinitionList no longer truncates

`components/DetailLayout.tsx::DefinitionList` `dd` cells switched from hard `truncate` to `min-w-0 break-words` + `title` (when value is a string). Long values now wrap to two lines instead of getting clipped. Used by SO, PO, Trip, Lorry, Driver, Project finance summaries.

## Header field row layout — PO + SO

PO + SO detail pages restructured: the side aside (Header Fields / Order / Address / Notes) moved to a full-width row above the line-items table. `DetailGrid` with `DetailMain`/`DetailAside` retired on these pages — content runs full canvas.

## 403 toast pipeline

`api/client.ts` exports `onForbidden(fn)`; `useToast` subscribes inside `ToastProvider`. Body parsed as `{"error": "..."}`. Same-message dedupe within 1.5s prevents double-fire when a page also catches and toasts manually. Used by every brand-validation 403 + every legacy `requirePermission` rejection.


---

## Drizzle conversion progress refresh (2026-04-28)

**13 of 25 routes** converted to Drizzle. Remaining ~12 stay on raw SQL until each handler is touched for another reason.

| Batch | Routes converted                                                  |
| :---: | ----------------------------------------------------------------- |
| 1     | `notifications.ts` · `roles.ts` · `departments.ts`                |
| 2     | `events.ts` · `users.ts` (full) · `trips.ts` (route file)         |
| 3     | `orders.ts` · `po.ts` · finance reads inside `projects.ts`        |
| 4     | `creditors.ts` · `balance.ts` · `overdue.ts`                      |
| Auth  | `services/auth.ts::hydrateAuthUser` (with `user_brands` UNION)    |

Targeted for May (see `[[../OKR/May/2026-05 OKRs]]` Obj 1):
- `assr.ts` (1,138 LOC) — biggest single file
- `sales.ts`, `inbox.ts`, `auth.ts`
- Service layers: `services/projects.ts`, `services/trips.ts`, `services/delivery.ts`, `services/fleet.ts`, `services/assr.ts`
- `projectScopeWhere(user)` helper to collapse the 3 hand-written PIC + brand WHERE callsites

## New shared components (2026-04-28)

| Component                                       | Use sites                                                                  |
| ----------------------------------------------- | -------------------------------------------------------------------------- |
| `components/RowActionsMenu.tsx`                 | Project Maintenance (5 row types) · per-task attachment chip               |
| `components/ColorPicker.tsx`                    | BrandManager · DepartmentEditor                                            |
| `components/ProjectGantt.tsx`                   | Per-project Gantt view in the Tasklist panel                               |
| `components/ExpandableText.tsx`                 | ServiceCases complaint, Notifications activity, FloatingChatWidget, PO/SO line tables, FieldRow, DefinitionList |
| `components/MobileTabBar.tsx`                   | Mobile bottom-tab rail                                                     |
| `components/FloatingChatWidget.tsx`             | Global chat FAB                                                            |
| `components/ProjectChat.tsx`                    | Extracted from Projects.tsx                                                |

## File-size refresh (2026-04-28)

| File                                                   | LOC    | Notes                                                  |
| ------------------------------------------------------ | -----: | ------------------------------------------------------ |
| `frontend/src/pages/Projects.tsx`                      |  ~6,800 | Tasklist redesign + Gantt added; CollapsibleDetails removed; still split candidate |
| `backend/src/routes/projects.ts`                       |  2,671 | +Section CRUD + tasklist attachment endpoints           |
| `backend/src/routes/assr.ts`                           |  1,138 | Untouched this round — Batch 5 candidate                |
| `frontend/src/pages/ProjectMaintenance.tsx`            |  ~1,000 | Section management + drag-and-drop + Mgmt-review flag   |
| `backend/src/db/schema.ts`                             |   ~330 | Drizzle schema for converted tables                     |
| `frontend/src/components/ProjectGantt.tsx`             |   ~330 | New                                                    |
| `frontend/src/components/RowActionsMenu.tsx`           |   ~140 | New                                                    |
| `frontend/src/components/ColorPicker.tsx`              |   ~135 | New                                                    |

## Migrations applied (50 total, latest = `050_tasklist_sections_and_attachments.sql`)

| Migration                                                | What it added                                          |
| -------------------------------------------------------- | ------------------------------------------------------ |
| `046_unlock_system_roles.sql`                            | `is_system = 0` flip for all roles except Owner; seeded IT Admin |
| `047_sales_hierarchy_roles.sql`                          | Sales Director role; widened Sales Person with `projects.chat`   |
| `048_department_brands.sql`                              | (Reverted) Dept-level brand allow-list                 |
| `049_user_brands.sql`                                    | `user_brands(user_id, brand)` — current brand source   |
| `050_tasklist_sections_and_attachments.sql`              | `project_checklist_sections` + template equivalent + `requires_review` flag + per-task `project_checklist_attachments` |

## Endpoint inventory delta (since last sync)

Added:

- `POST /api/projects/:id/sections` · `PATCH /api/projects/sections/:sectionId` · `DELETE /api/projects/sections/:sectionId` · `PUT /api/projects/:id/sections/reorder`
- `POST /api/projects/checklist-templates/:id/sections` · `PATCH /api/projects/checklist-templates/sections/:sectionId` · `DELETE /api/projects/checklist-templates/sections/:sectionId` · `PUT /api/projects/checklist-templates/:id/sections/reorder`
- `PUT /api/projects/checklist/:itemId/attachments` · `DELETE /api/projects/checklist/attachments/:attId`
- `GET /api/users/:id/brands` · `PUT /api/users/:id/brands`

Modified surface:

- `POST /api/projects/:id/checklist` and `PATCH /api/projects/checklist/:itemId` accept `section_id`
- Template item POST/PATCH accept `section_id` + `requires_review`
- `GET /api/projects/:id` returns `sections[]`, `section_progress[]`, `checklist_attachments[]`
- `GET /api/users` returns `brands: string[]` (GROUP_CONCAT subquery, US-separator split)


---

## Migrations applied (54 total, latest = `054_checklist_due_offset.sql`)

| Migration                                            | What it added                                                       |
| ---------------------------------------------------- | ------------------------------------------------------------------- |
| `051_sales_entries_payment_split.sql`                | `ref_no`, `deposit_amount`, `deposit_payment_type`, `sales_person_id` on `sales_entries`. Backfills sales_person from created_by. |
| `052_sales_entries_customer_contact.sql`             | `customer_address`, `customer_phone` on `sales_entries`. B2C contact for post-event balance chase. |
| `053_simplify_project_stages.sql`                    | Stage enum 7 → 5: planning+build → setup, teardown → dismantle, closed/cancelled → completed. Full-table rebuild with self-heal `DROP IF EXISTS projects_rebuild`. |
| `054_checklist_due_offset.sql`                       | `due_offset_days` on `project_checklist`. Backfilled via `julianday` diff. Source of truth for tasklist auto-shift on `start_date` change. |

Migrations 051–054 all carry the standard "fix forward in a new file if anything turns out wrong" disclaimer — see [[Decisions#Migration discipline]].

---

## DataTable.mobileCard prop (2026-04-30)

> [!summary]
> `DataTable` gained an optional `mobileCard` prop that customises the mobile (`<sm`) card layout per consumer. Purely additive — every existing caller keeps today's labelled-stack behaviour because the prop defaults to undefined.

### Prop shape

```ts
mobileCard?: {
  /** Column key used as card title. Defaults to first visible column. */
  primary?: string;
  /** Ordered keys to show below the title. Defaults to remaining visible. */
  cells?: string[];
  /** "stack" (today) | "grid-2" — two equal columns, value-only. */
  layout?: "stack" | "grid-2";
  /** Hide `<dt>` labels even in stack layout. Default false (true if grid-2). */
  hideLabels?: boolean;
};
```

### Resolution

- `primaryCol` = column matching `mobileCard.primary` ?? first visible column.
- `cellCols` = lookup of `mobileCard.cells` (preserves render / align / className), or remaining visible minus primary when omitted.
- `grid-2`: `<dl className="grid grid-cols-2 gap-x-3 gap-y-1">`, only `<dd>` (no `<dt>`). hideLabels implicit.
- `stack`: today's `grid-cols-[auto_1fr]` with `<dt>` + `<dd>`. `hideLabels` collapses to a single column of `<dd>` only.

### First consumer

`components/QueueTab.tsx` Trips Queue table:
```tsx
mobileCard={{ primary: "doc_no", cells: ["warehouse", "doc_date", "expiry_date"], layout: "grid-2" }}
```

Cards on phones now show doc_no as the title and `[warehouse]  [doc_date]  [expiry_date]` in a 2-col value-only grid — no labels eating space. Other tables stay on the labelled stack until they ask for the prop.

---

## New shared components (2026-04-30)

| Component                                       | Use sites                                                  |
| ----------------------------------------------- | ---------------------------------------------------------- |
| `components/Carousel.tsx`                       | Static-class horizontal swipe row that collapses to a CSS grid at a configurable breakpoint (`sm` / `md` / `lg`). 85% width per snap cell so the next card peeks. |
| `components/EmptyState.tsx`                     | Centred icon + title + description + optional action. Replaces the prior ad-hoc empty rows across 13+ list pages. |

Plus the `components/Skeleton.tsx` surface gained `ListSkeleton` for stacked list-row placeholders during initial loads.

`hooks/useStickyFilters.ts` is now a real hook file (was inlined inside several pages). Persists allow-listed URL params to localStorage; restore-side `pluck()` filters legacy non-allow-listed keys (added with the Logistics inner-tab rename — keeps stale storage from polluting the URL).

---

## File sizes refreshed (2026-04-30)

| File                                                   | LOC    | Notes                                                    |
| ------------------------------------------------------ | -----: | -------------------------------------------------------- |
| `frontend/src/pages/Projects.tsx`                      |  ~6,800 | Tasklist auto-shift wiring + stage chip rewrite for 5-value enum |
| `frontend/src/pages/Trips.tsx`                         |  1,250 | Sub-tab key rename + filter-row mobile sizing             |
| `frontend/src/pages/Fleet.tsx`                         |    400 | Sub-tab key rename + whitelist guard                      |
| `frontend/src/components/DataTable.tsx`                |    700 | `mobileCard` branch in mobile render                      |
| `frontend/src/components/MobileTabBar.tsx`             |    343 | MenuModal mirrors full Sidebar nav tree (NAV_TABS export) |
| `backend/src/routes/sales.ts`                          |  ~960 | +deposit/balance + customer contact + reassign           |
| `backend/src/services/projects.ts`                     |  ~1,490 | `redateChecklistFromOffsets`, date-range validation       |


---

## Engagement / Houzs Points (mig 055)

A new top-level module landed (Phase 1 of three). See [[Modules/Engagement]] for the full surface; the architectural ripples are:

### Cron triggers (now two distinct cadences)

```toml
# backend/wrangler.toml
crons = [
  "0 2 * * *",   # daily 02:00 UTC — projects digest, streak rollup, leaderboard refresh
  "0 0 1 * *",   # 1st of month, 00:00 UTC — monthly gifting reset (NEW)
]
```

`backend/src/index.ts::scheduled` branches on `event.cron`:
- daily branch wraps `recomputeWeeklyStreaks(env)` + `refreshAllLeaderboards(env)` in `event.waitUntil(...)` next to the existing project digest job
- monthly branch fires `resetMonthlyGifting(env)`, which is keyed on `gifting_reset_at = YYYY-MM-01` so re-runs no-op

### `AuthUser` shape extension

`hydrateAuthUser` now also returns `points_balance`, `gifting_balance`, `current_streak` from the same row as the existing user fields — no extra round-trip.

### Notifications payload extension

`GET /api/notifications` returns the same three fields. `useNotifications` exposes them via context; the `<PointsChip>` topbar component reads from there with no second poller. See [[Modules/Engagement#Polling payload extension]] and [[Polling Strategy]].

### Migrations applied (55 total, latest = `055_houzs_points.sql`)

| Migration                          | What it added                                                  |
| ---------------------------------- | -------------------------------------------------------------- |
| `055_houzs_points.sql`             | 4 columns on `users` (`points_balance`, `gifting_balance`, `gifting_reset_at`, `current_streak`) + 4 new tables (`point_transactions`, `user_streak_weeks`, `leaderboard_cache`, `gamify_settings`) + 7 seeded settings rows + initial gifting grant for every active user |

### File-size deltas (2026-04-30, post-mig 055)

| File                                                   | LOC    | Notes                                                  |
| ------------------------------------------------------ | -----: | ------------------------------------------------------ |
| `backend/src/services/points.ts`                       |    574 | New — points service (award / transfer / spend / streak / leaderboard) |
| `backend/src/routes/gamify.ts`                         |    311 | New — 11 endpoints                                     |
| `frontend/src/pages/Gamification.tsx`                  |    510 | New — 3 sub-tabs                                       |
| `frontend/src/components/SendPointsButton.tsx`         |    243 | New — popover gift trigger                             |
| `frontend/src/components/StreakBoard.tsx`              |    116 | New — 26-week heatmap                                  |
| `frontend/src/components/PointsChip.tsx`               |     64 | New — topbar pill (points + streak)                    |
| `backend/src/services/auth.ts`                         |   ~190 | +3 column SELECTs in `getUserBySession`/`getUserById`  |
| `backend/src/routes/notifications.ts`                  |   ~225 | +1 `users` SELECT, +3 fields in JSON                   |
| `frontend/src/hooks/useNotifications.tsx`              |   ~170 | Context grew `pointsBalance` / `giftingBalance` / `currentStreak` |

### `NAV_TABS` addition

`frontend/src/components/Sidebar.tsx::NAV_TABS` gained `{ to: "/gamification", label: "Engagement", icon: Trophy }` between Team and Settings — no `perm` field per [[Decisions#No permission gates on user-facing gamification]]. Mobile `MenuModal` mirrors it automatically.


---

## Engagement Phase 2 + 3 (mig 056 + 057)

The award shop and idea boxes landed alongside the Phase 1 foundation, so the Engagement module is now a single cohesive surface. See [[Modules/Engagement]] for the schema, endpoint inventory, and frontend layout. The architectural ripples:

### Migrations applied (57 total, latest = `057_idea_boxes.sql`)

| Migration                      | What it added                                                              |
| ------------------------------ | -------------------------------------------------------------------------- |
| `056_award_shop.sql`           | `awards` (catalog) + `award_redemptions` (lifecycle: pending → shipped → delivered, or cancelled with `redeem_refund` ledger row) |
| `057_idea_boxes.sql`           | `innovations` (5-stage), `suggestions` (3-stage), `votes` (polymorphic UNIQUE on `(target_type,target_id,user_id)`) |

### Backend route folders (38 files in `routes/`)

```
... existing 35 ... + gamify · awards · innovations · suggestions
```

`/api/awards/*` reuses the `POD_BUCKET` R2 binding for catalog images (key prefix `award/{id}/{ts}-{filename}`). Same binding the trip POD photos and checklist attachments already use — no `wrangler.toml` change.

### Frontend route mounts (App.tsx)

```
/gamification          (Phase 1)
/gamification/admin    (Phase 2)
/innovations           (Phase 3)
/suggestions           (Phase 3)
```

None gated — engagement endpoints are open to every authed user; admin endpoints check `*` server-side. See [[Decisions#No permission gates on user-facing gamification]].

### NAV_TABS structural change

The flat `{ to: "/gamification", label: "Engagement", icon: Trophy }` entry was promoted to a `groupId="engagement"` parent with four children (Houzs Points / Award Shop / Innovations / Suggestions). Mobile MenuModal mirrors the tree automatically.

### Cron schedule deploy note

The new `0 0 1 * *` monthly trigger was already added in mig 055. Cloudflare's free-tier 5-cron cap can return `Workers/limits` errors when re-applying schedules even though the worker code itself uploads cleanly — the existing schedule remains in effect, no functional impact. If a future deploy needs more triggers, consolidate inside the existing daily 02:00 batch instead of adding a 6th line.


---

## Migrations applied (60 total, latest = `060_petty_cash.sql`)

| Migration                       | What it added                                                                                                       |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `058_user_profile_pic.sql`      | `users.profile_pic_r2_key` (nullable). Single column, no table changes. R2 key prefix `profile-pic/{user_id}/...`   |
| `059_idea_attachments.sql`      | `idea_attachments` polymorphic table — `target_type CHECK ('innovation','suggestion')`, soft-archive via `archived_at` |
| `060_petty_cash.sql`            | `petty_cash_entries` — single-float ledger, `direction CHECK ('in','out')`, `amount_cents` always positive, optional R2 receipt |

See [[Modules/Engagement#Profile pictures (mig 058)]], [[Modules/Engagement#Idea attachments (mig 059)]], and [[Modules/Petty Cash]].

---

## Backend route folders (40 files in `routes/`)

```
... existing 38 ... + ideaAttachments · pettyCash
```

`/api/idea-attachments/*` and `/api/petty-cash/*` reuse the existing `POD_BUCKET` R2 binding (key prefixes `idea-attach/{target}/{id}/...` and `petty-cash/{entry_id}/{ts}-{name}`). No `wrangler.toml` change.

---

## Mobile shell refresh (2026-04-30)

The bottom tab rail composition changed. The original `[Home][Logistic][Menu*][ASSR][Profile]` shipped early in the project when only ops staff used the mobile shell; now that engagement (gifts, shop, leaderboard) and finance (petty cash) drive most mobile traffic, the rail moves to:

```
[ Home ] [ Points ] [ Menu* ] [ Shop ] [ Profile ]
```

- **Logistics** + **ASSR** removed — they were always thin on mobile (no per-row action surface) and the Menu modal continues to hold them.
- **Points** and **Shop** added — engagement is the most-used personal surface; promoting it to the rail saves a tap from every interaction.
- **Profile** now renders `<Avatar size={28} ring={isActive}>` instead of the generic `CircleUser` icon. The avatar updates immediately after a self-upload because the `Avatar` component's `cacheKey` is keyed on `profile_pic_r2_key`.

The raised brass `Menu` slot still lifts a bottom-sheet that mirrors the (newly-grouped) `NAV_TABS`, so any sidebar entry remains reachable from mobile in two taps. See [[Modules/Engagement#Sidebar reorg (2026-04-30)]].

---

## Pull-to-refresh — global, F5 semantics

> [!summary]
> A single `<PullToRefresh>` is mounted inside `Layout.tsx` around the centred content div. The default `onRefresh` is `window.location.reload()`, so any page rendered through Layout gets browser-native F5 behaviour from a top-of-scroll downward swipe. Per-page wrappers were removed.

### Component shape (`frontend/src/components/PullToRefresh.tsx`)

- Walks up to find the closest scroll ancestor; only engages when its `scrollTop === 0`.
- **Touch listeners only** (`touchstart` / `touchmove` / `touchend`) — desktop mouse drags do nothing, F5 / Ctrl-R unaffected.
- Tunables: `DEAD_ZONE = 14` px (ignore micro-scroll), `RESISTANCE = 0.55` (eased throughout the pull, not just past threshold), `THRESHOLD = 80` px (release-to-refresh), `MAX_PULL = 130` px.
- Renders chevron + label (`Pull down to refresh` → `Release to refresh` → `Refreshing…`) above the content while active.
- `className` is applied to the **inner translated div** so wrapped CSS-grid / flex layouts survive the wrapping (regression fixed during initial rollout).
- `onRefresh` is optional; omitting it calls `window.location.reload()`. The optional form is kept for the case where a soft refetch is preferable, but in practice every page now relies on the default.

### Mounting

`Layout.tsx` wraps its centred max-width div with `<PullToRefresh className="mx-auto w-full max-w-[1400px] ...">`. Login screens, error fallbacks, and the driver shell are outside Layout and intentionally do not get the gesture.

Modal / drawer / dropdown overflow scrolling is bounded by inner containers, so a swipe inside a modal doesn't engage the page-level gesture (the `touchstart` originates inside the modal subtree).

See [[Decisions#Global pull-to-refresh = F5, not soft refetch]].

---

## File sizes refreshed (2026-04-30, post-petty-cash)

| File                                                   | LOC    | Notes                                                  |
| ------------------------------------------------------ | -----: | ------------------------------------------------------ |
| `backend/src/routes/ideaAttachments.ts`                |   ~225 | New — 4 endpoints                                      |
| `backend/src/routes/pettyCash.ts`                      |   ~430 | New — 8 endpoints + summary aggregation                 |
| `backend/src/db/migrations/058_user_profile_pic.sql`   |    ~10 | One ALTER                                              |
| `backend/src/db/migrations/059_idea_attachments.sql`   |    ~30 | 1 table + 2 indexes                                    |
| `backend/src/db/migrations/060_petty_cash.sql`         |    ~35 | 1 table + 4 indexes                                    |
| `frontend/src/pages/PettyCash.tsx`                     |   ~640 | New — page + filter strip + 3 stat cards + AddEntryModal |
| `frontend/src/pages/Shop.tsx`                          |   ~340 | New — split out of Gamification.tsx                     |
| `frontend/src/components/Avatar.tsx`                   |    ~95 | New — auth-aware blob URL with initials fallback        |
| `frontend/src/components/PullToRefresh.tsx`            |   ~155 | New — global F5 swipe gesture                           |
| `frontend/src/components/IdeaList.tsx`                 |   ~640 | +`<IdeaAttachments>` lazy strip; DecisionPanel inline removed |
| `frontend/src/components/Sidebar.tsx`                  |   ~470 | Reorganised `NAV_TABS` into 8 department groups          |
| `frontend/src/components/MobileTabBar.tsx`             |   ~360 | Logistics+ASSR slots replaced with Points+Shop; Avatar in Profile slot |


---

## Mobile UI refresh — Pass A through E (2026-05-03)

> [!summary]
> Five-pass app-wide mobile audit landed without schema, route, or permission changes. Every fix is frontend-only. Brass / cream / ink Manrope vocabulary unchanged. The result is a mobile shell that reads as a designed iOS-feeling surface rather than a desktop app squeezed onto a phone.

### Floating bottom tab rail

`MobileTabBar.tsx` switched from `fixed inset-x-0 bottom-0 border-t` to a floating pill:

```tsx
className={cn(
  "fixed left-3 right-3 z-30 lg:hidden",
  "bottom-[calc(env(safe-area-inset-bottom)+0.5rem)]",
  "rounded-2xl border border-border bg-surface/95 backdrop-blur-md shadow-slab"
)}
```

The brass top-edge hairline is gone — the shadow + rounded silhouette already separate the rail from the canvas. Centre disc shrunk to `h-12 w-12 -translate-y-2` (was `h-14 w-14 -translate-y-3`) so it doesn't crowd neighbour underlines at 320 px portrait. Each `BottomTab` got `px-1` for tap centering inside the cell. `Avatar` size on Profile slot stays at 22 px.

`FloatingChatWidget` FAB raised to `bottom-[calc(theme(spacing.24)+env(safe-area-inset-bottom))]` (= 96 px + safe-area) so it clears the floating rail with ~32 px breathing room. Panel anchor follows.

### Layout root viewport

`Layout.tsx` root: `flex h-screen` → `flex h-dvh min-h-dvh`. Closes the white-gap-on-URL-bar-collapse on iOS Safari. Tailwind 3.4+ ships `dvh` natively — no util shim needed.

### Touch target floor

Every close / back / kebab button below 44×44 was wrapped in `inline-flex h-11 w-11 items-center justify-center`. Negative-margin (`-mr-2 / -ml-2`) absorbs the new width into surrounding header padding so visual layout doesn't grow. Surfaces touched: `Panel`, `Sidebar` (mobile drawer + sign-out), `MobileTabBar` `MenuModal`, `FloatingChatWidget` (back / close), `GlobalSearch` palette close. `DataTable.toolbarBtn` is `h-11 sm:h-8` — 44 px on mobile, 32 px on desktop.

### iOS input zoom suppressor

`index.css` adds:

```css
@media (max-width: 639px) {
  input[type="text"], input[type="search"], ..., textarea, select {
    font-size: 16px !important;
  }
}
```

`!important` is required — Tailwind's `text-[13px]` class selectors win over an element-selector rule by default. Single global rule fixes every form page; no per-page edits.

### Sidebar drawer responsiveness

`w-[260px]` → `w-[88vw] max-w-[280px]` with `lg:max-w-none lg:w-[232px]` reset. 320 px viewport now keeps a ~38 px tap-out gutter; lg+ retains exact 232/16 px widths.

### `PageHeader` mobile-collapse contract

`Layout.tsx::PageHeader` gained two new optional props on top of the existing `actions: ReactNode`:

```ts
primaryAction?: ReactNode;          // always visible, right-most
secondaryActions?: MenuItem[];      // sm+ inline buttons, <sm kebab
```

Strategy:
- `<sm`: `[actions] [primaryAction] [kebab→secondaryActions]`
- `sm+`: `[actions] [secondary inline buttons] [primaryAction]`

Reuses existing `RowActionsMenu` for the kebab (size 44). Pages opt in by splitting their inline action JSX into `primaryAction` + `secondaryActions: MenuItem[]`. Existing `actions: ReactNode` slot preserved for back-compat. Threaded on `Projects` (Import CSV → secondary), `Sales` (Fields → secondary), `Orders` (Sync → primary), `ServiceCases` (New Case → primary).

### Scroll-fade affordance — `.mask-fade-r`

`index.css` utility class for horizontally-scrolling rows on mobile. Auto-disables on `sm+`:

```css
.mask-fade-r {
  -webkit-mask-image: linear-gradient(to right, black calc(100% - 32px), transparent);
  mask-image: linear-gradient(to right, black calc(100% - 32px), transparent);
}
@media (min-width: 640px) { .mask-fade-r { ...: none; } }
```

Applied to `DataTable` toolbar (Import / Export / Density / Columns row) and `Logistics.tsx` tab strip — users see a fade where rows scroll off-screen.

### `Panel` accessibility upgrade

`components/Panel.tsx`:

- `role="dialog"` + `aria-modal="true"` + `aria-label={title}`.
- **Focus trap**: captures `document.activeElement` on open, focuses first focusable inside (50 ms after slide-in), Tab/Shift-Tab cycle inside the panel, focus restored on close.
- **Dirty guard**: new optional props `dirty?: boolean` and `onAttemptClose?: () => void`. When `dirty && open`, both Esc and the X-click route through `onAttemptClose` (page-side `useDialog().confirm`) instead of `onClose`. `onClose` callers (e.g. submit-success path) bypass the guard.
- **Responsive padding**: header / body / footer all `px-4 py-4 sm:px-6 sm:py-5` — adds 32 px usable field column at 320 px.

Wired on `IdeaList.SubmitPanel` (innovations + suggestions submit / edit). `Sales.EntryPanel` and `Projects` edit panels still need wiring — needs careful capture of async-loaded custom-field initial state; deferred to a focused follow-up.

### `prefers-reduced-motion` global

`index.css`:

```css
@media (prefers-reduced-motion: reduce) {
  .animate-rise, .animate-fade-in, .animate-shimmer,
  .animate-toast-in, .animate-modal-in, .skeleton {
    animation: none !important;
  }
  *, *::before, *::after {
    transition-duration: 0.01ms !important;
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    scroll-behavior: auto !important;
  }
}
```

One rule cuts every component's animations + transitions. Removes need for per-component overrides.

`PullToRefresh` additionally hooks `matchMedia('(prefers-reduced-motion: reduce)')` to clamp indicator translation, arrow rotation, and content shift to 0 when set — the gesture still triggers refresh, the visual jolt is suppressed.

### `PullToRefreshGuardProvider` — refcount block

`PullToRefresh.tsx` exports two context primitives:

```ts
export function PullToRefreshGuardProvider({ children }): JSX.Element;
export function usePullToRefreshBlock(active: boolean): void;
```

Refcount-based: many components can hold a block concurrently, refresh only fires when the count is zero. When blocked, the gesture still recognises (indicator pulls) but `handleEnd` skips the refresh and toasts "You have unsaved changes. Save or discard before refreshing."

`Layout.tsx` wraps `PullToRefresh` + children in the provider. `IdeaList.SubmitPanel` calls `usePullToRefreshBlock(open && dirty)`. Sales / Projects / Settings can register the same way once their dirty tracking lands.

### Mobile search trigger

`Layout.tsx::MobileTopBar` switched from `<GlobalSearchTrigger collapsed />` (36×36 icon) to the expanded text variant wrapped in `w-32 sm:w-40`. Thumb-reachable Search field shape with kbd hint preserved.

### Type-size floor on small mono labels

`<sm` minimum bumped to `text-[10.5px]` for mono eyebrows that previously fell below the dynamic-type comfortable floor:

| File | Symbol | Before → After |
|---|---|---|
| `MobileTabBar.tsx` | tab labels | `text-[9px]` → `text-[10.5px]` |
| `Layout.tsx` | PageHeader eyebrow | `text-[9.5px]` → `text-[10.5px] sm:text-[10px]` |
| `DataTable.tsx` | mobile-card `<dt>` | `text-[9.5px]` → `text-[10.5px] sm:text-[9.5px]` |

### `DetailLayout` sticky chrome stacking

`components/DetailLayout.tsx` line 78: `top-0 ... lg:top-12` → `top-14 ... lg:top-12`. The back-row no longer slides under `MobileTopBar` (h-14, sticky top-0 z-20) on scroll — it docks below it.

### File-size deltas (this pass)

| File | Δ | Notes |
|---|---:|---|
| `frontend/src/components/Panel.tsx` | +80 | Focus trap + dirty guard + responsive padding |
| `frontend/src/components/PullToRefresh.tsx` | +85 | Guard provider + reduced-motion gating |
| `frontend/src/components/Layout.tsx` | +75 | PageHeader primary/secondary split + mobile search + provider wrap |
| `frontend/src/components/MobileTabBar.tsx` | +20 | Floating pill + disc shrink + tab padding |
| `frontend/src/components/IdeaList.tsx` | +50 | Dirty computation + dialog confirm + guard hook |
| `frontend/src/index.css` | +60 | iOS zoom + reduced-motion + mask-fade-r |
| `frontend/src/components/DataTable.tsx` | +5 | Toolbar 44 px + mask-fade-r + dt sm:bump |
| `frontend/src/components/Sidebar.tsx` | +5 | Drawer 88vw + sign-out 44 px |
| `frontend/src/components/FloatingChatWidget.tsx` | +10 | Back/close 44 px + FAB clearance |
| `frontend/src/components/GlobalSearch.tsx` | +1 | Palette close 44 px |
| `frontend/src/components/DetailLayout.tsx` | +1 | Sticky chrome top-14 |
| 6 page files (Projects, Sales, Orders, Innovations, Suggestions, ServiceCases, Logistics) | +50 | PageHeader primary/secondary threading + scroll-fade |

No new components, no new tokens, no new dependencies. Every fix uses existing primitives (`RowActionsMenu`, `useDialog`, `Panel`, `useStickyFilters`).

See [[Decisions#Floating bottom tab rail]], [[Decisions#44x44 touch-target floor]], [[Decisions#iOS input zoom — global !important rule]], [[Decisions#PageHeader primaryAction + secondaryActions split]], [[Decisions#PullToRefresh guard via refcount context]], [[Decisions#prefers-reduced-motion as a single global rule]], [[Decisions#DetailLayout sticky chrome offset under MobileTopBar]].


---

## Idea-box CRUD + comments + soft-delete (2026-05-04)

> [!summary]
> Innovations and suggestions are now full CRUD surfaces with comments, X-style detail pages, and soft delete. Admin review stays on the engagement admin console; admins no longer edit other people's posts directly.

### Migrations applied (62 total, latest = `062_idea_archive.sql`)

| Migration                       | What it added                                                                                            |
| ------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `061_idea_comments.sql`         | `idea_comments` polymorphic table mirroring `votes` / `idea_attachments`. Soft-archive via `archived_at`. Comments do not award points. |
| `062_idea_archive.sql`          | `archived_at TEXT` on `innovations` + `suggestions`. Soft-delete via DELETE handlers; list / detail SELECTs filter `archived_at IS NULL`. |

### Backend route folders (41 files in `routes/`)

```
... existing 40 ... + ideaComments
```

`/api/idea-comments` — `GET` (?target + ?target_id), `POST` (create), `PATCH /:id` (owner edit, sets `edited_at`), `DELETE /:id` (owner OR admin, soft-archive). 2 000-char body cap. Reuses the polymorphic discriminator pattern from `votes` and `idea_attachments`.

### Surface changes (innovations + suggestions)

| Endpoint                                      | Change                                                                                |
| --------------------------------------------- | ------------------------------------------------------------------------------------- |
| `PATCH /api/innovations/:id` + suggestions    | Owner-only-while-`review` (admin override removed). 403 on other-user; 409 past review. |
| `DELETE /api/innovations/:id` + suggestions   | NEW — owner OR `*` admin, soft-archive via `archived_at`. R2 attachment bytes preserved. |
| `GET /api/innovations` (list + detail)        | `+comment_count` subquery; `+cover_attachment_id` subquery (first non-archived attachment); `WHERE archived_at IS NULL`. |
| `PUT /api/idea-attachments/:target/:id`       | Image-only MIME filter (`image/*`); ext allow-list reduced to `png/jpg/jpeg/webp/heic/gif`. Photo upload is now optional at submit (was mandatory in an interim shape that did not ship). |

### Frontend restructure

`pages/IdeaDetail.tsx` — new dedicated post-detail page at `/innovations/:id` + `/suggestions/:id`. Uses `DetailLayout` chrome (consistent breadcrumb behaviour with Orders / Projects / Trips). X-style hierarchy: byline (avatar + name + timestamp) → title → body → tags → cover image → stats row (`N Likes · M Comments`) → action rail (`Like` / `Comment` jump) → compact `<VotersStrip>` → comments thread anchored at `#comments`. Dot menu in DetailLayout `actions` slot exposes `Edit` (owner-while-review only) and `Delete` (owner OR admin) via `RowActionsMenu`. Decision panel is gone — review lives in [[Modules/Engagement#Phase 2 — Award shop (mig 056)|GamificationAdmin]] tabs.

`components/IdeaList.tsx` — list cards became thin teasers. The hero (header + title + body line-clamp-3 + tags + optional cover) is wrapped in a `<Link>` to the detail page. Action rail outside the link: inline `<UpvoteButton>` (extracted helper) + comment-count chip (also a `<Link>`) + `View →` affordance. Body now visible on the card (was hidden behind expand previously). The expanded section, voters strip, and inline comments composer are all gone — they live on the detail page now.

`<VotersStrip>` — refactored to compact form: 4 overlapping 24 px avatars + lead voter's first name + "and N others liked this" text. Replaces the long horizontal name-pill list.

`<UpvoteButton size="md" | "lg">` — extracted from inline IdeaRow logic so cards (md, h-9) and detail page (lg, h-11) share the same toggle / dedup / disabled-on-owner code.

`<IdeaCover>` — auth-aware blob-URL image renderer (mirrors `<Avatar>` + `<AwardImage>`). Used on the card and the detail page. Aspect-video, full-bleed inside `rounded-2xl overflow-hidden` parent.

`<IdeaComments>` — list + composer with edit/delete on own comments (kebab→pencil/trash), Esc-cancel inline edit, dialog-confirm delete. Composer auto-focuses when the user lands on the page via the comment chip (`#comments` hash + URL-driven scroll).

`<PhotoPicker>` — single image-only picker with preview via `URL.createObjectURL`. Required badge dropped — text-only posts allowed; if a user attaches an image it must be image/*.

### Permission system optimization (2026-05-04)

> [!summary]
> The frontend and backend now hydrate permissions into a `Set<string>` once per session, so `can(perm)` / `requirePermission(perm)` are O(1) lookups. AuthProvider's context value is memoised so consumers don't re-render on unrelated state ticks.

`frontend/src/auth/AuthContext.tsx`:
- `permSet = useMemo(() => new Set(state.user?.permissions ?? []), [state.user?.permissions])`
- `can(perm) = permSet.has("*") || permSet.has(perm)` — was an array `.includes()` chain
- New `canAny(perms)` and `canAll(perms)` — short-circuit via Set.has loops
- Provider `value` is `useMemo`-wrapped so `useAuth()` consumers don't re-render when AuthProvider's status poll fires

`backend/src/services/auth.ts` — `AuthUser` gained `permissions_set: Set<string>`, hydrated alongside `permissions: string[]`. `services/permissions.ts::hasPermission` accepts `ReadonlyArray<string> | ReadonlySet<string>` (Array.isArray narrows; explicit cast in the else branch). `middleware/auth.ts::requirePermission` and `requireAnyPermission` read `user.permissions_set ?? user.permissions` so test fixtures that build AuthUser without the Set still work.

`frontend/src/components/Gate.tsx` — new opt-in wrapper: `<Gate perm="X">` / `<Gate anyPerm={[...]}>` / `<Gate allPerm={[...]}>` with optional `fallback`. Voluntary adoption — existing inline `{can("X") && …}` patterns keep working.

### Mobile shell follow-ups (2026-05-04)

- **MobileTopBar hamburger removed** — `Layout.tsx::MobileTopBar` is now `[brand] [PointsChip] [search icon]`. The mobile drawer-opening hamburger was redundant once the bottom rail's centre Menu disc became the canonical mobile nav. `mobileOpen` state, route-change auto-close effect, and body-scroll-lock effect all dropped.
- **MobileTabBar slot composition** — right-of-disc slot changed from `Shop` to `Inbox` (`/notifications`). New rail: `[Home][Points][Menu*][Inbox][Profile]`.
- **Sidebar group expand on mobile** — chevrons get `hidden lg:inline`; nested children render unconditionally below `lg`. The localStorage-backed expand state still drives desktop; on mobile drawer, every group is always fully expanded.
- **Panel mobile inset** — `max-w-[calc(100vw-1.5rem)] sm:max-w-[100vw]` so the right-side modal sits with a 24 px canvas gutter on the left at narrow widths instead of edge-to-edge takeover.
- **Mobile search reverted** to `<GlobalSearchTrigger collapsed />` (icon-only, h-11 w-11 hit area on `<sm`, h-9 w-9 on `sm+`). Pass E3's expanded text variant didn't earn its width budget.
- **QuickActionsFAB** replaces the previous `FloatingChatWidget` mount in `App.tsx`. Brass speed-dial of permission-gated "New X" shortcuts. Nine actions today; `Sales entry` was dropped because the page already exposes its own create flow front-and-centre. `FloatingChatWidget.tsx` stays on disk in case the chat surface returns.

### `DataTable` mobile card refresh + view toggle (2026-05-04)

`components/DataTable.tsx`:

- **Card hierarchy**: brass left rail (matches IdeaList card pattern), title bumped to `font-display text-[14.5px] font-extrabold tracking-tight`, chevron-right tap-affordance icon when `onRowClick`, hairline divider between title and body, fixed-width label column (`grid-cols-[5.5rem_1fr]`) so values align in a clean ladder. Right-aligned cells get `tabular-nums font-semibold` so amounts/dates stack cleanly across rows.
- **Mobile view toggle**: new `mobileView: "cards" | "table"` state via `useLocalStorage` keyed `dt:mview:${tableId}`. Default `"cards"`. Toolbar button visible only on `<sm` next to Density / Columns; click flips between the stacked cards (default) and the desktop-style `<table>` rendered inside its existing `overflow-x-auto` wrapper. On `sm+` the table is always shown — the toggle is mobile-only. Choice persists per-table so Sales / PO / Logistics / etc. each remember their own preference.

### `Dashboard` cards mobile (2026-05-04)

`components/Dashboard.tsx::DashboardGrid` — now renders `grid-cols-2 sm:grid-cols-N lg:grid-cols-N` for `cols=3/4/5`, matching the Workspace home pattern. `DashboardPanels` reverted to a plain stack (one full-width breakdown panel per row on `<lg`) — bar-chart panels read better at full width than at 2-up.

`components/StatCard.tsx` — mobile density tweak: `px-4 py-4 sm:px-5 sm:py-5`, value `text-[22px] sm:text-[26px]`, `h-full` so heterogeneous cards equalise inside the grid. Brass top hairline preserved.

### Streak heatmap fix (2026-05-04)

`components/StreakBoard.tsx` — Tailwind doesn't ship `grid-cols-13` or `grid-cols-26` by default, and `tailwind.config.js` doesn't extend `gridTemplateColumns`. The 26-cell weekly heatmap was rendering as a single tall column because the grid had no `grid-template-columns` rule. Fixed by switching to arbitrary values: `grid-cols-[repeat(13,minmax(0,1fr))] sm:grid-cols-[repeat(26,minmax(0,1fr))]`.

### File-size deltas (2026-05-04)

| File                                                   | Δ        | Notes                                                                |
| ------------------------------------------------------ | -------: | -------------------------------------------------------------------- |
| `frontend/src/components/IdeaList.tsx`                 |   ~1,500 | Card refresh + IdeaCover + IdeaComments + UpvoteButton + PhotoPicker + soft-delete-aware shape |
| `frontend/src/pages/IdeaDetail.tsx`                    |     ~270 | New — single-post page with DetailLayout chrome                      |
| `frontend/src/components/Gate.tsx`                     |      ~50 | New — perm-gated render wrapper                                      |
| `frontend/src/components/QuickActionsFAB.tsx`          |     ~210 | New — replaces FloatingChatWidget mount                              |
| `frontend/src/components/DataTable.tsx`                |     +70 | Mobile card hierarchy + view toggle                                  |
| `backend/src/routes/ideaComments.ts`                   |     ~190 | New — 4 endpoints                                                    |
| `backend/src/routes/innovations.ts` + `suggestions.ts` |     +50 | DELETE handlers + comment_count + cover_attachment_id subqueries     |
| `backend/src/db/migrations/061_idea_comments.sql`      |      ~25 | 1 table + 2 indexes                                                  |
| `backend/src/db/migrations/062_idea_archive.sql`       |      ~10 | 2 ALTERs                                                             |

See [[Decisions#Idea soft-delete vs hard-delete]], [[Decisions#Admin cannot edit other users' posts]], [[Decisions#Photo on idea-box posts is optional, image-only]], [[Decisions#Permission lookups via Set, not array]], [[Decisions#DataTable mobile view toggle]].


---

## Typography — Plus Jakarta Sans replaces JetBrains Mono (2026-05-04)

> [!summary]
> The `font-mono` alias points to **Plus Jakarta Sans** instead of JetBrains Mono. Manrope retains the body / display role. The 440 existing `font-mono` className usages keep working — they now resolve to Jakarta and pick up tabular figures via a CSS rule.

### Stack today

| Tailwind alias | Family                                   | Where it shows up                                                       |
| -------------- | ---------------------------------------- | ----------------------------------------------------------------------- |
| `font-body`    | `Manrope, system-ui, sans-serif`         | Default body text, descriptions, form inputs                            |
| `font-display` | `Manrope, system-ui, sans-serif`         | StatCard values, page titles (`PageHeader` / `IdeaDetail`), card titles |
| `font-mono`    | `Plus Jakarta Sans, system-ui, sans-serif` | Eyebrow labels (`tracking-brand` uppercase), numeric chips, kbd hints, activity timestamps |

### Why the alias name stays `font-mono`

After the swap the alias no longer points to a monospaced font, but renaming would touch 440 sites for zero visual gain. The *meaning* of the alias is now "data / labels / numbers" — encoded in the CSS rule below, not the family.

### Tabular figures via CSS

`frontend/src/index.css`:

```css
.font-mono {
  font-variant-numeric: tabular-nums;
}
```

JetBrains Mono used to give numeric figures a fixed-width grid for free. Plus Jakarta Sans is variable-width — so we explicitly opt into tabular figures via the OpenType `tnum` feature whenever `.font-mono` is on an element. Vote counts, dates, balances, and kbd hints stay column-aligned.

### Google Fonts URL (`frontend/index.html`)

```html
<link href="https://fonts.googleapis.com/css2?family=Manrope:wght@300;400;500;600;700;800&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet" />
```

Two families, six weights of Manrope, four weights of Jakarta. JetBrains Mono dropped.

### Caveat — two geometric sans pairing

Both Manrope and Plus Jakarta Sans are geometric sans-serifs. At small sizes they read similarly; the visual contrast on labels comes from the surrounding treatment (10 px, uppercase, `tracking-brand` 0.18em letter-spacing) rather than the letterforms themselves. If the boss feels they read samey after living with the swap, the next move is either single-font (drop Manrope, Jakarta everywhere) or replace the display face with something more characterful — neither attempted in this pass.

See [[Decisions#Plus Jakarta Sans replaces JetBrains Mono]].

---

## Backend tooling — migration runner with `_migrations` tracker (2026-05-04)

> [!summary]
> `npm run db:migrate` no longer iterates every `.sql` file and swallows errors on the ones already applied. A new `_migrations(name TEXT PRIMARY KEY, applied_at TEXT)` table on remote D1 records what's been applied; the runner only executes files not in the table. One-time `db:migrate:baseline` marks every existing file as applied without executing anything.

### Scripts (`backend/package.json`)

```json
"db:migrate":          "node scripts/migrate.mjs",
"db:migrate:baseline": "node scripts/migrate.mjs --baseline"
```

### `backend/scripts/migrate.mjs`

Steps:
1. `CREATE TABLE IF NOT EXISTS _migrations (name TEXT PRIMARY KEY, applied_at TEXT NOT NULL DEFAULT (datetime('now')))` on remote D1 — idempotent, runs every invocation.
2. `SELECT name FROM _migrations` — get the applied set.
3. For each `.sql` file in `src/db/migrations/` not in the set:
   - `wrangler d1 execute autocount-sync --remote --file=src/db/migrations/<name>`
   - `INSERT OR IGNORE INTO _migrations (name) VALUES ('<name>')`
4. Print `Applied N migration(s). M total tracked.`

`--baseline` mode skips the file execs entirely and just records every existing filename in the tracker via a single multi-row INSERT. Used once after deploying this change since 62 migrations had already been applied manually.

### Operational flow

| Situation                                            | Command                          |
| ---------------------------------------------------- | -------------------------------- |
| One-time bootstrap of the tracker on production D1   | `npm run db:migrate:baseline`    |
| Adding a new migration file (e.g. `063_*.sql`)       | `npm run db:migrate`             |
| Re-running after a no-op merge (no new files)        | `npm run db:migrate` — fast-exits |
| Local dev D1 has different state                     | Same scripts, but local would need its own tracker; not currently wired |

### Cost savings

Old runner: 62 wrangler invocations per `db:migrate` × ~3-5 s each = 3-5 min, even when nothing was due. New runner: 1 wrangler invocation to query the tracker (when nothing is due), or +2N invocations when N new files exist (one to apply, one to record). On a typical day with no new migrations, `db:migrate` finishes in seconds.

See [[Decisions#Migration tracker over re-run-and-swallow]].


---

## Migrations head — `073_role_page_access.sql` (2026-05-15)

Migrations table since the last sync:

| Migration | Slice |
|---|---|
| `063_project_cost_rates.sql` | Auto cost-line engine per brand |
| `064_assr_workflow_extensions.sql` | ASSR workflow fields |
| `065_assr_lookups.sql` | Editable lookups for ASSR |
| `066_pm_workflow_template_refresh.sql` | Project Maintenance template seed refresh |
| `067_sales_team.sql` | Retail rep org chart (separate from `users`) |
| `068_sales_team_extras.sql` | NRIC, secondary upline, per-rep tier table |
| `069_sales_team_test_seed.sql` | Test data |
| `070_sales_entries_so_form.sql` | Sales Order form expansion (items + payments tables, 16 new columns) |
| `071_projects_backfill_name.sql` | Canonical name rewrite |
| `072_projects_audit_indexes.sql` | project_activity + project_checklist indexes |
| `073_role_page_access.sql` | Per-page access matrix |

---

## CI/CD pipeline (2026-05-15)

GitHub Actions wires both ends now. `.github/workflows/`:

- `ci.yml` — PR gate. Parallel `backend` + `frontend` jobs: `npm ci`,
  `tsc --noEmit`, `npm test` / `npm run build`. Concurrency cancels
  in-flight runs when a PR pushes a new commit.
- `deploy.yml` — main-push deploy. Same checks then
  `cloudflare/wrangler-action@v3` runs `wrangler deploy` (backend) +
  `wrangler pages deploy ./dist --project-name=houzs-erp` (frontend).
  Concurrency `cancel-in-progress: false` so rapid merges both finish.

Secrets (repo Settings → Secrets and variables → Actions, scoped to
the **Production environment**):

- `CLOUDFLARE_API_TOKEN` — token with `Workers Scripts: Edit` +
  `Pages: Edit`
- `CLOUDFLARE_ACCOUNT_ID`

Variables (same path, **Variables** tab — values are public, baked
into the JS bundle):

- `VITE_API_URL = https://autocount-sync-api.houzs-erp.workers.dev` —
  required because Cloudflare Pages `_redirects` cannot proxy `/api/*`
  to a different origin. The frontend hits the Worker directly with
  CORS enabled.

Node version pinned at **22** (wrangler 4 requires it). Both jobs use
`actions/setup-node@v4` with `cache: npm`.

D1 migrations stay **manual** (`npm --prefix backend run db:migrate`)
— CI never touches D1, matching the immutable-after-deploy convention.

---

## Forbidden / 404 page (2026-05-15)

`frontend/src/pages/Forbidden.tsx` — a unified access-denied / not-found
component. Two modes via `kind` prop:

- `forbidden` (default) — 403 copy, `ShieldOff` icon, "Your role doesn't
  have access to this page"
- `not-found` — 404 copy, "We couldn't find what you were looking for"

Wired at three places:

| Caller | Behaviour |
|---|---|
| `<PageGuard>` denies | renders `<Forbidden page={pageKey} />` inline (URL preserved) |
| Legacy `<Guard>` denies | same, with `page={perm}` |
| Catch-all route in `App.tsx` | `<Forbidden kind="not-found" />` |

Renders the page key as a muted mono chip so admins can debug a
misconfigured role from a screenshot. Includes "Go back" + "Dashboard"
buttons.

URL stays on the original path — better UX than silent redirect to
`/`, since the user can refresh after an admin updates their role
without re-navigating.

---

## Sidebar nav — page-access gating

`NavTab` gained two optional fields in
[`frontend/src/components/Sidebar.tsx`](frontend/src/components/Sidebar.tsx):

- `pageAccess: string` — visible when level >= partial
- `pageAccessFull: string` — visible only when level === full
  (for admin-only tabs like Project Maintenance)

Projects nav children all migrated:

```ts
{ to: "/projects?view=list",        pageAccess: "projects.list" },
{ to: "/projects?view=calendar",    pageAccess: "projects.calendar" },
{ to: "/projects?view=finances",    pageAccess: "projects.finances" },
{ to: "/projects?view=maintenance", pageAccessFull: "projects.maintenance" },
```

`filterTab()` reads `pageAccess(key)` from the auth context.
Wildcard `*` short-circuits to full. Groups with no visible children
hide entirely (recursive filter).

---

## Service worker v3 cache bump

`frontend/public/sw.js` — `VERSION` bumped `houzs-erp-v2` →
`houzs-erp-v3` to flush stale `/assets/*` cache entries that left some
iPhone Safari clients rendering the HTML with no Tailwind classes
applied after a deploy. The `activate` handler already purges any
cache whose key doesn't start with the current `VERSION`, so the
bump itself does the work — no other change needed.

---

## Hard-delete user (mig n/a)

`backend/src/routes/users.ts::DELETE /api/users/:id` now branches on
`?hard=1`:

- default — soft delete (existing behaviour): set `status='disabled'`,
  revoke sessions, null `lorries.default_driver_user_id`
- `?hard=1` — true hard delete. Cleans up CASCADE-missing tables
  (`project_activity`, `project_reads`, `point_transactions`,
  `user_streak_weeks`, `award_redemptions`), then `DELETE FROM users`.
  FK constraint failures return a clear 400 explaining what blocks
  the delete ("trips, sales entries, …") — admin uses Disable
  instead for users with real activity.

Frontend `Team.tsx` Trash button now sends `?hard=1` with a stronger
confirm dialog. Disable / Enable toggle (UserX / UserCheck button)
remains the soft-delete path.



---

## ASSR/QMS v3.1 — schema + service layer (2026-05-15)

> [!summary]
> Migrations head: **`078_assr_supplier_portal.sql`**. Five new ASSR migrations (074-078), one new middleware (`supplierTrack`), two new service modules (`assrAlerts`, `supplierPortal`), two new route files (`assrPortal`, `supplierPortal`), one new frontend tracker component, one new admin page (`ServiceLeadTimePortal`), one new portal page (`PortalSupplierCase`).

### Migration head walk-forward

| Migration | What it adds |
|---|---|
| `074_assr_v31_stages.sql` | 9-stage workflow + `assr_stage_history` + per-stage columns on `assr_cases` |
| `075_assr_lead_time_portal.sql` | `assr_lead_time_profiles` / `assr_stage_targets` / `assr_lead_time_amendments`; seeds Normal + Peak |
| `076_assr_alerts.sql` | `assr_alert_acks` for ack + snooze ledger |
| `077_assr_service_log.sql` | Append-only audit columns on `assr_activity` (stage_elapsed_days, stage_target_days, source_channel, references_entry_id, is_correction) |
| `078_assr_supplier_portal.sql` | `assr_supplier_tokens` for supplier portal auth |

### New cron wiring

`*/30 * * * *` slot now also runs `runAssrAlerts(env)` — scans open `assr_stage_history` rows, fires half-time / approaching / breach emails idempotently via the `alerts_fired` bit-mask. Shares the slot with the existing PO docs + lines pulls.

`0 2 * * *` daily slot now also runs `runAssrDailyDigest(env)` — sends one email per manager summarising every case at ≥80% of stage target. Shares the slot with SLA escalation + creditors refresh + leaderboards.

Both wired in [`backend/src/index.ts`](backend/src/index.ts) inside the existing `scheduled` handler. The Workers free-plan cron-trigger cap (5) stays at 3 used — no new triggers added.

### New routes (cumulative count: ~43)

- [`backend/src/routes/assrPortal.ts`](backend/src/routes/assrPortal.ts) — Lead Time Portal CRUD + alert ack/snooze/override
- [`backend/src/routes/supplierPortal.ts`](backend/src/routes/supplierPortal.ts) — supplier-token-scoped case view + stage update + remarks

Mounted in [`backend/src/index.ts`](backend/src/index.ts):
```ts
// Mount the Lead Time Portal BEFORE the main /api/assr handler so
// /api/assr/portal/* doesn't fall through into the catch-all /:id.
app.route("/api/assr/portal", assrPortal);
app.route("/api/assr", assr);
// Supplier portal — same shape as customer portal, different middleware.
app.use("/api/supplier-portal/*", supplierTrack);
app.route("/api/supplier-portal", supplierPortal);
```

### Hono route-order guardrail

The `RegExpRouter` (default) is declaration-order sensitive. `app.get("/:id")` in `routes/assr.ts` was unconstrained and swallowed `GET /api/assr/metrics`. Fix: constrain the catch-all `/:id` (GET + PATCH) to digits via the `{[0-9]+}` Hono syntax:

```ts
app.get("/:id{[0-9]+}", async (c) => { ... });
app.patch("/:id{[0-9]+}", async (c) => { ... });
```

`/metrics`, `/summary`, `/by-creditor`, `/export.csv`, future literal routes — all reachable. See [[Decisions#Catch-all /:id routes constrained to digits]].

### New frontend surfaces

| File | Role |
|---|---|
| [`frontend/src/components/ServiceProgressTracker.tsx`](frontend/src/components/ServiceProgressTracker.tsx) | 9-step horizontal stepper, `full` + `compact` variants |
| [`frontend/src/pages/ServiceLeadTimePortal.tsx`](frontend/src/pages/ServiceLeadTimePortal.tsx) | Manager admin page — `/assr?view=lead_time` |
| [`frontend/src/portal/pages/PortalSupplierCase.tsx`](frontend/src/portal/pages/PortalSupplierCase.tsx) | Supplier portal — `/portal/supplier/:token` |

`StatCard` ([`components/StatCard.tsx`](frontend/src/components/StatCard.tsx)) gained a `warning` tone (`text-amber-700`) for the new Pending Review + Aging KPI tiles.

### Bundle size

`ServiceLeadTimePortal` + `PortalSupplierCase` + `ServiceProgressTracker` add ~12 kB pre-gzip. Frontend index bundle now **~1.32 MB** minified / ~330 kB gzipped. Still over Vite's 500 kB warn — see [[Roadmap]] for code-split candidates.

### See also

[[Modules/ASSR#v3.1 — 9-stage workflow (mig 074)]] for the per-module detail.


## Migrations + cron — walk-forward (2026-05-21)

### Migrations head

`080_assr_lead_time_schedule_history.sql` — see [[Modules/ASSR#Lead Time Portal — schedule + history (mig 080)]].

| # | File | What it does |
|---|---|---|
| 079 | `clean_sales_team_demo.sql` | Deletes the dev-phase `@example.my` reps left by mig 067 + 069 (see [[Modules/Sales Team#Demo seed removed (mig 079)]]) |
| 080 | `assr_lead_time_schedule_history.sql` | Adds `assr_lead_time_scheduled_activations` + `assr_lead_time_activations` |

### Cron slots

No new triggers since the v3.1 sync; the existing two carry one
additional worker each.

| Slot | Workers |
|---|---|
| `*/30 * * * *` | `runPull` · `runPODocsPull` · `runPOPull` · `runAssrAlerts` · **`runScheduledLeadTimeActivations`** (new — mig 080) |
| `0 2 * * *` (daily 02:00 UTC ≈ 10:00 MYT) | `runOverdue` · `runSlaEscalation` · `runAssrDailyDigest` · `runProjectDueReminders` · `runCreditorsPull` · `runStockItemsRefresh` · weekly streak recompute · monthly leaderboard refresh |

The 30-min granularity is the practical lower bound for "around time X"
features. Scheduled lead-time activations fire on the next tick after
their `scheduled_for`, not exactly at it (this is documented in the
schedule modal under the time input).

---

## Page width — `max-w-[1400px]` cap removed (2026-05-21)

[frontend/src/components/Layout.tsx](../../frontend/src/components/Layout.tsx) main scroll
container and read-only banner, plus `DetailLayout`'s sticky header,
used to cap at `max-w-[1400px]` so wide displays got ~250 px of empty
gutter each side on `/assr`-style pages.

New classes drop the cap entirely and scale padding instead:

```
w-full px-4 sm:px-6 lg:px-10 xl:px-12 2xl:px-16
```

The three sites stay in lockstep so the banner and detail-page sticky
bar align with the content underneath.

Form pages that set their own inner `max-w-*` (Settings, Profile,
IdeaDetail) are unaffected — they stay narrow regardless. See
[[Decisions#Page width — full-bleed with growing gutters]].

---

## PnL drill-down — direct detail routes (2026-05-21)

`frontend/src/components/PnlCalendar.tsx` `BucketDetailPanel` used to
link drill rows to `?focus=X` list URLs (e.g. `/projects?focus=42`),
which would land on the list view, then the list page's
`useFocusFromUrl` would redirect to the detail. User-visible: a flash
of the table before navigation.

Switched to direct detail routes via `useNavigate`:

| Section | Link |
|---|---|
| Sales orders | `/orders/:docNo` |
| Project cost lines | `/projects/:id` |
| Service cases | `/assr/:id` |
| PO lines | `/po/:docNo` |

Whole row is the tap target now (was a tiny `ExternalLink` icon).
Panel closes before `navigate` fires so the back button returns to
the page that opened the panel.

Affects every surface that embeds `<PnlCalendar>` — Overview, Orders,
Projects, PurchaseOrders, Service Cases.


---

## Migrations head: 082 (2026-05-21)

Two migrations added in the late afternoon session:

| # | File | What |
|---|---|---|
| 081 | `081_assr_verification.sql` | `assr_cases.verification_outcome` enum + `verified_root_cause` + `verified_by` FK + `verified_at` + partial index |
| 082 | `082_assr_priority_stage_targets.sql` | `assr_priority_stage_targets(priority_id, stage, target_days)` + 32-row seed for the 4 standard priorities |

Both applied directly via `npx wrangler d1 execute --remote --file=…`
then recorded in `_migrations` after the fact (the `npm run db:migrate`
script's tracker stayed consistent). Mig 082 was rewritten once after
hitting D1's compound-SELECT cap — split 32 UNION ALL terms into 32
individual `INSERT … SELECT … WHERE slug='…'` statements.

See [[ASSR#Verification card (mig 081)]] and
[[ASSR#Priority-driven stage targets (mig 082)]].

---

## Auth middleware: userId alias on the context (2026-05-21)

`middleware/auth.ts` now sets `c.set("userId", user.id)` alongside
`c.set("user", user)`, and the `ContextVariableMap` in the same file
declares `userId: number | null` so the typed reads work. Same alias
in the service-token branch.

Was a latent bug — every ASSR route called `c.get("userId") ?? 0` so
audit columns (`created_by`, `verified_by`, `archived_by`, the per-
note `user_id`, etc.) wrote `0` on every authenticated request. Mig
081's `verified_by` FK to `users(id)` surfaced the bug by rejecting
the FK violation outright.

The fix is **non-invasive** — none of the 15+ existing callsites
needed to change. Future routes can pick either pattern; the wiki
recommends `c.get("userId")` for audit columns because it's shorter
and the typed map now backs it.

---

## Page width cap removed (2026-05-21)

`max-w-[1400px] mx-auto` was dropped from `components/Layout.tsx` and
`components/DetailLayout.tsx` so wide screens actually use the
available width. Replaced with `xl:px-12 2xl:px-16` padding so the
content doesn't crash into the viewport edge. Same treatment on the
read-only banner and the detail bleed bar's negative-margin
compensation.

This was driven by the user reporting visible padding/whitespace
on zoom-out; the prior cap was a defensive measure that out-lived its
usefulness now that the typography + grid layouts handle wider lines
gracefully.


---

## Migrations head walk-forward (2026-06-05)

Head moved from `082_assr_priority_stage_targets` to
**`088_project_status`**. Six new migrations land in the Projects
domain — full content covered in [[Modules/Projects]] (Phase crew +
phase photos / Tasklist as universal primitive / Sales attendees /
Project status) but indexed here for the schema-head trail:

| Mig | File | One-line |
|---|---|---|
| 083 | `083_project_phase_helpers.sql` | Six helper columns on `projects` mirroring the trips schema |
| 084 | `084_project_phase_photos.sql` | New `project_phase_photos` table (crew-uploaded evidence) |
| 085 | `085_checklist_role_label_and_display_mode.sql` | `role_label` on items + `display_mode` on sections |
| 086 | `086_checklist_crew_visible.sql` | `crew_visible` flag on items + template items |
| 087 | `087_project_sales_attendees.sql` | Junction `(project_id, sales_rep_id)` |
| 088 | `088_project_status.sql` | `projects.status` (`confirmed/pending/cancelled`) + backfill to `confirmed` |

`_migrations` tracker count: **89 total** (mig 044 backfill row +
088 most-recent head).

---

## New backend route file — `driverProjects.ts` (2026-05-28)

Mount: `app.route("/api/driver/projects", driverProjects)` in
[backend/src/index.ts](backend/src/index.ts). Row-level scoping via
`getUserPhasesOnProject(env, projectId, userId)` from
[services/projects.ts](backend/src/services/projects.ts) — empty
phase array = 403. No new permission key; the gate is "is the user
crewed on at least one phase of this project".

| Method | Path | Purpose |
|---|---|---|
| GET | `/` | List projects where the caller is crewed |
| GET | `/:id` | Project brief + crew per phase + photos + crew-visible tasklist docs |
| PUT | `/:id/photos/upload` | Crew uploads bytes for a phase |
| POST | `/:id/photos` | Register the row after binary upload |

Backend route count rises by 1.

---

## New backend route — `/api/projects/sales-rep-options` (2026-06-04)

Project-scoped picker source. Gated on `projects.write` so any user
who can add/remove an attendee can read the candidate list. Returns
`{ id, code, name }` only — no PII. Filters to
`position.slug = 'sales_person'` + case-insensitive brand match.
Sits in [backend/src/routes/projects.ts](backend/src/routes/projects.ts)
above the `POST /:id/sales-attendees` block.

Replaces direct calls to `/api/sales-team/reps` from the project
detail picker — that endpoint requires `sales_team.read` (which
project roles don't carry) AND returns phone/email/NRIC the picker
doesn't need.

---

## GMT+8 timezone — global sweep (2026-06-05)

The codebase already had a centralised formatter in
[frontend/src/lib/utils.ts](frontend/src/lib/utils.ts):

- `APP_TZ = "Asia/Kuala_Lumpur"`
- Memoised `Intl.DateTimeFormat` instances (`dateFmt`,
  `dateTimeFmt`, `timestampFmt`) all pinned to `APP_TZ`
- `parseDate(s)` tags bare SQLite `YYYY-MM-DD HH:MM:SS` strings as
  UTC by appending `Z` before `new Date()` so the parser doesn't
  silently shift by the browser's local offset
- `formatDate` / `formatDateTime` / `formatTimestamp` branch on
  shape: wall-clock `YYYY-MM-DDTHH:MM` → display verbatim (no
  conversion); date-only → verbatim; everything else → parse-as-UTC
  + format in `APP_TZ`

This sweep replaced the remaining naive-local renderers that were
bypassing the helper. Pattern `value.slice(0, 16).replace("T", " ")`
shows UTC literally — fine when the DB stored local time, broken
once SQLite-`datetime('now')` rows (UTC) crossed the path:

| File | Spots |
|---|---|
| [`PortalCaseDetail.tsx`](frontend/src/portal/pages/PortalCaseDetail.tsx) | Removed the local `fmtTs` helper that used `d.getHours()`; swapped call site to `formatDateTime` |
| [`ServiceCases.tsx`](frontend/src/pages/ServiceCases.tsx) | activity timeline + archived banner + deadline tooltip + approved_at + stage_entered_at |
| [`SalesTeamDetail.tsx`](frontend/src/pages/SalesTeamDetail.tsx) | activity log |
| [`Projects.tsx`](frontend/src/pages/Projects.tsx) | stock-transfer row |
| [`Overdue.tsx`](frontend/src/pages/Overdue.tsx) | pull history |

`toLocaleDateString` callers were audited too: the surviving ones
either already pass `timeZone: APP_TZ` (Overview) or operate on
constructed `new Date(y, m, 1)` values that have no time portion
(calendar grid month/day labels in `Projects.tsx`).

---

## ProjectMaintenance brand colour picker removed (2026-06-04)

`ColorPicker` import + `BRAND_PALETTE` constant + both color UI
(form picker + per-row inline picker) removed from
[`ProjectMaintenance.tsx`](frontend/src/pages/ProjectMaintenance.tsx).
DB column `project_brands.color` stays (append-only) and backend
`PATCH /api/projects/brands/:id` still accepts the field — no UI
to set new values.

The corresponding `useBrandPalette` hook + `brandStyle` + `brandHex`
+ `BRAND_FALLBACK_HEX` dead code was deleted from
[`Projects.tsx`](frontend/src/pages/Projects.tsx). Calendar bar
tinting now uses the status palette from mig 088.

---

## Documents-mode toggle removed (2026-06-04)

The `FileText`-icon toggle on tasklist sections (Project Detail +
Project Maintenance template editor) was deleted. The toggle had
added a column-header strip without changing the row layout, so the
columns it promised never materialised. `display_mode` columns on
`project_checklist_sections` + `project_checklist_template_sections`
stay (append-only); backend PATCH still accepts the field; clone
semantics still propagate; type definitions stay as
`display_mode?: "list" | "documents"`. Purely a UI removal.

Driver visibility of tasklist docs is unaffected — it's gated by
the separate `crew_visible` flag (mig 086).
