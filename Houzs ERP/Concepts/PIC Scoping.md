---
tags:
  - houzs
  - concept
  - acl
  - security
updated: 2026-04-28
---

# PIC Scoping

> [!abstract] Idea in one sentence
> Each project has a **Person-In-Charge** (PIC). A scoped user — typically a sales rep — sees their own projects plus those of their direct manager. Nothing else.

## The mechanic

```mermaid
flowchart TD
    Subgraph[Project list query] --> Check{user.scope_to_pic?}
    Check -->|no| Unscoped[Return all visible]
    Check -->|yes| Scope[WHERE COALESCE pic_id created_by IN self, manager_id]
```

The SQL fragment, repeated across `list`, `calendar`, `finance/by-project`, `finance/lines`:

```sql
COALESCE(p.pic_id, p.created_by) IN (?, ?)
```

`?, ?` bind to `[user.id, user.manager_id]`. The `COALESCE` handles legacy projects where `pic_id` is null — they fall back to `created_by`, which `043_backfill_project_pic.sql` already populated for historical rows.

## Why one-hop

Every additional reporting hop multiplies query complexity. A 2-hop walk needs a recursive CTE or a denormalised `manager_path` column. Two reasons we stopped at one:

1. **Org shape.** The current org tree is shallow — a manager and their direct reports. No layer below sales reps.
2. **Predictability.** A flat scope is auditable: a sales rep can see *me + my boss*. No surprises.

If the org deepens, options are documented on the [[Roadmap]].

## Access level vs scope

These are different:

| Concept       | Question it answers                        |
| ------------- | ------------------------------------------ |
| **Scope**     | Which rows appear in the list?             |
| **Access level** | What does *this* row's detail render?   |

A scoped user *can* see their PIC's projects (scope passes) but only renders the **limited** view (no finance lines, restricted edits). The detail endpoint returns:

```json
{ "_access": { "level": "limited", "is_pic": false, "scoped": true } }
```

Both layers compose — neither is sufficient alone.

## What can a sales rep do?

