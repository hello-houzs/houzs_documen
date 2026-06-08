---
tags:
  - houzs
  - journal
  - daily-log
updated: 2026-05-25
---

# Daily Log

> [!summary]
> Day-by-day progress on Houzs ERP since the project started on
> 2026-04-09. Newest first. Reconstructed from the git history,
> migration filenames, and the dated index blocks in
> [[00 Home]] / [[Roadmap]] / [[Decisions]]. Not every day has an
> entry — only days with shipped work.

## 2026-05-25 (today)

**Stage milestone documents.** Generalised the sign-off
attachment slot into a reusable `MilestoneAttachmentSlot`. Added
four new attachment categories on `AssrAttachment`:
`inspection_report`, `pickup_form`, `ready_doc`, `delivery_pod`.
Surfaced as:

- New Inspection PanelSection (renders `inspection_result` dropdown
  pass / fail / na plus a report upload slot) — appears once the case
  reaches `pending_inspection` or later
- Pickup form slot under "Supplier Pickup Date" in the Resolution card
- Supplier work-completion doc slot under "Items Ready Date"
- POD slot on every delivery-type `LogisticsRow`

No backend / migration changes — the existing
`PUT /api/assr/:id/attachments?category=…` endpoint accepts any
category string. Office print picks up new categories automatically
through its "Additional Attachments" block. See [[Modules/ASSR]].

**SOLO event-type forces the organizer slot.** When the event type
is "solo", both `name` and `code` derivation now force the organizer
slot to the literal `SOLO` regardless of the chosen organizer. Was a
silent divergence: frontend `composeDefaultProjectName` already did
this, but backend `deriveProjectName` / `deriveProjectCode` only fell
back to SOLO when organizer was empty. `createProject` now looks up
`project_event_types.slug` from `event_type_id` and threads it
through both helpers. See [[Modules/Projects]].

---

## 2026-05-21 — ASSR/QMS 5-item TODO complete

Massive ASSR/QMS afternoon — the five items in [[TODO]] all shipped
in one session, plus print artifacts and several fixes.

**Migrations.** Mig 081 (`assr_verification.sql`) — Verification card
columns. Mig 082 (`assr_priority_stage_targets.sql`) — per-priority
× per-stage targets with 32-row seed.

**Verification card.** Replaces the weak "page opened" trigger for
the Under Verification → Pending Solution gate. Three outcomes
(`accepted` / `rejected` / `needs_more_info`) plus a root-cause
field. `accepted + root_cause + stage='under_verification'` pops a
modal to advance; `rejected` short-circuits to Completed. Server-
stamped `verified_at` + `verified_by`.

**Priority-driven lead time.** `assr_priority_stage_targets` is the
new source of truth for stage SLA targets. Lookup order:
priority targets → active Lead Time profile → hardcoded fallback.
Snapshots on stage entry so historic SLAs don't drift. Lead Time
Portal page rewritten from 895 LOC to 244 — legacy Normal / Peak
profile UI stripped; the page is now a priorities × stages matrix
with inline-editable cells. New Lead Time pill on the case-detail
header.

**Sign-Off Quality Review rename + attachment.** Quality Review's
"Issue Category" relabelled to "Issue Cause" (storage column
`ncr_category` unchanged for Pareto continuity). New
`SignOffAttachmentSlot` for the verification photo / doc using
attachment `category=sign_off`.

**Editable complaint text.** `complaint_issue` no longer read-only.
`patchAssrCase` diffs the old vs new value and writes a
`complaint_edited` row to `assr_activity`.

**Logistics editor + Service tab.**
- Per-row inline editor on the case detail (date / time / assigned
  / status / remark)
- New `GET /api/assr/logistics/all` paginated feed
- New `ServiceLogistics.tsx` page mounted as a third **Service**
  tab inside [[Logistics & Fleet]] (gated by `service_cases.read`)

**Stage auto-transitions.** `useStageAutoAdvance` hook watches a
per-stage completion predicate and prompts an advance modal on
the false → true transition. Covers rows 1, 3, 4, 5, 6, 7 of the
matrix; row 2 (Verification) is owned by `VerificationCard`.

