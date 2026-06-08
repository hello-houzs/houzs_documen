---
tags:
  - houzs
  - module
  - projects
updated: 2026-06-08
---

# Projects

> [!summary]
> The biggest module in the system. Tracks event/install projects from sale through to delivery: scheduling, finance, checklist, group chat, brand, event type, venue, and PIC. Every other module either feeds into Projects or pulls reports out of it.

## Surface map

| Surface         | Lives in                                  | Notes                                              |
| --------------- | ----------------------------------------- | -------------------------------------------------- |
| Listing         | `frontend/src/pages/Projects.tsx`         | Filters in URL, paginated server-side              |
| Calendar        | same file                                 | Per-cell flat grid + per-week lane-packing         |
| Detail          | same file                                 | Two-column: chat top-right, collapsible details    |
| Maintenance     | `pages/ProjectMaintenance.tsx`            | See [[Project Maintenance]]                        |
| Backend         | `backend/src/routes/projects.ts`          | List + calendar + brands + event-types + activity  |

> [!warning] Refactor candidate
> `Projects.tsx` is ~5k LOC. The plan is to split into `ProjectsList.tsx`, `ProjectDetail.tsx`, `ProjectCalendar.tsx`, and a few sub-panels. See [[Roadmap]].

## Calendar — how the bars work

The calendar is a flat 42-cell grid (6 weeks × 7 days). Multi-day projects render as **per-cell** bars with a `-7px` negative margin that visually bridges the gap to the next cell, so a 3-day project looks like one continuous pill.

Lane-packing is greedy and **per-week**: each Sunday-anchored row computes its own lane assignments, so a 10-day project gets a fresh lane on the second week if the first week's lane is taken. Earlier attempt at a single global lane assignment was rejected — see [[Decisions#Calendar bridging]].

## Chat

Top-right of the detail layout, above a `CollapsibleDetails` block. WhatsApp-style:

- **Mine** → right, accent bubble
- **Others** → left, surface bubble
- **System** → centred, muted
- Adjacent messages from the same author within 5 minutes group (no avatar repeat)
- Polls every 3 s; pause when tab hidden
- "N new ↓" chip appears when scrolled up and new messages arrive
- Marks read on mount via `POST /projects/:id/read`

See [[Notifications & Chat]] for the broader pattern.

## Brands and event types

Both are admin-editable from [[Project Maintenance]]:

- `project_brands` — full table rebuild in migration 044 to drop the old CHECK constraint
- `project_event_types` — added in same wave

The project form pulls dropdown options from these tables on load. No code changes needed when sales adds a new brand.

## ACL behaviour

The list endpoint applies the [[PIC Scoping]] filter via `COALESCE(p.pic_id, p.created_by) IN (...)`. Detail endpoint:

- 404s if a scoped user requests a project they can't see
- Returns `_access: { level, is_pic, scoped }` on success
- Sales rep with `level = "limited"` sees the chat, checklist, and basic metadata but not finance lines

## Activity polling

`GET /projects/:id/activity?since=ISO_TIMESTAMP` returns chat + system events newer than the cursor. The chat component owns the cursor; the bell aggregates across all projects via `/api/notifications`.

## Field changes recently shipped

- ❌ `state` removed everywhere — venue already carries it
- ✅ `pic_id` added; `COALESCE(pic_id, created_by)` keeps legacy rows working
- ✅ `brand_id` references `project_brands` (was a CHECK enum)
- ✅ `event_type_id` references `project_event_types`

## See also

- [[PIC Scoping]] · [[Project Maintenance]] · [[Notifications & Chat]] · [[EM Tracking]]


---

## Concrete reference

### Endpoint inventory (74 handlers in `routes/projects.ts`)

Grouped by surface:

**Brands & event types (lookups)**
- `GET /event-types` · `POST /event-types` · `PATCH /event-types/:id` · `DELETE /event-types/:id`
- `GET /brands` · `POST /brands` · `PATCH /brands/:id` · `DELETE /brands/:id`

**Projects core**
- `GET /summary` — dashboard counters
- `GET /` — list, paginated, filtered
- `GET /:id` — detail, returns `_access` envelope
- `POST /` · `PATCH /:id` · `POST /:id/notes`
- `POST /:id/archive` · `POST /:id/unarchive`

**Activity (chat backbone)**
- `GET /:id/activity?since=...` — chat poll
- `POST /:id/read` — read receipt upsert (writes to `project_reads`)

**Lookups**
- `GET /states` · `GET /payment-statuses`
- `GET /organizers` · `POST /organizers` · `DELETE /organizers/:id`
- `GET /venues` · `POST /venues` · `PATCH /venues/:id` · `DELETE /venues/:id`

**Checklist templates**
- `GET /checklist-templates`
- `GET /:id/checklist` · `POST /:id/checklist` · `PATCH /:id/checklist/:itemId` · `DELETE /:id/checklist/:itemId` · `PUT /:id/checklist/reorder`

**Finance**
- `PATCH /:id/finance` (header)
- `GET /finance/categories` · `GET /finance/by-project` · `GET /finance/lines`
- `POST /:id/finance/lines` · `PATCH /finance/lines/:lineId` · `DELETE /finance/lines/:lineId`
- `PUT /:id/finance/upload` · `POST /:id/finance/resync`

**Payment**
- `POST /:id/payment` · `PUT /:id/payment/proof`

**Stock transfers**
- `POST /:id/stock-transfers` · `PUT /:id/stock-transfers/upload`
- `POST /stock-transfers/:tid/confirm` · `POST /stock-transfers/:tid/unconfirm` · `DELETE /stock-transfers/:tid`

**Analytics**
- `GET /analytics/profitability`

### Project status enum (still DB-enforced)

```sql
stage IN ('draft','planning','build','live','teardown','closed','cancelled')
```

7 stages. Calendar colour map and the action menu both key off this.

### `/:id/read` — actual SQL

```sql
INSERT INTO project_reads (user_id, project_id, last_read_at)
VALUES (?, ?, datetime('now'))
ON CONFLICT(user_id, project_id)
DO UPDATE SET last_read_at = datetime('now');
```

Atomic upsert. The chat component fires this on mount and on user-driven scroll-to-bottom; the bell relies on the `project_reads` table to compute `unread_by_project` (see [[Notifications & Chat]]).

### Activity poll endpoint

```
GET /:id/activity?since=2026-04-27T08:00:00Z
```

Returns activity rows newer than `since`, ordered ascending so the chat can append. Cursor is the last seen `created_at` — see `frontend/src/pages/Projects.tsx::ProjectChat`.

### Brand seed values (with hex)

From `044_brand_config.sql`:

| Brand           | Hex      | Sort |
| --------------- | -------- | :--: |
| AKEMI           | `#10b981` |  10  |
| ZANOTTI         | `#3b82f6` |  20  |
| DUNLOPILLO      | `#8b5cf6` |  30  |
| ERGOTEX         | `#f59e0b` |  40  |
| MY SOFA FACTORY | `#ec4899` |  50  |
| AKEMI C&C       | `#06b6d4` |  60  |

These were the six values formerly hard-coded in the CHECK constraint.

### Detail response `_access` envelope

