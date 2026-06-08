---
tags:
  - houzs
  - uat
  - projects
  - pms
updated: 2026-05-06
---
	
# UAT — PMS (Projects Module)

> [!summary]
> Role-by-role acceptance tests for the Projects module (a.k.a. PMS).
> Covers visibility, CRUD, scoping, finance ledger, calendar, picker
> management, and the new quick-log → enrich workflow. Each test has
> a unique TC-XXX id so failures can be referenced in tickets.

## Roles in scope

| Role                    | scope_to_pic | Project permissions held                                                 | Notes                                                                                   |
| ----------------------- | :----------: | ------------------------------------------------------------------------ | --------------------------------------------------------------------------------------- |
| **Owner**               |      no      | `*`                                                                      | Smoke test only — every TC should pass.                                                 |
| **Admin**               |      no      | `projects.read`, `projects.write`, `projects.approve`, `projects.manage` | Same matrix as Owner minus the wildcard escape hatches.                                 |
| **Sales Person**        |     yes      | `projects.read`, `projects.write`, `projects.chat`                       | PIC-scoped (one-hop); only sees own + manager's projects.                               |
| **Sales Director**      |     yes      | `projects.read`, `projects.chat`, `projects.checklist.tick`              | PIC-scoped, narrow verbs; can post chat + tick non-gated items but **not** edit config. |
| **Designer / Ops**      |      no      | `projects.read`, `projects.write`, `projects.approve`                    | Cross-functional — no PIC scope, can approve gated items (e.g. 3D final approval).      |
| **Driver / Dispatcher** |    yes/no    | none                                                                     | Negative tests only — must not see the Projects tab.                                    |

Permission catalogue lives in [[Auth & ACL]]. PIC scope mechanics in [[PIC Scoping]].

## Pre-test fixtures

Required before running any test:

- [ ] At least 3 active projects on remote (run [[Modules/Projects|seed-projects.mjs]] or use existing seeded data — there are 345+ projects already on remote as of 2026-05-06).
- [ ] One **Sales Person** test account. Their `manager_id` set to a known Manager account.
- [ ] One **Sales Director** test account, scope_to_pic=1, with one project where they are the PIC.
- [ ] A project with at least one finance line + one sales_entries row + one quick-log so the cost-rate engine has data to display.
- [ ] At least one rate card configured in **Service Maintenance → Cost Rates** for AKEMI (boost tier 17%).

> [!info] Test data hygiene
> All TCs assume the boss-approved seed (`seed-projects-cleaned.tsv`) is loaded. Do not run destructive TCs (archive, stage→cancelled) on production-canonical rows; create a throwaway test project first.

## Test legend

- ✅ **Pass** — expected outcome observed
- ❌ **Fail** — record screenshot + console log + reproducer steps in the notes column
- ⚠️ **Blocked** — environment / permissions / data prevented running the TC; record reason

---

## §1 — Owner & Admin (full access)

> [!summary]
> The privileged baseline. Every TC below must pass for both roles
> before any narrower-role TC is meaningful.

### Read & list

| TC ID    | Action                                                                  | Expected result                                                                                  | Pass |
| -------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | :--: |
| TC-O-01  | Open `/projects`                                                        | List loads; pagination, brand/stage/organizer filters all visible                                | [ ]  |
| TC-O-02  | Filter by brand=AKEMI                                                   | Only AKEMI rows; URL contains `?brand=AKEMI`; refresh restores the filter                        | [ ]  |
| TC-O-03  | Sort by Sales (desc)                                                    | Numeric sort, descending, drives header arrow                                                    | [ ]  |
| TC-O-04  | Open any project's detail page                                          | All sections render: header, chat, finance ledger, logistics, attachments, checklist, activity   | [ ]  |
| TC-O-05  | View calendar (`/projects?view=calendar&month=2026-04`)                 | Bars render; "+N more" overflow opens a popover listing hidden projects (mig 2026-05 fix)        | [ ]  |
| TC-O-06  | Click "+N more" then click a hidden project                            | Navigate to that project's detail page; popover dismisses                                        | [ ]  |
| TC-O-07  | Press Escape with overflow popover open                                 | Popover closes                                                                                   | [ ]  |
| TC-O-08  | Click outside the popover                                               | Popover closes                                                                                   | [ ]  |

