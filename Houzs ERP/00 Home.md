---
tags:
  - moc
  - houzs
  - erp
type: map-of-content
updated: 2026-06-05
---
	
# Houzs ERP — Vault Home

> [!abstract] What this is
> Internal ERP for Houzs. Cloudflare Workers backend, React/Vite SPA frontend, D1 SQLite, R2 storage. This vault is the human-readable counterpart to the codebase — concepts, decisions, and module guides that don't belong in `git log`.

---

## Start here

- [[Tech Stack]] — what runs where, and why
- [[Architecture]] — backend + frontend layout
- [[Auth & ACL]] — sessions, permissions, scoping
- [[Glossary]] — vocabulary unique to this system

## Modules

| Module                          | One-line                                           |
| ------------------------------- | -------------------------------------------------- |
| [[Projects]]                    | Event/install projects, calendar, chat, checklist  |
| [[Sales]]                       | Income capture, UDF-driven, AutoCount push (later) |
| [[Team & Org Chart]]            | People, roles, departments, reporting tree         |
| [[Logistics & Fleet]]           | Trips, lorries, drivers, helpers, maintenance      |
| [[Notifications & Chat]]        | Polling-driven bell, project chat, presence        |
| [[Project Maintenance]]         | Admin-editable dropdowns: brands, event types, …   |

## Concepts (the "why" pieces)

- [[PIC Scoping]] — one-hop ACL via reporting hierarchy
- [[UDF Pattern]] — admin-configurable fields, no migrations
- [[EM Tracking]] — 7-step East Malaysia order pipeline
- [[Polling Strategy]] — when polling beats WebSockets here

## Decisions log

- [[Decisions]] — ADRs in one place

## Forward-looking

- [[Roadmap]] — open items + technical debt

## UAT

- [[UAT/PMS - Projects|UAT — PMS (Projects)]] — role-by-role acceptance tests for the Projects module

---

## How this vault is organised

```
Houzs ERP/
├── 00 Home.md                  ← you are here
├── Tech Stack.md
├── Architecture.md
├── Auth & ACL.md
├── Glossary.md
├── Decisions.md
├── Roadmap.md
├── Modules/
│   ├── Projects.md
│   ├── Sales.md
│   ├── Team & Org Chart.md
│   ├── Logistics & Fleet.md
│   ├── Notifications & Chat.md
│   └── Project Maintenance.md
└── Concepts/
    ├── PIC Scoping.md
    ├── UDF Pattern.md
    ├── EM Tracking.md
    └── Polling Strategy.md
```

> [!tip] Convention
> Module notes describe **what** the surface does. Concept notes describe **why** a pattern exists. Decisions capture **trade-offs** at the time of choice. If a piece of knowledge would rot when the code changes, it belongs in code comments — not here.


---

## Index update — 2026-04-28

The wiki now also covers:

- [[Modules/ASSR]] — After-Sales Service & Repair (was previously only a glossary mention; now a full module note)
- New sections in existing notes — see each note's appended blocks for: floating chat widget, mobile shell, calendar span-bar revert, trip CRUD, project-derived events, Sales-in-project, ASSR Issue/Resolution split, checklist drag-reorder.


---

## Index update — 2026-04-28 (Gantt added)

- [[Gantt]] — visual project timeline. Mermaid chart of foundation, in-flight, improvements, and initiatives, with a per-bar receipt table linking back to the relevant Roadmap or Decision entry.


---

## Index update — 2026-04-30 (Engagement / Houzs Points)

The wiki now also covers the gamification surface that landed as Phase 1 of three:

- [[Modules/Engagement]] — Houzs Points two-pool model, weekly ISO streaks, cached leaderboard, topbar `PointsChip`, monthly cron, all 11 `/api/gamify/*` endpoints
- New section in [[Notifications & Chat]] — the payload extension that delivers `points_balance` / `gifting_balance` / `current_streak` over the existing 30 s bell poll
- New decisions in [[Decisions]] — two-pool model, no permission gates on user-facing endpoints, weekly streak metric, cron piggyback
- [[Architecture]] — second cron trigger (`0 0 1 * *`) and updated migrations table (head = `055_houzs_points.sql`)
- [[Auth & ACL]] — gamify endpoints are open to all authed users by design; admin endpoints gated by `*`
- [[Roadmap]] — Phase 2 (award shop) and Phase 3 (idea boxes) drafted but not built


---

## Index update — 2026-04-30 (Engagement Phase 2 + 3 shipped)

