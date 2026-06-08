---
tags:
  - houzs
  - module
  - notifications
  - chat
updated: 2026-04-30
---

# Notifications & Chat

> [!summary]
> Polling-driven realtime. The bell shows unread-only with a "View all" footer; project chat polls every 3 s; presence is in the navbar. No WebSockets — see [[Polling Strategy]] for the rationale.

## The pieces

```
NotificationsProvider           ← polls /api/notifications?unread=1 every 30s
        │
        ├── NotificationBell    ← popover, direction + align props (top navbar safe)
        │
        ├── BrowserPushSink     ← invisible; fires native banners
        │
        └── unread_by_project   ← per-project badges in [[Projects]] list
```

## Bell endpoint

`GET /api/notifications`

| Param      | Default | Meaning                                            |
| ---------- | ------- | -------------------------------------------------- |
| `unread`   | `0`     | `1` filters to unread (LEFT JOIN `project_reads`)  |
| `limit`    | `20`    | max 100                                            |
| `offset`   | `0`     | for the `/notifications` Load-more page            |
| `since`    | —       | optional cursor                                    |

Response shape:

```json
{
  "feed": [...],
  "unread_by_project": { "12": 3, "47": 1 },
  "total_unread": 4,
  "has_more": true
}
```

> [!note] Self-exclusion
> The query excludes the caller's own activity rows (`act.user_id != me`). Otherwise every chat send would self-notify.

## Read receipts

Per-user × per-project, stored in `project_reads.last_read_at` (migration `045_project_reads.sql`). Unread filter:

```sql
LEFT JOIN project_reads pr ON pr.project_id = p.id AND pr.user_id = ?
WHERE act.created_at > COALESCE(pr.last_read_at, '1970-01-01')
```

`POST /projects/:id/read` upserts the timestamp. The chat component fires this on mount and on user-driven scroll-to-bottom.

## Project chat

| Feature                         | Implementation                              |
| ------------------------------- | ------------------------------------------- |
| Layout                          | Right bubbles for self, left for others     |
| Grouping                        | 5-min window with same author               |
| System messages                 | Centred, muted                              |
| Polling                         | 3 s interval, paused on `visibilitychange`  |
| Auto-scroll                     | `wasAtBottomRef` tracks scroll position     |
| "N new ↓" chip                  | Shows when new messages land while scrolled |
| Dedupe                          | `liveById` Map merges polled rows           |

## Browser push

`BrowserPushSink` is a sibling of the provider that subscribes to the same updates and calls `new Notification(...)` for new entries when permission is granted. Opt-in: the user has to click the prompt once.

## /notifications page

Full-feed page with **All** / **Unread** tabs. Paginated via `offset`. The bell's "View all →" footer links here. Unread badge in the sidebar/navbar uses `total_unread` from the same provider.

## Presence

Separate hook (`usePresence`) hits a different endpoint that returns currently-active members. Two surfaces:

- [[Architecture|TopNavbar]] → `PresenceIndicator` (compact, popover)
- Sidebar → `PresencePanel` (richer, hover popover)

Both hide the row entirely while loading or when no one is online — avoids flashing "0 online".

## See also