### Create & edit

| TC ID    | Action                                                                  | Expected result                                                                                  | Pass |
| -------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | :--: |
| TC-O-10  | Click "+ New Project", fill name + brand + dates + event type, save     | Code auto-generated `PRJ-YYYY-NNN`; stage = `setup`; activity log shows `created`                | [ ]  |
| TC-O-11  | Edit project name inline                                                | Saves; activity log shows `name_change` from old → new                                            | [ ]  |
| TC-O-12  | Change brand from AKEMI → ZANOTTI                                       | Saves; cost-rate engine re-applies on next finance edit                                          | [ ]  |
| TC-O-13  | Set venue from picker dropdown                                          | Picker shows only NOCASE-unique active venues; selection auto-fills `state`                      | [ ]  |
| TC-O-14  | Type a brand-new venue                                                  | Saves as free text; picker shows it on next reload                                                | [ ]  |
| TC-O-15  | Edit start/end dates so end < start                                     | Saved with warning toast OR rejected (current behaviour: validation blocks)                      | [ ]  |

### Stage transitions (mig 053 enum: draft / setup / live / dismantle / completed)

| TC ID    | Action                                                                  | Expected result                                                                                  | Pass |
| -------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | :--: |
| TC-O-20  | Move project setup → live                                                | Stage updates; activity log entry; calendar tint changes                                          | [ ]  |
| TC-O-21  | Move live → dismantle                                                    | Same                                                                                              | [ ]  |
| TC-O-22  | Move dismantle → completed                                               | Same; project is read-only on most fields after this point                                        | [ ]  |
| TC-O-23  | Revert completed → live (admin override, mig 064 ASSR added flexibility) | For ASSR yes; for **Projects** verify whether the same flexibility applies — if not, ❌ block here | [ ]  |

> [!note] Project stage flexibility
> Mig 064 relaxed the linear constraint on **ASSR** stages. Projects still use the original linear flow under mig 053. If reverts are required for projects too, file a follow-up.

### Archive

| TC ID    | Action                                                                  | Expected result                                                                                  | Pass |
| -------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | :--: |
| TC-O-30  | Archive a test project from detail page                                 | Project disappears from default list; appears with `?include_archived=1`                          | [ ]  |
| TC-O-31  | Restore archived project                                                | Returns to default list; archived_at cleared                                                      | [ ]  |
| TC-O-32  | Try to edit finance lines on archived project                           | Edits blocked — auto cost-line engine also skips archived projects (per `recomputeAutoCostLines`) | [ ]  |

### Finance ledger

| TC ID    | Action                                                                  | Expected result                                                                                  | Pass |
| -------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | :--: |
| TC-O-40  | Open Finance Ledger panel on a project with sales                       | Headline strip shows Sales / Total cost / Net profit                                              | [ ]  |
| TC-O-41  | Per-category breakdown grid renders                                     | Cells: Sales/day, COGS, GP%, Rental, Rent/m², Setup, Transport, Commission, Merchandise, Others, Margin% | [ ]  |
| TC-O-42  | Add manual COST line via "+ Add" → category=cogs, amount=1000            | Line added; auto cost lines recompute (transport/merchandise/commission update via mig 063)       | [ ]  |
| TC-O-43  | Edit a non-auto, non-sales-entry cost line via Pencil icon              | Inline edit form opens; Save updates amount; auto rows recompute                                  | [ ]  |
| TC-O-44  | Try to edit an `auto:transport` row                                      | Edit/delete buttons hidden on those rows; "AUTO" pill visible                                     | [ ]  |
| TC-O-45  | Delete a manual cost line                                                | Row archived; auto rows recompute; project list `cogs` total drops                                 | [ ]  |
| TC-O-46  | Sales rep adds quick-log on project (TC-S-30 below) — verify the row appears in finance ledger as `Quick log · {ref}` (mig 064 + cosmetic tweak) | Description reads "Quick log · HCXXXX", not "(quick log) · HCXXXX"                                | [ ]  |

### Cost rate management (Service Maintenance — applies to projects too)