The award shop and idea boxes that were drafted-not-built in the morning landed in the afternoon. The wiki now reflects the full surface:

- [[Modules/Engagement]] — appended Phase 2 (award shop with stock + R2 image + admin fulfilment workflow) and Phase 3 (innovation box, suggestion box, polymorphic votes) sections. Sidebar grouping updated to `Engagement → Houzs Points / Award Shop / Innovations / Suggestions`.
- [[Architecture]] — migrations table at head `057_idea_boxes.sql`; route folder count = 38; new frontend route mounts (`/gamification/admin`, `/innovations`, `/suggestions`); cron deploy cap noted.
- [[Decisions]] — four new ADRs: `cost_points` snapshots on the redemption row · stock decrement is race-checked then refunded on loss · two idea-box surfaces with polymorphic votes · vote toggle does NOT refund upvote points · award images stream through worker and render via blob URL.
- [[Roadmap]] — Phase 2 + 3 done table; bundle size crossed 1 MB (code-split Gamification pages is the next cheap win); Cloudflare free-plan cron cap warning; Pages deploy 502 retry note.


---

## Index update — 2026-04-30 (Petty Cash + idea attachments + sidebar reorg)

The wiki now also covers the Finance module landing and the engagement-surface extensions:

- [[Modules/Petty Cash]] — new module note. Single global float, signed direction + positive amount, R2 receipts, 24 h grace window for self-edits. mig 060.
- [[Modules/Engagement]] — appended sections for **profile pictures** (mig 058) and **idea attachments** (mig 059), plus the **sidebar reorg** snippet showing the new department-grouped `NAV_TABS`.
- [[Architecture]] — migrations table at head `060_petty_cash.sql`; route folder count = 40; **mobile tab rail recomposition** (Logistics+ASSR → Points+Shop); **global pull-to-refresh** (F5 semantics, mounted once in Layout).
- [[Auth & ACL]] — three new permission keys (`petty_cash.read` / `.post` / `.manage`). Catalogue total: 41 keys + `*`.
- [[Decisions]] — five new ADRs: sidebar grouping by department · mobile tab rail composition · idea attachments polymorphic · petty cash single-float design · global pull-to-refresh = F5 not soft refetch.


---

## Index update — 2026-05-03 (Idea-box UX refresh)

The Innovations / Suggestions surface was reshaped without touching the data model:

- [[Modules/Engagement]] — appended **Idea-box UX refresh** section: PATCH endpoints (owner-while-review + admin), GET `:id/voters`, vote dedup pre-check on `point_transactions`, SubmitPanel modal (replaces inline aside), `Post` button in PageHeader via `registerPostTrigger` callback, "My posts" filter, `<VotersStrip>`, card grid layout (`grid-cols-1 sm:grid-cols-2 xl:grid-cols-3`).
- [[Decisions]] — four new ADRs: idea-box edit window is status-gated not perm-gated · vote dedup is a code-level pre-check not a unique index · composer is a modal panel not an inline aside · list is a card grid not single-column rows.


---

## Index update — 2026-05-03 (Mobile UI refresh — Pass A through E)

App-wide mobile audit + targeted fixes shipped, no schema or routes touched. Captured in:

