---
tags:
  - houzs
  - module
  - logistics
  - fleet
updated: 2026-06-08
---

# Logistics & Fleet

> [!summary]
> Trips, lorries, drivers, helpers, maintenance, and a separate mobile shell for drivers. The Logistics page is dispatcher-facing; the Driver App is its mobile counterpart, gated by an `isDriverOnly()` check at the route layer.

## Two faces of the same data

```
┌──────────────────┐               ┌────────────────────┐
│  /logistics      │               │  /driver           │
│  Dispatcher view │               │  Driver mobile shell│
│  desktop-first   │               │  driver-only auto- │
│  Trips · Fleet   │               │  redirect          │
└──────────────────┘               └────────────────────┘
        │                                   │
        └───────────────┐    ┌──────────────┘
                        ▼    ▼
                ┌─────────────────────┐
                │  trips · lorries ·  │
                │  drivers · helpers  │
                │  maintenance · pay  │
                └─────────────────────┘
```

## Driver-only detection

`App.tsx::isDriverOnly()`:

- has `trips.read.own`
- does **not** have `trips.read.all`, `*`, `sales_orders.read`, or `delivery_orders.read`

Result: pure driver users get auto-bounced to `/driver` from any other path. Owners with `*` are exempt.

## Surfaces

| Page                          | Lives in                                |
| ----------------------------- | --------------------------------------- |
| Logistics dashboard           | `pages/Logistics.tsx`                   |
| Trip detail                   | `pages/TripDetail.tsx`                  |
| Lorry detail                  | `pages/LorryDetail.tsx`                 |
| Staff (driver/helper) detail  | `pages/StaffDetail.tsx`                 |
| Driver home                   | `pages/DriverHome.tsx`                  |
| Driver trip                   | `pages/DriverTrip.tsx`                  |
| Driver profile                | `pages/DriverProfile.tsx`               |

## Legacy redirects

Bookmarks for `/trips` and `/fleet` are preserved by `RedirectKeepQuery` — they redirect to `/logistics?tab=trips` and `/logistics?tab=fleet`, carrying any `?focus=...` deep-link parameter through. This matters for cron-emailed links and inbox notifications that pre-date the merge.

## Cost rules

The 3% budget rule and self-vs-outsource cost comparison live in dedicated pricing logic — see the project memory note on logistics costing for the calculation rules.

## See also

- [[EM Tracking]] — where trips fit into the East Malaysia milestone pipeline
- [[Auth & ACL]] — `trips.read.own` vs `trips.read.all`


---

## Concrete reference

### Backend route files

| File                          | What's in it                                |
| ----------------------------- | ------------------------------------------- |
| `routes/trips.ts`             | Trip CRUD, assignment, GPS pings            |
| `routes/lorries.ts`           | Lorry profiles, maintenance, inspections    |
| `routes/fleet.ts`             | Drivers + helpers + compliance              |
| `routes/delivery.ts`          | Delivery orders                             |
| `routes/track.ts`             | Public tracking links (no auth)             |
| `routes/planner.ts`           | Auto-scheduling agent                       |
| `routes/maps.ts`              | Geocoding helpers                           |
| `routes/warehouses.ts`        | Origin/destination warehouses               |

### Frontend pages

| Page                        | Audience                              |
| --------------------------- | ------------------------------------- |
| `pages/Logistics.tsx`       | Dispatcher dashboard (default tab)    |
| `pages/TripDetail.tsx`      | Single-trip detail + POD              |
| `pages/LorryDetail.tsx`     | Vehicle profile, service history      |
| `pages/StaffDetail.tsx`     | Driver/helper profile                 |
| `pages/Trips.tsx`           | Legacy → redirects to `/logistics`    |
| `pages/Fleet.tsx`           | Legacy → redirects to `/logistics`    |
| `pages/DeliveryOrders.tsx`  | Delivery order list                   |
| `pages/DeliveryTracking.tsx`| Customer-facing tracking page         |
| `pages/DriverHome.tsx`      | Mobile shell — today's trips          |
| `pages/DriverTrip.tsx`      | Mobile shell — single-trip workflow   |
| `pages/DriverProfile.tsx`   | Mobile shell — own salary, profile    |

### Driver auto-redirect — the real check

From `frontend/src/App.tsx::isDriverOnly`:

```ts
function isDriverOnly(can: (p: string) => boolean): boolean {
  if (can("*")) return false;
  if (can("trips.read.all")) return false;
  if (!can("trips.read.own")) return false;
  return !can("sales_orders.read") && !can("delivery_orders.read");
}
```