| TC ID    | Action                                                                  | Expected result                                                                                  | Pass |
| -------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | :--: |
| TC-O-50  | Open `/assr?view=settings` (renamed Service Maintenance)                | Page loads with all four picker managers + Default assignee                                       | [ ]  |
| TC-O-51  | Edit AKEMI commission_normal_pct from 14 → 15 in Project Maintenance    | Save → all active AKEMI projects' auto cost lines recompute (commission tier rule honoured)       | [ ]  |
| TC-O-52  | Verify boost tier still fires when GP ≥ 57% AND sales ≥ RM 130k           | Boosted projects show 17% commission; others 15%                                                  | [ ]  |

---

## §2 — Sales Person (PIC-scoped)

> [!summary]
> Critical scope test. Sales Person sees only projects where they
> (or their direct manager) are the PIC. The list endpoint filters
> via `COALESCE(p.pic_id, p.created_by) IN (self.id, manager_id)`.

### Visibility

| TC ID    | Action                                                                  | Expected result                                                                                  | Pass |
| -------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | :--: |
| TC-S-01  | Login as Sales Person; open `/projects`                                  | Only own + manager's projects visible; total count matches PIC-scope SQL                          | [ ]  |
| TC-S-02  | Filter by brand they have access to                                     | Filter applies on top of scope                                                                    | [ ]  |
| TC-S-03  | Direct-link to a project they don't own (e.g. type the URL manually)    | 404 Not found (NOT 403 — scope returns "not found" so existence isn't leaked)                     | [ ]  |
| TC-S-04  | Open a project where their manager is PIC                               | Detail page loads; `_access.level = "full"`                                                       | [ ]  |
| TC-S-05  | Open the calendar                                                        | Only scoped projects render as bars                                                               | [ ]  |

### Limited access view

| TC ID    | Action                                                                  | Expected result                                                                                  | Pass |
| -------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | :--: |
| TC-S-10  | Open a project where they're scoped but NOT the PIC (manager-owned)     | Detail loads with `_access.level = "limited"`; finance panel hidden; Cost columns hidden          | [ ]  |
| TC-S-11  | Try to add a finance line on a limited project                          | Add Finance button absent OR returns 403                                                          | [ ]  |
| TC-S-12  | View the chat panel on a limited project                                | Chat visible; can post via `projects.chat`                                                        | [ ]  |

### Quick-log workflow (the new feature)

| TC ID    | Action                                                                  | Expected result                                                                                  | Pass |
| -------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | :--: |
| TC-S-20  | Open the project's Sales section                                         | "+ Quick Log" amber button visible next to "+ New Sale"                                            | [ ]  |
| TC-S-21  | Click "+ Quick Log", enter amount=1500, ref=HC9999, save                | Quick log saves; toast "Quick log saved — complete details on the Sales page when you have time"   | [ ]  |
| TC-S-22  | Verify project headline Sales total ticks up by 1500 immediately        | Updated total visible without page refresh                                                        | [ ]  |
| TC-S-23  | Verify the row appears in project Sales section with "Quick log" pill   | Yellow pill in Customer column + small "Complete" link                                            | [ ]  |
| TC-S-24  | Verify the project finance ledger shows description "Quick log · HC9999" | Not the raw "(quick log) · HC9999" sentinel                                                       | [ ]  |
| TC-S-25  | Try to submit the quick-log via Submit icon                              | 400 toast: "Fill customer details before submitting"                                              | [ ]  |
| TC-S-26  | Navigate to /sales (Sales Entries page) — Quick Logs tab                | Tab badge shows pending count; the row appears with prominent "Complete" button                   | [ ]  |
| TC-S-27  | Click "Complete" on the row                                             | EntryPanel opens; customer name field empty (sentinel stripped); Save & submit disabled            | [ ]  |
| TC-S-28  | Type "Sarah Lim", Save & submit                                         | Button enables on first keystroke; row promotes to `submitted`; pill swap to standard "submitted"  | [ ]  |
| TC-S-29  | Verify project total still 1500 (single-record, no double count)        | Total unchanged after promotion                                                                    | [ ]  |
| TC-S-30  | Repeat TC-S-21 with no `ref_no`                                         | Frontend blocks save with toast "Ref No is required" (server stays permissive — see backend POST)  | [ ]  |

### Project chat + checklist