**Print artifacts (proposal §12).** Three branded variants
under `/api/assr-print/:id?variant=customer|supplier|office`
(default `office` preserves legacy bookmark). Customer print
embeds a QR code (inline SVG, no external request) pointing at the
existing customer-portal token. Supplier print has a highlighted
PO + creditor + target-completion banner and an acknowledgement
section (signature grid). New helpers `printQr.ts` +
`printTracker.ts` (SSR-safe Workflow Progress Tracker SVG). Print
button on case detail became a 3-option dropdown.

**Hide Completed toggle** on Projects + Service Cases lists,
backed by `exclude_done` / `exclude_stage` query params.
Disabled when the matching positive filter is active so the two
can't fight.

**Service Cases list dashboard removed.** 4 stat cards + 2
breakdown panels dropped — duplicate of Quality Metrics. One
fewer `/api/assr/summary` round-trip per list view.

**Auth middleware fix.** `c.set("userId", user.id)` aliased
alongside `c.set("user", user)` — retroactively fixes audit
stamps in 15+ ASSR callsites that were writing `0` on
`created_by` / `verified_by` / etc.

**`customer-history` 500 fix.** Column is `phone`, not
`customer_phone`. Pre-existing bug uncovered when case 616 was
opened.

**Earlier in the day:**

- Mig 079 — demo sales-rep cleanup (40 `@example.my` reps
  removed) + the "no demo data in numbered migrations" rule
  encoded in CLAUDE.md
- Mig 080 — Lead Time scheduled activations + activation history
  (30-min cron worker)
- Sales Team auto-sync with Team Members (PATCH hook + lazy
  backfill + identity rules)
- ServiceMetrics drill-down side-panel (`/api/assr/metrics/drill`)
- Period-filter COALESCE pattern — `complained_date IS NULL`
  rows were silently excluded from every window
- `/api/assr/summary` honours `since_days`
- Issue Categories breakdown + Case Duration tile on
  `/api/assr/metrics`
- Service Maintenance tabs (General / Lead Time)
- Project list — PIC + Created By columns
- Project create fix (D1 LIKE complexity → `substr()`)
- Project create form — brand + state validation, state
  editable
- PnL drill rows navigate to detail page directly
- Page-width cap (`max-w-[1400px]`) removed; full-bleed with
  `xl:px-12 2xl:px-16` growing gutters

Commit: `68b8406 feat: ASSR v3.1 workflow + supplier portal +
per-priority lead time`

---

## 2026-05-15 — Per-page access + ASSR v3.1 launch

**Morning (commit `dcd3925`).**

- **Mig 073** — `role_page_access` table + `requirePageAccess`
  middleware + backfill + admin UI matrix. 13 top-level pages × 19
  sub-pages. Sales is the pilot. See [[Auth & ACL]].
- **Section-driven project stages.** Tasklist sections drive the
  list view's current stage. `active_section_name` /
  `sections_total` / `sections_complete` added to the list
  endpoint. New "Section" pill column replaces the legacy
  `draft/setup/live/...` stage enum on the list (kept in detail
  for the next-stage button).
- **New project code format** —
  `YYYY-MM-{ORG|SOLO}-{STATE}-{VENUE}-{BRAND}`. Backfilled 274
  legacy `PRJ-YYYY-NNN` rows.
- **ProjectDetail editorial redesign** — stage progress strip,
  Spec strip metadata grid, reordered Main (Sales → Tasklist →
  Logistics → Finance Ledger).
- **Calendar refresh** — section filter, week-view jump from "+N
  more", sharper brand colours (alpha 0.78 → 0.96).
- **CI/CD on GitHub Actions** (prod-only, PR gate + main-push
  deploy).
- **Forbidden / 404 page** — inline, URL preserved.
- **SW v3 cache bump.**
- Hard-delete user via `?hard=1` with FK-safe cleanup.

**Afternoon — ASSR v3.1 (proposal-driven).**

- **Mig 074** — 9-stage workflow.
  `pending_review → under_verification → pending_solution →
  pending_inspection → pending_item_pickup → pending_supplier_pickup
  → pending_item_ready → pending_delivery_service → completed`.
  Legacy 6-stage names rewritten in the same migration. Per-stage
  lifecycle table `assr_stage_history` introduced. Workflow
  Progress Tracker component on case detail.
- **Mig 075** — Lead Time Portal.
  `assr_lead_time_profiles` + `assr_stage_targets` +
  `assr_lead_time_amendments`. Normal / Peak seeded profiles.