```json
{
  "data": { /* project columns */ },
  "_access": {
    "level": "full" | "limited",
    "is_pic": true | false,
    "scoped": true | false
  }
}
```

The frontend reads `_access` once and gates whole panels (finance, payment proof, stock transfers) on `level === "full"`.


---

## Calendar — continuous span bars (revised)

> [!summary]
> The per-cell pill + `-7px` bridging margins approach was replaced with **per-week absolutely-positioned bars**. Each multi-day project now renders as a single labelled pill spanning its days, with the project name visible. Wraps at week boundaries via clipLeft / clipRight chevrons.

### Mechanic

- The 42-cell grid is restructured into 6 week-row grids (`relative grid grid-cols-7`).
- Per-week lane-packing produces `WeekSeg[]` with `startCol`, `endCol`, `lane`, `clipLeft`, `clipRight`.
- Each row gets an absolute overlay positioned at `top: BAR_TOP_OFFSET`, with one `<button>` per segment: `left: ${startCol/7*100}%`, `width: ${span/7*100}%`, `top: lane * LANE_TOTAL`.
- `MAX_LANES = 3` (was 2 with the per-cell approach); overflow falls into the existing "+N more" indicator.
- Cells reserve `MAX_LANES * LANE_TOTAL` vertical space for the overlay so day numbers / holidays / task chips stay below the bars.

