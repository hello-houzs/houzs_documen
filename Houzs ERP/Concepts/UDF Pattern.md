---
tags: [houzs, concept, schema]
updated: 2026-04-27
---

# UDF Pattern (User-Defined Fields)

> [!abstract] Idea in one sentence
> Two tables — `udf_fields` and `udf_values` — let admins add fields to a record type without writing a migration.

## When to reach for it

Reach for UDF when:

- Field set is **policy**, not **structure** (e.g. *"Sales wants to track lead source for now"*)
- Admins need to add or rename without a deploy
- Reporting on the field is rare or scoped

Don't reach for it when:

- The field is queried in `WHERE` for hot list endpoints (UDF is JOIN-heavy)
- The field has hard referential integrity needs (foreign keys can't live on a UDF value)

In practice: [[Sales]] entries use it. [[Projects]] core fields don't — they're structural.

## Tables

```sql
CREATE TABLE udf_fields (
  id            INTEGER PRIMARY KEY,
  entity_type   TEXT NOT NULL,        -- 'sales_entry', 'project', ...
  key           TEXT NOT NULL,        -- machine name, e.g. 'lead_source'
  label         TEXT NOT NULL,        -- display, e.g. 'Lead source'
  type          TEXT NOT NULL,        -- 'text' | 'number' | 'date' | 'select' | 'currency'
  options_json  TEXT,                 -- for select: JSON array of choices
  required      INTEGER NOT NULL DEFAULT 0,
  sort_order    INTEGER NOT NULL DEFAULT 0,
  active        INTEGER NOT NULL DEFAULT 1,
  UNIQUE(entity_type, key)
);

CREATE TABLE udf_values (
  field_id      INTEGER NOT NULL REFERENCES udf_fields(id),
  entity_id     INTEGER NOT NULL,
  value_text    TEXT,
  PRIMARY KEY (field_id, entity_id)
);
```

> [!note] Single value column
> All values are stored as `TEXT`. Type info comes from `udf_fields.type`; the writer is responsible for casting before save (e.g. ISO format for dates).

## Read/write helper

`backend/src/services/customFields.ts::writeCustomFields(entityType, entityId, payload)`:

1. Loads active fields for the entity type
2. Filters payload to known keys
3. Casts values per type
4. Upserts into `udf_values`

The list endpoint hydrates by joining and pivoting in JS — fine at SMB scale; revisit if a UDF-heavy entity ever needs server-side filtering.

## Frontend rendering

`pages/Sales.tsx` renders a dynamic form: it fetches the field list, iterates, and renders the right input per `type`. Adding a field is two clicks for the admin, zero work for the engineer.

## Future extensions

- **Projects UDF.** Same pattern, different `entity_type`. Useful for one-off campaign trackers without polluting the core schema.
- **Search.** Surface UDF values in [[Notifications & Chat|global search]] when their `searchable` flag is on (column not added yet).

## See also

- [[Sales]] — the current consumer
- [[Project Maintenance]] — structurally similar, but bound to known fields


---

## Concrete reference

### Real table names

The actual tables are `udf_fields` (definitions, keyed by `table_name`) and `udf_values` (per-row values). The early-comment in `041_sales_entries.sql` confirms the wiring:

> *Field customisation reuses the existing UDF mechanism (backend/src/routes/udf.ts). Admins add fields via the UDF UI with `table_name='sales_entries'` and `row_key=<entry.id>`.*

### Where it's wired today

| Consumer            | `table_name` value | Notes                                              |
| ------------------- | ------------------ | -------------------------------------------------- |
| [[Sales]]           | `'sales_entries'`  | Entry form renders from this dynamically           |
| (none on projects)  | —                  | Projects use a fixed schema today; UDF on the [[Roadmap]] |

### Backend route surface

`backend/src/routes/udf.ts` (separate from the consumer routes):

- `GET /udf/fields?table_name=...` — list active fields for a table
- `POST /udf/fields` — admin only (`udf.manage`)
- `PATCH /udf/fields/:id` — rename, reorder, toggle active
- `DELETE /udf/fields/:id`
- `GET /udf/values/:table/:row` — pivoted values for a row
- `POST /udf/values/:table/:row` — bulk upsert

### Permission

`udf.manage` (`Manage custom fields`). Not in any of the role presets — admins grant it explicitly.

### Frontend rendering

`frontend/src/components/UdfManager.tsx` is the admin grid. `UdfCell.tsx` is the per-cell renderer used in dynamic tables. The Sales entry panel inlines the field rendering rather than using `UdfCell` because the form layout is bespoke.

### Type → input map

| `udf_fields.type` | Input element                        |
| ----------------- | ------------------------------------ |
| `text`            | `<input type="text">`                |
| `number`          | `<input type="number">`              |
| `currency`        | `<input>` with masked decimal        |
| `date`            | `<input type="date">` (ISO format)   |
| `select`          | `<select>` populated from `options_json` |

All values land in `udf_values.value_text` as text — the type tells the renderer how to interpret it.