- **Mig 076** — Alert engine. Half / approaching / breach +
  daily digest. Bit-mask idempotency. Ack + snooze ledger
  (`assr_alert_acks`). 5 new `EmailPurpose` values.
- **Mig 077** — Service log refactor. `is_correction` +
  `references_entry_id` + `stage_elapsed_days` +
  `stage_target_days` + `source_channel` columns on
  `assr_activity`. `/timeline.csv` export. `/notes/:id/correct`
  route.
- **Mig 078** — Supplier portal. `assr_supplier_tokens` (case +
  creditor_code scoped). Supplier-token middleware + dedicated
  portal page matching Lim's paper-form layout. "Generate
  Supplier Link" button on case detail.
- **Dashboard expansion** — Stage Funnel panel, CSAT 13-week
  rolling trend, v3.1 pulse tiles, `StatCard.tone="warning"`.
- **`/:id{[0-9]+}` route-order fix** — `/metrics` route was being
  shadowed by the catch-all id pattern.

---

## 2026-05-12 — CI/CD shakedown + PMS audit

- Multiple `CI/CD Pipeline` commits — iterating the GitHub
  Actions workflow until it landed cleanly.
- `change role page` commit — small admin UI touch-up.
- **PMS production-readiness audit.** Flagged two missing
  activity-log writes (project payment + stock transfer); both
  now write to `project_activity` on every mutation. `bumpProject
  Finance` rollup error surfaced via `console.error` instead of
  silent swallow.
- **Mig 072** — two composite indexes added for the project
  timeline and overdue-task queries
  (`project_activity(project_id, created_at)`,
  `project_checklist(project_id, due_date)`). Cheap to add; flagged
  as a 6-month-out perf risk.

---

## 2026-05-04 — Idea-box CRUD + permission optimization + typography

Commit `ec4629d`. Single-shot feature day with several layered
pieces:

- **Mig 061 + 062** — Idea-box comments + soft-delete. Reddit-style
  threaded comments with edit / delete. Admin can hide / soft-delete
  ideas without losing the upvote history.
- **Permission optimization** — frontend `permSet` memo +
  `canAny` / `canAll`; backend `AuthUser.permissions_set` +
  `hasPermission` Set fast-path. New `<Gate>` primitive.
- **Mobile follow-ups** — hamburger removed, MobileTabBar Inbox
  slot, sidebar mobile-expand removed, Panel mobile inset,
  QuickActionsFAB.
- **DataTable mobile-card refresh + view toggle.**
- **Dashboard cards** rendered as 2-up grid on mobile.
- **Streak heatmap fix** — Tailwind arbitrary-value bug.
- **Typography swap** — Plus Jakarta Sans replaces JetBrains
  Mono as the `font-mono` alias.
- **Migration runner** — `scripts/migrate.mjs` + `_migrations`
  tracker. `db:migrate` only applies new files (was re-running
  every .sql and swallowing duplicates).

---

## 2026-05-03 — Mobile UI refresh + idea-box UX

No-migration day — pure UX layering. Captured in the Decisions
log as the "Mobile UI refresh — Pass A through E" entry.

**Mobile UI refresh (5 passes):**

- Floating bottom tab rail replaces the static one
- Layout switches to `dvh` (dynamic viewport height) so iOS
  Safari's collapsing URL bar doesn't crop the bottom rail
- 44×44 minimum touch-target floor across the app
- iOS input zoom suppressor (global `!important` rule on
  `input[type]` font-size ≥ 16px)
- Sidebar drawer widens to 88vw on mobile
- PageHeader splits into primary / secondary action rows
- Scroll-fade affordance on horizontal overflow strips
- Panel gains focus-trap + dirty guard
- `prefers-reduced-motion` global rule wired
- `PullToRefresh` gets a refcount guard provider
- Mobile search inputs widened; type-size floor enforced
- DetailLayout sticky chrome offset under MobileTopBar

**Idea-box UX refresh:**

- PATCH endpoints (owner-while-review + admin)
- `GET /:id/voters`
- Vote dedup pre-check on `point_transactions`
- `SubmitPanel` modal replaces the inline aside
- "Post" button hoisted to PageHeader via
  `registerPostTrigger` callback
- "My posts" filter
- `<VotersStrip>` component
- Card grid layout (`grid-cols-1 sm:grid-cols-2 xl:grid-cols-3`)

Seven new ADRs landed for the mobile pass; four for the
idea-box refresh. See [[Decisions]].