Plain English: has `trips.read.own`, lacks `trips.read.all` and the office-tab reads. Owners with `*` are exempt; admins with broader reads stay on the dispatcher view.

### Region split

- **West Malaysia** trips ride this module end-to-end (assign lorry + driver + helper, single-day delivery)
- **East Malaysia** orders branch off at the DO step into the [[EM Tracking]] 7-step pipeline

The split is operational, not schema-level — both sides write to `trips` and `delivery_orders`, but the EM milestone columns only populate for EM orders.

### Permission layering

| Surface           | Required permission                                   |
| ----------------- | ----------------------------------------------------- |
| `/logistics`      | `trips.read.all` OR `fleet.read`                      |
| `/trips/:id`      | `trips.read.all` OR `trips.read.own`                  |
| `/lorries/:id`    | `fleet.read`                                          |
| `/staff/:id`      | `fleet.read`                                          |
| `/driver/*`       | `trips.read.own` (typically the only permission)      |

`Guard` in `App.tsx` enforces `anyPerm` for OR-style requirements. See [[Auth & ACL]].


---

## Project-derived events (added)

> [!summary]
> The Events tab in Logistics now merges two sources: manual rows from the `events` table, and synthetic rows derived from any non-archived project that has `setup_start_at` or `dismantle_start_at` configured. No double-entry — set the date on the project and it surfaces here automatically with the assignment baked in.

### Source layout

`backend/src/routes/events.ts` `GET /api/events` pulls:

1. **Manual events** — same as before. Tagged `source: "manual"`.
2. **Project setup phase** — every project with `setup_start_at IS NOT NULL`, joined to `users` (driver) and `lorries` (vehicle). Tagged `source: "project"`, id is `"project-{id}-setup"` (string).
3. **Project dismantle phase** — same shape, id is `"project-{id}-dismantle"`.

Merged client-side response sorts by `event_date DESC`. Filters (`date_from` / `date_to` / `type`) apply to both sources. The string id sentinel keeps synthetic rows from colliding with the autoincrement primary key on the `events` table.

### Synthetic event shape

```
id:            "project-42-setup" | "project-42-dismantle"
type:          "setup" | "dismantle"
title:         "{project_code} · {project_name}"
event_date:    project.setup_start_at (or dismantle_start_at) sliced to YYYY-MM-DD
address:       project.venue_address ?? project.venue
status:        project.stage
notes:         "Driver: {name} · Lorry: {plate}"   (omitted if neither set)
source:        "project"
project_id:    {n}
project_code:  …
driver_name:   from users join on setup_driver_user_id / dismantle_driver_user_id
lorry_plate:   from lorries join on setup_lorry_id / dismantle_lorry_id
end_at:        project.setup_end_at | project.dismantle_end_at
```

### Frontend rendering

`frontend/src/components/EventsTab.tsx` `EventCard` now branches on `source`:

