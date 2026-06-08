---
tags: [hookka, concept, production, manufacturing]
updated: 2026-04-27
---

# Production Departments

> [!summary]
> Eight departments form the production graph. **Bedframes and sofas traverse all eight** in a fixed dependency order. **Accessories skip production entirely.** Each work order spawns one job card per piece × per applicable department. The dept tracker UI groups by department band; each band has its own colour token (`dept.fabCut`, `dept.fabSew`, …) for instant recognition on the floor.

## The dependency graph

```
Fab Cut → Fab Sew → Foam Bonding ─┐
                                   ├── Upholstery → Packing
Wood Cut → Framing ───────────────┘
              ↘ Webbing ───────────┘
```

```mermaid
flowchart LR
    FC[Fab Cut]      --> FS[Fab Sew]
    FS               --> FB[Foam Bonding]
    WC[Wood Cut]     --> FR[Framing]
    FR               --> WB[Webbing]
    FB               --> UP[Upholstery]
    FR               --> UP
    WB               --> UP
    UP               --> PK[Packing]
```

## Department list

| #   | Name           | Token            | Notes                                                       |
| --- | -------------- | ---------------- | ----------------------------------------------------------- |
| 1   | Fab Cut        | `dept.fabCut`    | Roll cuts to panel cuts                                     |
| 2   | Fab Sew        | `dept.fabSew`    | Panels → covers + cushion shells                            |
| 3   | Foam Bonding   | `dept.foamBond`  | Foam + dacron lamination                                    |
| 4   | Wood Cut       | `dept.woodCut`   | Sheet stock to dimensioned timbers                          |
| 5   | Framing        | `dept.framing`   | Wood frames assembled                                       |
| 6   | Webbing        | `dept.webbing`   | Suspension webbing on frames                                |
| 7   | Upholstery     | `dept.uphol`     | Foam + sewn cover + frame → finished form                   |
| 8   | Packing        | `dept.packing`   | Wrapping, labelling, ready-for-delivery                     |

## Which products use which departments

| Category         | Departments traversed                                       |
| ---------------- | ----------------------------------------------------------- |
| Bedframe (BF)    | All 8 — both `Divan` and `HB` go through                    |
| Sofa (SF)        | All 8 — Base, Cushion, Arm 1, Arm 2 each get their own cards |
| Accessory        | **None** — stock-only, never enters production              |
| Custom Order     | **Configurable** — clerk picks subset at SO entry           |

> [!info]
> The graph above is the **maximum**. A custom order may route through e.g. `Fab Cut → Fab Sew → Packing`. The `bom`/route metadata on the SO line decides which depts apply.

## Department state on a job card

Each job card has:

```sql
job_cards (
  id TEXT PRIMARY KEY,
  work_order_id TEXT NOT NULL,
  department TEXT NOT NULL,        -- 'FAB_CUT', 'FAB_SEW', …
  piece_index INTEGER NOT NULL,    -- 0-based within the WO
  status TEXT NOT NULL,            -- PENDING, IN_PROGRESS, DONE, BLOCKED
  assigned_user_id TEXT,           -- worker assignment
  started_at TEXT,
  completed_at TEXT,
  notes TEXT,
  …
)
```

A WO is **complete in a dept** when every job card for that (WO, dept) is `DONE`.
A WO is **complete overall** when its last applicable dept is complete.
A plan is **READY** when all its WOs are complete overall.

## Floor entry — per-piece stepper

Workers don't bulk-complete. They tick off cards one by one via the **per-piece stepper** in the worker view. This:
- Keeps an honest `completed_at` per piece (used for throughput dashboards).
- Lets the next dept pull pieces as they're released, instead of waiting for a whole WO.
- Surfaces stalls earlier (one slow piece doesn't get hidden in a "WO done" bulk action).

See: [[Worker Stations]] for the UI.

## Tracker / Overview matrix

The Production Overview shows a department-grid view: rows = WOs (or grouped SO lines), columns = depts. Each cell shows the WO's progress at that dept (`12 / 12`, `7 / 12`, etc.) coloured by the dept band.

For multi-module sofa lines, the matrix expands a parent row into N child rows so each module's variant is visible. See [[Multi-Module Sofa Lines]].

## Routing for custom orders

Custom Orders pick their dept route at SO entry. Stored on the line:

```sql
sales_order_items (
  …
  custom_route_json TEXT,   -- e.g. '["FAB_CUT","FAB_SEW","PACKING"]'
  …
)
```

The confirm flow reads this and only generates job cards for the listed depts.

## Critical legacy reference

The Apps Script's six-pass auto-fill encoded department dependencies as colour transitions in a 39-col grid. **Don't port that.** Use the relational state above. The *rules* (which dept follows which) are unchanged; the *shape* is.

See [[Decisions#ADR-003 — Don't port Apps Script literally]].

See also: [[Production]] · [[Worker Stations]] · [[Confirm-to-Job-Cards Pipeline]] · [[Multi-Module Sofa Lines]]