- [[Polling Strategy]] · [[Projects]] · [[Decisions#Polling vs WebSocket]]


---

## Concrete reference

### Bell feed query (real SQL from `routes/notifications.ts`)

```sql
SELECT act.id, act.project_id, act.action, act.from_value, act.to_value,
       act.note, act.created_at,
       act.user_id, u.name AS user_name,
       p.code AS project_code, p.name AS project_name, p.brand
  FROM project_activity act
  JOIN projects p          ON p.id = act.project_id
  LEFT JOIN project_reads pr ON pr.project_id = p.id AND pr.user_id = ?  -- only when unread=1
  LEFT JOIN users u        ON u.id = act.user_id
 WHERE p.archived_at IS NULL
   AND act.archived_at IS NULL
   AND (act.user_id IS NULL OR act.user_id != ?)              -- exclude self
   AND COALESCE(p.pic_id, p.created_by) IN (?, ?)             -- PIC scope (when scoped)
   AND act.created_at > ?                                     -- since cursor (optional)
   AND act.created_at > COALESCE(pr.last_read_at, '1970-01-01')  -- only when unread=1
 ORDER BY act.created_at DESC, act.id DESC
 LIMIT ? OFFSET ?
```

The route fetches `LIMIT + 1` rows so it can return `has_more` without a second `COUNT(*)` query.

### Per-project unread counts

Run as a separate query (so the bell can paint dots on the [[Projects]] list):

```sql
SELECT p.id AS project_id, COUNT(*) AS unread_count
  FROM projects p
  JOIN project_activity a    ON a.project_id = p.id
  LEFT JOIN project_reads pr ON pr.project_id = p.id AND pr.user_id = ?
 WHERE p.archived_at IS NULL
   AND a.archived_at IS NULL
   AND (a.user_id IS NULL OR a.user_id != ?)
   AND a.created_at > COALESCE(pr.last_read_at, '1970-01-01')
   AND COALESCE(p.pic_id, p.created_by) IN (?, ?)             -- PIC scope when applicable
 GROUP BY p.id
HAVING COUNT(*) > 0
```

`total_unread` is the sum across `unread_by_project`.

### `useNotifications` provider — real shape

From `frontend/src/hooks/useNotifications.tsx`:

```ts
const POLL_INTERVAL_MS = 30_000;

interface NotificationItem {
  id: number;
  project_id: number;
  project_code: string | null;
  project_name: string | null;
  brand: string | null;
  action: string;
  from_value: string | null;
  to_value: string | null;
  note: string | null;
  user_id: number | null;
  user_name: string | null;
  created_at: string;
}

interface Ctx {
  feed: NotificationItem[];
  unreadByProject: Record<number, number>;
  totalUnread: number;
  reload: () => void;
  lastTick: number;   // bumps when a fresh payload lands; BrowserPushSink watches this
}
```

Bell calls: `GET /api/notifications?unread=1&limit=20`. The full `/notifications` page calls without `unread=1` and paginates with `offset`.

### `BrowserPushSink` trigger

The sink subscribes to `lastTick` and the previous feed length. When a new tick arrives with extra items, it fires `new Notification(...)` per new item — but only if `Notification.permission === "granted"` and the tab is hidden (no point banner-spamming a focused tab).

### Project chat polling

Cadence: `setInterval(poll, 3000)` from `frontend/src/pages/Projects.tsx::ProjectChat`. The component:

1. Fetches `GET /:id/activity?since=<lastSeenISO>` every 3 s
2. Merges into a `liveById: Map<number, ActivityItem>` for dedupe
3. Tracks `wasAtBottomRef` via a scroll listener
4. Auto-scrolls only if the user was at the bottom
5. Shows a "N new ↓" chip otherwise
6. Calls `POST /:id/read` on mount + on user-driven scroll-to-bottom

Pause: a `visibilitychange` listener kills the interval when `document.hidden` and restarts on focus.


---

## Floating chat widget (added)

> [!summary]
> Bottom-right FAB on every page (except `/projects/:id`). Click → bottom-sheet panel with two views: a list of recently-active projects and an inline chat. Same bubbles, same polling, same mark-read as the project-detail aside — just a faster way to triage and reply without navigating.

### Files

| File                                              | Role                                                  |
| ------------------------------------------------- | ----------------------------------------------------- |
| `frontend/src/components/ProjectChat.tsx`         | Extracted from `Projects.tsx`. `activity` + `height` are now optional; self-fetches history when `activity` is undefined |
| `frontend/src/components/FloatingChatWidget.tsx`  | FAB + portal panel + list/chat views                  |
| `frontend/src/App.tsx`                            | Mounts `<FloatingChatWidget />` next to `<BrowserPushSink />` |

### List view data path

The bell context only returns `?unread=1` items, which made the list go empty as soon as the user caught up. The widget runs its own fetch on open + on `notifs.lastTick` against `/api/notifications?limit=50` (no unread filter) so projects with active chat stay visible after read. `unreadByProject` from the bell still drives the per-row badges.

Each row's title now shows `CODE — DD/MM/YYYY` where the date is the project's `start_date` (event date). Backend `routes/notifications.ts` joins `p.start_date AS project_start_date` and `p.end_date AS project_end_date` into the feed for this purpose.

### Visibility gates

- Hidden if `!can("projects.read")`
- Hidden on `/projects/:id` (the same chat already lives in the detail aside)
- Driver-only users never reach `Layout`, so it never renders for them

### Project chat self-fetch

When mounted without `activity` (the floating widget case), `ProjectChat` calls `GET /api/projects/:id/activity` once on mount to bootstrap history. After the first send, it re-fetches once to make the new bubble appear before the next 3-second poll tick. Project detail still passes pre-loaded activity, so it sees zero behavioural change.

### Notification feed shape additions

`NotificationItem` (in `frontend/src/hooks/useNotifications.tsx`) now carries:

```ts
project_start_date: string | null;
project_end_date:   string | null;
```

Joined server-side from `projects` columns of the same name.


---

## Engagement piggyback (mig 055)

The bell poll now also carries Houzs Points snapshot data. Same 30 s cadence, no new poller.

### Payload extension

`GET /api/notifications` JSON gained three optional fields, read from a single `SELECT` against `users` at the end of the handler:

```ts
points_balance?:  number;   // earned pool
gifting_balance?: number;   // monthly gifting allowance
current_streak?:  number;   // consecutive qualified ISO weeks
```

The `useNotifications` provider reads them off the payload and exposes them through context as `pointsBalance` / `giftingBalance` / `currentStreak`. The `<PointsChip>` topbar component (mounted in `TopNavbar` on `lg+` and in `MobileTopBar` on small screens) reads from there directly — no second hook, no additional fetch.

### `NotificationsPayload` shape — current

```ts
interface NotificationsPayload {
  feed: NotificationItem[];
  unread_by_project: Record<number, number>;
  total_unread: number;
  has_more?: boolean;
  // Houzs Points (mig 055) — piggybacked so the topbar chip + gamification
  // page header don't need a second round-trip.
  points_balance?:  number;
  gifting_balance?: number;
  current_streak?:  number;
}
```

### Why piggyback

The numbers move slowly (a gift here and there during the day; streak refreshes once nightly). Polling them at the bell's cadence is plenty fresh, the extra `SELECT` is negligible, and the alternative would be a second polling hook just to render two numbers in the topbar. Same pattern as `unread_by_project`. See [[Decisions#Cron piggyback for engagement balances]].

### Topbar pill linkage

The two pills inside `<PointsChip>` link directly into the new gamification surface:

| Pill                 | Target                           |
| -------------------- | -------------------------------- |
| Coins + balance      | `/gamification?sub=activity`     |
| Flame + streak count | `/gamification?sub=streak`       |

When `currentStreak > 0` the flame pill switches to `text-warning-text` (warm amber) so the active streak reads as alive at a glance.

See [[Modules/Engagement]] for the rest of the points system.