- **Manual rows** → existing card, click opens edit dialog, trash button soft-deletes.
- **Project rows** → "From Project" brass chip in header, ends-date hint, click navigates to `/projects/:id`, no edit dialog (managed from the project's Logistics Schedule), `CODE ↗` chip on the right links straight to the project.

`CalendarEvent` interface in `frontend/src/types.ts` was extended with `source`, `project_id`, `project_code`, `driver_name`, `lorry_plate`, `end_at`. `id` widened to `number | string`.

---

## Trip CRUD on the live list (added)

> [!summary]
> The live trip list previously only supported click-to-detail. Per-row Edit + Cancel buttons (gated by `trips.manage`) now let dispatchers fix scheduling errors inline. History rows get a stronger "Delete forever" affordance, plus a bulk "Clear History" page-level action.

### Per-row affordances (`frontend/src/pages/Trips.tsx`)

- **Edit** (Pencil) — opens an `EditTripPanel` side panel. Fields: date · warehouse · type (delivery/setup/dismantle/sg/mixed) · status · driver · lorry · notes. Save sends a **diff-only** PATCH to `/api/trips/:id` so the activity log stays clean and the auto-stamp transition for status doesn't fire on no-op updates.
- **Cancel** (Trash) — visible only on non-terminal rows; calls the existing soft-cancel `DELETE /api/trips/:id` which transitions to `cancelled` (preserves stops for audit).
- **Delete forever** (Trash with red border) — visible only on completed/cancelled rows. Calls the new permanent endpoint.

### Bulk action

"Clear History" header button on the `history` tab. Calls `DELETE /api/trips/history/clear` (optionally scoped via `?warehouse=`). Underlying sales orders return to the Queue tab automatically because Queue derives from "orders not currently on a trip".

### New endpoints (`backend/src/routes/trips.ts`)

| Method | Path                                  | Auth            | Behaviour                                                                                              |
| ------ | ------------------------------------- | --------------- | ------------------------------------------------------------------------------------------------------ |
| DELETE | `/api/trips/:id/permanent`            | `trips.manage`  | 409 if status not `completed` or `cancelled`. Cascades: nulls `lorry_incidents.trip_id`, deletes `salary_trip_lines`, `trip_locations`, `trip_stops`, then the trip row |
| DELETE | `/api/trips/history/clear?warehouse=` | `trips.manage`  | Bulk version of the above across every terminal trip (optionally filtered by warehouse)                |

The `/permanent` route is registered before the soft-cancel `/:id` route so Hono's pattern matcher routes it correctly.

### FK strategy

`trip_stops` and `trip_locations` already have `ON DELETE CASCADE`. `lorry_incidents.trip_id` is nullable so the handler nulls it (preserves the incident row). `salary_trip_lines.trip_id` is `NOT NULL` so the handler deletes those lines — acceptable for the test-data wipe scenario; if real payroll lands here later, this becomes a guard.


---

## URL convention — outer `?tab=`, inner `?sub=`

> [!important]
> The Logistics outer wrapper owns `?tab=trips|fleet`. Each child page (Trips, Fleet) puts *its* sub-tab on `?sub=` instead. Sharing `?tab=` between layers used to crash Fleet on click — see [[Decisions#Logistics inner sub-tabs use `?sub=`, not `?tab=`]] for the bug + rationale.

### Outer (`pages/Logistics.tsx`)

```
/logistics?tab=trips    → mounts <Trips />
/logistics?tab=fleet    → mounts <Fleet />
```

`Logistics.setTab` clears `?sub=` and `?focus=` on switch — those belong to the outgoing child.

### Trips inner sub-tabs (`pages/Trips.tsx`)

| Sub-key             | Tab                            |
| ------------------- | ------------------------------ |
| `?sub=queue` (default, omitted) | Queue — unscheduled DOs |
| `?sub=drafts`       | Draft trips                    |
| `?sub=live`         | Live & Upcoming                |
| `?sub=tracking`     | Tracking                       |
| `?sub=events`       | Trip events                    |
| `?sub=history`      | Completed / cancelled          |

### Fleet inner sub-tabs (`pages/Fleet.tsx`)

| Sub-key                  | Tab                  |
| ------------------------ | -------------------- |
| `?sub=drivers` (default, omitted) | Drivers              |
| `?sub=helpers`           | Helpers              |
| `?sub=lorries`           | Lorries              |
| `?sub=compliance`        | Compliance           |

### Whitelist guard

Both children whitelist the raw `?sub=` value against their `*_TABS` array and fall back to the default if the value is missing or unknown. Stops a stale URL from crashing the page on `TAB_HEADER[invalid].title`.

### Localstorage migration

`useStickyFilters` runs `pluck()` on the restored value too, so legacy entries that contained the old `tab=` key (from before the rename) get their non-allow-listed keys dropped silently on first mount. Self-healing.

### Deep-link recipes

| From            | Use                                              |
| --------------- | ------------------------------------------------ |
| Project events | `/logistics?tab=trips&sub=events`                 |
| Lorry detail breadcrumb → Lorries | `/logistics?tab=fleet&sub=lorries`  |
| Driver detail breadcrumb → Drivers | `/logistics?tab=fleet&sub=drivers` |
| Helper detail breadcrumb → Helpers | `/logistics?tab=fleet&sub=helpers` |
| Single-trip back-link | `/logistics?tab=trips` (defaults to queue)   |

The legacy redirects in `App.tsx` (`/trips`, `/fleet`) keep working because they only target the outer tab.

---

## Mobile customisation — Trips Queue cards

The Trips Queue mobile-card layout was tightened to surface only what dispatchers scan for: location + dates. Built on the new `mobileCard` prop on `<DataTable>`:

```tsx
<DataTable
  ...
  mobileCard={{
    primary: "doc_no",
    cells: ["warehouse", "doc_date", "expiry_date"],
    layout: "grid-2",
  }}
/>
```

- `primary` → card title (otherwise falls back to first visible column).
- `cells` → ordered keys to render below the title.
- `layout: "grid-2"` → two-column value-only grid, no `<dt>` labels (good for homogenous fields).
- `layout: "stack"` (default when `mobileCard` is set) → today's labelled-stack with optional `hideLabels`.

Other Trips sub-tabs (drafts, live, history, events, tracking) keep the legacy labelled-stack — the heterogeneous fields there read better with labels. Drivers / Helpers / Lorries / Compliance untouched.

See [[../Architecture#DataTable.mobileCard prop (2026-04-30)]] for the prop's full shape and the additive-falls-back-to-legacy contract.


---

## Service tab — ASSR logistics feed (2026-05-21)

The Logistics page now hosts a **third tab** alongside Trips and Fleet:
**Service**. Lists ASSR case pickups + deliveries across all open cases
in one place, so ops can see what's moving without drilling into
individual case detail pages.

### Surface

- `frontend/src/pages/Logistics.tsx` — `LogisticsTab` type widened to
  `"trips" | "fleet" | "service"`. Tab gated on `service_cases.read`.
  Default still falls through to whichever tab the user has perms for.
- `frontend/src/pages/ServiceLogistics.tsx` — new dedicated page (~210
  LOC). DataTable + Pagination + FilterPills. Row click navigates to
  `/assr/:assr_id`.

### Endpoint

`GET /api/assr/logistics/all` (in `routes/assr.ts`, registered above
`POST /:id/logistics` so the digit-only `:id` constraint protects it):

```sql
SELECT l.*,
       ca.assr_no,
       ca.customer_name,
       ca.stage,
       ca.priority,
       u.name as assigned_to_name
  FROM assr_logistics l
  JOIN assr_cases ca ON ca.id = l.assr_id
  LEFT JOIN users u ON u.id = l.assigned_to
 WHERE l.archived_at IS NULL AND ca.archived_at IS NULL
   [+ optional status, type, search filters]
 ORDER BY COALESCE(l.scheduled_date, l.created_at) DESC, l.id DESC
 LIMIT ? OFFSET ?
```

Query params: `page`, `per_page` (clamped 10–200), `status`, `type`,
`search` (matches `assr_no`, `customer_name`, or `notes`).

Permission: `service_cases.read` (same as the rest of ASSR).

### Why not a synthetic source in `/api/events`

Project setup/dismantle phases already merge into `/api/events` as
synthetic rows (see [[#Project-derived events (added)]]), but ASSR
logistics have a different rendering need — they want their own
filterable list with case context (ASSR number, customer name, stage,
priority). Keeping it as a separate tab is cheaper than retrofitting
the Events tab to render two different shapes.

### See also

- [[ASSR]] for the underlying `assr_logistics` schema and per-case
  inline `LogisticsRow` editor


## Driver App — searchable My Projects + calendar (2026-06-08)

The driver-facing **My Projects** screen
(`frontend/src/pages/DriverProjects.tsx`, fed by
`GET /api/driver/projects`) gained search and a calendar, both
client-side -- no backend change, the list endpoint already returns
the phase datetimes (`setup_*`, `dismantle_*`, `start_date`,
`end_date`, `my_phases`).

- **Search** filters by name, venue, address, brand, code, or state.
- **List / Calendar toggle** stored in the URL (`?view=calendar`),
  per the URL-is-state convention.
- **Month calendar** is built from the driver's own crewed phases:
  each `my_phases` entry buckets onto every day in its
  `setup_*` / `dismantle_*` range (falling back to `start_date` /
  `end_date`). Setup days dot accent, dismantle days dot amber;
  tapping a day opens an agenda of that day's projects, each linking
  to `/driver/projects/:id`. "Today" is computed in `APP_TZ`
  (GMT+8); phase dates bucket on the `slice(0,10)` wall-clock day,
  matching `formatDate`'s wall-clock handling.

### Self-service name edit

`PATCH /api/fleet/me` now allows `name` alongside the contact fields
(`phone`, `emergency_contact_name`, `emergency_contact_phone`);
salary / type / role stay office-only (`PATCH /api/fleet/staff/:id`,
`users.manage`). `DriverProfile` adds a Name field and calls
`auth.reload()` after save so the header and nav reflect the change
immediately. The office-side crew picker that surfaces the same
`/api/fleet/staff` profiles lives in
[[Projects#Crew info card on the logistics picker]].
