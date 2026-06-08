---
tags: [houzs, glossary]
updated: 2026-04-27
---

# Glossary

> [!summary]
> Terms that mean something specific in Houzs ERP. If a word here also has a generic industry meaning, the entry covers what *we* mean by it.

---

**ACL** — Access Control List. Concretely: which rows a user can see *given* their role passes the verb check. See [[Auth & ACL]].

**ASSR** — After-Sales Service & Repair. Local Suppliers in our system are exclusively ASSR/3PL — never AutoCount creditors. See [[Decisions#Suppliers vs PO Creditors]].

**AutoCount** — External accounting system. Source of truth for AP creditors and invoiced sales orders. We push to it; we don't pull *master data* from it.

**Brand** — A configurable label on a [[Projects|project]] (used to be a CHECK enum). Now lives in `project_brands` and is admin-editable in [[Project Maintenance]].

**Bell** — The `NotificationBell` in the [[Architecture|TopNavbar]]. Shows unread-only by default; "View all →" footer routes to `/notifications`.

**Creditor** — AutoCount AP entity. Local suppliers do **not** FK to creditors.

**DO** — Delivery Order. Step 1 of [[EM Tracking]].

**Driver-only** — A user with `trips.read.own` and *none* of the office permissions. Auto-redirected to `/driver` mobile shell.

**EM** — East Malaysia. Has its own 7-step pipeline distinct from West Malaysia same-day deliveries. See [[EM Tracking]].

**PIC** — Person-In-Charge of a project. Drives [[PIC Scoping]] for sales reps.

**Polling** — Our chosen "realtime" mechanism. 30s for the bell, 3s for chat, paused on tab hidden. See [[Polling Strategy]].

**Presence** — Who is currently active. Shown in two places: navbar (`PresenceIndicator`) and sidebar (`PresencePanel`). Hides itself when nobody's online.

**Read receipt** — `project_reads.last_read_at`, per user × per project. The unread filter on `/api/notifications` joins against this.

**Scope** — Row-level filter applied to a query. Verb permissions decide *if* you can; scope decides *which*.

**scope_to_pic** — Boolean flag on a role. When true, list queries apply the [[PIC Scoping]] filter for users with this role.

**Trip** — A single logistics movement. Lives in `trips`; rendered on the [[Logistics & Fleet]] dashboard.

**UDF** — User-Defined Field. Admin-configurable, no migration. See [[UDF Pattern]].

**3PL** — Third-Party Logistics provider. Vendor profile with rating, pricing, contracts. Local Suppliers in our schema are 3PLs.

**`*` (wildcard permission)** — Granted to Owners. Bypasses every permission check including driver-only redirect logic.

---

## See also

[[00 Home]]


---

## Quick lookup — terms → first appearance

| Term                  | Introduced in migration              | Code anchor                                          |
| --------------------- | ------------------------------------ | ---------------------------------------------------- |
| `manager_id`          | `039_org_hierarchy_and_pic.sql`      | `users.manager_id` column                            |
| `pic_id`              | `039_org_hierarchy_and_pic.sql`      | `projects.pic_id` column                             |
| `scope_to_pic`        | `039_org_hierarchy_and_pic.sql`      | `roles.scope_to_pic` column                          |
| `department_id`       | `040_departments.sql`                | `users.department_id` column                         |
| `sales_entries`       | `041_sales_entries.sql`              | `routes/sales.ts`                                    |
| `Sales Person` role   | `042_sales_person_role.sql`          | seeded with `["sales.read","sales.write","projects.read"]` |
| `project_brands`      | `044_brand_config.sql`               | replaces `projects.brand` CHECK enum                 |
| `project_reads`       | `045_project_reads.sql`              | per-user × per-project last-read timestamp           |
| `_access` envelope    | `services/projectAcl.ts`             | `{ level, is_pic, scoped }`                          |
| `effectivePicId`      | `services/projectAcl.ts`             | `pic_id ?? created_by`                               |
| `getProjectPicScope`  | `services/projectAcl.ts`             | returns `null` / `[ids]` / `[]`                       |
| `requirePermission`   | `middleware/auth.ts`                 | the verb-check gate on every protected route          |
| `POLL_INTERVAL_MS`    | `hooks/useNotifications.tsx`         | `30_000`                                             |
| `BrowserPushSink`     | `components/BrowserPushSink.tsx`     | invisible component; subscribes to `lastTick`        |
| `udf_fields` / `udf_values` | (early migration)              | `routes/udf.ts`                                      |
| `AUTOCOUNT_WRITES_DISABLED` | `services/autocount.ts`        | flip-it flag; today: `true`                          |

## Numbers worth memorising

- **45** migrations applied
- **35** backend route files
- **74** route handlers in `routes/projects.ts`
- **9** sales endpoints
- **36** permission keys (plus the `*` wildcard)
- **7** project stages (`draft`, `planning`, `build`, `live`, `teardown`, `closed`, `cancelled`)
- **6** seeded brands
- **30 s** notification poll interval
- **3 s** project-chat poll interval
- **3 %** logistics budget rule (manager approval gate above this)
- **6,230 LOC** in `Projects.tsx` — the file most worth splitting