---

## 2026-04-30 — Engagement big bang + Petty Cash

13 commits — the biggest single-day push. Engagement Phase 1
through 3 plus a parallel finance landing.

**Engagement Phase 1 — Houzs Points** (commit `5038b28`).
- **Mig 055** — `houzs_points` two-pool ledger (`points_balance`
  + `gifting_balance`), weekly ISO streaks, monthly gifting
  reset cron.
- Leaderboard cache + nightly rebuilds.
- `/gamification` page with 3 sub-tabs (leaderboard / streak /
  activity).
- `SendPointsButton` popover, `StreakBoard` 26-week heatmap,
  `PointsChip` topbar pill.
- Bell payload extended (`points_balance` / `gifting_balance`
  / `current_streak`) — no new poll.

**Engagement Phase 2 — Award Shop.**
- **Mig 056** — `awards` catalog + `award_redemptions`
  workflow (ship / deliver / cancel).
- Race-safe stock decrement with refund on race loss.
- Auth-aware image rendering via `AwardImage` + blob URL.

**Engagement Phase 3 — Idea boxes.**
- **Mig 057** — `innovations` + `suggestions` tables sharing a
  polymorphic `votes` table.
- Innovation: 5-stage pipeline (review → accepted → in_progress
  → shipped → declined). Shipped awards 500 points.
- Suggestion: 3-stage pipeline. Approved awards 50 points.
- Upvotes credit author + count toward streak.

**Finance — Petty Cash** (commit `31a7c8e`).
- **Mig 060** — single global float, signed direction +
  positive amount, R2 receipts, 24h grace window for self-edits.
- 3 new permission keys (`petty_cash.read` / `.post` / `.manage`).

**Other shipped this day:**
- **Mig 058** — user profile pictures.
- **Mig 059** — idea attachments (polymorphic).
- Sidebar reorg — department-grouped `NAV_TABS`.
- Mobile UX sweep — pagination, NewTripDialog, maintenance form,
  filter row.
- DataTable `mobileCard` prop (primary / cells / grid-2 /
  hideLabels).
- MobileTabBar mirrors the full Sidebar tree.
- Pull-to-refresh hoisted into Layout (F5-style).
- Avatars across the app + universal mobile tab bar.
- **Mig 053** — project stages simplified 7 → 5
  (`planning` + `build` → `setup`; `teardown` → `dismantle`;
  `closed` + `cancelled` → `completed`).
- **Mig 054** — tasklist auto-shift on `start_date` via
  `due_offset_days`. `redateChecklistFromOffsets` in
  `services/projects.ts`. `patchProject` returns
  `{ shifted_tasks, delta_days }`.
- **Mig 051** — sales deposit / balance split.
- **Mig 052** — sales customer contact (address + phone).
- Fleet/Trips URL collision (blank screen on Fleet click) — inner
  sub-tab key renamed `tab` → `sub`, whitelist guard, `useSticky
  Filters` drops legacy keys.
- Trip CRUD on the live list (edit + soft-cancel + hard-delete +
  bulk Clear History).
- Loading skeletons + EmptyState swept across list pages.
- `dialog.confirm` + success toasts replacing raw `confirm()`.

---

## 2026-04-28 — Tasklist sections + Drizzle

Commit `3659a85`. Single commit but a significant landing.

- **Mig 050** — `project_checklist_sections` +
  `project_checklist_template_sections` +
  `project_checklist_attachments` + `requires_review` flag on
  template items.
- Template clone semantics — `instantiateChecklistFromEventType`
  maps old → new section ids.
- Stage progress chip row (`<StageProgressRow>`) replaces the
  percent progress bar.
- Per-task `<TaskAttachmentChip>` (image thumbnail or muted
  FileText). Project-level Attachments panel removed from the UI.
- Section drag-and-drop in the template editor.
- Per-project Gantt view (`<ProjectGantt>`, ~330 LOC) —
  milestones, today marker, holiday bands, click-to-list jump.
- Section reorder endpoints + bulk reorder (`PUT
  /:id/sections/reorder` renumbers in steps of 10).
- **Drizzle ORM adoption.** Schema in `db/schema.ts`, client via
  `getDb(env)`. Batches 1-5 of route conversions follow over the
  next weeks.
- **Sales hierarchy roles + ACL.** Mig 047 — `projects.chat` and
  `projects.checklist.tick` permissions. `requireAnyPermission`
  helper. Sales Director role unlocked.
