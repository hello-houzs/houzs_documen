---
tags: [houzs, gantt, roadmap, timeline]
updated: 2026-04-28
---

# Project Timeline

> [!summary]
> Where the Houzs ERP is on its build curve. Past phases as anchor, in-flight work for the current sprint, debt to clear, and the initiatives that aren't just bug fixes. Each task on the chart links back to a real receipt — a migration, a Roadmap entry, or a stated initiative — so the picture stays auditable.

## Implemented · in flight · planned

```mermaid
gantt
    title Houzs ERP — development timeline
    dateFormat  YYYY-MM-DD
    axisFormat  %b %Y

    section Foundation (shipped)
    AutoCount sync core (Phase 1)               :done, found1, 2025-10-01, 60d
    Orders / Delivery / PO / ASSR (Phase 2)     :done, found2, 2025-12-01, 60d
    Project Management module (Phase 3)         :done, found3, 2026-02-01, 45d
    Team & Org Chart + departments              :done, found4, 2026-03-15, 21d
    Mobile shell + content density              :done, found5, 2026-04-10, 18d
    Sales hierarchy ACL (mig 047 + 049)         :done, found6, 2026-04-25, 4d
    Drizzle ORM scaffold + Batch 1 routes       :done, found7, 2026-04-28, 1d

    section In flight (Apr–May 2026)
    Drizzle Batch 2 (events, users, trips reads):active, flight1, 2026-04-29, 5d
    Drizzle Batch 3 (orders, po, finance reads) :flight2, after flight1, 5d
    Soak sales-rep brand inheritance            :active, flight3, 2026-04-29, 7d

    section Improvements (May–Jul 2026)
    Centralise projectScopeWhere helper         :imp1, 2026-05-12, 3d
    Drizzle conversion of routes/projects.ts    :imp2, 2026-05-15, 7d
    Drizzle conversion of routes/assr.ts        :imp3, 2026-05-22, 5d
    Split frontend pages/Projects.tsx           :imp4, after imp2, 6d
    Endpoint smoke tests on Drizzle routes      :imp5, 2026-06-01, 10d
    Playwright on Project detail flow           :imp6, after imp5, 7d
    GitHub Actions CI/CD                        :imp7, 2026-06-22, 5d

    section Initiatives (Jun–Dec 2026)
    AutoCount push (sales pipeline)             :init1, 2026-06-08, 14d
    Real ERP-side Gantt view (per project)      :init2, 2026-07-01, 12d
    Sales dashboard (per-rep totals + pipeline) :init3, 2026-07-15, 14d
    UDF on Projects                             :init4, 2026-08-04, 10d
    Recursive org views (manager_path denorm)   :init5, 2026-09-01, 14d
    Bidirectional AutoCount sync (pull invoices):init6, 2026-10-06, 21d
    Generic lookup-table abstraction            :init7, 2026-11-03, 7d
```

## What each bar means

### Foundation (shipped)

