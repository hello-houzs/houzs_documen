---
tags:
  - houzs
  - todo
  - shipped
  - planning
updated: 2026-05-21
---

# TODO

> [!summary]
> Working brief — what's queued ([[#Pending]]) and what's already landed
> ([[#Shipped]]). Pending items graduate to a migration + plan when the
> user signs off; Shipped items stay so you can see at a glance what
> changed and when.
Add document to supplier pickup date / item ready date
- inspection report
- item pickup => supplier (schedule pickup)
- spplier => item ready (schedule pickup date)
- supplier => item ready (schedule item ready date)
- item ready => delivery (schedule delivery)
- delivery => completed (delivery completed)

 

update column in service list, all data available, 
See [[Modules/ASSR]] for the current case-detail surface.

---

## Pending

> [!note]
> The original five ASSR/QMS items all shipped on 2026-05-21 — see the
> [[#2026-05-21]] block below. This section will fill up again as new
> requirements arrive.


*(No pending items right now.)*

---

## Shipped

Newest first. Each item: title — what + files / migration.

### 2026-05-21

#### ASSR / QMS — original five-item TODO complete

- **(item 1) Lead time driven by priority** — [mig 082](backend/src/db/migrations/082_assr_priority_stage_targets.sql)
  adds `assr_priority_stage_targets(priority_id, stage, target_days)`,
  seeded for the four standard priorities (urgent 12d → low 30d e2e,
  scaled by stage-type). [services/assr.ts](backend/src/services/assr.ts)
  `lookupStageTargetDays` checks the case's priority first then falls
  back to the active Lead Time profile. [routes/assr.ts](backend/src/routes/assr.ts)
  and the intake form ([ServiceCases.tsx](frontend/src/pages/ServiceCases.tsx))
  pass `priority` through; `stage_target_days` snapshots at stage
  entry so retroactive priority edits don't move historic SLAs.
- **(item 2) Sign-Off Quality Review — Issue Cause + attachment** —
  [ServiceCases.tsx](frontend/src/pages/ServiceCases.tsx).
  "Issue Category" relabelled to "Issue Cause" on the Quality Review
  card (storage column `ncr_category` unchanged for Pareto continuity).
  New `SignOffAttachmentSlot` component reuses the existing attachments
  endpoint with `category=sign_off` for the verification photo / doc.
  Frontend `AssrAttachment` category union widened.
- **(item 3) Editable Complaint text** — [services/assr.ts](backend/src/services/assr.ts)
  patches now diff `complaint_issue` and append a `complaint_edited`
  row to `assr_service_log` with old → new values. Frontend swaps the
  read-only `FieldRow` for an `InlineEdit textarea` on the Issue card.
- **(item 4) Logistics — remarks, editable, new Service tab** —
  Per-row `LogisticsRow` editor on case detail (date / time / assigned /
  status / remark), wired through the existing
  `PATCH /api/assr/:id/logistics/:logId` endpoint. New
  [GET /api/assr/logistics/all](backend/src/routes/assr.ts) returns a
  paginated feed of ASSR logistics across all cases with case context.
  New [ServiceLogistics.tsx](frontend/src/pages/ServiceLogistics.tsx)
  page mounted as a third tab ("Service") inside
  [Logistics.tsx](frontend/src/pages/Logistics.tsx), gated by
  `service_cases.read`.
- **(item 5) Stage auto-transitions** — `useStageAutoAdvance` hook in
  [ServiceCases.tsx](frontend/src/pages/ServiceCases.tsx) watches a
  per-stage completion predicate (Issue card complete → Resolution
  card complete → supplier_pickup_at → items_ready_at → logistics
  scheduled → delivery completed) and prompts a confirm modal on
  the false → true transition. Calls the existing
  `POST /api/assr/:id/transition`; manual override still works. Row 2
  (Under Verification → Pending Solution) was shipped earlier today
  via the Verification card.

#### Other ASSR / wiki polish

- **Attachments panel re-ordered** — [ServiceCases.tsx](frontend/src/pages/ServiceCases.tsx).
  Intake evidence now sits under Issue, next to the complaint that
  prompted it. Stage order: Issue → Attachments → Verification →
  Resolution.
- **Verification card** (row 2 auto-transition) — [mig 081](backend/src/db/migrations/081_assr_verification.sql),
  [services/assr.ts](backend/src/services/assr.ts) (PATCH_FIELDS +
  server-stamp `verified_at`/`verified_by`), [types.ts](frontend/src/types.ts),
  [ServiceCases.tsx](frontend/src/pages/ServiceCases.tsx)
  (`VerificationCard`). Under Verification → Pending Solution gate via
  `accepted` + root-cause predicate; side-paths for `rejected`
  (→ Completed) and `needs_more_info` (hold). See [[Decisions]].
- **Lead Time Portal — scheduled activations + history** — [mig 080](backend/src/db/migrations/080_assr_lead_time_schedule_history.sql),
  [routes/assrPortal.ts](backend/src/routes/assrPortal.ts),
  [services/assrLeadTime.ts](backend/src/services/assrLeadTime.ts) cron
  worker, [ServiceLeadTimePortal.tsx](frontend/src/pages/ServiceLeadTimePortal.tsx).
  Admin can defer profile swap to a future date+time; activation
  history logged for audit. 30-min cron fires due rows.
- **Service Maintenance as tabs (General / Lead Time)** —
  [ServiceSettings.tsx](frontend/src/pages/ServiceSettings.tsx).
  Sidebar Lead Time Portal entry retired with redirect from old
  `?view=lead_time` URL.
- **ServiceMetrics drill-down panels** — `/api/assr/metrics/drill`
  endpoint, [ServiceMetrics.tsx](frontend/src/pages/ServiceMetrics.tsx).
  Clicking a stat card opens a side panel listing the underlying cases.
- **Issue Categories breakdown + Case Duration tile** —
  [services/assr.ts](backend/src/services/assr.ts) `/metrics`,
  [ServiceMetrics.tsx](frontend/src/pages/ServiceMetrics.tsx). The two
  Excel dashboards Lim shared are now in-app.
- **Period-filter COALESCE pattern** — [services/assr.ts](backend/src/services/assr.ts).
  `complained_date IS NULL` rows were silently excluded from every
  window; `COALESCE(complained_date, created_at)` makes 30d/90d/180d/12M
  actually diverge.
- **/api/assr/summary honours since_days** — [services/assr.ts](backend/src/services/assr.ts).
  Pulse row above CSAT scopes to the selected period.
- **PnL drill rows go straight to detail page** —
  [PnlCalendar.tsx](frontend/src/components/PnlCalendar.tsx). Switched
  from `?focus=X` (list + redirect) to direct routes via `useNavigate`.
- **Page-width cap removed** — [Layout.tsx](frontend/src/components/Layout.tsx),
  [DetailLayout.tsx](frontend/src/components/DetailLayout.tsx). Dropped
  `max-w-[1400px]`; added `xl:px-12 2xl:px-16`.
- **Project list — PIC + Created By columns** —
  [services/projects.ts](backend/src/services/projects.ts),
  [Projects.tsx](frontend/src/pages/Projects.tsx).
- **Project create fix (LIKE → substr)** —
  [services/projects.ts](backend/src/services/projects.ts). D1's
  "LIKE/GLOB pattern too complex" on the uniqueness check; swapped for
  `substr(code, 1, ?) = ?`.
- **Project create form — brand + state validation** —
  [Projects.tsx](frontend/src/pages/Projects.tsx),
  [routes/projects.ts](backend/src/routes/projects.ts). 500s now surface
  as 400s with a useful message; State editable dropdown auto-fills
  from venue.
- **Sales Team auto-sync with Team Members** —
  [services/salesTeam.ts](backend/src/services/salesTeam.ts),
  [routes/users.ts](backend/src/routes/users.ts). Hiring into Sales dept
  now creates a `sales_reps` row automatically.
- **Demo sales-rep cleanup** — [mig 079](backend/src/db/migrations/079_clean_sales_team_demo.sql).
  Removed the 40 `@example.my` reps from migs 067/069. CLAUDE.md
  updated with the "no demo data in numbered migrations" rule.

### 2026-05-15

- **Per-page access matrix** — mig 073. Schema + middleware + backfill
  + admin UI. Sales is the pilot. See [[Auth & ACL]].
- **Project code format `YYYY-MM-{ORG|SOLO}-{STATE}-{VENUE}-{BRAND}`** —
	  backfilled 274 legacy `PRJ-YYYY-NNN` rows.
- **ASSR v3.1 — 9-stage workflow + lifecycle** — mig 074.
- **Lead Time Portal — Normal/Peak profiles + amendments** — mig 075.
- **Alert engine — half / approaching / breach + daily digest** — mig 076.
- **Service Log append-only refactor** — mig 077. `is_correction`,
  `references_entry_id`, `/timeline.csv`, `/notes/:id/correct`.
- **Supplier portal infrastructure** — mig 078. Supplier-token
  middleware, portal page matching Lim's reference, "Generate Supplier
  Link" button on case detail.

---

## See also

- [[Modules/ASSR]] — current case lifecycle + stage list
- [[Decisions]] — log the chosen approach when each Pending item graduates
- [[Auth & ACL]] — which roles can override the auto-advance modal
- [[Roadmap]] — promote items here when scope is locked in