This supersedes the [[Decisions#Calendar bridging]] entry — see [[Decisions#Calendar bars — full revert to span layout]] for the new ADR.

---

## In-project Sales section (added)

> [!summary]
> The standalone `/sales` page used to be a top-level sidebar item. The rep-facing Sales log now lives **inside each project's detail page** instead — reps draft sales for the exhibition they're working on, with the project_id hard-locked.

### Surface

- Rendered as `ProjectSalesEntriesSection` between `SalesReportsSection` and the checklist.
- Fetches `/api/sales/entries?project_id=<id>` for the scoped list.
- Inline summary tiles: total, drafts, submitted, pushed.
- Status filter (All/Draft/Submitted/Pushed/Void).
- "+ New Sale" opens the existing `EntryPanel` from `pages/Sales.tsx` with `lockedProjectId` set so the project picker becomes a read-only label.

### What stayed

- The `/sales` route still resolves (managers may bookmark it for the global view) — just hidden from the sidebar.
- `EntryPanel`, `SalesEntry`, `EntryStatus`, `STATUS_BADGE` are now exported from `pages/Sales.tsx` so the in-project section reuses them.

See [[Sales]] for the broader module-level changes.

---

## Logistics Schedule phase chip (added)

> [!summary]
> The `LogisticsScheduleSection` on the project detail page now shows a brass chip per phase (Setup / Dismantle) reflecting whichever logistics surface the phase maps to today: a real linked Trip → `/trips/:id`; or a project-configured date → `/logistics?tab=events`; or "Not scheduled" if neither.

### `PhaseHeader` decision tree

| State                                                | Chip rendered                                                  |
| ---------------------------------------------------- | -------------------------------------------------------------- |
| Real Trip linked (matched on `trip_type` lower-cased)| `Truck` icon · trip code · status · external-link, → `/trips/:id` |
| `setup_start_at` / `dismantle_start_at` set          | `Calendar` icon · DD/MM/YYYY · driver name, → `/logistics?tab=events` |
| Neither                                              | Muted "Not scheduled" hint                                     |

Driver name is resolved from the already-loaded `drivers` list (the existing select needs it anyway), so no extra fetch.

The Logistics page's Events tab merges these synthetic events from project setup/dismantle config — see [[Logistics & Fleet#Project-derived events (added)]].

---

## Updated file size

`frontend/src/pages/Projects.tsx` — **6,303 LOC** (was 6,230 at the last sync). The `ProjectChat` component (~370 LOC) was extracted to `components/ProjectChat.tsx`, but in-project Sales section + calendar refactor + PhaseHeader / Trip CRUD touch points netted slight growth. Split is still on the [[Roadmap]].


---

## Tasklist redesign (mig 050) — sections, attachments, Gantt

> [!summary]
> The flat "Checklist" became a sectioned "Tasklist" in May. Tasks group under user-defined stages (Pre-event / Setup / Live / Teardown / etc.), each task carries its own attachments, and a per-project Gantt view plots task milestones across the project's calendar window. Templates were extended in lockstep so admins configure once and the structure flows through to every new project.

### Schema (mig 050)

```sql
CREATE TABLE project_checklist_sections (
  id          INTEGER PRIMARY KEY AUTOINCREMENT,
  project_id  INTEGER NOT NULL,
  name        TEXT NOT NULL,
  sort_order  INTEGER NOT NULL DEFAULT 0,
  created_at  TEXT DEFAULT (datetime('now')),
  FOREIGN KEY (project_id) REFERENCES projects(id) ON DELETE CASCADE
);

CREATE TABLE project_checklist_template_sections (
  id          INTEGER PRIMARY KEY AUTOINCREMENT,
  template_id INTEGER NOT NULL,
  name        TEXT NOT NULL,
  sort_order  INTEGER NOT NULL DEFAULT 0,
  ...
);

ALTER TABLE project_checklist
  ADD COLUMN section_id INTEGER REFERENCES project_checklist_sections(id) ON DELETE SET NULL;

ALTER TABLE project_checklist_template_items
  ADD COLUMN section_id INTEGER REFERENCES project_checklist_template_sections(id) ON DELETE SET NULL;

ALTER TABLE project_checklist_template_items
  ADD COLUMN requires_review INTEGER NOT NULL DEFAULT 0;

CREATE TABLE project_checklist_attachments (
  id            INTEGER PRIMARY KEY AUTOINCREMENT,
  item_id       INTEGER NOT NULL,
  r2_key        TEXT NOT NULL,
  file_name     TEXT NOT NULL,
  content_type  TEXT,
  size_bytes    INTEGER,
  uploaded_by   INTEGER,
  uploaded_at   TEXT DEFAULT (datetime('now')),
  archived_at   TEXT,
  FOREIGN KEY (item_id) REFERENCES project_checklist(id) ON DELETE CASCADE
);
```

### Template clone semantics

`instantiateChecklistFromEventType` in `services/projects.ts`:
1. Clones template sections → per-project sections (keeping a map of old_id → new_id).
2. When inserting items, translates `template_item.section_id` to the new project section_id.
3. `requires_review = 1` translates to `required_perm = 'projects.approve'` on the cloned task — hooks the existing review pipeline (mig 024) without a new permission.

### Stage progress chip row

The percentage progress bar at the top of project detail was replaced by `<StageProgressRow>`. Renders one pill per section in `sort_order`:
- Solid green + check when every non-NA task done
- Brass with `done/total` count when in progress
- Muted outline when nothing started

`section_progress` is computed server-side in `getProjectDetail` and returned alongside `sections` and `checklist`.

### Per-task attachments

Each task row's metadata strip carries `<TaskAttachmentChip>` per attachment:
- For `image/*` content types: 28 px thumbnail fetched as a blob via `api.fetchBlobUrl` (the auth-protected R2 endpoint can't be hit by `<img src>` directly because it requires a Bearer header).
- For other types: `FileText` glyph in a muted square.
- Filename + size, click-to-download.
- `<RowActionsMenu>` ellipsis with **Download** + **Remove** (gated on `projects.write`).

The project-level **Attachments** PanelSection was removed from the UI. The `project_attachments` table stays populated for legacy data; nothing surfaces it.

### Section reorder controls

Both the per-project tasklist and the template editor expose ▲/▼ arrows on each section header. Persists via:
- `PUT /api/projects/:id/sections/reorder { ids: [...] }` for project sections
- `PUT /api/projects/checklist-templates/:id/sections/reorder { ids: [...] }` for template sections

`sort_order` is renumbered in steps of 10 so future inserts can land between two existing rows without another full renumber.

### Section drag-and-drop in template editor

The template editor groups items by section. Each section block is a drop zone — drag a row's handle and drop it on a different section's block to move the item. Cross-section row-on-row drop also works (the dragged row inherits the target's section). Replaces the per-row section dropdown that was visually noisy.

### Per-project Gantt view

`<ProjectGantt>` (`components/ProjectGantt.tsx`, ~330 LOC). Toggle in the Tasklist panel header — `?tasklist_view=gantt` URL param so a Gantt link is shareable. Same data, different lens:

- **Vertical**: one swim lane per section in `sort_order` + an "Uncategorised" lane.
- **Horizontal**: Monday-anchored calendar weeks between `project.start_date` and `project.end_date`, padded ±1 week. Off-plan columns get a muted background.
- **Per task**: a 20 px diamond positioned by `due_date`. Status colours: brass-outlined hollow (pending), filled `err` with pulse (overdue), green-filled with check (done), muted (na), amber (blocked).
- **Gated tasks** carry a small lock badge.
- **Today marker**: dotted brass vertical line.
- **Lane tint**: brass when partial, green when section complete.
- **Holiday bands**: shared `getHolidaysOn` from `lib/holidays.ts` (same hook PnlCalendar uses).
- **Click a diamond** → flips to List view, scrolls the matching task into center, 1.5 s brass highlight pulse via `data-task-id` selector.

Phase B (planned May 2026): per-task `start_date` so tasks render as bars instead of milestones, drag-to-reschedule.

### New endpoints

| Endpoint                                                        | Purpose                                              |
| --------------------------------------------------------------- | ---------------------------------------------------- |
| `POST /api/projects/:id/sections`                               | Create section                                       |
| `PATCH /api/projects/sections/:sectionId`                       | Rename / reorder by sort_order                       |
| `DELETE /api/projects/sections/:sectionId`                      | Delete (tasks fall back to Uncategorised)            |
| `PUT /api/projects/:id/sections/reorder`                        | Bulk reorder, renumbers in steps of 10               |
| `POST /api/projects/checklist-templates/:id/sections`            | Template section CRUD (3 endpoints — POST/PATCH/DELETE) |
| `PUT /api/projects/checklist-templates/:id/sections/reorder`    | Template section bulk reorder                        |
| `PUT /api/projects/checklist/:itemId/attachments`               | Binary upload (R2-backed)                            |
| `DELETE /api/projects/checklist/attachments/:attId`             | Soft archive                                         |

Existing `POST /:id/checklist` and `PATCH /checklist/:itemId` accept the new `section_id` field. Template item POST/PATCH accept `section_id` + `requires_review`.

### Project Details collapse removed

The `<CollapsibleDetails>` wrapper around Basics / Venue / Booth / External Links / Add to Calendar in the right aside was deleted. Those PanelSections now render directly with no parent expansion arrow.

See [[Decisions#Tasklist redesign (mig 050)]] for the rationale.


---

## Stage flow simplified (mig 053)

> [!summary]
> The stage enum collapsed from 7 values to 5. `planning` + `build` merged into `setup`. `teardown` renamed to `dismantle` (matches the existing `dismantle_*` columns and trip type). `closed` renamed to `completed`. `cancelled` was rare, folded into `completed` for now.

### Current CHECK constraint (replaces the prior 7-value version)

```sql
stage IN ('draft','setup','live','dismantle','completed')
```

### Remap performed by the migration

| Old stage   | New stage   |
| ----------- | ----------- |
| `planning`  | `setup`     |
| `build`     | `setup`     |
| `teardown`  | `dismantle` |
| `closed`    | `completed` |
| `cancelled` | `completed` |
| `draft`, `live` | unchanged |

Same full-table rebuild dance as `044_brand_config.sql`. Self-heal step at the top: drops a residual `projects_rebuild` table left behind by `044` re-running on a DB that already holds new stage values.

See [[Decisions#Project stage flow collapsed 7 → 5 (mig 053)]] for rationale.

---

## Tasklist auto-shift on `start_date` change (mig 054)

> [!summary]
> Each task on `project_checklist` carries a `due_offset_days` column. Whenever the project's `start_date` moves, every task's `due_date` is re-derived as `start_date + due_offset_days`. The offset itself is persisted (not recomputed from current dates), so the schedule stays in lockstep with the template policy even across multiple reschedules.

### Schema (mig 054)

```sql
ALTER TABLE project_checklist ADD COLUMN due_offset_days INTEGER;

UPDATE project_checklist
   SET due_offset_days = CAST(
         julianday(due_date) -
         julianday((SELECT start_date FROM projects WHERE id = project_checklist.project_id))
         AS INTEGER
       )
 WHERE due_date IS NOT NULL
   AND (SELECT start_date FROM projects WHERE id = project_checklist.project_id) IS NOT NULL;
```

Backfill leaves `due_offset_days` NULL for tasks that never had a `due_date` or whose project never had a `start_date` — both legitimate states the recompute path skips.

### Where the offset comes from

- **Template clone** (`instantiateChecklistFromEventType`): copies `project_checklist_template_items.due_offset_days` straight onto the cloned project task.
- **Manual create** (`addChecklistItem`): if the user picks a `due_date`, the offset is computed at write time as `due_date - project.start_date`.
- **Manual edit** (`patchChecklistItem`): same — when `due_date` is patched, `due_offset_days` is re-derived against the project's current `start_date`.

### Recompute path (`redateChecklistFromOffsets`)

Called by `patchProject` whenever `start_date` changes:

```ts
UPDATE project_checklist
   SET due_date = date(?, '+' || due_offset_days || ' days')
 WHERE project_id = ?
   AND due_offset_days IS NOT NULL
```

`patchProject` returns `{ ok, shifted_tasks, delta_days }` so the UI can toast how many tasks moved.

### Date-range validation

`patchProject` also rejects (400) when `end_date < start_date`. Single guard that prevents the date dropdown from putting a project into a self-contradictory window.

### Sort by due date (URL-backed)

The Tasklist panel's sort toggle reads `?tasklist_sort=due` (default = section + sequence). URL-as-state, same convention as `?tasklist_view=gantt`. Useful for the "what's overdue across all sections" view without flattening the section grouping.

See [[Decisions#Tasklist auto-shift via per-task `due_offset_days` (mig 054)]] for the why-this-not-delta-shift reasoning.


---

## Canonical project name (mig 071)

> [!summary]
> The boss locked in a canonical name format for projects so a `git blame`-style scan of `/projects` lists the state, brand, organizer, and venue at a glance. Mig 071 backfilled every non-archived row to match; `createProject` now auto-derives when no name is supplied.

### Format

```
{state} [{brand}] {organizer | SOLO} @ {venue}
```

Examples:

- `JOHOR [AKEMI] KAI HAO (KL CHEN) @ PARADIGM MALL`
- `SABAH [AKEMI] SOLO @ SURIA SABAH`   ← organizer NULL → literal `SOLO`
- `KL [MY SOFA] HOMELOVE @ PAVILION BUKIT JALIL`

### Helper (`services/projects.ts`)

```ts
export function deriveProjectName(input: {
  state?: string | null;
  brand?: string | null;
  organizer?: string | null;
  venue?: string | null;
}): string {
  const state = (input.state || "").trim() || "—";
  const brand = (input.brand || "").trim() || "—";
  const organizer = (input.organizer || "").trim() || "SOLO";
  const venue = (input.venue || "").trim() || "—";
  return `${state} [${brand}] ${organizer} @ ${venue}`;
}
```

`createProject` now does `const name = input.name?.trim() || deriveProjectName(...)`. Backward compatible — callers that pass an explicit name keep that name.

### Backfill SQL (mig 071)

```sql
UPDATE projects
   SET name = printf(
         '%s [%s] %s @ %s',
         COALESCE(NULLIF(TRIM(state),     ''), '—'),
         COALESCE(NULLIF(TRIM(brand),     ''), '—'),
         COALESCE(NULLIF(TRIM(organizer), ''), 'SOLO'),
         COALESCE(NULLIF(TRIM(venue),     ''), '—')
       ),
       updated_at = datetime('now')
 WHERE archived_at IS NULL;
```

Idempotent — re-running produces the same string per row. Archived rows are skipped so historical references aren't disturbed. 343 rows rewritten when applied.

`backend/scripts/seed-projects.mjs::buildName()` was rewritten to produce the same format so re-seeds converge.

---

## Cost-rate engine (mig 063)

> [!summary]
> Per-brand rate card driving auto-generated cost lines (transport / merchandise / commission). Edited via Project Maintenance → Cost Rates by anyone with `projects.manage`. Recompute is idempotent — the engine purges and rewrites every row tagged with `auto_source` whenever a rate changes or a project finance line moves.

### Schema (mig 063)

```sql
CREATE TABLE project_cost_rates (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  brand TEXT NOT NULL UNIQUE,
  transport_rate REAL,          -- per-project flat
  merchandise_rate REAL,        -- % of total_sales
  commission_rate REAL,         -- % of total_sales
  -- Boost tiers (e.g. >= 50k revenue boosts the commission %)
  boost_tier_threshold REAL,
  boost_tier_rate REAL,
  active INTEGER NOT NULL DEFAULT 1,
  created_at TEXT DEFAULT (datetime('now'))
);

ALTER TABLE project_finance_lines ADD COLUMN auto_source TEXT;  -- 'transport'|'merchandise'|'commission'
```

### `recomputeAutoCostLines(env, projectId)` (`services/projectCostRates.ts`)

1. Purge: `DELETE FROM project_finance_lines WHERE project_id = ? AND auto_source IS NOT NULL`.
2. Read brand rate card.
3. Compute three cost lines (transport flat, merchandise %, commission % with boost-tier check against `total_sales`).
4. Insert with `auto_source` set.
5. `syncFinanceRollup` then sums everything.

Called inline from `PUT /cost-rates/:brand` for every active project on that brand. Synchronous, fast path — D1 latency is low for the small cohorts the boss runs (<50 active projects per brand).

### UI

Project Maintenance grows a **Cost Rates** card using the shared [[Project Maintenance|LookupManager]] component with an `extra` numeric column.

Project finance lines with `auto_source != NULL` show a "auto" pill in the UI and lock edit + delete — the recompute service is the only writer. Manual cost lines are unchanged.

---

## Audit-log gaps closed (2026-05-12)

The May 2026 PMS production-readiness audit (see [[Roadmap]]) flagged two endpoints that didn't write to `project_activity`. Both now do.

### `POST /:id/payment`

```ts
const prior = await c.env.DB.prepare(
  `SELECT payment_status FROM projects WHERE id = ?`
).bind(id).first<{ payment_status: string | null }>();

await setPaymentStatus(c.env, id, body.status, …);

await logProjectActivity(
  c.env, id, "payment_status",
  prior?.payment_status ?? null,
  body.status,
  body.notes ?? null,
  user?.id,
);
```

The catch also now `console.error`s the swallowed exception so the wrangler-logs trace survives the generic 400.

### Stock-transfer confirm / unconfirm

Both `POST /stock-transfers/:tid/confirm` and `/unconfirm` resolve `project_id` + `direction` from `project_stock_transfers` **before** mutating, so the activity entry survives even if the transfer row is later deleted. Action keys: `stock_transfer_confirmed` / `stock_transfer_unconfirmed`.

### Swallowed rollup error surfaced

`bumpProjectFinance` in `routes/sales.ts` (called after every sales-entry mutation) used to `try { syncFinanceRollup } catch {}` silently. Now `console.error("[bumpProjectFinance]", projectId, e)` so a corrupt `project_finance.total_sales` doesn't hide. Still doesn't re-throw — the rollup is best-effort and shouldn't 500 a "save sale" click.

---

## Missing audit indexes (mig 072)

> [!summary]
> The audit flagged two index gaps that serve queries via full scans today. Mig 072 adds the composites.

```sql
CREATE INDEX IF NOT EXISTS idx_project_activity_project_created
  ON project_activity(project_id, created_at);

CREATE INDEX IF NOT EXISTS idx_project_checklist_project_due
  ON project_checklist(project_id, due_date);
```

- **`project_activity(project_id, created_at)`** — timeline fetches in the project detail view sort by `created_at` within a single `project_id`. Composite covers the WHERE + ORDER without a sort step.
- **`project_checklist(project_id, due_date)`** — overdue-task queries (calendar + reminder cron) filter on `project_id` then range-scan `due_date`.

Both fine at current row counts (~1k activity rows per active project, ~50 checklist rows per project) but flagged as a 6-month-out perf risk. Cheap to add now.

See [[Decisions#PMS production-readiness audit — May 2026]].


---

## Project codes — new identity-derived format (2026-05-15)

The legacy `PRJ-YYYY-NNN` counter is retired. Codes now derive from
the project's own fields, so the code itself describes the event.

```
YYYY-MM-{ORGANIZER|SOLO}-{STATE}-{VENUE}-{BRAND}
```

Examples:

- `2026-04-KAI-HAO-KL-CHEN-JOHOR-PARADIGM-MALL-AKEMI`
- `2025-10-SOLO-SABAH-SURIA-SABAH-AKEMI` (no organizer → literal `SOLO`)
- `2025-12-MEGAHOME-PENANG-PISA-SPICE-ARENA-CONVENTION-CENTRE-AKEMI-2` (collision suffix)

### Rules

- Year + month from `start_date` (or `created_at` if `start_date` is null)
- ORGANIZER null → literal `SOLO`. Otherwise slugified.
- STATE / VENUE / BRAND **required** — `createProject` throws if missing
- Slug: uppercase, every run of non-alphanumeric chars → single `-`,
  trim leading / trailing `-`
- Duplicates: append `-2`, `-3`, … (id order: lowest-id keeps the bare base)

### Code

`backend/src/services/projects.ts`:

| Function | Role |
|---|---|
| `deriveProjectCode({ year, month, organizer, state, venue, brand })` | Pure helper. Throws on missing state/venue/brand. |
| `uniqueProjectCode(env, base)` | Disambiguator. Queries `code = ?` and `code LIKE 'base-%'`, returns the next free suffix. |
| `createProject` | Uses both. `nextProjectCode` removed. |

### Backfill

`backend/scripts/backfill-project-codes.mjs` — one-shot Node script:

- Reads every project's identity fields + dates
- Computes new code per row; skips rows missing state / venue / brand
  (logged for fix-up)
- Assigns disambiguating `-N` suffixes in id order
- Batched `UPDATE … CASE id WHEN … END` via temp `.sql` files passed
  through `wrangler d1 execute --file` so Windows' 8 KB argv cap
  doesn't truncate large chunks. Chunk size 50.
- `--dry` shows the first 20 planned updates without writing
- Idempotent — re-run after fixing skipped rows lands a no-op for the
  ones already on the new format

Run order: `--dry` to preview, then non-dry to commit.

---

## Project list — section-driven stages (mig 050 + 073)

The legacy `projects.stage` enum (`draft / setup / live / dismantle /
completed / cancelled`) is no longer the source of truth for project
progress in the list view. **Tasklist sections** drive it now.

### What that means

Each project clones its sections from the active checklist template at
create time. The **current stage** = the lowest-`sort_order` section
that still has open tasks (status not in `done`/`na`). Today's canonical
order from Project Maintenance:

```
Contract → 3D Approval → Operation → Closeout
→ Booth Layout & Setup → Setup & Dismantle Document
→ Expo Map – Competitor Research
```

### List endpoint additions

`backend/src/services/projects.ts::listProjects` now returns three
new fields per row:

| Field | Meaning |
|---|---|
| `active_section_name` | Current section, or `null` when all done / no sections |
| `sections_total` | Count of sections defined for this project |
| `sections_complete` | Count of sections with zero open tasks |

Computed via correlated sub-SELECTs against `project_checklist_sections`
+ `project_checklist`. Filter parameter `?section=<name>` matches
`active_section_name`. Special values: `__done` (every section
complete), `__none` (no sections defined).

### Frontend "Section" column

`frontend/src/pages/Projects.tsx` Stage column (renamed effectively
to "Section") renders one of three pills per row:

- `[○] Contract  3/7` — accent pill (active section + count)
- `[✓] Complete` — synced (green) pill (all sections done)
- `No sections` — dashed muted pill

### Filter pill row

Replaces the old `STAGE_OPTIONS` FilterPills. Pills sourced live from
`GET /api/projects/sections-distinct` which queries the
**most-recently-created active template** (MAX(t.id) WHERE active=1)
and returns its sections in their exact `sort_order`. Admin edits in
Project Maintenance — reorder, rename, add, delete — flow into the
pill row on the next list-page load.

Final pill row: `All · {template sections in order} · Completed`.

---

## ProjectDetail page — editorial redesign (2026-05-15)

The detail page was reshuffled top-to-bottom for a cleaner read-flow:

```
[Page header (DetailLayout)]      title + eyebrow + actions (Archive · Print · Next-stage)
─────────────────────────────────
[Stage progress strip]            StatusDot + section pills with tick + Xd-left chip
─────────────────────────────────
[Project Spec strip]              editorial titleblock: identity grid with Edit toggle
─────────────────────────────────
[Payment strip]                   if fullAccess
─────────────────────────────────
[DetailGrid]
  Main:                           Aside:
    Project Sales Entries          Chat
    Tasklist Sections
    Logistic Schedule
    Finance Ledger    (bottom)
```

### Spec strip (replaces the 2-col PanelSection grid)

`ProjectSpecStrip` — a flat metadata grid that reads like an
engineering drawing titleblock. Subtle dividers, mono uppercase
labels (`tracking-[0.16em]`), 12.5px Manrope values. Cells: Brand,
Event Type, PIC, Created, Start, End, Duration, Booth, Venue, State,
Organizer, Size, Name, Notion, Add to Calendar.

**Read-only by default**; the header has an `Edit` button (admin only)
that flips every editable cell to its input/select form. Click `Done`
to lock again. Inside the edit mode, every editor uses the same
`SPEC_INPUT_CLASS` so dropdowns + text + dates render with identical
chrome — fixes the "inconsistent dropdown" complaint.

### Stage progress strip

Directly under the title. `StageProgressRow` accepts `checklist` to
compute per-section lead times. Each section pill shows:

- Tick (`CheckCircle2`, synced tone) when complete
- Lead-time chip (`[Xd]` / `[today]` / `[Nd over]`) when in progress
- `done/N` count

### Section reorder in Main

Old order: Logistics, Finance, Sales, Tasklist (with finance
front-loaded). New order — set by request: Sales → Tasklist →
Logistics → Finance Ledger (bottom). Finance at the very end matches
the "after-event reconciliation" mental model.

---

## Calendar refresh (2026-05-15)

- Section filter dropdown replaces the legacy stage filter; sourced
  from the same `/api/projects/sections-distinct` as the list view
- Backend `/calendar/events` projects query returns
  `active_section_name` + `sections_total` for client-side filtering
- "+N more" in month view no longer opens a popover — clicking it now
  jumps to **week view anchored on that cell's week**, where lanes are
  uncapped and every task renders inline. The 60-line popover dead
  code was removed.
- Brand bar / chip alpha bumped **0.78 → 0.96** in `brandStyle()` plus
  a matching-hue `borderColor`. Bars now read crisp instead of washed
  out. Every consumer (calendar bars, task chips, brand badges) picks
  up the change automatically.

---

## Tasklist section lead-time

Each section header in `TasklistSections` now shows a colour-coded
chip with days-to-deadline:

- > 3 days → muted gray `12d left`
- 0-3 days → amber `2d left`
- Day-of → amber `today`
- Past → red `4d overdue`

Computed from the **latest `due_date` among unfinished items** in the
section (excludes `done`/`na`). Sections with no dated open items
show no chip. Same metric drives the `Xd-left` chips on the
StageProgressRow pills at the top of the page.

---

## PMS audit indexes (mig 072)

Two indexes added pre-emptively for the projects timeline and
checklist overdue queries:

```sql
CREATE INDEX idx_project_activity_project_created
  ON project_activity(project_id, created_at);
CREATE INDEX idx_project_checklist_project_due
  ON project_checklist(project_id, due_date);
```

Both queries previously did full table scans — fine at current row
counts but degrading. `IF NOT EXISTS` makes them safe to re-run.


## List columns: PIC + Created By (2026-05-21)

`/projects` list now shows two more sortable columns:

- **PIC** — `pic_name` from `LEFT JOIN users pic ON pic.id = p.pic_id`.
  Falls back to `created_by_name` in muted grey when no PIC is set, to
  mirror the ACL's `COALESCE(p.pic_id, p.created_by)` scope rule (see
  [[PIC Scoping]]).
- **Created By** — `cb.name` from `LEFT JOIN users cb ON cb.id = p.created_by`.

Both added to `PROJECT_SORT_MAP` in `backend/src/services/projects.ts`
so column-header click sorts on the joined name. Visible by default;
hide via the existing column toggler.

## Create form: brand + state validation, editable state

`CreateProjectPanel` in `Projects.tsx`:

- Validates `brand` AND `state` client-side. Create button stays
  disabled until brand, venue, AND state are all filled (was previously
  only venue) — this matches `deriveProjectCode`'s requirements so the
  user can't submit a form that the server will reject.
- **State is now editable**, not display-only. Renders as a dropdown of
  the 16 canonical Malaysian states (`PROJECT_STATES` mirrors
  `MY_STATES` in [[Project Maintenance]]). Auto-fills from the venue's
  record but the user can override when a venue has no state attached.
- Brand label gets a `*` marker; "No brands configured yet" hint shows
  when `brands` is empty.
- Backend `routes/projects.ts` POST `/` wraps `createProject` in a
  try/catch and returns 400 with the actual validation message instead
  of a generic 500 when `deriveProjectCode` throws on a missing
  required field.

## `uniqueProjectCode` — LIKE replaced with `substr`

`backend/src/services/projects.ts` `uniqueProjectCode` used to do:

```sql
SELECT code FROM projects WHERE code = ? OR code LIKE ?
-- bind: base, base || '-%'
```

Even with the simple `-%` wildcard, D1's pattern-complexity guard was
observed to reject the query with "LIKE or GLOB pattern too complex".
Replaced with:

```sql
SELECT code FROM projects
 WHERE code = ?1
    OR (length(code) > ?2 AND substr(code, 1, ?2) = ?3)
-- bind: base, prefix.length, base + '-'
```

Same semantics (exact match OR starts-with-`base-`), no LIKE involved.
Indexable on the `code` column. See [[Decisions#uniqueProjectCode swap LIKE for substr]].


---

## Hide Completed toggle (2026-05-21)

Project list filter row gained a `Hide completed` checkbox alongside
`Show archived`. Persists via `useLocalStorage<boolean>("projects:hideCompleted", false)`.

### Predicate

"Completed" already had a positive section filter via
`?section=__done`, defined in `services/projects.ts::listProjects`:
"project has at least one section AND none of them have open tasks".
The Hide Completed toggle adds the NEGATION of that same predicate.

Refactor extracted the predicate into a constant so the positive
(`section === "__done"`) and negative (`exclude_done`) cases reuse the
same SQL:

```ts
const SECTION_DONE_PREDICATE = `(
  EXISTS (SELECT 1 FROM project_checklist_sections s WHERE s.project_id = p.id)
  AND NOT EXISTS (
    SELECT 1 FROM project_checklist_sections s
     WHERE s.project_id = p.id
       AND EXISTS (
         SELECT 1 FROM project_checklist c
          WHERE c.project_id = p.id
            AND c.section_id = s.id
            AND c.status NOT IN ('done','na')
       )
  )
)`;
```

### Anti-fight logic

When the user picks the Completed section pill (`?section=__done`),
the Hide Completed checkbox is disabled with a tooltip — otherwise the
two filters would cancel and return zero rows. The route handler also
ignores `exclude_done=1` when `section=__done` is set, defensively.

### Backend

`ListProjectsFilters.exclude_done?: boolean` added. Route reads
`c.req.query("exclude_done") === "1"` and passes through.


---

## SOLO event-type forces organizer slot (2026-05-25)

When the event type is "solo", both the project **name** and
**code** now force the organizer slot to the literal `SOLO`
regardless of whether an organizer was picked. A solo event is by
definition not organised by anyone.

### Previous divergence

| Path | Behaviour before this fix |
|---|---|
| Frontend `composeDefaultProjectName` (create form auto-fill, detail "Replace name" button) | Already forced `SOLO` for solo events |
| Backend `deriveProjectName` (called when caller doesn't supply a name) | Only fell back to `SOLO` when organizer was empty |
| Backend `deriveProjectCode` (always called at create time) | Same — organizer-empty fallback only |

A solo event with an organizer (e.g. "MALL MGMT") would
end up with `name = "... SOLO @ venue"` but
`code = "...-MALL-MGMT-..."`. The two slots would disagree.

### Fix

Both `deriveProjectName` and `deriveProjectCode` in
[services/projects.ts](backend/src/services/projects.ts) now accept
an optional `event_type_slug` parameter. When `slug.toLowerCase() ===
"solo"`, the organizer slot becomes the literal `SOLO` regardless of
input.

`createProject` resolves the slug from `event_type_id` via a single
extra row:

```ts
SELECT slug FROM project_event_types WHERE id = ?
```

— cheap and indexable. Result threaded into both derive calls.

### Truth table after the fix

| Event type | Organizer picked | Name slot | Code slot |
|---|---|---|---|
| Solo | (blank) | `SOLO` | `SOLO` |
| Solo | MALL MGMT | `SOLO` | `SOLO` |
| Non-solo | MALL MGMT | `MALL MGMT` | `MALL-MGMT` |
| Non-solo | (blank) | *(omitted)* | `SOLO` |

Existing rows in the DB are untouched — mig 071's backfill went
through the backend helper, but at that point solo events
without an organizer already produced `SOLO`. The only edge
case this fix corrects is solo events created with an organizer
explicitly chosen.

See [[Decisions]] for the design rationale.


---

## Phase crew + crew-uploaded photos (migs 083 + 084)

Setup and dismantle phases each carry their own crew of one driver +
up to two helpers + an "outsourced" flag. Crew uploads phase-photo
evidence from the Driver App; office sees those photos read-only on
the project detail.

### Mig 083 — six helper columns on `projects`

```sql
ALTER TABLE projects ADD COLUMN setup_helper_1_id           INTEGER REFERENCES users(id);
ALTER TABLE projects ADD COLUMN setup_helper_2_id           INTEGER REFERENCES users(id);
ALTER TABLE projects ADD COLUMN setup_helper_outsourced     INTEGER NOT NULL DEFAULT 0;
ALTER TABLE projects ADD COLUMN dismantle_helper_1_id       INTEGER REFERENCES users(id);
ALTER TABLE projects ADD COLUMN dismantle_helper_2_id       INTEGER REFERENCES users(id);
ALTER TABLE projects ADD COLUMN dismantle_helper_outsourced INTEGER NOT NULL DEFAULT 0;
```

Mirrors the existing `trips.helper_1_id` / `helper_2_id` /
`helper_outsourced` columns so trip-link auto-copy can COALESCE the
project's planned crew into any empty crew slots on the linked trip.

### Mig 084 — `project_phase_photos`

```sql
CREATE TABLE project_phase_photos (
  id            INTEGER PRIMARY KEY AUTOINCREMENT,
  project_id    INTEGER NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
  phase         TEXT    NOT NULL CHECK (phase IN ('setup','dismantle')),
  r2_key        TEXT    NOT NULL,
  content_type  TEXT,
  caption       TEXT,
  uploaded_by   INTEGER REFERENCES users(id),
  uploaded_at   TEXT    NOT NULL DEFAULT (datetime('now'))
);
CREATE INDEX idx_project_phase_photos_proj_phase
  ON project_phase_photos(project_id, phase, uploaded_at DESC);
```

Separate from the legacy `project_attachments` because the access
model is "crew member on this phase may upload", scoped via the mig
083 columns, rather than `projects.write`. Endpoints:

| Route | Purpose |
|---|---|
| `PUT /api/projects/:id/phase-photos/upload` | Crew or PIC uploads bytes; returns r2_key + content_type |
| `POST /api/projects/:id/phase-photos` | Register the row after the binary upload |
| `GET  /api/projects/:id/phase-photos` | List for that project (office + driver) |
| `DELETE /api/projects/phase-photos/:id` | Office or original uploader deletes |

MIME map accepts images (jpg/jpeg/png/webp/heic) + pdf/xlsx/docx.

## Driver App surface — `My Projects`

Drivers + helpers who are crewed on a project see it in the new
Driver App tab. Backend at
[backend/src/routes/driverProjects.ts](backend/src/routes/driverProjects.ts);
frontend at [frontend/src/pages/DriverProjects.tsx](frontend/src/pages/DriverProjects.tsx)
and [DriverProjectDetail.tsx](frontend/src/pages/DriverProjectDetail.tsx).
Mounted under `/api/driver/projects`.

`getUserPhasesOnProject(env, projectId, userId)` in
[services/projects.ts](backend/src/services/projects.ts) returns the
phase(s) on which the user is crewed (`['setup']`, `['dismantle']`,
or both) — empty array means "not on the crew" → row-level 403. Same
helper gates phase-photo upload so a setup-only helper can't upload
to dismantle.

Driver-side detail surfaces: project brief, crew on each phase,
phase photo grid (camera + file picker, supports image/video/pdf/xlsx/
docx), and a Documents card pulling crew-visible tasklist items
(mig 086) so booth layouts / work permits open with a tap.

The clock-in / clock-out card is hidden behind `CLOCK_ENABLED=false`
gate in [DriverProfile.tsx](frontend/src/pages/DriverProfile.tsx) —
decision was to ship the project view first, attendance second.

---

## Tasklist as universal primitive (migs 085 + 086)

The boss's PMS had hardcoded "Document Table" widgets per section
(Booth Layout, Work Permit, Floorplan, etc.). Rather than build a
parallel schema, mig 085 + 086 extended `project_checklist` so the
tasklist already covers every "document slot" use case.

### Mig 085 — role_label + display_mode

```sql
ALTER TABLE project_checklist                 ADD COLUMN role_label TEXT;
ALTER TABLE project_checklist_template_items  ADD COLUMN role_label TEXT;
ALTER TABLE project_checklist_sections          ADD COLUMN display_mode TEXT NOT NULL DEFAULT 'list';
ALTER TABLE project_checklist_template_sections ADD COLUMN display_mode TEXT NOT NULL DEFAULT 'list';
```

- **`role_label`** — free-text owner tag rendered as a chip next to
  the task title (e.g. `DRIVER`, `SALES PIC`, `BD`, `PURCHASER`).
  Separate from `required_perm` (which gates *who can complete*);
  `role_label` is purely *who owns it at a glance*. Template-level
  values clone onto every new project.
- **`display_mode`** — column added on sections + template-sections
  with `'list'` (default) or `'documents'`. The documents-mode UI
  toggle (FileText icon next to section title) was **removed 2026-06-04**
  because it added a column header without changing row layout.
  Columns stay on disk (append-only policy); backend PATCH still
  accepts the field; clone semantics still propagate.

### Mig 086 — crew_visible

```sql
ALTER TABLE project_checklist                ADD COLUMN crew_visible INTEGER NOT NULL DEFAULT 0;
ALTER TABLE project_checklist_template_items ADD COLUMN crew_visible INTEGER NOT NULL DEFAULT 0;
```

Per-task opt-in. Default 0 → nothing leaks to the Driver App until
admin flips the eye-icon toggle on the row (gated `projects.write`).
Drivers see flagged rows in the Documents card on the project
detail — read-only, tap to download attachment. Crew visibility is
the **only** way docs reach drivers; the office-side
`display_mode='documents'` flag is unrelated.

---

## Sales attendees (mig 087)

`pic_id` already carries the single User who owns the project. Mig
087 adds the list of sales reps who'll physically attend on-site
(booth duty etc).

```sql
CREATE TABLE project_sales_attendees (
  project_id   INTEGER NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
  sales_rep_id INTEGER NOT NULL REFERENCES sales_reps(id) ON DELETE CASCADE,
  created_at   TEXT NOT NULL DEFAULT (datetime('now')),
  created_by   INTEGER,
  PRIMARY KEY (project_id, sales_rep_id)
);
CREATE INDEX idx_project_sales_attendees_rep
  ON project_sales_attendees(sales_rep_id);
```

Picks from `sales_reps` (NOT `users`) so off-app reps still
candidate. `getProjectDetail` returns `sales_attendees` joined to
`sales_reps` + `users` for fallback names.

### Picker endpoint (`projects.write`, not `sales_team.read`)

Reusing `/api/sales-team/reps` would 403 most project users (Sales
Director / Sales Person / PIC roles don't carry `sales_team.read`)
AND expose phone/email/NRIC. New project-scoped endpoint:

```
GET /api/projects/sales-rep-options?brand=AKEMI
→ { data: [{ id, code, name }] }
```

- Gated on `projects.write`
- Filtered to `position.slug = 'sales_person'` only
- Brand match is case-insensitive (`UPPER(srb.brand) = UPPER(?)`)
- No PII columns — just `id / code / name`

Routes for managing the list:

| Method | Path | Notes |
|---|---|---|
| POST | `/api/projects/:id/sales-attendees` | Body `{ sales_rep_id }`. Logs `sales_attendee_add`. |
| DELETE | `/api/projects/:id/sales-attendees/:repId` | Logs `sales_attendee_remove`. |

### `ProjectTeamSection` sidebar card

The PIC `SpecCell` was removed from `ProjectSpecStrip`. PIC + Sales
Attending now live in a single `ProjectTeamSection` rendered above
Chat in `DetailAside`. PIC dropdown unchanged (brand-scoped users);
Sales Attending is a chip list with `+ Add rep` picker and
per-chip remove (`dialog.confirm` flow).

---

## Project status (mig 088) — replaces brand-coloured calendar

Boss-facing lifecycle indicator. Independent from `stage` (which
continues to drive the section tracker + internal workflow).

```sql
ALTER TABLE projects ADD COLUMN status TEXT NOT NULL DEFAULT 'pending';
UPDATE projects SET status = 'confirmed';
CREATE INDEX idx_projects_status ON projects(status);
```

- **confirmed** (blue `#2563eb`) — booked, going ahead
- **pending** (orange `#f59e0b`) — tentative, not yet committed
- **cancelled** (red `#ef4444`) — called off

New projects default to `pending`. The 372-row backfill set every
existing project to `confirmed`.

### UI

The "Go Live" / "Start Dismantle" / "Complete Project" stage button
on the detail header was replaced with `ProjectStatusSelect` — a
three-option dropdown saving via the same `patch` flow. `NEXT_STAGE`
map and `nextStage` lookup deleted; stage continues to advance
via the section tracker (mig 050).

### Calendar tinting

Bars are no longer brand-coloured. `useBrandPalette`, `brandHex`,
`brandStyle`, `BRAND_FALLBACK_HEX` all deleted. New `statusBarStyle`
and `STATUS_OPTIONS` / `STATUS_BY_VALUE` palette drive both the
project bars and the task chip dots. Day-modal project rows render
the status pill (`CONFIRMED` / `PENDING` / `CANCELLED`) where the
brand chip used to be; brand still appears as a small mono code
beside it.

Brand-colour picker removed from `ProjectMaintenance.tsx`. The
`project_brands.color` column stays on disk (append-only); backend
`PATCH /api/projects/brands/:id` still accepts the field — just no UI.

---

## Project code hidden from rendering (2026-06-04)

The long machine-generated code (`2026-04-HOMEDEC-KL-KLCCCONVENTIONCENTRE-AKEMI`)
no longer renders anywhere user-visible. Sweep covered ~11 surfaces:
list column → `defaultHidden: true` (`getValue` preserved for CSV
export), detail eyebrow drops to "Project", sidebar code label
gone, calendar inline mono code dropped, picker dropdowns drop the
code half, [PnlCalendar](frontend/src/components/PnlCalendar.tsx)
inline label gone, [NotificationBell](frontend/src/components/NotificationBell.tsx)
+ [Notifications](frontend/src/pages/Notifications.tsx) +
[BrowserPushSink](frontend/src/components/BrowserPushSink.tsx) +
[FloatingChatWidget](frontend/src/components/FloatingChatWidget.tsx)
+ [EventsTab](frontend/src/components/EventsTab.tsx) swap to
`project_name`. Backend `inbox.ts` subtitle templates trimmed.

What stays: tooltips (hover-only `title=` on calendar bars + task
overflow links), iCal payload `Project: ${p.code}`, PDF browser-tab
title, server-side search-by-code matching, type definitions
(`project_code` stays on every interface). Data layer untouched.

---

## Calendar refresh (2026-06-04)

- **Week starts Monday.** Header row, month-grid offset, week-mode
  anchor snap, and `?week=YYYY-MM-DD` URL normaliser all use
  `(d.getUTCDay() + 6) % 7` so Monday → 0 days back, Sunday → 6.
- **Mobile horizontal scroll.** Calendar wrapped in a
  `thin-scroll overflow-x-auto lg:overflow-visible` container with
  `min-w-[1024px] lg:min-w-0` inner div. Below `lg`, the calendar
  scrolls horizontally so each day cell stays ~146px wide
  regardless of viewport; project pills no longer truncate to
  illegible on phones.
- **Day modal portal.** `CalendarDayModal` now renders via
  `createPortal(..., document.body)` so the `fixed inset-0`
  overlay escapes any transformed ancestor in the calendar tree.
  Prior bug: long calendars pushed the modal off-viewport.

---

## Tasklist row UX (2026-06-05)

`ChecklistRow` action cluster cleaned up:

- **N/A button removed.** `MinusCircle` icon dropped; `status='na'`
  values continue to load (and the section progress still subtracts
  them) — there's just no UI to set new ones.
- **"Assigned to" dropdown removed.** The expanded-section assignment
  selector is gone; `onReassign` prop + caller deleted. Tasks now
  carry only `role_label` (display-only owner) and `required_perm`
  (gate). Backend still accepts `owner_user_id` on PATCH.
- **Icon-with-caption layout.** Each surviving action button now
  stacks an icon over a small uppercase caption: **REVIEW** (or
  count when comments > 0), **BLOCK**, **CREW**, **DEL**. Attach
  button keeps its pre-existing "+ Attach" label.

### Add Task form moves into its section

Previously a single `<AddChecklistItem>` form rendered once below
the entire tasklist; clicking any section's "+ Add task" button
opened it there, visually disconnected. Form now renders inside the
section loop, gated on `addItemOpen && addInSectionId === sectionId`.
Only one open at a time; clicking another section's button hides A
and shows B.

### Per-task attachments → table layout

`TaskAttachmentChip` replaced by `TaskAttachmentRow`: each
attachment is a grid row (`grid-cols-[minmax(0,1fr)_110px_90px_28px]`)
under a header strip **Name | Uploaded by | Date | _**. Click the
filename to download (auth-protected R2 via `api.fetchBlobUrl`);
image attachments still show a thumbnail in the Name cell. Trash
icon on the right deletes via the existing confirmation dialog.
`RowActionsMenu` import removed.


## Finance Ledger — one cost line per category, receipts preserved (2026-06-08)

The cost side of the Finance Ledger moved to a **one-editable-line-
per-category** model so receipts stop getting dropped on edits.

### Receipt-loss fix

`replaceCategoryAmount` (the Financial Snapshot click-to-edit) used
to delete every non-auto line in a category and re-insert one
consolidated line **without `r2_key`**, silently discarding the
attached receipt. Now:

- exactly one existing line -> `PATCH /api/projects/finance/lines/:id`
  in place (keeps `r2_key`, `file_name`, `mime_type`, line identity)
- many lines -> consolidate, but carry the first line's receipt
  forward onto the merged row
- zero lines / amount 0 -> archive as before

### No duplicate categories

`AddFinanceLineForm` receives a `usedCategories` set and hides any
category that already has a non-auto cost line, so a category can
never get a second line. When all are used it shows an
"edit the existing row" notice instead of an empty dropdown.

### "Cost lines" section + edit-row upload

The bottom section (was "Attachments", receipt-only) is renamed
**Cost lines** and now lists *every* non-auto, non-`source` cost
line -- with or without a receipt -- each editable.
`EditFinanceLineRow` gained a file input that uploads via
`PUT /api/projects/:id/finance/upload` and patches `r2_key` /
`file_name` / `mime_type`, so any existing line can attach or
replace its receipt; leaving the file empty preserves the current
one. The auto cost-line engine (`recomputeAutoCostLines`) is
untouched -- it only ever rewrites `auto_source` rows.

### Crew info card on the logistics picker

`LogisticsScheduleSection` renders a `CrewInfoCard` (phone + IC)
under each selected setup/dismantle driver/helper, read from the
existing `/api/fleet/staff` payload (no extra request). Pay rates
are deliberately not surfaced in the project view. See
[[Logistics & Fleet#Driver App — searchable My Projects + calendar (2026-06-08)]].

### Calendar mobile fit + spec strip order

The office `ProjectsCalendarView` no longer scrolls horizontally on
mobile -- the seven columns shrink to fit (see
[[Decisions#2026-06-08 — Project calendar fits the viewport on mobile (reverts the scroll)]]).
The detail spec strip reorders to **Duration -> Start -> End**.