| Bar                                       | What it covers                                                                                              | Receipt                                                                  |
| ----------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| AutoCount sync core (Phase 1)             | Initial sync engine, creditor pull, AutoCount API client                                                    | Early migrations, `routes/sync.ts`                                       |
| Orders / Delivery / PO / ASSR (Phase 2)   | Sales-order ingestion, delivery tracking, PO docs, service cases (ASSR) base                                | `routes/orders.ts`, `routes/po.ts`, `routes/assr.ts`, `mig 010`–`030`    |
| Project Management module (Phase 3)       | Projects table, checklist, calendar, finance, organizers + venues, brand lookup                             | `mig 021_projects.sql` → `mig 044_brand_config.sql`                      |
| Team & Org Chart + departments            | Roles editor, members CRUD, drag-to-assign manager, departments as first-class with hex colours             | `mig 039_org_hierarchy_and_pic.sql`, `mig 040_departments.sql`           |
| Mobile shell + content density            | Bottom-tab rail, card-view tables, ExpandableText, PO/SO header relayout, 403 toast pipeline                | `[[Architecture#Mobile shell (added)]]`, OKR April Objective 3           |
| Sales hierarchy ACL (mig 047 + 049)       | Sales Director role, `projects.chat` + `projects.checklist.tick` permission split, `user_brands` + manager-inheritance UNION, PIC-vs-brand validation | `mig 046`–`049`, [[Decisions#Sales hierarchy — split chat / checklist tick out of projects.write]] |
| Drizzle ORM scaffold + Batch 1 routes     | `drizzle-orm/d1` + `drizzle-kit` installed, `schema.ts` + `client.ts`, `CLAUDE.md` rule update, auth pipeline + 3 routes (notifications / roles / departments) converted | [[Decisions#Drizzle ORM adopted alongside raw SQL]], OKR April Objective 2 |

### In flight (Apr–May 2026)

| Bar                                          | What it covers                                                                  | Receipt                            |
| -------------------------------------------- | ------------------------------------------------------------------------------- | ---------------------------------- |
| Drizzle Batch 2 (events, users, trips reads) | Convert `routes/events.ts`, finish `routes/users.ts`, convert `routes/trips.ts` read paths | [[Roadmap#Convert remaining routes to Drizzle]] |
| Drizzle Batch 3 (orders, po, finance reads)  | `routes/orders.ts`, `routes/po.ts`, finance read endpoints inside `projects.ts` | Same                               |
| Soak sales-rep brand inheritance             | Verify in production that Sales Reps under a Director see the right projects after the manager-inheritance UNION fix; broader rep population than the single-rep fixture | OKR April KR 1.8                   |

### Improvements (May–Jul 2026)

| Bar                                          | What it covers                                                                                              | Receipt                                                  |
| -------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| Centralise `projectScopeWhere` helper        | Stop hand-writing `WHERE COALESCE(p.pic_id, p.created_by) IN (…) AND p.brand IN (…)` across three callsites; one helper returns `{ where, binds }` | [[Roadmap#Consolidate the PIC + brand AND-clause]]       |
| Drizzle conversion of `routes/projects.ts`   | The 2,330 LOC monster. Convert in passes — list + detail first, then finance, then checklist + activity     | [[Roadmap#Convert remaining routes to Drizzle]]          |
| Drizzle conversion of `routes/assr.ts`       | 1,138 LOC. Cases CRUD, supplier flow, photos, comments                                                      | Same                                                     |
| Split `frontend/src/pages/Projects.tsx`      | ~6.4k LOC → 7 files (`ProjectsList`, `ProjectsCalendar`, `ProjectDetail`, `ProjectChat`, `ProjectFinance`, `ProjectChecklist`, `ProjectPaymentPanel`). Easier now that `useBrandPalette` is its own clean extraction target. | [[Roadmap#Split Projects.tsx (still ~6.4k LOC)]]         |
| Endpoint smoke tests on Drizzle routes       | First test target. Worker-pool friendly, no Playwright yet. Hit each converted route with a representative request, assert response shape | [[Roadmap#Automated tests]]                              |
| Playwright on Project detail flow            | Browser-side E2E: create project → add checklist item → tick → post chat → confirm bell badge clears        | Same                                                     |
| GitHub Actions CI/CD                         | Workflow: tsc + tests → apply pending D1 migrations → deploy Worker → deploy Pages. Catches "deploy without migration" class | [[Roadmap#CI/CD]]                                        |

### Initiatives (Jun–Dec 2026)

| Bar                                    | What it covers                                                                                                                                                                                    | Receipt                                                                  |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| AutoCount push (sales pipeline)        | Lift `AUTOCOUNT_WRITES_DISABLED`. Push `sales_entries` rows from `submitted` → `pushed`. Idempotency key, doc-no roundtrip, push-error UI                                                         | [[Roadmap#Wire AutoCount push]], [[Sales]] piles up at `submitted` today |
| Real ERP-side Gantt view (per project) | New tab on the Project detail page rendering checklist items + setup/teardown windows as a Gantt. Separate from the existing month-grid calendar.                                                 | User-stated initiative (this conversation)                               |
| Sales dashboard                        | Per-rep totals, pipeline view, brand breakdown. Powered by the now-stable `sales_entries` + `user_brands`                                                                                         | [[Roadmap#Nice-to-have]]                                                 |
| UDF on Projects                        | Admin-configurable extra fields per project, same UDF pattern already used by `sales_entries`                                                                                                     | [[Roadmap#Nice-to-have]], reuses [[UDF Pattern]]                         |
| Recursive org views                    | Denormalised `users.manager_path` (`/2/14/87/`) regenerated on manager change. Unblocks org > 2 levels deep                                                                                       | [[Roadmap#Multi-hop scoping]]                                            |
| Bidirectional AutoCount sync           | Pull invoices back into the ERP. Currently sync is push-only on creditors and outbound on sales                                                                                                   | [[Roadmap#Nice-to-have]]                                                 |
| Generic lookup-table abstraction       | Project Maintenance grew brands + event types + organizers + venues. Next dropdowns (lead sources, campaign tags, venue categories) shouldn't each be a bespoke route + table — extract a pattern | [[Roadmap#Config creep]]                                                 |

## Conventions

- **Past dates use month-granularity.** Phase 1–3 didn't have a single ship date — the bars show roughly when active work happened. The migration numbering is the canonical receipt.
- **In-flight items** start at the first weekday after today and use the realistic working days needed.
- **Planned items** use `after <task-id>` when the sequence is hard (Drizzle conversion of `projects.ts` must precede the file split), and absolute dates when the start is independent.
- **No invented work.** Every bar matches a shipped artefact, a [[Roadmap]] entry, or a user-stated initiative. If a bar doesn't have a receipt in the table below the chart, it shouldn't be on the chart.
- **Update cadence.** This note refreshes alongside `/sync-wiki` runs. As items ship, flip them to `:done,` and bump `updated:`.

## See also

- [[Roadmap]] — full backlog detail
- [[Decisions]] — ADRs behind the big shifts
- [[../OKR/April/2026-04 OKRs|April 2026 OKRs]] — retrospective with KR-level receipts
- [[Auth & ACL]] — for the sales-ACL items
- [[Architecture]] — for the file sizes the split items reference
- [[Concepts/PIC Scoping]] — for the brand + manager UNION rule