- [[Architecture#Mobile UI refresh — Pass A through E (2026-05-03)]] — floating tab rail, Layout `dvh`, 44×44 touch floor, iOS zoom suppressor, sidebar drawer 88vw, PageHeader primary/secondary split, scroll-fade affordance, Panel focus-trap + dirty guard, reduced-motion global, PullToRefresh guard provider, mobile search widening, type-size floor, DetailLayout sticky offset.
- [[Decisions]] — seven new ADRs: floating bottom tab rail · 44×44 touch-target floor · iOS input zoom global !important · PageHeader primary/secondary split · PullToRefresh guard via refcount context · prefers-reduced-motion as a single global rule · DetailLayout sticky chrome offset under MobileTopBar.


---

## Index update — 2026-05-04 (Idea-box CRUD + permission optimization + mobile polish)

A wide release across the engagement surface, the auth context, and DataTable mobile rendering. Captured in:

- [[Modules/Engagement]] — appended **Idea-box CRUD + comments + soft-delete (mig 061 + 062)** + **Idea attachments image-only** + **IdeaDetail page** (X-style hierarchy with `DetailLayout` chrome) + **Points abuse hardening** (streak DISTINCT counterparties, per-author daily upvote cap, `admin_adjust` acted_by).
- [[Auth & ACL]] — appended **Permission lookups via Set** (frontend `permSet` memo + `canAny` / `canAll`; backend `AuthUser.permissions_set` + `hasPermission` Set fast-path; new `<Gate>` primitive).
- [[Architecture]] — appended **Idea-box CRUD + comments + soft-delete**, **Permission system optimization**, **Mobile shell follow-ups** (hamburger removed, MobileTabBar Inbox slot, sidebar mobile-expand removed, Panel mobile inset, search reverted, QuickActionsFAB), **DataTable mobile card refresh + view toggle**, **Dashboard cards mobile (2-up grid)**, **Streak heatmap fix** (Tailwind arbitrary values).
- [[Decisions]] — six new ADRs: idea soft-delete vs hard-delete · admin cannot edit other users' posts · photo on idea-box posts is optional + image-only · permission lookups via Set, not array · DataTable mobile view toggle · streak metric distinct counterparties + per-author cap + acted_by audit.
- Migrations table head = `062_idea_archive.sql`. Backend route folder count = 41 (added `ideaComments`).


---

## Index update — 2026-05-04 (Typography + migration runner)

Two follow-ups that landed after the morning sync:

- [[Architecture#Typography — Plus Jakarta Sans replaces JetBrains Mono (2026-05-04)]] — `font-mono` alias points to Plus Jakarta Sans; Manrope retained for body / display; tabular figures preserved via `font-variant-numeric: tabular-nums` on `.font-mono`.
- [[Architecture#Backend tooling — migration runner with `_migrations` tracker (2026-05-04)]] — new `scripts/migrate.mjs` + `_migrations` table on remote D1; `db:migrate` only applies new files; `db:migrate:baseline` for one-time backfill.
- [[Decisions]] — two new ADRs: Plus Jakarta Sans replaces JetBrains Mono · migration tracker over re-run-and-swallow.


---

## Index update — 2026-05-15 (Page-access model + section stages + new code format)

A wide release across auth, project module, CI/CD, and tooling.
Captured in:

- [[Auth & ACL#Per-page access model (mig 073)]] — `role_page_access`
  table, `requirePageAccess` middleware, 13 top-level pages × 19
  sub-pages, admin UI matrix in the Roles editor, Sales pilot
  migrated.
- [[Modules/Projects]] — new code format
  `YYYY-MM-{ORG|SOLO}-{STATE}-{VENUE}-{BRAND}` with backfill;
  list view section pill + template-driven filter pills (legacy
  `draft / setup / live / dismantle / completed` enum retired
  from the list); ProjectDetail editorial spec strip + reordered
  Main column (Sales → Tasklist → Logistics → Finance bottom);
  Calendar section filter + week-view jump from "+N more" +
  sharper brand colors; Tasklist section lead-time chips;
  mig 072 audit indexes.
- [[Architecture]] — migrations table head `073_role_page_access`;
  CI/CD pipeline on GitHub Actions (prod-only); Forbidden / 404
  page replaces silent redirects; Sidebar gating via `pageAccess`
  / `pageAccessFull`; SW v3 cache bump.
- [[Modules/Team & Org Chart]] — hard-delete user via
  `DELETE /api/users/:id?hard=1` with FK-safe cleanup; Disable
  / Enable stays as the soft-delete path.
- [[Decisions]] — seven new ADRs: per-page access over flat
  permission keys · tasklist sections are the new stages · project
  code format from identity fields · CI/CD via GitHub Actions
  prod-only · Forbidden inline (URL preserved) · SW v3 cache
  bump as a recovery tool · hard-delete user via `?hard=1`.
- [[Roadmap]] — done items struck; Phase 2 page-access migrations
  drafted (12 remaining pages).



---

## Index update — 2026-05-15 (afternoon) — ASSR/QMS v3.1

Five new ASSR migrations + two new route modules + two new frontend
surfaces landed against the v3.1 proposal. Captured in:

- [[Modules/ASSR]] — full sections appended for: 9-stage workflow
  (mig 074), Lead Time Portal (mig 075), Alert engine (mig 076),
  Workflow Progress Tracker, Service Log refactor (mig 077),
  Customer + Supplier portals (mig 078), Quality Metrics dashboard
  expansion, route-order fix, NCR → Issue Category rename,
  `email_for_survey` wiring, legacy timestamp anomaly handling.
- [[Auth & ACL]] — appended supplier portal middleware section + 5
  new ASSR alert email purposes. Permission catalogue unchanged at
  **52 keys** + `*`.
- [[Architecture]] — appended migration head walk-forward, new cron
  wiring (`*/30` alerts + `0 2` digest, no new triggers), route
  mount order, new files index. Migrations head:
  `078_assr_supplier_portal.sql`.
- [[Decisions]] — nine new ADRs: 9-stage replaces 6-stage ·
  per-stage lifecycle table over activity-walk · Lead Time Portal
  governance model · alert bit-mask idempotency · append-only
  log with correction pointers · supplier portal token model ·
  print artifacts deferred · `StatCard.tone="warning"` · catch-all
  `/:id{[0-9]+}` constraint · avg-duration clamp < 365d.
- [[Roadmap]] — Phase A-H done; outstanding work documented (print
  artifacts pending layouts, 6-role RBAC, timestamp data cleanup,
  tracker on portal + emails, WhatsApp/Telegram channel).


---

## Index update — 2026-05-21 (ASSR drill + Lead Time schedule + Sales auto-sync + cleanup)

A wide release across Service, Projects, Sales Team, and the global
layout. Two new migrations (079, 080), no new module notes — all
content lands as appended sections in existing notes:

- [[Modules/ASSR]] — appended **Lead Time Portal: schedule + history
  (mig 080)** (sidebar entry merged into [[Service Maintenance]] tab,
  scheduled activation queue + 30-min cron + cancel/audit history) +
  **ServiceMetrics drill-down** (every windowed StatCard clickable,
  Repeat Customer / Item drills via `/api/assr/metrics/drill`) +
  **`/summary` honours since_days** + **Issue Categories + Case
  Duration on `/metrics`** + **Period filter resilience COALESCE
  pattern**.
- [[Modules/Sales Team]] — appended **Auto-sync with Team Members**
  (department=Sales → auto-create / archive / restore the rep row;
  three convergent paths: PATCH hook + lazy backfill on GET +
  identity rules) + **Demo seed removed (mig 079)** (40
  `@example.my` reps wiped).
- [[Modules/Projects]] — appended **PIC + Created By columns**,
  **Create form: brand+state validation, editable state**, and
  **`uniqueProjectCode` LIKE → substr** (D1 pattern-complexity fix).
- [[Architecture]] — migrations head walked to
  `080_assr_lead_time_schedule_history`, **new cron worker**
  (`runScheduledLeadTimeActivations` in the existing `*/30` slot), **page
  width cap removed** (full-bleed with `xl:px-12 2xl:px-16`
  growing gutters), **PnL drill rows navigate to detail routes**.
- [[Decisions]] — seven new ADRs: demo seed data does NOT belong in
  numbered migrations · period filters fall back to `created_at` ·
  page width full-bleed with growing gutters · Lead Time Portal
  schedule profile activation · PnL drill rows navigate to detail
  routes · Sales Team auto-syncs from Team Members ·
  `uniqueProjectCode` swap LIKE for substr.
- `CLAUDE.md` (repo-side, not in this vault) — encoded the
  demo-seed rule as a working convention so future sessions don't
  repeat the mig 067/069 → mig 079 cleanup chain.


---

## Index update — 2026-05-21 (afternoon) — ASSR/QMS TODO complete + Lead Time by Priority

The full 5-item ASSR/QMS TODO that was outstanding this morning shipped
end-to-end. Migration head walked to `082_assr_priority_stage_targets`.
No new module notes; everything lands as appended sections:

- [[Modules/ASSR]] — appended **Verification card (mig 081)**,
  **Priority-driven stage targets (mig 082)** (Lead Time Portal page
  rewritten to a priorities × stages matrix; legacy Normal/Peak
  profile UI stripped), **Case-detail UX cluster** (Attachments under
  Issue, editable complaint with audit, sign-off attachment slot,
  logistics row inline editor, stage auto-advance modal for rows 1
  + 3-7, list dashboard removed, Hide Completed toggle, intake
  priority field, Lead Time pill on detail header),
  **`/customer-history` column fix**, and **Auth middleware
  `userId` alias** (retroactively fixes audit stamps on 15+ ASSR
  callsites).
- [[Modules/Logistics & Fleet]] — appended **Service tab**
  (`/logistics?tab=service` lists ASSR pickups/deliveries across all
  cases; `GET /api/assr/logistics/all` endpoint; `ServiceLogistics.tsx`).
- [[Modules/Projects]] — appended **Hide Completed toggle**
  (`exclude_done` query param + `useLocalStorage` toggle, reuses the
  `__done` predicate via a `SECTION_DONE_PREDICATE` constant for
  positive + negative filter parity).
- [[Architecture]] — migrations head walked to `082_assr_priority_stage_targets`,
  **auth middleware userId alias** (`ContextVariableMap.userId`),
  **page width cap removed** (recap of the 2026-05-21 morning change).
- [[Decisions]] — six new ADRs: Verification card owns the
  Under-Verification gate · priority replaces profile as lead-time
  source of truth · drop the dashboard from the Service Cases list
  · auth middleware aliases `userId` (no rewrite of 15+ readers) ·
  Hide Completed is a backend negation, not client-side filter ·
  Lead Time pill on case detail header.
- [[TODO]] — Pending section is now empty for the first time today;
  Shipped section newest-first with file links.


---

## Index update — 2026-05-25 (Daily Log added)

- [[Daily Log]] — day-by-day progress on Houzs ERP since
  2026-04-09. Reconstructed from git history, migration
  filenames, and the dated blocks in [[Roadmap]] / [[Decisions]].
  Newest first. Going forward, new days will be appended at the
  top.
- [[Modules/ASSR]] — appended **Stage milestone documents**:
  `MilestoneAttachmentSlot` (generalised from the sign-off slot)
  + new `inspection_report` / `pickup_form` / `ready_doc` /
  `delivery_pod` attachment categories on `AssrAttachment`. New
  Inspection PanelSection surfaces `inspection_result` (was
  defined in mig 074 but never rendered). Pickup + ready slots
  drop under their date fields in the Resolution card. POD slot
  on every delivery-type `LogisticsRow`.
- [[Modules/Projects]] — appended **SOLO event-type forces
  organizer slot**: `deriveProjectName` + `deriveProjectCode` now
  accept `event_type_slug` and force the organizer slot to
  literal `SOLO` when the event type is "solo", regardless of
  whether an organizer was picked. `createProject` resolves the
  slug from `event_type_id` via a one-row lookup. Brings the
  backend into line with the frontend `composeDefaultProjectName`
  which already had this behaviour.


---

## Index update — 2026-06-05 (Projects v3 + ASSR timeline + GMT+8 sweep)

A wide release across Projects (migs 083-088), the ASSR detail page,
and the global timezone-display layer. No new module notes; six new
migrations + several non-migration UI rebuilds land as appended
sections in existing notes:

- [[Modules/Projects]] — appended **Phase crew + crew-uploaded
  photos (migs 083 + 084)** (six helper columns on projects;
  `project_phase_photos` table; new `/api/driver/projects` surface)
  · **Tasklist as universal primitive (migs 085 + 086)**
  (`role_label` + `display_mode` + `crew_visible`; documents-mode
  toggle removed 2026-06-04) · **Sales attendees (mig 087)** + new
  `ProjectTeamSection` sidebar card replacing the PIC SpecCell ·
  **Project status (mig 088)** (`confirmed/pending/cancelled` replaces
  the Go Live button + brand-coloured calendar) · **Project code
  hidden from rendering** · **Calendar refresh** (Mon-Sun, mobile
  horizontal scroll, day modal portal) · **Tasklist row UX** (N/A +
  Assign-to removed, icon-with-caption labels, Add Task moves into
  its section, attachments as table).
- [[Modules/ASSR]] — appended **Timeline redesign** (Clock-icon
  header + Add Note button + ring-marker rows; note rows skip the
  bold title since the category pill already says it) · **Customer
  notes flow through to portal** (portal filter now includes
  `action='note' && category='customer'`) · **Timeline timestamps
  use APP_TZ**.
- [[Architecture]] — migrations head walked from
  `082_assr_priority_stage_targets` to `088_project_status` · new
  `driverProjects.ts` route file · new `/api/projects/sales-rep-options`
  endpoint · **GMT+8 timezone — global sweep** (4 files, 8 call
  sites swept) · ProjectMaintenance brand colour picker removed ·
  documents-mode toggle removed.
- [[Decisions]] — large ADR cluster: per-phase helper crew · crew
  photos in own table · tasklist absorbs document slots ·
  crew_visible opt-in default-0 · sales attendees from sales_reps ·
  status independent from stage · documents-mode removed not
  finished · project code hidden · calendar week starts Monday ·
  mobile horizontal scroll · day modal portal · tasklist row UX
  cluster · ASSR timeline redesign · customer notes flow through ·
  GMT+8 sweep.
