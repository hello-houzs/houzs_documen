---
tags:
  - houzs
  - module
  - assr
  - service
updated: 2026-06-05
---

# ASSR — After-Sales Service & Repair

> [!summary]
> Customer service-case workflow: complaint intake → triage → action → logistics → resolution → closed. Cases pull customer + sales-agent context from AutoCount on create, link to a sales order (`doc_no`) and one-or-many items, and track cost on both the revenue side (linked SO) and supplier side (linked PO).

## Surface map

| Surface              | Lives in                                           |
| -------------------- | -------------------------------------------------- |
| Listing + summary    | `frontend/src/pages/ServiceCases.tsx`              |
| Detail panel         | same file (`DetailContent`)                        |
| Backend              | `backend/src/routes/assr.ts` (1,138 LOC)           |
| Service logic        | `backend/src/services/assr.ts`                     |
| Escalation cron      | `backend/src/services/assrEscalation.ts`           |

## Lifecycle stages

```
registration → triage → action → logistics → resolution → closed
```

Status field is computed from stage:

- `registration` → "Open"
- `closed` → "Closed"
- everything else → "In Progress"

## Intake form (revised)

Captured at creation (`POST /api/assr`):

- **Sales order** (`doc_no`) — looked up via AutoCount `getSingle`; populates customer name, phone, location, sales agent, addr1–4, optional PO no
- **Items** (multi-select from PO lines or manual entry)
- **Issue description** (free-text → `complaint_issue`)
- **Issue Category** — five canonical options + Other (custom label):
  - Product defect
  - Incorrect item delivered
  - Missing / short item
  - Warranty / service request
  - Installation / assembly issue
- **Defect photos / videos** — uploaded as "complaint" attachments

> [!note] Issue vs Service category
> The older `service_category` taxonomy has been retired from the UI. The intake form captures `issue_category` instead, the dashboard "By Category" widget groups by it, and the detail page no longer shows `ServiceCategoryField`. The DB column stays for historical rows.

## Detail page sections (revised)

The case detail now splits into two distinct sections:

### Issue (intake-time)

- Complaint (read-only display)
- Issue Category (editable; populated at creation)
- Priority (drives SLA — `urgent: 24h`, `high: 72h`, `normal: 168h`, `low: 336h`)

### Resolution (filled as the case progresses)

- Resolution Method (dropdown)
- Creditor — auto-derived from item code via `StockItem.MainSupplier`
- PO No (free-text + "Generate PO" button)

Other sections on the page (unchanged): Items, Customer, Logistics, Activity, Cost tracking.

## Cost suggestion auto-fill

Endpoint: `POST /api/assr/:id/cost-suggestion`. Pulls revenue from the linked SO (live AutoCount call) and cost from the linked PO line (D1 cache).

PO query reads `original_qty` and `remaining_qty` from `purchase_orders` (added in migration 030). An earlier reference to a non-existent `ordered_qty` column threw `D1_ERROR: no such column` until the field name was corrected.

## Permissions

| Key                        | Verb   | Who                                       |
| -------------------------- | ------ | ----------------------------------------- |
| `service_cases.read`       | read   | View cases tab                            |
| `service_cases.write`      | write  | Create + update cases                     |
| `service_cases.manage`     | manage | Triage, assign, schedule logistics        |

Roles seeded with these in migration `014_qms_roles.sql`.

## Mobile bottom rail