- Brand inheritance UNION fix — rep inherits director's brands.
- Generic `RowActionsMenu` extracted (used by 6+ row types).
- `ColorPicker` extracted (HTML5 picker + presets) — replaces
  8-swatch palettes.
- Project Details collapse arrow removed.

---

## 2026-04-27 — Wiki baseline

No commits — wiki / docs day. The Obsidian vault's
[[Roadmap]] note was baselined with the file-size audit (e.g.
`Projects.tsx` at 6,230 LOC, `routes/projects.ts` at 2,278 LOC,
`Team.tsx` at 1,423 LOC, `Sales.tsx` at 908 LOC) so future
refactor candidates have a known anchor. The roadmap's
"Concrete reference" section dates from this audit. See
[[Roadmap]].

---

## 2026-04-24 — Team / org chart / chat / notifications

13 commits — the relationships layer.

- **Mig 039** — org hierarchy + project PIC scoping.
- **Mig 040** — departments as first-class grouping.
- **Mig 041** — `sales_entries` table — rep-entered sales log with
  UDF-driven configurable fields.
- **Mig 042** — Sales Person role preset.
- **Mig 043** — backfill `project.pic_id`.
- **Mig 044** — brand_config (`project_brands` rebuild dropping the
  CHECK enum).
- **Mig 045** — `project_reads` table for chat read receipts.
- **Mig 046** — unlock system roles (everything except Owner / IT
  Admin).
- **OrgChart visual tree with drag-to-assign.**
- **PIC scoping fallback** — `COALESCE(pic_id, created_by)` so
  legacy rows without a PIC still resolve.
- **Project chat** — WhatsApp-style group chat layout
  (mine right / others left / system centred, adjacent-msg
  grouping within 5 min).
- **Project Maintenance** — maintainable brands + event types.
- **Drop the State field** from projects (venue carries it).
- **ProjectDetail layout** — chat top-right, collapsible
  metadata.
- **Notifications** — polling-driven bell, live chat, browser
  push, popover fix, unread-only filter, `/notifications` page.
- **Desktop top navbar** — breadcrumb + search + bell + profile.
- **Presence indicator** on the topnavbar.

---

## 2026-04-22 — Calendar tuning

Three commits.

- Continuous multi-day project bars (per-week absolutely-
  positioned lanes; replaced the per-cell pill approach).
- Detail-page card density tightening.
- Revert: restore per-cell styling but bridge multi-day pills
  with `-7px` negative margin so a 3-day project still reads as
  one continuous bar.

---

## 2026-04-20 — Repo reorganisation + sidebar restructure

18 commits — the day the codebase took its current shape.

- `Reorganize repo, unify modules, flip to AutoCount creditors`
  (commit `c87599d`) — drops the legacy `suppliers` table in
  favour of AutoCount-derived creditors.
- **Detail-page DetailLayout** — sticky chrome, back top-left,
  2-col grid (Main + Aside).
- **Detail side panels → dedicated pages** with breadcrumbs.
- **Project + ServiceCase detail bodies** converted to 2-col.
- **ASSR** — default assignee, service-category dropdown, cost
  auto-fill.
- **Venue dropdown** + settings-managed organizers / venues /
  checklist templates.
- **Sidebar nested groups** — Project Management with 4 sub-
  entries; Quality Management with 4 sub-entries.
- Drop workspace wrappers, flatten to root.
- Move Project Maintenance to `/projects`.
- **Finances tab on Projects** — List / Analytics / P&L.
- **Per-project Finances List** (one row = one project).
- **Service tab** moved out of Settings to `/assr?view=settings`.
- **Calendar filters + Malaysian holidays toggle.**
- Build command setup.

---

## 2026-04-10

- `add map functionality` (2 commits) — geocoding / planner
  helpers.
- `add redirect` — small route patch.

---

## 2026-04-09 — Day 0

- Initial commit: Houzs ERP (commit `1a5b03e`).
- `docs: rewrite README for Houzs ERP, untrack internal specs`.

---

## See also

- [[Roadmap]] — open items + technical debt (dated refresh blocks
  mirror this log)
- [[Decisions]] — the *why* for each ADR (one section per decision
  date)
- [[TODO]] — what's queued + what's shipped (today's brief)
- [[00 Home]] — vault map of content