After live SQL touch-ups (the seed migration's `INSERT OR IGNORE` skipped these on already-existing rows):

- ✅ Read projects in scope
- ✅ Write checklist items
- ✅ Send chat messages
- ✅ Create / edit their own [[Sales]] entries
- ❌ See finance lines on PIC-owned projects
- ❌ Reassign PIC

## Failure modes seen

| Symptom                          | Cause                                                  |
| -------------------------------- | ------------------------------------------------------ |
| "Sales can't access projects"    | Role missing `projects.read`                           |
| "Can't write checklist or chat"  | Role missing `projects.write`                          |
| Empty calendar but list works    | Calendar route forgot the COALESCE filter (now fixed)  |

## See also

- [[Auth & ACL]] — verb permissions vs scope
- [[Team & Org Chart]] — where `manager_id` is set
- [[Decisions#Org chart drives ACL]]


---

## The actual code

`backend/src/services/projectAcl.ts` is 62 lines total. The whole mechanic:

```ts
export function getProjectPicScope(user: AuthUser): number[] | null {
  if (!user.scope_to_pic) return null;
  const ids: number[] = [];
  if (user.id) ids.push(user.id);
  if (user.manager_id) ids.push(user.manager_id);
  return ids;
}

function effectivePicId(project: { pic_id: number | null; created_by?: number | null }): number | null {
  if (project.pic_id != null) return project.pic_id;
  return project.created_by ?? null;
}

export function projectAccessLevel(user, project): "full" | "limited" {
  if (!user.scope_to_pic) return "full";
  if (effectivePicId(project) === user.id) return "full";
  return "limited";
}

export function canSeeProject(user, project): boolean {
  if (!user.scope_to_pic) return true;
  const pic = effectivePicId(project);
  if (pic == null) return false;
  if (pic === user.id) return true;
  if (user.manager_id && pic === user.manager_id) return true;
  return false;
}
```

## Three return shapes from `getProjectPicScope`

| Return     | Meaning                                              | Caller behaviour                                  |
| ---------- | ---------------------------------------------------- | ------------------------------------------------- |
| `null`     | Role isn't scoped (admin, owner, ops, finance)       | Run unfiltered query                              |
| `[ids]`    | Scoped user with at least one PIC id resolvable      | Apply `WHERE COALESCE(pic_id, created_by) IN (?)` |
| `[]`       | Scoped user with no manager + no self.id (rare)      | Short-circuit to empty list — don't even query    |

The third case is why `notifications.ts` checks `picScope.length === 0` before building the SQL clause:

```ts
const picScope = getProjectPicScope(user);
if (picScope && picScope.length === 0) {
  return c.json({ feed: [], unread_by_project: {}, total_unread: 0, has_more: false });
}
```

## Where the SQL fragment lives

`COALESCE(p.pic_id, p.created_by) IN (...)` is duplicated across:

- `routes/projects.ts` — list (line ~318)
- `routes/projects.ts` — finance/by-project (line ~1037)
- `routes/projects.ts` — finance/lines (line ~1202)
- `routes/notifications.ts` — feed query
- `routes/notifications.ts` — unread-count query

Five places. Extracting to a helper that returns `{ where, binds }` is a high-leverage chore — see [[Roadmap]].


---

## Brand scope (mig 049)

The PIC one-hop rule is now AND-ed with a **brand allow-list** on the user. Effective scope for a `scope_to_pic` user:

```
projects WHERE
  COALESCE(p.pic_id, p.created_by) IN (self.id, manager_id)   -- pic dimension
  AND
  (p.brand IS NOT NULL AND p.brand IN (<self_and_manager's user_brands>))   -- brand dimension
```

Both clauses must pass. An empty brand allow-list (no rows in `user_brands` for self OR manager) short-circuits to **zero results** — admins must configure brands explicitly. Unbranded projects are deliberately invisible to scoped users.

### Schema

```sql
-- mig 049
CREATE TABLE user_brands (
  user_id    INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  brand      TEXT    NOT NULL,
  created_at TEXT DEFAULT (datetime('now')),
  PRIMARY KEY (user_id, brand)
);
CREATE INDEX idx_user_brands_brand ON user_brands(brand);
```

`brand` is TEXT (no FK) — soft-references `project_brands.name` to match the existing `projects.brand` pattern from mig 044. Validation against the canonical brand list happens in the route layer when admins edit user brands.

### Manager-inheritance UNION

`services/auth.ts::hydrateAuthUser` builds `brand_scope` via a single Drizzle query:

```ts
const ids = managerId ? [row.id, managerId] : [row.id];
const rows = await db
  .select({ brand: user_brands.brand })
  .from(user_brands)
  .where(inArray(user_brands.user_id, ids));
brandScope = Array.from(new Set(rows.map((r) => r.brand)));
```

Why UNION instead of fallback-only: a rep can have brands of their own (specialisation case) on top of what the director carries. The set semantics handle both — reps without their own brands inherit the director's; reps with extras get the union.

### `getProjectScope` (replaces `getProjectPicScope`)

```ts
export interface ProjectScope {
  pic_ids: number[];   // [self.id, manager_id] dropping nulls
  brands: string[];    // user_brands UNION
}

export function getProjectScope(user: AuthUser): ProjectScope | null {
  if (!user.scope_to_pic) return null;
  const pic_ids = [user.id, user.manager_id].filter(Boolean) as number[];
  const brands = user.brand_scope ?? [];
  return { pic_ids, brands };
}
```

`getProjectPicScope` kept as a thin shim returning `pic_ids` only — back-compat for callers that haven't been updated to also bind the brand list.

### `canSeeProject` updated

```ts
export function canSeeProject(user, project): boolean {
  if (!user.scope_to_pic) return true;
  const pic = effectivePicId(project);
  if (pic == null) return false;
  const inPicLine = pic === user.id || (user.manager_id != null && pic === user.manager_id);
  if (!inPicLine) return false;
  const brands = user.brand_scope ?? [];
  if (brands.length === 0) return false;
  if (!project.brand) return false;
  return brands.includes(project.brand);
}
```

A project with no brand is invisible to scoped users. Set the brand to make it appear.

### PIC validation on POST/PATCH

Brand inheritance does **not** extend PIC eligibility. `routes/projects.ts::canPicProjectBrand` checks the picked user's *own* `user_brands` rows directly:

```ts
const rows = await db
  .select({ one: user_brands.user_id })
  .from(user_brands)
  .where(and(eq(user_brands.user_id, picUserId), eq(user_brands.brand, brand)))
  .limit(1);
return rows.length > 0;
```

A rep can SEE projects via inheritance, but to BE assigned PIC of a brand they need that brand on their own row. Same migration, different rule — visibility is generous, ownership is strict.

### Where the AND clause now lives

Updated callers (Drizzle and raw SQL coexist for now):

- `services/projects.ts::listProjects` — `f.brand_scope` AND-clause next to `f.pic_scope`
- `routes/projects.ts` calendar/events — same AND-clause built inline
- `routes/notifications.ts` — feed + unread count, both clauses

Five sites became three (project list / calendar / notifications) once the helper centralised. The old SQL fragment `COALESCE(p.pic_id, p.created_by) IN (...)` is still hand-written in those three sites; full helper extraction stays on the [[Roadmap]].

### Failure modes — refreshed

| Symptom                                              | Cause                                                                |
| ---------------------------------------------------- | -------------------------------------------------------------------- |
| Director sees their projects, rep sees nothing       | Rep had no `user_brands` row AND wasn't yet inheriting from manager. Fixed by mig 049's UNION rule (manager_id contributes to brand_scope) |
| Scoped user sees nothing despite being PIC           | Project has `brand = NULL`. Set the brand to make it visible.        |
| 403 on PIC assignment despite seeing the project     | PIC eligibility uses self-only lookup — assigning user lacks brand on their own row. Add the brand directly. |
| New brand added in Project Maintenance, not visible  | Browser session AuthUser cached pre-update. Log out / wait for next session refresh — `hydrateAuthUser` runs per-session lookup. |


---

## Brand inheritance via UNION (refresh)

The first cut of `brand_scope` (mig 049) only read the user's own `user_brands` rows. That broke as soon as a Sales Rep was created with no brands of their own — they'd see nothing despite their director carrying the brand list.

The fix in `services/auth.ts::hydrateAuthUser`:

```ts
const ids = managerId ? [row.id, managerId] : [row.id];
const rows = await db
  .select({ brand: user_brands.brand })
  .from(user_brands)
  .where(inArray(user_brands.user_id, ids));
brandScope = Array.from(new Set(rows.map((r) => r.brand)));
```

Reps now inherit their director's brand list automatically. They can also hold extra brands of their own (specialisation case) — set semantics handle the merge.

This mirrors the `pic_ids` rule: same one-hop, same `[self, manager]` shape. The pattern is now load-bearing across both dimensions of the scope.