| TC ID    | Action                                                                  | Expected result                                                                                  | Pass |
| -------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | :--: |
| TC-S-40  | Post a chat message on a scoped project                                  | Message visible; `projects.chat` honoured                                                         | [ ]  |
| TC-S-41  | Tick a non-gated checklist item                                          | Status flips to `done`; activity log entry                                                        | [ ]  |
| TC-S-42  | Try to tick a `projects.approve`-gated item (e.g. "3D approved")         | Click is gated; message indicates approval required                                               | [ ]  |
| TC-S-43  | Try to archive a project from detail page                                | Archive button hidden OR 403 — only `projects.manage` allowed                                     | [ ]  |
| TC-S-44  | Try to change brand or event_type                                        | Edit blocked — only `projects.manage`                                                             | [ ]  |

---

## §3 — Sales Director (narrow verbs, PIC-scoped)

> [!summary]
> Sales Director can see + chat + tick on any scoped project but
> **cannot** edit project config. Verifies mig 047's narrow verbs.

| TC ID    | Action                                                                  | Expected result                                                                                  | Pass |
| -------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | :--: |
| TC-D-01  | Open `/projects` as Sales Director                                       | Only PIC-scoped rows visible                                                                       | [ ]  |
| TC-D-02  | Open a project, post a chat message                                     | Posts successfully (`projects.chat`)                                                              | [ ]  |
| TC-D-03  | Tick a checklist item                                                    | Saves (`projects.checklist.tick`)                                                                 | [ ]  |
| TC-D-04  | Try to add a finance line                                                | Blocked — no `projects.write`                                                                     | [ ]  |
| TC-D-05  | Try to create a new project                                              | Button hidden OR 403                                                                              | [ ]  |
| TC-D-06  | Try to edit the project's name inline                                   | Blocked — read-only                                                                               | [ ]  |
| TC-D-07  | Try to log a sale (sales.write held)                                    | Sales section visible; quick-log + new-sale work                                                  | [ ]  |

---

## §4 — Designer / Ops (no PIC scope, has approve)

| TC ID    | Action                                                                  | Expected result                                                                                  | Pass |
| -------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | :--: |
| TC-DG-01 | Login; open `/projects`                                                  | All projects visible (no PIC scope)                                                              | [ ]  |
| TC-DG-02 | Tick a `projects.approve`-gated checklist item                          | Saves (gate honoured)                                                                             | [ ]  |
| TC-DG-03 | Edit project finance line                                                | Saves (`projects.write` held)                                                                     | [ ]  |
| TC-DG-04 | Try to archive a project                                                 | Blocked — no `projects.manage`                                                                    | [ ]  |
| TC-DG-05 | Try to edit checklist templates in Project Maintenance                  | Blocked — no `projects.manage`                                                                    | [ ]  |

---

## §5 — Driver / Dispatcher (no project access — negative tests)

| TC ID    | Action                                                                  | Expected result                                                                                  | Pass |
| -------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | :--: |
| TC-DR-01 | Login as Driver; observe sidebar                                         | Projects nav entry hidden                                                                          | [ ]  |
| TC-DR-02 | Type `/projects` directly                                                | Guard blocks; redirect to home or 403                                                              | [ ]  |
| TC-DR-03 | Try API call `GET /api/projects`                                         | 403                                                                                               | [ ]  |
| TC-DR-04 | Open a trip linked to a project — verify the project link is read-only or hidden | Project deeplink either absent or rendered as plain text                                          | [ ]  |

---

## §6 — Project Maintenance (admin only)

> [!summary]
> Picker management for brands, event types, organizers, venues,
> checklist templates, and cost rates. All gated by
> `projects.manage`.

| TC ID    | Action                                                                  | Expected result                                                                                  | Pass |
| -------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | :--: |
| TC-M-01  | Open `/projects?tab=maintenance` as Owner / Admin                       | Page loads with: Brands, Event Types, Organizers, Venues, Cost Rates, Checklist                   | [ ]  |
| TC-M-02  | Add a new brand "MYLATEX" (per mig 063)                                  | Saves; brand picker on new-project form shows MYLATEX                                              | [ ]  |
| TC-M-03  | Hide a venue (soft-delete via Trash icon)                               | Venue disappears from picker; existing projects keep the value                                    | [ ]  |
| TC-M-04  | Reorder venues via drag handle / arrow buttons                          | Order persists; picker reflects new sort_order                                                    | [ ]  |
| TC-M-05  | Add a checklist template item                                           | Saves; new projects of that event_type seed it                                                    | [ ]  |
| TC-M-06  | Edit an AKEMI cost rate (transport_pct → 5)                              | Save; auto cost lines recompute on every active AKEMI project; toast confirms count               | [ ]  |
| TC-M-07  | Login as Sales Person, attempt to open `/projects?tab=maintenance`      | Tab not visible; URL navigation 403s                                                              | [ ]  |

