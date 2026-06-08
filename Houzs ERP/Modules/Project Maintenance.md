---
tags:
  - houzs
  - module
  - admin
updated: 2026-04-28
---

# Project Maintenance

> [!summary]
> Admin surface for the dropdown values used across [[Projects]]. Brands, event types — anything that used to be a CHECK enum or a hard-coded array now lives in a maintenance table behind this page.

## Why it exists

When Sales said "we have a new brand," the dev cycle used to be:

1. Edit a CHECK constraint in a migration
2. Edit a TS array on the frontend
3. Deploy

That's three coupled changes for one new value. Project Maintenance moves all of that to runtime config.

## Managers on the page

| Manager            | Backs which field             |
| ------------------ | ----------------------------- |
| `BrandManager`     | `projects.brand_id`           |
| `EventTypeManager` | `projects.event_type_id`      |

Each manager is a small inline-editable list:

- 8-swatch palette for colours (brands)
- Active toggle (soft-delete; preserves historical references)
- Inline rename
- Add/remove buttons

## Brand migration story

Migration `044_brand_config.sql` is the interesting one. SQLite can't drop a CHECK constraint directly, so the migration:

1. Creates `project_brands` and seeds the existing 6 values
2. Creates a new `projects` table without the CHECK
3. Copies all 1 row of historical data across (it was a fresh deploy)
4. Drops the old `projects`, renames the new one
5. Recreates indexes

The full-table-rebuild pattern is documented in SQLite's official migration guide; we use it whenever a constraint needs to disappear.

## Idempotency

Adds use `INSERT OR IGNORE`-style guards on name. The frontend disables the Add button if the typed name already exists. Both are needed — fast-clicking Add can otherwise produce duplicates before the new row appears.

## See also

- [[Projects]] · [[UDF Pattern]] · [[Decisions]]


---

## Concrete reference

### `project_brands` schema (`044_brand_config.sql`)

```sql
CREATE TABLE project_brands (
  id         INTEGER PRIMARY KEY AUTOINCREMENT,
  name       TEXT NOT NULL UNIQUE,
  color      TEXT NOT NULL DEFAULT '64748b',  -- 6-char hex, no '#'
  sort_order INTEGER NOT NULL DEFAULT 0,
  active     INTEGER NOT NULL DEFAULT 1,
  created_at TEXT DEFAULT (datetime('now'))
);
```

### Seeded brands (with hex)

| Brand           | Hex      | sort_order |
| --------------- | -------- | :--------: |
| AKEMI           | `10b981` | 10         |
| ZANOTTI         | `3b82f6` | 20         |
| DUNLOPILLO      | `8b5cf6` | 30         |
| ERGOTEX         | `f59e0b` | 40         |
| MY SOFA FACTORY | `ec4899` | 50         |
| AKEMI C&C       | `06b6d4` | 60         |

These match the original CHECK enum that lived in `021_projects.sql`. Soft-delete via `active = 0`; the column stays in projects so historical rows keep their label.

### `project_event_types` schema (`021_projects.sql`)

```sql
CREATE TABLE project_event_types (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  slug TEXT NOT NULL UNIQUE,             -- 'solo' | 'exhibition'
  name TEXT NOT NULL,                    -- display label
  default_template_id INTEGER,           -- → project_checklist_templates.id
  sort_order INTEGER DEFAULT 0,
  active INTEGER NOT NULL DEFAULT 1,
  created_at TEXT DEFAULT (datetime('now'))
);
```

Each event type points at a default checklist template; new projects of that type clone the template's items into `project_checklist`.

### Endpoints (8 handlers in `routes/projects.ts`)

| Method | Path                  | Permission           |
| ------ | --------------------- | -------------------- |
| GET    | `/event-types`        | (public — list)      |
| POST   | `/event-types`        | `projects.manage`    |
| PATCH  | `/event-types/:id`    | `projects.manage`    |
| DELETE | `/event-types/:id`    | `projects.manage`    |
| GET    | `/brands`             | (public — list)      |
| POST   | `/brands`             | `projects.manage`    |
| PATCH  | `/brands/:id`         | `projects.manage`    |
| DELETE | `/brands/:id`         | `projects.manage`    |

### The full-table rebuild

`044_brand_config.sql` is the longest interesting migration in the repo. The mechanics:

1. `DROP INDEX` on every `idx_projects_*` (else SQLite carries them to the new table with the wrong shape)
2. `CREATE TABLE projects_rebuild` — same columns minus the brand CHECK, plus FK declarations for `event_type_id` and `pic_id`
3. `INSERT INTO projects_rebuild (...) SELECT ... FROM projects` — explicit column list on both sides
4. `DROP TABLE projects` then `RENAME projects_rebuild TO projects`
5. Recreate all 6 indexes

This pattern is the only way to drop a CHECK in SQLite. Migration `036_drop_legacy_suppliers.sql` did the same dance for a different reason. Worth knowing for next time.

### Adding a new lookup table — the playbook

When the next dropdown comes (e.g. lead sources, venue categories), the steps are:

1. New migration: `CREATE TABLE project_<thing>` with `id, name, color, sort_order, active`
2. If replacing a CHECK enum, do the full-table rebuild dance
3. New `<Thing>Manager` component in `pages/ProjectMaintenance.tsx`
4. New 4-endpoint set (`GET`, `POST`, `PATCH`, `DELETE`) in `routes/projects.ts`
5. Wire the project create/edit form to read from the new lookup

Step 2 is the only step worth pausing on. The other four are mechanical.


---

## Checklist drag-and-drop reorder (added)

> [!summary]
> The default-checklist editor used to expose the raw `seq` integer as an editable input. It's now a drag handle (`GripVertical`) plus up / down chevron buttons, with optimistic local order.

### Frontend (`pages/ProjectMaintenance.tsx::ChecklistItemsEditor`)

- Each row gets a drag handle, ChevronUp, ChevronDown, position number (1, 2, 3 — display only, not editable).
- HTML5 native drag-and-drop on the `<li>`. Source row dims (`opacity-40`); drop target highlights (`bg-accent-soft/40`).
- Up / down arrows disable at the edges.
- Local `localOrder` state mirrors server data and overrides while a reorder is in flight, so the UI feels instant.
- Failure path: toast + `q.reload()` reverts to server truth.

### Backend (`routes/projects.ts`)

New endpoint:

```
PUT /api/projects/checklist-templates/:id/items/reorder
Body:  { ids: number[] }   // new display order
Auth:  projects.manage
```

Renumbers `seq` in steps of 10 (`10, 20, 30, …`) so a future fine-grained insert can pick a value between two existing rows without another full renumber. Scoped via `WHERE id = ? AND template_id = ?` so a stray id from another template is a silent no-op rather than a security hole.

The previous per-row PATCH-`seq` flow is still wired but no longer surfaced — the dispatcher never needs to touch raw seq numbers.