ASSR has its own dedicated tab in the mobile bottom navigation (`Headphones` icon). One-tap path from anywhere in the app — see [[Architecture#Mobile shell]].

## See also

- [[Auth & ACL]] for the `service_cases.*` permission row
- [[Architecture]] for where the route file sits
- [[Decisions#Issue / Resolution split on ASSR detail]]



---

## v3.1 — 9-stage workflow (mig 074)

The 6-stage flow (registration → triage → action → logistics → resolution → closed) collapsed inspection into "action" and bundled every pickup / handover / ready / delivery move into a single "logistics" stage. v3.1 splits that into **9 explicit stages** so each step has its own SLA target:

```
1. pending_review              (Service Admin)
2. under_verification          (Service Admin)
3. pending_solution            (Service Admin / Manager)
4. pending_inspection          (SA → Logistic Admin schedules)
5. pending_item_pickup         (SA → Logistic Admin picks up)
6. pending_supplier_pickup     (SA contacts supplier)
7. pending_item_ready          (SA updates on supplier return)
8. pending_delivery_service    (SA → Logistic Admin delivers)
9. completed                   (system)
```

Old → new mapping applied in-migration:

| Legacy | v3.1 |
|---|---|
| registration | pending_review |
| triage | under_verification |
| action | pending_solution |
| logistics | pending_item_pickup |
| resolution | pending_delivery_service |
| closed | completed |

`assr_activity.from_value` / `to_value` rows where action='stage_change' are rewritten in the same migration so the timeline doesn't show stale labels. The `stage` CHECK constraint is widened by a full table recreate (same pattern mig 036 used for `projects`).

### Per-stage lifecycle (`assr_stage_history`)

New child table — one row per (case, stage entry) capturing the entire lifecycle:

```sql
CREATE TABLE assr_stage_history (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  assr_id INTEGER NOT NULL REFERENCES assr_cases(id) ON DELETE CASCADE,
  stage TEXT NOT NULL,
  entered_at TEXT NOT NULL DEFAULT (datetime('now')),
  exited_at TEXT,
  target_days REAL,
  status TEXT,            -- 'green' | 'amber' | 'red'
  skipped INTEGER NOT NULL DEFAULT 0,
  skip_reason TEXT,
  alerts_fired INTEGER NOT NULL DEFAULT 0,
  snoozes_applied INTEGER NOT NULL DEFAULT 0
);
```

`alerts_fired` is a **bit-mask** — 1=entered, 2=half-time, 4=approaching, 8=breach. The alert scanner OR-s in bits as it fires, so idempotent re-runs only send what hasn't been sent.

The open row for a case is `exited_at IS NULL`. `transitionStage` closes the open row and inserts a new one in a single helper call.

### New columns on `assr_cases`

| Column | Purpose |
|---|---|
| `stage_entered_at` | When this case entered the current stage (mirrors the open `assr_stage_history.entered_at`) |
| `stage_target_days` | Snapshot of target at entry (mirrors `assr_stage_history.target_days`) |
| `inspection_result` | NULL / `pass` / `fail` / `na` — captured during stage 4 |
| `email_for_survey` | Separate CSAT recipient (proposal §14) so the survey can hit a different inbox than the notify channel |
| `lead_time_profile_id` | FK to the profile that governs this case — stamped at create so SLA accounting stays deterministic across portal amendments |


---

## v3.1 — Lead Time Portal (mig 075)

Manager-editable per-stage SLA targets with seasonal profiles and a full amendment audit. Proposal §10.

### Schema

```sql
assr_lead_time_profiles    (id, name UNIQUE, description, is_active, ...)
assr_stage_targets         (id, profile_id FK, stage, target_days, UNIQUE(profile_id, stage))
assr_lead_time_amendments  (id, profile_id FK, stage, before_days, after_days,
                            reason TEXT NOT NULL, user_id FK, created_at)
```

Exactly **one profile is active** — enforced at the route layer (not via a partial UNIQUE index). New cases stamp the active `profile_id` on create; in-flight cases keep their stamped target through profile amendments (proposal §10 effective-date rule).

### Seeded profiles (proposal §8.1)

| Profile | E2E target | Use when |
|---|---|---|
| **Normal** (active) | 21d total (1+2+2+2+2+3+5+4+0) | Default operating conditions |
| **Peak** | 28d total (1+2+3+3+3+4+7+5+0) | Hari Raya / CNY / year-end / monsoon |

D1 has a compound-SELECT cap (8 terms) — the seed inserts each stage target as a separate `INSERT … SELECT id, 'stage', N FROM profile WHERE name=…` statement to stay under the cap. Worth remembering for any future bulk seed.

### Routes (`/api/assr/portal/*`)

| Method | Path | Perm | Purpose |
|---|---|---|---|
| GET | `/profiles` | `service_cases.read` | Full matrix |
| POST | `/profiles` | `service_cases.manage` | Create custom (seeds from active) |
| PATCH | `/profiles/:id/activate` | `service_cases.manage` | Switch active |
| PATCH | `/targets/:id` | `service_cases.manage` | Amend target (reason ≥1 chars at route, ≥10 enforced UX) |
| GET | `/amendments` | `service_cases.read` | History with paging |

Amendments are **append-only**. The PATCH /targets/:id route writes a new `assr_lead_time_amendments` row in the same batch as the UPDATE, capturing before → after + reason + user.

### Frontend

[`frontend/src/pages/ServiceLeadTimePortal.tsx`](frontend/src/pages/ServiceLeadTimePortal.tsx) — sub-tab on `/assr?view=lead_time`. Profile switcher → 9-stage table → amendment history. Edit modal requires a reason ≥10 characters.

Sidebar entry added under Service group (Clock icon) gated on `service_cases.read`.

### How transition picks the target

`services/assr.ts::lookupStageTargetDays(env, stage)` queries the active profile's `assr_stage_targets` row. Falls back to the hardcoded Normal-profile defaults if no active profile exists or the lookup throws — keeps the transition deterministic on day 1 / during migration windows.


---

## v3.1 — Alert + reminder engine (mig 076)

Five alert types per stage, per proposal §9. Idempotent via the `assr_stage_history.alerts_fired` bit-mask.

| Event | Trigger | Channels | Recipients | Bit |
|---|---|---|---|---|
| stage_entered | history insert | (inline ack — no email) | stage owner | 1 |
| half_time | elapsed_pct ≥ 50% | email | owner | 2 |
| approaching_breach | elapsed_pct ≥ 80% | email | owner + manager | 4 |
| breach | elapsed_pct ≥ 100% | email | owner + manager | 8 |
| daily_digest | 02:00 UTC (10:00 MYT) | email | manager | n/a |

`transitionStage` and `createAssrCase` both set `alerts_fired = 1` on the new history row so the entered bit is pre-flipped — saves a redundant email since the case detail + assignment row already cover the "stage entered" notification.

### Cron wiring

- `*/30 * * * *` slot in [`wrangler.toml`](backend/wrangler.toml) — `runAssrAlerts` shares with the existing PO pulls. Cheap: one query over open stage_history rows, no fetches.
- `0 2 * * *` daily batch — `runAssrDailyDigest` shares with the SLA escalation + creditors refresh slot. 02:00 UTC = 10:00 MYT — a bit later than proposal §9's 08:00 target but folded into the existing slot to stay under the Workers free-plan cron-trigger cap (5 total).

### Snooze + ack (mig 076 cont.)

```sql
assr_alert_acks (id, assr_id, stage, event, user_id, note, snoozed_until, created_at)
```

Routes under `/api/assr/portal/alerts/*`:

| Route | What it does |
|---|---|
| `POST /alerts/ack` | Acknowledge an alert with a note (audit-only) |
| `POST /alerts/snooze` | Suppress (case, stage, event) for 24h. Max 2 per stage. |
| `POST /alerts/override` | Manager wipes all alerts on a case — stamps `alerts_fired = 15` (all bits) + writes per-stage audit rows |

The scanner filters out (case, stage, event) tuples where `snoozed_until > now()` so snoozes don't re-fire.

### Email purposes (added to `EmailPurpose` union)

- `assr_alert_stage_entered`
- `assr_alert_half_time`
- `assr_alert_approaching_breach`
- `assr_alert_breach`
- `assr_daily_digest`

Each has its own `email.<purpose>` toggle key in `system_settings` so admins can mute half-time chatter while leaving breach alerts on.


---

## v3.1 — Workflow Progress Tracker

The signature visual from proposal §13. [`frontend/src/components/ServiceProgressTracker.tsx`](frontend/src/components/ServiceProgressTracker.tsx).

Props:
```ts
type Props = {
  history?: AssrStageHistoryRow[];
  currentStage: AssrStage;
  variant?: "full" | "compact";
};
```

Renders the 9-node stepper with green/amber/red connectors (driven by `stage_target_days` snapshot vs `entered_at`):

| Node state | Visual |
|---|---|
| Completed | Solid `synced` circle with white check |
| Current | Pulsing circle (`accent`/`amber-500`/`err` by elapsed_pct) with the stage number |
| Skipped | Dashed muted outline, tooltip shows skip reason |
| Future | Empty outline with grey number |

Mobile (`< sm`): collapses to a one-line summary "Stage 4 of 9 — Pending Inspection · 2.1 / 2 days" to avoid horizontal scroll on phones. Desktop shows the full stepper. The compact variant uses the summary only.

Renders at the top of `<ServiceCaseDetail>` above the case header. Also intended to render on the customer + supplier portal pages and outbound emails (slated for incremental adoption).


---

## v3.1 — Service Log refactor (mig 077)

`assr_activity` gains five columns to make it a true append-only audit log per proposal §14:

| Column | Purpose |
|---|---|
| `stage_elapsed_days` | Snapshot of `days-in-old-stage` on stage_change rows |
| `stage_target_days` | Snapshot of target at transition |
| `source_channel` | `app` / `email` / `whatsapp` / `customer_portal` / `supplier_portal` |
| `references_entry_id` | FK to the prior entry being corrected |
| `is_correction` | 1 for correction rows; the UI shows them inline under the referenced row |

The `logActivity` helper accepts an `extras` object so existing callers don't break. `transitionStage` stamps `stage_elapsed_days` + `stage_target_days` from the closing history row + `source_channel` from the request origin.

### Corrections (append-only)

`assr_activity` rows are never edited or deleted. To correct a misposted note:

```
POST /api/assr/:id/notes/:noteId/correct
  body: { note: "Customer name was misspelled — correct spelling is …", category: "purchasing" }
```

Writes a NEW activity row with `is_correction = 1` and `references_entry_id` pointing at the prior one. The audit trail keeps both visible.

### Export

`GET /api/assr/:id/timeline.csv` — manager-only download of the full activity stream with stage_change snapshots, source channels, and correction pointers. Filename: `<ASSR-NO>-timeline.csv`.


---

## v3.1 — Customer + Supplier portals

### Customer portal (existing, untouched in v3.1)

Token-gated read + comment + photo upload at `/portal/case/:token`. See [`routes/portal.ts`](backend/src/routes/portal.ts) and [`PortalCaseDetail.tsx`](frontend/src/portal/pages/PortalCaseDetail.tsx). v3.1 only relabels stage values to the new vocabulary on the timeline pill via `customerStatusFor()` ([services/caseTracking.ts](backend/src/services/caseTracking.ts)).

### Supplier portal (new — mig 078)

Entirely new surface. Token issued from the case detail's "Generate Supplier Link" button, scoped to (case, creditor_code).

```sql
assr_supplier_tokens (id, token UNIQUE, assr_id FK, creditor_code,
                      expires_at, created_at, last_seen_at, revoked_at)
```

Default TTL **30 days**, idempotent on (case, creditor_code) — reissuing returns the same active token.

Middleware [`backend/src/middleware/supplierTrack.ts`](backend/src/middleware/supplierTrack.ts) mirrors `caseTrack` but populates `c.var.supplierScope = { assr_id, creditor_code, token_id }`.

Routes under `/api/supplier-portal/*`:

| Route | Purpose |
|---|---|
| `GET /case` | Hand-picked whitelist — case header, items, supplier-visible attachments, stage history (for the tracker), supplier name (joined from `creditors`). Hides customer phone + full address. |
| `POST /stage` | Restricted stage updates: `pending_supplier_pickup` / `pending_item_ready` / `pending_delivery_service` only — supplier can't jump arbitrary stages. Source channel = `supplier_portal`. |
| `POST /remarks` | Free-text supplier remark — written to `assr_activity` with category=`purchasing`, source_channel=`supplier_portal`. |

Frontend at [`frontend/src/portal/pages/PortalSupplierCase.tsx`](frontend/src/portal/pages/PortalSupplierCase.tsx) — paper-form layout matching the boss's reference screenshot (title bar → metadata strips → Supplier Info → Problem Description → 5-row Items table → Service Issue + QC picture panels → Proof of Service dates → Supplier Remarks + Warehouse Acknowledgement → Print / Back footer). Route registered at `/portal/supplier/:token` in [`PortalApp.tsx`](frontend/src/portal/PortalApp.tsx).

The supplier portal is a **portal page**, NOT a print artifact. The three printable PDF variants (Customer / Supplier / Office) are deferred until the boss shares those layouts — the existing `/api/assr/print/:id` HTML endpoint continues to serve Office print.


---

## v3.1 — Quality Metrics dashboard expansion

[`frontend/src/pages/ServiceMetrics.tsx`](frontend/src/pages/ServiceMetrics.tsx) gained a v3.1 pulse strip + two new panels above the existing dashboard:

### v3.1 KPI tiles (real-time, from `/api/assr/summary`)

| Tile | Source |
|---|---|
| Pending Review | `COUNT(*) WHERE stage='pending_review' AND archived_at IS NULL` |
| Aging > 3 days | Existing aging query (stage_changed_at > 3 days) |
| SLA Breached (now) | Existing breach query |
| Avg E2E Lead Time | `AVG(julianday(closed_at) - julianday(created_at))` clamped at < 365d |

### Stage Funnel panel

9 horizontal bars, count per stage, fill colour by per-stage breach percentage (green / amber / red). Joins `assr_cases` to the open `assr_stage_history` row to compute breach state. Renders even when a stage has 0 cases.

### CSAT 13-week rolling trend

SVG line chart over the last 13 weeks of `satisfaction_rating` averages (`strftime('%Y-W%W', closed_at)`). Tooltips show week + avg + N.

### `StatCard` tone gained "warning"

[`components/StatCard.tsx`](frontend/src/components/StatCard.tsx) added a `warning` tone (`text-amber-700`) alongside the existing `default | success | error`. Used by the Pending Review and Aging tiles — they're attention-worthy but not errors.


---

## v3.1 — Route order fix (`/:id{[0-9]+}` constraint)

Hono's default `RegExpRouter` is order-sensitive. `app.get("/:id")` at line ~668 was matching `GET /api/assr/metrics` (with `id = "metrics"`) and returning 400, making the Quality Metrics dashboard render with empty data. Same hazard for any future literal route under `/api/assr`.

Fix: constrain the catch-all id routes to digits:

```ts
app.get("/:id{[0-9]+}", ...)
app.patch("/:id{[0-9]+}", ...)
```

`/metrics`, `/summary`, `/by-creditor`, `/export.csv` and the new `/portal/*` routes all fall through cleanly.


---

## v3.1 — Cleanup

### "NCR" → "Issue Category" rename (frontend only)

`assr_ncr_categories` lookup table keeps its name on disk. The UI now labels it "Issue Category" in [ServiceCases.tsx](frontend/src/pages/ServiceCases.tsx) detail panel and the breakdown panel in [ServiceMetrics.tsx](frontend/src/pages/ServiceMetrics.tsx). In [ServiceSettings.tsx](frontend/src/pages/ServiceSettings.tsx) the lookup admin is renamed "Root-Cause Classifications". Storage layer is unchanged.

### `email_for_survey` field wired

Detail panel has a separate "Email (survey)" `InlineEdit` underneath "Email (notify)". The CSAT survey trigger prefers `email_for_survey` and falls back to `customer_email`. Lets ops route surveys to a CC inbox without changing the notify channel.

### Legacy timestamp data anomaly

Two classes of `assr_cases` rows have anomalous timestamps:

- `closed_at` predates `created_at` (likely AutoCount import where `closed_at` came from `DocDate` and `created_at` from row insertion)
- Diff between `closed_at` and `created_at` > 365 days

Both are filtered out of the avg-resolution-hours / avg-E2E queries in `/metrics` headline and `/summary` so the mean doesn't blow up. A one-off data cleanup against these rows is on the [[Roadmap]] but not gating.


## Lead Time Portal — schedule + history (mig 080)

The Lead Time Portal is now a **tab inside [[Service Maintenance]]** rather
than its own sidebar entry. URL: `/assr?view=settings&tab=lead_time`.
Legacy `/assr?view=lead_time` is redirected by a `useEffect` in
`ServiceCases.tsx` so old bookmarks survive.

### Three audit axes

| Table (migration) | Captures |
|---|---|
| `assr_lead_time_amendments` (mig 075) | Per-target stage-day changes with required reason >=10 chars |
| `assr_lead_time_activations` (mig 080) | One row per actual profile flip — `source IN ('manual','scheduled')`, with `previous_profile_id` |
| `assr_lead_time_scheduled_activations` (mig 080) | Pending future flips with `status IN ('pending','fired','cancelled')` |

### Scheduling

`PATCH /api/assr/portal/profiles/:id/activate` now accepts an optional
`{ scheduled_for: ISO, reason? }`. When the body is empty, behaviour is
unchanged (immediate flip + write to `assr_lead_time_activations` with
`source='manual'`). When `scheduled_for` is in the future, the row goes
into `assr_lead_time_scheduled_activations` with `status='pending'`
instead — past-or-now timestamps are rejected with a 400.

New endpoints under `/api/assr/portal`:

- `GET /scheduled` — pending queue (joins `users` for `scheduled_by_name`
  and `assr_lead_time_profiles` for `profile_name`)
- `DELETE /scheduled/:id` — cancel a pending row (sets `status='cancelled'`,
  captures `cancelled_by`, refuses if already `fired`)
- `GET /activations` — paginated activation history

### Cron worker

`runScheduledLeadTimeActivations` in `backend/src/services/assrLeadTime.ts`
runs in the existing `*/30 * * * *` slot alongside `runAssrAlerts`. Cheap
when there's no work — one indexed SELECT for `WHERE status = 'pending'
AND scheduled_for <= datetime('now')`. The loop flips the active profile,
writes the activation history row, and marks the schedule row `fired`,
all in a single `DB.batch([])` per due item.

Granularity caveat: a schedule set for 08:00 MYT fires on the **next**
30-min tick after 08:00 — could be 08:00, 08:30, or anywhere in between.
The frontend `SchedulePanel` notes this under the time input.

### Defensive

`assrLeadTime.ts` also verifies the profile still exists before flipping
(belt-and-braces against the ON DELETE CASCADE). If the profile is gone,
the schedule row is marked `cancelled` and the loop moves on.

---

## ServiceMetrics drill-down (no migration)

Every windowed StatCard on `/assr?view=metrics` is now a button. Click
opens a side `<Panel>` with the matching cases via
`GET /api/assr/metrics/drill?metric=<name>&since_days=<n>&limit=<n>`.

### Supported `metric` values

| Metric | Filter applied |
|---|---|
| `pending_review` | `stage = 'pending_review'` |
| `aging` | open + stuck in stage > 3 days (mirrors `/summary` aging_count) |
| `breach_now` | `stage != 'completed' AND datetime('now') > deadline_at` |
| `open_now`, `opening_count` | `stage != 'completed'` |
| `total_period` | `COALESCE(complained_date, created_at) >= date('now', '-N days')` |
| `closed_period` | period + `stage = 'completed'` |
| `breach_period` | period + breach |
| `qa_passed` | period + `quality_review_passed = 1` |
| `over_1_month`, `over_3_weeks`, `over_2_weeks` | open + complained_date age bucketed |
| `customer_cases` | requires `customer_name` (+ optional `phone`); matches the (name, phone) bucketing the metrics aggregate uses |
| `item_cases` | requires `item_code`; joins `assr_items` with DISTINCT to dedupe |

The Repeat Customer and Repeat Item rows on `/metrics` are themselves
buttons that fire `customer_cases` / `item_cases` with the row identity.
Panel title becomes "Ahmad Bin Said — 3 cases in period" instead of a
generic metric label.

Response shape is slim: `id`, `assr_no`, `customer_name`, `stage`,
`priority`, `complained_date`, `deadline_at`, `issue_category`,
`creditor_code` + name, `age_days`, `is_breached`. Each row clicked
navigates to `/assr/:id` (and closes the panel first so the back button
returns to `/metrics`).

---

## `/summary` honours since_days

`GET /api/assr/summary?since_days=N` — pulse row (Pending Review,
Aging > 3 days, SLA Breached now), Stage Funnel, and Avg E2E all narrow
to `COALESCE(c.complained_date, c.created_at) >= date('now', '-N days')`.

CSAT stays on the fixed 13-week rolling window — it's a trend chart, not
a windowed stat. Case Duration also ignores the dropdown by design
("currently open cases bucketed by age" already covers the relevant
slices on its own).

---

## Issue Categories + Case Duration on `/metrics`

`GET /api/assr/metrics` now also returns:

- `issue_categories` — `GROUP BY issue_category` (customer-facing
  taxonomy mirroring the legacy Excel "Service issues category").
  Distinct from the existing `ncr` breakdown which is the engineering
  root-cause taxonomy. Frontend renders both: "Service Issue Categories"
  (intake) and "NCR Categories (root-cause)" (post-mortem).
- `case_duration` — `{ opening_count, over_1_month, over_3_weeks,
  over_2_weeks, avg_per_month }`. Buckets are non-overlapping and
  computed against `complained_date`. `avg_per_month` is rolling
  4-month intake (matches the Excel formula `monthly_case/month
  (last 4 month data)`).

---

## Period filter resilience — COALESCE pattern

All period-windowed queries in `/metrics`, `/metrics/drill`, and
`/summary` use `COALESCE(complained_date, created_at) >= date('now',
'-N days')` instead of bare `complained_date`. Reason: rows where
`complained_date IS NULL` (legacy imports, manual SQL inserts) were
silently excluded from every window, making 30 / 90 / 180 / 365 day
filters look identical for tenants whose data had gaps. `created_at`
is always populated by the schema default, so the fallback is safe.

Same treatment on monthly_trend's `WHERE` + `strftime` — `HAVING month
IS NOT NULL` strips rows where the date string is malformed.


---

## Verification card (mig 081)

Closes the only weakly-triggered row in the 7-row auto-stage matrix:
Under Verification → Pending Solution. Mig 081 adds four nullable
columns to `assr_cases` and a partial index, no schema break for
in-flight cases:

```sql
ALTER TABLE assr_cases ADD COLUMN verification_outcome  TEXT
  CHECK (verification_outcome IN ('accepted','rejected','needs_more_info'));
ALTER TABLE assr_cases ADD COLUMN verified_root_cause   TEXT;
ALTER TABLE assr_cases ADD COLUMN verified_by           INTEGER REFERENCES users(id);
ALTER TABLE assr_cases ADD COLUMN verified_at           TEXT;

CREATE INDEX idx_assr_cases_verification_outcome
  ON assr_cases(verification_outcome) WHERE verification_outcome IS NOT NULL;
```

### Server-stamped audit fields

`patchAssrCase` in `services/assr.ts` adds `verification_outcome` and
`verified_root_cause` to `PATCH_FIELDS`, and on a write that sets the
outcome it also stamps:

- `verified_at = datetime('now')`
- `verified_by = userId` (NULL when no auth context, to avoid the FK)

The `getAssrDetail` SELECT joins `users` on `verified_by` to surface
`verified_by_name`. Clearing the outcome clears both stamps.

### UI — `VerificationCard` PanelSection

New section between Issue and Resolution on the case detail. Three
outcome chips with semantic tones:

| Outcome | Tone | Side-effect |
|---|---|---|
| `accepted` | green | When root cause non-empty AND stage is `under_verification`, modal prompts to advance to `pending_solution` |
| `needs_more_info` | amber | Saved silently. Case stays put. |
| `rejected` | red | Modal offers to short-circuit to `completed` (not-our-issue) |

Root cause is a short free-form text field that appears once an
outcome is picked (placeholder copy varies by outcome). The
`Verified by X · YYYY-MM-DD` line renders once `verified_at` is set.

### See also

- [[Decisions]] for the predicate-vs-button design call
- [[#v3.1 — 9-stage workflow (mig 074)]] for the stage flow this gates

---

## Priority-driven stage targets (mig 082)

Adds a per-priority × per-stage target table. Replaces the legacy
Normal / Peak profile system as the **primary** source of truth for
stage SLA; profiles remain only as a soft fallback.

### Schema

```sql
CREATE TABLE assr_priority_stage_targets (
  id            INTEGER PRIMARY KEY AUTOINCREMENT,
  priority_id   INTEGER NOT NULL REFERENCES assr_priorities(id) ON DELETE CASCADE,
  stage         TEXT NOT NULL,
  target_days   REAL NOT NULL,
  created_at    TEXT NOT NULL DEFAULT (datetime('now')),
  updated_at    TEXT NOT NULL DEFAULT (datetime('now')),
  UNIQUE(priority_id, stage)
);
CREATE INDEX idx_assr_priority_stage_targets_lookup
  ON assr_priority_stage_targets(priority_id, stage);
```

### Seeded e2e totals

| Priority | Total days | Notes |
|---|---|---|
| Urgent | 12 | Internal stages 1d each, supplier-side flex held at 2/3/2 |
| High | 16 | Internal slightly relaxed |
| Normal | 21 | Matches the legacy Normal profile exactly |
| Low | 30 | Internal stages 2-3d, supplier-side 4/7/5 |

Internal stages (review / verification / solution / inspection) flex
hard with priority; supplier-dependent stages (pickup / supplier
pickup / ready / delivery) flex less because they're bottlenecked by
external parties.

D1 \"too many terms in compound SELECT\" cap forced the seed to use 32
individual `INSERT … SELECT id, 'stage', N FROM assr_priorities WHERE slug='…'`
statements instead of UNION ALL batches. Same gotcha mig 075 hit.

### Lookup order (now three-tiered)

`services/assr.ts::lookupStageTargetDays(env, stage, prioritySlug?)`:

1. `assr_priority_stage_targets` row for the case's priority + new stage
2. `assr_stage_targets` from the active `assr_lead_time_profiles` row
3. Hardcoded `DEFAULT_STAGE_TARGET_DAYS` map

Profile lookup never fires in practice because the mig 082 seed
populates every priority × stage cell. It stays as a belt-and-braces
fallback if an admin blanks a cell out.

### `createAssrCase` + `transitionStage` rewired

- `CreateAssrInput` gained `priority?: string | null` (defaults to
  `'normal'` when omitted)
- `slaHours` + `deadline_at` derive from the chosen priority
- INSERT now includes `priority` (was relying on the column default)
- `transitionStage` reads `c.priority` and passes the slug into
  `lookupStageTargetDays`

Snapshot semantics: `stage_target_days` is stamped at stage entry, so
editing a priority's targets only affects FUTURE stages of existing
cases. New cases pick up the new targets immediately.

### Lead Time Portal rewritten (frontend)

`pages/ServiceLeadTimePortal.tsx` collapsed from 895 LOC to ~244 LOC.
The legacy Normal / Peak profile editor, schedule queue, activation
history, and amendment log were stripped from the UI. The only thing
on the page now is the priorities × stages matrix:

- Rows = priorities (from `assr_priorities WHERE active = 1`)
- Columns = the 8 non-completed stages (full labels, not abbreviations)
- Cell = inline `<input type=\"number\" step=\"0.5\">` — blur or Enter
  commits, Escape reverts. Blank cell = fall back to profile.
- Trailing column shows the e2e sum per priority

Backend endpoints under `/api/assr/portal/`:

| Method | Path | Perm |
|---|---|---|
| GET | `/priority-targets` | `service_cases.read` |
| PATCH | `/priority-targets` | `service_cases.manage` |

PATCH is an upsert keyed on `(priority_id, stage)`. No audit log
because `assr_lead_time_amendments.profile_id` is NOT NULL — a
priority-target audit would need its own table; deferred until needed.

### Intake form

`CreateCaseForm` now has a Priority dropdown alongside Issue Category.
Defaults to Normal. The chosen priority is passed to `POST /api/assr`
which threads it through to `createAssrCase`.

### Lead Time pill on detail header

New `LeadTimePill` in the case-detail header flex row, next to the
priority dot. Shows `Lead Time: 2.0d · Urgent`. Tone matches
`ServiceProgressTracker`'s elapsed/target ratio (< 0.5 green, 0.5–1.0
amber, > 1.0 red). Hidden on `completed` cases and on legacy rows
without `stage_target_days`. Native tooltip explains the snapshot
semantics.

---

## Case-detail UX (2026-05-21)

A cluster of polish edits to the case-detail page, all in
`pages/ServiceCases.tsx`:

### Layout reorder

```
Issue → Attachments → Verification → Resolution → …
```

Attachments moved up under Issue so intake evidence sits next to the
complaint that prompted it.

### Editable complaint

`complaint_issue` is no longer a read-only `FieldRow`. Now an
`InlineEdit textarea` on the Issue card. The backend `patchAssrCase`
SELECTs the prior value before the UPDATE, diffs it, and appends a
`complaint_edited` row to `assr_activity` via `logActivity` with
`category='customer'` when the value actually changed.

### Sign-off attachment slot

Quality Review card relabels its `ncr_category` field from \"Issue
Category\" to \"Issue Cause\" (storage column unchanged for Pareto
continuity), and gains a `SignOffAttachmentSlot` component. Uses the
existing `PUT /api/assr/:id/attachments?category=sign_off` endpoint
— backend accepts the new category string without change. The
attachment list is filtered client-side by `category === 'sign_off'`.

`AssrAttachment.category` union widened to include `\"sign_off\"`.

### Logistics row inline editor

`LogisticsRow` component replaces the per-row read-only block. Each
row toggles into an inline grid editor for date / time / assigned /
status / remark. Save calls the existing
`PATCH /api/assr/:id/logistics/:logId` endpoint (already accepted all
five fields, just had no UI).

### Stage auto-advance modal (rows 1, 3-7)

`useStageAutoAdvance` hook watches a per-stage completion predicate
and pops a confirm modal on the false-to-true transition. Calls the
existing `POST /api/assr/:id/transition`; manual override still works.
Row 2 (Under Verification → Pending Solution) is intentionally
not in this hook — `VerificationCard` owns it because the predicate
is an acceptance decision plus side-paths, not a field-fill.

Per-stage predicates:

| Stage                                             | Predicate                                                            |
| ------------------------------------------------- | -------------------------------------------------------------------- |
| `pending_review` → `under_verification`           | `complaint_issue` + `issue_category` + `priority` all set            |
| `pending_solution` → `pending_inspection`         | `resolution_method` + `po_no` + `action_remark` all set              |
| `pending_inspection` → `pending_item_pickup`      | `supplier_pickup_at` set                                             |
| `pending_item_pickup` → `pending_item_ready`      | `items_ready_at` set                                                 |
| `pending_item_ready` → `pending_delivery_service` | any active logistics row has `scheduled_date`                        |
| `pending_delivery_service` → `completed`          | any active logistics row is `type='delivery' AND status='completed'` |

A `useRef` baselines the predicate on first sighting of `(case.id, case.stage)`
so the modal doesn't pop on initial mount of an already-ready case.

### List dashboard removed

The 4-card `DashboardGrid` (Pending Review / SLA Breached / Completed
/ Aging) and the 2-panel `DashboardPanels` (By Location / By Category)
were removed from `/assr?view=cases`. Quality Metrics
([[#v3.1 — Quality Metrics dashboard expansion]]) is now the single
source for those breakdowns. Dropped `/api/assr/summary` from the list
view's `useQuery` graph — one fewer round-trip per page load.

### Hide Completed toggle

New `useLocalStorage<boolean>(\"assr:hideCompleted\", false)` in the
filter row. Adds `?exclude_stage=completed` to both the list query and
the CSV export when active. Disabled (grayed with tooltip) when the
user picks the Completed stage pill so the two filters can't fight.

Backend: `ListAssrFilters` gained `exclude_stage?: string` (comma-
separated). `listAssrCases` and `exportAssrCases` both honor it via
`c.stage != ?` (single) or `c.stage NOT IN (…)` (multi).

---

## `customer-history` column name fix

`GET /api/assr/:id/customer-history` was SELECTing a non-existent
`customer_phone` column — the schema column is just `phone`. The route
500'd on every case detail open. Swapped both the SELECT and the
WHERE clauses to `phone`.

---

## Auth middleware `userId` alias (2026-05-21)

ASSR routes (`routes/assr.ts` + `routes/assrPortal.ts`) read
`c.get(\"userId\")` in 15+ callsites for audit columns (`created_by`,
`verified_by`, etc.). The `auth` middleware was only setting
`c.set(\"user\", user)` — the userId reads were undefined and the
`?? 0` fallback wrote `0`, which on the new `verified_by` FK column
(mig 081) triggered `FOREIGN KEY constraint failed`.

Fix: `middleware/auth.ts` now also calls `c.set(\"userId\", user.id)`
after the user load, and the Hono `ContextVariableMap` gains a
`userId: number | null` entry so the typed reads work. Same line
added in the service-token branch using `(SERVICE_USER as any).id`.

Retroactively fixes audit stamps on `notes` create, attachment
archive, alert ack/snooze/override, logistics archive, and stage
transitions — all previously written with `user_id = 0`.


---

## Stage milestone documents (2026-05-25)

Paper-trail attachments at every stage handoff per the TODO. The
five auto-advance conditions already lived in
`useStageAutoAdvance` (shipped 2026-05-21); what was missing was a
**document slot** at each milestone.

### Four new attachment categories

`AssrAttachment.category` in [frontend/src/types.ts](frontend/src/types.ts)
widened from 5 values to 9 — added:

| Category | Where it lives | What it captures |
|---|---|---|
| `inspection_report` | new Inspection card | QA findings at `pending_inspection` |
| `pickup_form` | under "Supplier Pickup Date" in Resolution | consignment / pickup form when supplier collects |
| `ready_doc` | under "Items Ready Date" in Resolution | supplier work-completion form when item returns |
| `delivery_pod` | on every delivery-type `LogisticsRow` | signed proof-of-delivery |

No backend or migration changes — the existing
`PUT /api/assr/:id/attachments?category=…` endpoint accepts any
category string.

### `MilestoneAttachmentSlot` — generalised slot helper

`SignOffAttachmentSlot` from the morning of 2026-05-21 became the
specific case of a parameterised `MilestoneAttachmentSlot`. New
props: `{ caseId, category, label, emptyLabel?, uploadLabel?,
attachments, archived, detail, dialog, toast, compact? }`. The
existing sign-off call site keeps working via a thin wrapper that
passes `category="sign_off"`.

The `compact` prop is for inline placement under a date field —
drops the uppercase header label and the dashed empty-state block
because the surrounding context already explains the slot.

### Inspection card surfaces `inspection_result`

`inspection_result` (`pass` / `fail` / `na`) was added to
`assr_cases` in mig 074 but never rendered. New
`<InspectionCard>` between Verification and Resolution exposes
the dropdown plus the report upload slot. Hides on early-stage
cases — appears once the case reaches `pending_inspection` or
later, or if a result / report is already on file.

### Print integration is automatic

Office print already lists every attachment category in its
"Additional Attachments" block; supplier print surfaces images
via its photo grid. Customer print already filters on
`visible_to_customer` so these internal documents stay hidden.
No print-route changes needed.


---

## Timeline redesign (2026-06-05)

The Activity PanelSection on `ServiceCases.tsx` became a Timeline
card matching the boss's reference design:

- **Header**: Clock icon + `TIMELINE` label + green "+ Add Note"
  button on the right.
- **Add-note form** is hidden behind the header button. Opens as an
  inline panel with category select (`Purchasing (internal)` /
  `Customer-visible`), textarea, and `Cancel / Post note` pair.
  Cmd/Ctrl+Enter submits. Closes after a successful post.
- **Filter pills** (All / Purchasing / Customer / System, from mig
  064) move directly under the form.
- **Rows** anchor to a small ring marker on a vertical guide line
  (`absolute left-[7px]` rail + `-left-5` markers). Markers tint
  accent when `source === 'customer'`, red on `action === 'escalated'`,
  border-grey otherwise.
- Row content reads top-to-bottom: date in muted text → bold title
  (e.g. "Status changed to Pending Item Pickup") → `by {user}` with
  optional category pill → body text below.

### Note rows skip the bold title

For `action === 'note'` and `action === 'customer_comment'` the
title is intentionally `null` — the CATEGORY pill on the `by` line
already conveys whether it's a purchasing or customer-visible note.
The note body absorbs the headline role with stronger styling
(`text-[12.5px] text-ink` vs `text-[12px] text-ink-secondary` for
rows that also have a title). All other action types keep their
bold title.

### Author resolution

| Source | Author label |
|---|---|
| `source === 'customer'` | `customer_name_display` → `customer_email` → "Customer" |
| Anything else | `user_name` → "System" |

The "by Customer" line + the accent-coloured ring marker carry the
visual cue that used to come from the bold "Comment from customer"
title.

---

## Customer notes flow through to portal (2026-06-05)

Staff posts a customer-facing note via the existing
`POST /api/assr/:id/notes` with `category='customer'`. The row lands
in `assr_activity` as `{action: 'note', category: 'customer',
source: null}` — written by `logActivity` in
[backend/src/services/assr.ts](backend/src/services/assr.ts).

### Portal filter was incomplete (fixed)

[`backend/src/routes/portal.ts`](backend/src/routes/portal.ts) GET
`/api/portal/case` previously only surfaced `source === 'customer'`,
`stage_change`, `created`, and `survey_submitted` rows. Staff
customer-category notes were silently filtered out. The query now
also SELECTs `category`, and the filter adds:

```ts
if (a.action === "note" && a.category === "customer") return true;
```

Rendered with label **"Note from Houzs"** + the body text. Internal
(`category='purchasing'`) notes stay hidden — the boss-facing
visibility model is unchanged for those.

---

## Timeline timestamps use APP_TZ (2026-06-05)

[`PortalCaseDetail.tsx`](frontend/src/portal/pages/PortalCaseDetail.tsx)
had its own `fmtTs` helper using `d.getHours()` (browser local time)
and parsing bare SQLite timestamps as local — both wrong. The local
helper was deleted; calls now use the shared
[`formatDateTime`](frontend/src/lib/utils.ts) which parses SQLite
strings as UTC and renders in `Asia/Kuala_Lumpur`.

Same naive-slice pattern (`.slice(0, 16).replace("T", " ")`) was
swept from the staff side too:

| File | Spot |
|---|---|
| [ServiceCases.tsx](frontend/src/pages/ServiceCases.tsx) | activity timeline, archived banner, deadline tooltip, approved_at, stage_entered_at |
| [SalesTeamDetail.tsx](frontend/src/pages/SalesTeamDetail.tsx) | activity log |
| [Projects.tsx](frontend/src/pages/Projects.tsx) | stock-transfer row |
| [Overdue.tsx](frontend/src/pages/Overdue.tsx) | pull history |

All routed through `formatDateTime` (or `formatTimestamp` where
seconds matter). See [[Architecture#GMT+8 timezone — global sweep (2026-06-05)]].