---

## §7 — Cross-cutting

### Calendar overflow popover (mig 2026-05 fix)

| TC ID    | Action                                                                  | Expected result                                                                                  | Pass |
| -------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | :--: |
| TC-X-01  | Find a calendar cell with > 3 project bars                              | "+N more" appears                                                                                  | [ ]  |
| TC-X-02  | Click "+N more"                                                          | Popover lists hidden projects with code + name                                                     | [ ]  |
| TC-X-03  | Click a project in the popover                                           | Navigates to project detail; popover dismisses                                                     | [ ]  |
| TC-X-04  | Toggle the same "+N more" twice                                          | First click opens; second click closes (toggle behaviour)                                          | [ ]  |

### Auto cost-line engine (mig 063)

| TC ID    | Action                                                                  | Expected result                                                                                  | Pass |
| -------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | :--: |
| TC-X-10  | Add a sales line of RM 100k to an AKEMI project                          | Auto rows added: transport (4k), merchandise (2k), commission (14k normal OR 17k boost)           | [ ]  |
| TC-X-11  | Add COGS = RM 50k to that same project                                  | GP = (100k - 50k) / 100k = 50% → boost tier should NOT fire (< 57% threshold)                     | [ ]  |
| TC-X-12  | Reduce COGS to RM 40k → GP becomes 60%                                   | Boost tier fires → commission increases to 17%; auto rows update on save                          | [ ]  |
| TC-X-13  | Void the sales line                                                      | All three auto rows disappear (recompute hits sales=0 → purgeAuto)                                 | [ ]  |
| TC-X-14  | Try to edit an auto row directly via API PATCH                          | 400 with "auto rows are managed by the cost-rate engine" — manual edits blocked                   | [ ]  |
| TC-X-15  | Change a project's brand from AKEMI → ZANOTTI                            | Recompute on next finance change applies ZANOTTI rates (15% boost at GP ≥ 56%)                    | [ ]  |

### State + venue cleanup (mig 2026-05)

| TC ID    | Action                                                                  | Expected result                                                                                  | Pass |
| -------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | :--: |
| TC-X-20  | Open new-project form, click State picker                                | Only the 16 canonical entries (13 negeri + KL/PUTRAJAYA/LABUAN), all UPPERCASE                    | [ ]  |
| TC-X-21  | Verify no stray "IPOH", "KUANTAN", "SEREMBAN", "Kuala Lumpur" in dropdown | Cities rolled into PERAK, PAHANG, NEGERI SEMBILAN respectively; KL replaces "Kuala Lumpur"        | [ ]  |
| TC-X-22  | Verify "Midvalley Mega Mall" was merged into "MID VALLEY"                | Only one MID VALLEY venue in picker; 4 legacy projects retagged                                   | [ ]  |

---

## §8 — Sign-off

| Round       | Tester        | Date         | Pass count | Fail count | Notes                          |
| ----------- | ------------- | ------------ | :--------: | :--------: | ------------------------------ |
| Round 1     |               |              |            |            |                                |
| Round 2     |               |              |            |            |                                |
| Final       |               |              |            |            |                                |

> [!success] Acceptance criteria
> All Owner / Admin tests pass + all Sales Person scope tests pass +
> calendar popover works + cost-rate engine math matches the rate
> card. Driver / Dispatcher negative tests must show the Projects
> tab is unreachable.

## Cross-references

- [[Modules/Projects]] — module overview
- [[Modules/Project Maintenance]] — picker administration
- [[Auth & ACL]] — permission catalogue
- [[PIC Scoping]] — row-level scope mechanics
- [[Decisions]] — design rationale for stage flow + ACL choices
