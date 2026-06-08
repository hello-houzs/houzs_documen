---
tags:
  - houzs
  - module
  - gamification
  - engagement
  - points
updated: 2026-05-04
---

# Engagement (Houzs Points)

> [!summary]
> Bonusly-style peer recognition layered on top of the existing activity log. Two pools per user (`points_balance` accumulates, `gifting_balance` resets monthly), an append-only ledger, weekly ISO streaks, a cached leaderboard, and a brass topbar chip linking into the new `/gamification` page. Phase 1 of three — phases 2 (award shop) and 3 (innovation + suggestion boxes) are drafted in [[Roadmap]] but not built yet.

## Where it lives

```
backend/
├── src/db/migrations/055_houzs_points.sql   # 4 tables + 4 user columns
├── src/db/schema.ts                         # Drizzle defs for all 4 tables
├── src/services/points.ts        ~570 LOC   # award/transfer/spend/streak/leaderboard
├── src/routes/gamify.ts          ~310 LOC   # 11 endpoints under /api/gamify
├── src/routes/notifications.ts              # +3 fields piggybacked on the bell poll
├── src/services/auth.ts                     # AuthUser carries balances + streak
└── wrangler.toml                            # adds "0 0 1 * *" cron for monthly reset

frontend/
├── src/pages/Gamification.tsx    ~510 LOC   # 3 sub-tabs: ?sub=leaderboard|streak|activity
├── src/components/SendPointsButton.tsx ~245 LOC   # popover gift trigger
├── src/components/StreakBoard.tsx ~115 LOC  # 26-week heatmap
├── src/components/PointsChip.tsx  ~65 LOC   # topbar pill (points + streak)
├── src/hooks/useNotifications.tsx           # +3 fields in payload + context
├── src/components/TopNavbar.tsx             # mounts PointsChip on lg+
├── src/components/Layout.tsx                # mounts compact PointsChip on mobile top bar
├── src/components/Sidebar.tsx               # NAV_TABS adds Engagement entry (Trophy icon)
└── src/App.tsx                              # /gamification route (no Guard wrapper)
```

## The two pools

| Column                    | Type    | What it is                                                       |
| ------------------------- | ------- | ---------------------------------------------------------------- |
| `users.points_balance`    | INTEGER | Earned, accumulating. Future award-shop spend. Never sendable.   |
| `users.gifting_balance`   | INTEGER | Monthly allowance. Resets on the 1st of each month. Sendable only. |
| `users.gifting_reset_at`  | TEXT    | `YYYY-MM-01`. Idempotency key for the monthly cron.              |
| `users.current_streak`    | INTEGER | Computed by `recomputeWeeklyStreaks` — consecutive qualified weeks ending this week. |

The two columns are **caches** — the source of truth is `point_transactions`. All writes happen through `services/points.ts`; nothing else mutates these columns directly.

## Append-only ledger (`point_transactions`)

```
id · user_id · pool · delta · reason · ref_type · ref_id · counterparty_user_id · note · created_at
```

`pool` is `earned` or `gifting`. `delta` is signed (positive = credit, negative = debit). Indexed on `(user_id, created_at DESC)` for the activity tab and `(reason, created_at DESC)` for the streak rollup.

| `reason`              | What it represents                                                   |
| --------------------- | -------------------------------------------------------------------- |
| `gift_sent`           | Debit on the gifting pool when a peer gift is sent                   |
| `gift_received`       | Credit on the earned pool for the recipient (counts toward streak)   |
| `upvote_received`     | Credit when an idea-box post is upvoted (Phase 3 wiring; counts toward streak) |
| `innovation_shipped`  | Credit when a submitter's innovation reaches `shipped` (Phase 3)     |
| `suggestion_approved` | Credit when a suggestion reaches `approved` (Phase 3)                |
| `redeem`              | Debit when an award is redeemed (Phase 2)                            |
| `redeem_refund`       | Credit balancing a cancelled redemption (Phase 2)                    |
| `monthly_reset`       | The cron's gift-pool refill, one row per user per month              |
| `admin_adjust`        | Manual override via `POST /admin/adjust`                             |

## Streak mechanic

Weekly, not daily — the metric is "did you get >= N gifts/upvotes this ISO week" where N defaults to 5 (admin-tunable in `gamify_settings.streak_weekly_threshold`).

`user_streak_weeks` holds one row per `(user_id, iso_week)`. The nightly cron's `recomputeWeeklyStreaks(env)`:

1. Selects ledger rows with `reason IN ('gift_received', 'upvote_received')`, groups by `user_id × iso_week`, totals the count.
2. Upserts `user_streak_weeks` and stamps `qualified = upvotes_count >= threshold`.
3. Walks each user's history backward from the current ISO week and sets `users.current_streak` = the run length of consecutive qualified weeks ending at this week.

The 26-week `<StreakBoard>` heatmap (`?sub=streak`) reads the last 26 weeks of `user_streak_weeks` for the caller. Square intensity is `upvotes_count`; qualified weeks render with a brass ring.

Why 26 weeks: a daily GitHub-style 365-cell grid is misleading because the metric is weekly. Half a year is enough to show any meaningful pattern at one cell per week.

## Leaderboard cache

`leaderboard_cache(scope, period, computed_at, rows_json)` — `scope` is `company` or `department:{id}`, `period` is `week` / `month` / `all`. `getLeaderboardCached(env, scope, period, maxAgeMs=900_000)` reads the cache; on miss or stale (default 15 min) it recomputes by ranking `SUM(delta) WHERE pool = 'earned' AND delta > 0` over the period.

The daily cron's `refreshAllLeaderboards(env)` precomputes every (scope × period) combo once per night so the first hit is always warm. The 15-minute staleness cap absorbs in-day gift activity.

`rows_json` shape: `[{ user_id, name, department_name, points, streak, rank }]`, top 50.

## Topbar chip

`<PointsChip>` (`frontend/src/components/PointsChip.tsx`) renders two adjacent pills:

- **Coins icon + points balance** — links to `/gamification?sub=activity`
- **Flame icon + current streak** — links to `/gamification?sub=streak`. The flame goes warm-amber (`text-warning-text`) when the streak is positive.

Mounted in two places:

- `TopNavbar.tsx` (desktop, `lg+`) before the divider in front of `PresenceIndicator`
- `Layout.tsx::MobileTopBar` (compact mode, hides the `pts` suffix below `xl`) in the right cluster ahead of `GlobalSearchTrigger`

Both surfaces read from the existing `useNotifications` context — no second poll. See [[Polling Strategy]].

## Endpoints (`/api/gamify`, all under `requireAuth`)

| Method   | Path                          | Notes                                                                       |
| -------- | ----------------------------- | --------------------------------------------------------------------------- |
| `GET`    | `/me`                         | Personal snapshot — balances, streak, company rank                          |
| `GET`    | `/leaderboard`                | `?scope=company\|mine\|department:N&period=week\|month\|all` — cached       |
| `GET`    | `/transactions`               | `?limit=N` — recent ledger rows for self with hydrated counterparty name    |
| `GET`    | `/streak`                     | Last 26 ISO weeks of `user_streak_weeks` + threshold + current_streak        |
| `POST`   | `/gift`                       | `{ to_user_id, amount, note }` — atomic 4-statement batch via `transfer()`   |
| `GET`    | `/recipients`                 | `?q=` — typeahead-friendly search across active users for the picker        |
| `GET`    | `/departments`                | Departments list for the leaderboard scope dropdown                          |
| `GET`    | `/settings`                   | Read-open — every authed user sees the current point values + thresholds    |
| `PATCH`  | `/settings`                   | Admin only (`*`)                                                             |
| `POST`   | `/admin/adjust`               | Admin only — `{ user_id, delta, note }`                                      |
| `POST`   | `/admin/recompute-streaks`    | Admin only — manual cron rerun                                               |
| `POST`   | `/admin/reset-gifting`        | Admin only — manual monthly-reset rerun                                      |
| `POST`   | `/admin/refresh-leaderboards` | Admin only — manual cache rebuild                                            |

Per [[Decisions#No permission gates on user-facing gamification]], read + send are not permission-gated: every authenticated user can view the leaderboard and send a gift. Admin endpoints check `hasPermission(user.permissions, "*")`.

## Polling payload extension

`GET /api/notifications` (the existing 30 s bell poll) returns three additional fields read from a single `SELECT` against `users`:

```ts
points_balance?: number;
gifting_balance?: number;
current_streak?: number;
```

`useNotifications` exposes them as `pointsBalance` / `giftingBalance` / `currentStreak`. Zero new poll mechanisms added — this is the same trick used for `unread_by_project`.

## Crons

```
0  2  * * *   →  daily   →  recomputeWeeklyStreaks + refreshAllLeaderboards (in waitUntil)
0  0  1 * *   →  monthly →  resetMonthlyGifting   (added in mig 055)
```

`resetMonthlyGifting` is keyed on `gifting_reset_at = YYYY-MM-01`. A second run in the same calendar month no-ops; missing one cron run doesn't double-grant on the next.

## Settings keys (seeded in mig 055)

| Key                            | Default | Effect                                                  |
| ------------------------------ | ------- | ------------------------------------------------------- |
| `monthly_gifting_amount`       | `100`   | gifting refill on the 1st                               |
| `streak_weekly_threshold`      | `5`     | min upvotes/gifts received per ISO week to qualify      |
| `points.innovation_shipped`    | `500`   | award when an innovation reaches `shipped` (Phase 3)    |
| `points.suggestion_approved`   | `50`    | award when a suggestion reaches `approved` (Phase 3)    |
| `points.upvote_received`       | `5`     | award when your idea is upvoted (Phase 3)               |
| `points.gift_min`              | `5`     | floor on a single gift                                  |
| `points.gift_max`              | `100`   | ceiling on a single gift                                |

Stored as TEXT, parsed on read by `services/points.ts::getSettings`.

## See also

- [[Polling Strategy]] — why the topbar chip + balances ride the existing 30 s poll
- [[Decisions#Houzs Points two-pool model]]
- [[Decisions#No permission gates on user-facing gamification]]
- [[Roadmap]] — Phase 2 (award shop) and Phase 3 (idea boxes) are drafted there


---

## Phase 2 — Award shop (mig 056)

> [!summary]
> Real-prize redemption with admin fulfilment. Catalog rows carry `cost_points`, optional `stock` (NULL = unlimited), and an R2-backed image. Redemptions move pending → shipped → delivered (or cancelled with a balance refund). Open to every authed user for browse + redeem; admin endpoints gated by `*`.

### Tables (mig 056)

```sql
CREATE TABLE awards (
  id           INTEGER PRIMARY KEY AUTOINCREMENT,
  name         TEXT NOT NULL,
  description  TEXT,
  cost_points  INTEGER NOT NULL,
  stock        INTEGER,                  -- NULL = unlimited
  image_r2_key TEXT,                     -- key in POD_BUCKET; NULL = no image
  active       INTEGER NOT NULL DEFAULT 1,
  sort_order   INTEGER NOT NULL DEFAULT 0,
  created_at   TEXT DEFAULT (datetime('now')),
  updated_at   TEXT DEFAULT (datetime('now'))
);

CREATE TABLE award_redemptions (
  id            INTEGER PRIMARY KEY AUTOINCREMENT,
  award_id      INTEGER NOT NULL REFERENCES awards(id),
  user_id       INTEGER NOT NULL REFERENCES users(id),
  cost_points   INTEGER NOT NULL,        -- snapshot at time of redeem
  status        TEXT NOT NULL DEFAULT 'pending'
                  CHECK (status IN ('pending','shipped','delivered','cancelled')),
  shipping_addr TEXT,
  admin_note    TEXT,
  created_at    TEXT DEFAULT (datetime('now')),
  shipped_at    TEXT,
  delivered_at  TEXT,
  cancelled_at  TEXT,
  cancelled_by  INTEGER REFERENCES users(id),
  ledger_tx_id  INTEGER REFERENCES point_transactions(id)
);
```

`cost_points` snapshots on the redemption row so a future price change doesn't retroactively rewrite history. `ledger_tx_id` cross-links the row to its `point_transactions` audit entry.

### Endpoints (`/api/awards`)

| Method   | Path                                  | Gate         | Notes                                                                |
| -------- | ------------------------------------- | ------------ | -------------------------------------------------------------------- |
| `GET`    | `/`                                   | auth         | Active items only, sorted by `sort_order`                            |
| `GET`    | `/admin`                              | `*`          | All items including hidden (`active = 0`)                            |
| `POST`   | `/`                                   | `*`          | `{ name, cost_points, stock?, sort_order? }` — creates a new award   |
| `PATCH`  | `/:id`                                | `*`          | Partial update on any column                                         |
| `DELETE` | `/:id`                                | `*`          | Soft delete via `active = 0`                                         |
| `PUT`    | `/:id/image`                          | `*`          | Raw binary upload to R2 (`POD_BUCKET`); stores key as `award/{id}/{ts}-{name}` |
| `GET`    | `/:id/image`                          | auth         | Streams the image bytes via `r2.get`. Cache: 5 min.                  |
| `POST`   | `/:id/redeem`                         | auth         | Atomic spend + stock decrement + `redemption` insert. Stock race fixes refund. |
| `GET`    | `/redemptions/mine`                   | auth         | Self list                                                            |
| `GET`    | `/redemptions`                        | `*`          | Admin queue, optional `?status=` filter                              |
| `POST`   | `/redemptions/:id/ship`               | `*`          | Sets `shipped_at`                                                    |
| `POST`   | `/redemptions/:id/deliver`            | `*`          | Sets `delivered_at`                                                  |
| `POST`   | `/redemptions/:id/cancel`             | `*`          | Refunds points (`redeem_refund` ledger row), restores stock if tracked |

### Race-safe stock decrement

```sql
UPDATE awards SET stock = stock - 1 WHERE id = ? AND stock > 0
```

If `meta.changes === 0` after the UPDATE, two redemptions raced past the pre-check; the handler posts a `redeem_refund` ledger row to the user and returns 409.

### Frontend

- `?sub=shop` tab in `pages/Gamification.tsx` — grid of cards (image, name, cost, stock badge). Disabled / locked styling when balance is short or stock is zero.
- `RedeemModal` shows balance before / cost / balance after, optional `shipping_addr`. Confirm calls `POST /api/awards/:id/redeem`, toasts the result, reloads `useNotifications` so the topbar chip shows the new balance instantly.
- `MyRedemptions` strip mounted atop the Activity tab — recent redemptions with status icons (Clock / Truck / CheckCircle2 / XCircle).
- `pages/GamificationAdmin.tsx` mounted at `/gamification/admin` — two sub-tabs:
  - **Catalog** — inline row editor with image upload, name / description / cost / stock, save / hide / delete actions. Hide flips `active`; delete is soft (preserves redemption history).
  - **Redemptions** — `DataTable` queue with status filter chips, per-row Mark shipped / Mark delivered / Cancel buttons gated by current status.
- `components/AwardImage.tsx` — auth-aware image renderer. Award images are behind the bearer token, so `<img src>` cannot fetch them directly; the component uses `api.fetchBlobUrl` and renders from a blob URL (same pattern as POD photos).

### Sidebar

The flat Engagement entry was promoted to a group with four children. See [[#Sidebar grouping (mig 057)]] below — added at the same time the idea boxes were wired in.

---

## Phase 3 — Innovation + Suggestion boxes (mig 057)

> [!summary]
> Two distinct surfaces sharing a polymorphic vote table. Each post earns the submitter Houzs Points when it reaches a terminal positive status; each upvote credits the post's author and counts toward their weekly streak (the streak rollup query already includes `'upvote_received'` in its IN-list, so wiring was a one-line `points.award(...)` per surface — no further plumbing).

### Tables (mig 057)

```sql
CREATE TABLE innovations (
  id             INTEGER PRIMARY KEY AUTOINCREMENT,
  user_id        INTEGER NOT NULL REFERENCES users(id),
  title          TEXT NOT NULL,
  body           TEXT NOT NULL,
  tags           TEXT,                      -- comma-separated
  status         TEXT NOT NULL DEFAULT 'review'
                 CHECK (status IN ('review','accepted','in_progress','shipped','declined')),
  decided_by     INTEGER REFERENCES users(id),
  decided_at     TEXT,
  decline_reason TEXT,
  awarded_at     TEXT,                      -- idempotency key for the shipped award
  created_at     TEXT DEFAULT (datetime('now'))
);

CREATE TABLE suggestions (
  id             INTEGER PRIMARY KEY AUTOINCREMENT,
  user_id        INTEGER NOT NULL REFERENCES users(id),
  title          TEXT NOT NULL,
  body           TEXT,                      -- nullable; one-liners welcome
  status         TEXT NOT NULL DEFAULT 'review'
                 CHECK (status IN ('review','approved','declined')),
  decided_by     INTEGER REFERENCES users(id),
  decided_at     TEXT,
  decline_reason TEXT,
  awarded_at     TEXT,
  created_at     TEXT DEFAULT (datetime('now'))
);

CREATE TABLE votes (
  id          INTEGER PRIMARY KEY AUTOINCREMENT,
  target_type TEXT NOT NULL CHECK (target_type IN ('innovation','suggestion')),
  target_id   INTEGER NOT NULL,
  user_id     INTEGER NOT NULL REFERENCES users(id),
  created_at  TEXT DEFAULT (datetime('now')),
  UNIQUE (target_type, target_id, user_id)
);
```

### Surface comparison

|                       | Innovation                                                          | Suggestion                                              |
| --------------------- | ------------------------------------------------------------------- | ------------------------------------------------------- |
| Scope                 | Strategic ideas: build / explore / improve                          | Operational fixes — "this annoys me"                    |
| Status flow           | review → accepted → in_progress → shipped → declined                | review → approved → declined                            |
| Body                  | Required + tags                                                     | Optional one-liner                                      |
| Earning trigger       | `shipped` → `points.innovation_shipped` (default 500)               | `approved` → `points.suggestion_approved` (default 50)  |
| Idempotency           | `awarded_at` stamped on first transition; re-entering doesn't duplicate | Same                                                |

### Endpoints (`/api/innovations` + `/api/suggestions`, identical shape)

| Method   | Path                  | Gate    | Notes                                                                  |
| -------- | --------------------- | ------- | ---------------------------------------------------------------------- |
| `GET`    | `/`                   | auth    | List with `vote_count` + `has_voted` flag, optional `?status=`         |
| `POST`   | `/`                   | auth    | Submit a new post                                                      |
| `GET`    | `/:id`                | auth    | Detail with hydrated submitter + decider names                         |
| `POST`   | `/:id/vote`           | auth    | Upvote — UNIQUE constraint dedupes, awards `upvote_received` to author |
| `DELETE` | `/:id/vote`           | auth    | Untoggle. Does NOT refund the upvote points (anti-toggle-spam)         |
| `POST`   | `/:id/decision`       | `*`     | Set status. On `shipped`/`approved` (and `awarded_at IS NULL`), awards points and stamps `awarded_at` |

### Frontend

- `pages/Innovations.tsx` (`/innovations`) — strategic-idea page with Lightbulb eyebrow callout explaining the 5-stage pipeline. Submit form requires body, exposes a tags chip input.
- `pages/Suggestions.tsx` (`/suggestions`) — operational-fix page, shorter form with optional one-line body.
- `components/IdeaList.tsx` — shared list + voting + admin decision panel + submit form. Renders both surfaces from the same generic shape; the page passes `target` (`'innovation'` or `'suggestion'`) plus a `statuses` enum. Sort: active items first (review / accepted / in_progress), then by votes desc, then newest first. Shipped + approved + declined items rank below the live triage.

The IdeaList row card has a Reddit-style left-rail upvote button — large brass square, fills accent on press, animates on click. Status badge (with icon: Clock / CheckCircle2 / Hourglass / Rocket / XCircle) sits top-right of the title. Click anywhere on the row to expand; the expansion shows full body, decline reason (if any), and the admin decision panel for `*` users (chip strip of every status + optional decline-reason input).

### Sidebar grouping (mig 057)

The flat `Engagement` sidebar entry was promoted to a `groupId="engagement"` parent with four children, slotted between Team and Settings:

```ts
{
  label: "Engagement",
  icon: Trophy,
  groupId: "engagement",
  children: [
    { to: "/gamification",         label: "Houzs Points",  icon: Trophy },
    { to: "/gamification?sub=shop",label: "Award Shop",    icon: ShoppingBag },
    { to: "/innovations",          label: "Innovations",   icon: Lightbulb },
    { to: "/suggestions",          label: "Suggestions",   icon: MessageCircle },
  ],
}
```

No `perm` field — every authed user sees every entry. Mobile MenuModal mirrors the tree from `NAV_TABS` automatically.

## File-size deltas (Phase 2 + 3, 2026-04-30)

| File                                                   | LOC    | Notes                                                  |
| ------------------------------------------------------ | -----: | ------------------------------------------------------ |
| `backend/src/routes/awards.ts`                         |   ~410 | New — 12 endpoints                                     |
| `backend/src/routes/innovations.ts`                    |   ~205 | New — 6 endpoints                                      |
| `backend/src/routes/suggestions.ts`                    |   ~205 | New — 6 endpoints                                      |
| `backend/src/db/migrations/056_award_shop.sql`         |    ~55 | 2 tables + indexes                                     |
| `backend/src/db/migrations/057_idea_boxes.sql`         |    ~70 | 3 tables + indexes                                     |
| `frontend/src/pages/GamificationAdmin.tsx`             |   ~470 | New — catalog editor + redemption queue                |
| `frontend/src/pages/Innovations.tsx`                   |    ~40 | New — IdeaList wrapper                                 |
| `frontend/src/pages/Suggestions.tsx`                   |    ~35 | New — IdeaList wrapper                                 |
| `frontend/src/components/IdeaList.tsx`                 |   ~530 | New — shared list/vote/decision/submit                 |
| `frontend/src/components/AwardImage.tsx`               |    ~60 | New — auth-aware blob image                            |
| `frontend/src/pages/Gamification.tsx`                  |   ~810 | +Shop tab + RedeemModal + MyRedemptions strip          |

## Settings keys still load-bearing

| Key                            | Now wired                                          |
| ------------------------------ | -------------------------------------------------- |
| `points.innovation_shipped`    | `routes/innovations.ts` decision handler           |
| `points.suggestion_approved`   | `routes/suggestions.ts` decision handler           |
| `points.upvote_received`       | Both vote handlers                                 |
| `points.gift_min` / `gift_max` | `services/points.ts::transfer` validation           |


---

## Cron consolidation (2026-04-30, post-deploy)

The dedicated `0 0 1 * *` monthly trigger was dropped — Cloudflare's free-plan trigger cap rejected the 4-cron config at deploy time. `resetMonthlyGifting` is already idempotent on `users.gifting_reset_at = YYYY-MM-01`, so it now runs inside the daily 02:00 batch alongside `recomputeWeeklyStreaks` and `refreshAllLeaderboards`. It no-ops 30/31 days a month and grants exactly once on the 1st.

```
0 2 * * *   →  daily   →  recomputeWeeklyStreaks
                          + refreshAllLeaderboards
                          + resetMonthlyGifting   (idempotent on YYYY-MM-01)
```

Three crons total now: `*/5` (SO pull), `*/30` (PO pull), `0 2` (daily batch). The reverse trigger remains: if a future engagement feature needs another scheduled job, fold it into the existing daily slot rather than adding a 4th line.


---

## Profile pictures (mig 058)

> [!summary]
> Per-user avatar stored in R2, surfaced as a circular crop everywhere a name appears. Reuses the same auth-aware-blob-URL pattern as award images. The avatar is plumbed through every endpoint that returns a `user_*` join — leaderboard rows, idea-box authors, project chat, notifications feed, team list, mobile profile tab.

### Schema (mig 058)

```sql
ALTER TABLE users ADD COLUMN profile_pic_r2_key TEXT;  -- nullable; NULL = initials fallback
```

R2 key shape: `profile-pic/{user_id}/{ts}-{filename}`. Same `POD_BUCKET` binding as PODs and award images — no `wrangler.toml` change.

### Endpoints (`/api/users/me`, `/api/users/:id`)

| Method   | Path                          | Gate    | Notes                                                              |
| -------- | ----------------------------- | ------- | ------------------------------------------------------------------ |
| `PUT`    | `/me/profile-pic`             | auth    | Raw binary upload, 10 MB cap, image MIME allowlist                 |
| `DELETE` | `/me/profile-pic`             | auth    | Clears `profile_pic_r2_key`, keeps R2 object (orphan; cleanup TBD) |
| `GET`    | `/:id/profile-pic`            | auth    | Streams via `r2.get`. Cache: 5 min                                 |

The GET route is keyed by user id (not "me") so anyone can render anyone's avatar — same trust model as the existing Team page (every authed user can see who works here).

### `<Avatar>` component (`frontend/src/components/Avatar.tsx`)

- Accepts `userId`, `name`, `profilePicR2Key`, `size`, `ring`, `className`.
- `cacheKey = ?k=${encodeURIComponent(profilePicR2Key)}` busts the blob URL on re-upload — the URL changes only when the R2 key changes.
- Initials fallback when `profilePicR2Key` is null. Two-letter capital from `name`, brass-tinted background.
- Uses `api.fetchBlobUrl(...)` — same auth-aware blob URL trick as `<AwardImage>`.

### Wired into

| Surface                                                        | Notes                                                          |
| -------------------------------------------------------------- | -------------------------------------------------------------- |
| `pages/Profile.tsx`                                            | Self-edit: avatar + camera-overlay upload, remove button       |
| `pages/Team.tsx` Members + OrgCard                             | 36 px circle ahead of role/dept                                |
| `components/ProjectChat.tsx`                                   | 32 px next to author/email + timestamp                         |
| `components/NotificationBell.tsx`                              | 28 px on each feed-item link                                   |
| `components/MobileTabBar.tsx`                                  | Bottom-bar Profile slot renders the user's own avatar (with `ring={isActive}`) instead of the generic `CircleUser` icon |
| `pages/Gamification.tsx` leaderboard rows                      | 32 px ahead of name                                            |
| `components/IdeaList.tsx`                                      | 24 px on the row's submitter line                              |

### Backend SELECT plumbing

The avatar shows only if every join through to the user's row also reads `profile_pic_r2_key`. Missing the column anywhere makes that surface fall back to initials. The required SELECTs are now:

- `services/auth.ts` — `getUserBySession`, `getUserById`
- `routes/users.ts` — `GET /` (team list), `GET /:id`
- `routes/projects.ts` — project_activity, project chat hydration
- `routes/notifications.ts` — feed query
- `routes/gamify.ts` — `recipients`, leaderboard rows (also in `services/points.ts::computeLeaderboard`)
- `routes/innovations.ts` + `routes/suggestions.ts` — list and detail SELECTs
- `routes/ideaAttachments.ts` — uploader column

If a future surface adds an avatar but it doesn't render, the missing `u.profile_pic_r2_key` in the underlying SELECT is the first thing to check.

---

## Idea attachments (mig 059)

> [!summary]
> Innovations and suggestions can carry files (decks, sketches, screenshots, voice memos). One polymorphic `idea_attachments` table backs both surfaces — same shape as `votes` from mig 057. Owner of the idea or admin can upload / remove; everyone who can see the idea can download.

### Schema (mig 059)

```sql
CREATE TABLE idea_attachments (
  id            INTEGER PRIMARY KEY AUTOINCREMENT,
  target_type   TEXT NOT NULL CHECK (target_type IN ('innovation','suggestion')),
  target_id     INTEGER NOT NULL,
  r2_key        TEXT NOT NULL,
  file_name     TEXT NOT NULL,
  content_type  TEXT,
  size_bytes    INTEGER,
  uploaded_by   INTEGER NOT NULL REFERENCES users(id),
  created_at    TEXT DEFAULT (datetime('now')),
  archived_at   TEXT
);

CREATE INDEX idx_idea_attachments_target ON idea_attachments(target_type, target_id, archived_at);
CREATE INDEX idx_idea_attachments_uploaded_by ON idea_attachments(uploaded_by);
```

Soft-archive via `archived_at`. R2 keys persist (orphan cleanup is on the [[Roadmap]]).

### Endpoints (`/api/idea-attachments`)

| Method   | Path                   | Gate                                              | Notes                                                       |
| -------- | ---------------------- | ------------------------------------------------- | ----------------------------------------------------------- |
| `GET`    | `/`                    | auth                                              | `?target=innovation&target_id=N` returns active rows        |
| `PUT`    | `/:target/:id`         | auth (owner of idea OR `*`)                       | Raw binary, 25 MB cap, ext allowlist                        |
| `GET`    | `/:id/blob`            | auth                                              | Streams via `r2.get`                                        |
| `DELETE` | `/:id`                 | auth (uploader OR owner of idea OR `*`)           | Soft-archive — sets `archived_at`                           |

R2 key shape: `idea-attach/{target}/{id}/{ts}-{name}`.

Ext allowlist: pdf, png, jpg, jpeg, gif, webp, mp4, mov, mp3, m4a, wav, doc, docx, xls, xlsx, ppt, pptx, txt, csv, zip. Anything else 415s.

### Frontend

`<IdeaAttachments target=… targetId=… isOwner=…>` is mounted in `IdeaList.tsx`'s expanded row. Renders:

- A horizontal strip of attachment chips — file icon, name, formatted size (`formatBytes`).
- Click chip → `Download` icon: `api.fetchBlobUrl(/api/idea-attachments/:id/blob)` + invisible `<a download>`.
- Owner / admin sees a `+` chip that opens a hidden `<input type="file">`.
- Owner / admin sees a `Trash2` button on each chip.
- List is fetched lazily on row expand — no upfront cost on the list page.

### Why polymorphic, not two tables

The mechanic is identical (upload, list, download, archive) for both surfaces and the join column is small. One table means one route file, one component, one query. The `target_type` discriminator costs nothing at SMB scale; the alternative (`innovation_attachments` + `suggestion_attachments`) would have doubled the surface for no behavioural win.

If a future surface (e.g. polls, nominations) needs the same affordance, it joins the same table by adding a new `target_type` value.

---

## Sidebar reorg (2026-04-30)

The Engagement group already existed (Houzs Points / Award Shop / Innovations / Suggestions). On 2026-04-30 the rest of `NAV_TABS` was restructured into department-shaped groups so the sidebar reads as a department directory rather than a flat list:

```ts
[
  { to: "/",            label: "Workspace",   icon: LayoutDashboard },

  { groupId: "sales",      label: "Sales", icon: ShoppingCart, children: [
    { to: "/orders",          label: "Sales Orders" },
    { to: "/delivery-orders", label: "Delivery" },
    { to: "/po",              label: "Purchase Orders" },
  ]},

  { groupId: "operations", label: "Operations", icon: Truck, children: [
    { to: "/logistics",  label: "Logistics" },
  ]},

  { groupId: "service",    label: "Service", icon: Wrench, children: [
    { to: "/assr",       label: "ASSR" },
  ]},

  { groupId: "projects",   label: "Projects", icon: Briefcase, children: [
    { to: "/projects",   label: "Projects" },
    { to: "/sales",      label: "Sales Log" },
  ]},

  { groupId: "finance",    label: "Finance", icon: Wallet, children: [
    { to: "/petty-cash", label: "Petty Cash" },
  ]},

  { groupId: "people",     label: "People", icon: Users, children: [
    { to: "/team",       label: "Team" },
  ]},

  { groupId: "engagement", label: "Engagement", icon: Trophy, children: [
    { to: "/gamification",       label: "Houzs Points" },
    { to: "/shop",               label: "Award Shop" },
    { to: "/innovations",        label: "Innovations" },
    { to: "/suggestions",        label: "Suggestions" },
    { to: "/gamification/admin", label: "Admin Console", perm: "*" },
  ]},

  { to: "/settings",   label: "Settings",  icon: Settings },
]
```

The grouping is purely visual — permissions still hide individual children, and groups with zero visible children collapse.

`/shop` is now a **dedicated page** (split out from `Gamification.tsx::?sub=shop` — the earlier inline tab still works as a fallback but the sidebar links to the standalone `/shop` route).

The mobile MenuModal mirrors `NAV_TABS` automatically so the same grouping shows up in the mobile menu sheet.


---

## Idea-box UX refresh (2026-05-03)

> [!summary]
> The Innovations / Suggestions surface was reshaped from a list-of-rows into a card grid with a modal post composer, an owner-edit path, a "My posts" filter, an in-card voters strip, and a fix for the upvote-toggle ledger spam.

### New + changed endpoints

| Method   | Path                                | Gate                      | Notes                                                        |
| -------- | ----------------------------------- | ------------------------- | ------------------------------------------------------------ |
| `PATCH`  | `/api/innovations/:id`              | owner-while-`review` OR `*` | Update `title` / `body` / `tags`. Status-gated, not perm-gated. |
| `PATCH`  | `/api/suggestions/:id`              | owner-while-`review` OR `*` | Update `title` / `body`. Same gate shape.                    |
| `GET`    | `/api/innovations/:id/voters`       | auth                      | Hydrated voter list (id, name, email, profile pic, voted_at) |
| `GET`    | `/api/suggestions/:id/voters`       | auth                      | Same shape.                                                  |

`PATCH` rules: owner can edit while `status = 'review'`; once a decision lands the post is frozen for the owner (the admin who decided shouldn't have the row mutate beneath them). Admin (`*`) can edit at any status.

### Vote dedup — append-only ledger pre-check

Cycling upvote / cancel / upvote on the same post used to fill the activity feed with repeated `upvote_received` rows. Fixed by gating the `awardPoints(...)` call inside both vote handlers on a one-row pre-check:

```sql
SELECT 1 FROM point_transactions
 WHERE reason = 'upvote_received'
   AND ref_type = ?     -- 'innovation' | 'suggestion'
   AND ref_id = ?
   AND counterparty_user_id = ?
 LIMIT 1
```

If a row already exists for `(this voter, this target)`, the points credit is skipped on subsequent toggles — the vote row is still written / deleted as before, only the ledger entry is suppressed. The first upvote awards; later toggles are visual-only.

`services/points.ts::award(...)` was extended with an optional `counterparty_user_id` field on its opts, and both vote handlers pass `user.id` through. This is also what surfaces the voter's name on the activity tab (the existing transaction-list query already joins `counterparty_user_id` to the users table).

> [!note] No backfill
> Pre-fix `upvote_received` rows have a NULL `counterparty_user_id`. They render in the activity tab without the voter's name. Backfilling would require guessing which voter caused which credit, which is unsound — the audit trail stays untouched.

### SubmitPanel modal (replaces inline aside)

The earlier inline submit card (right-side aside on `lg+`) was replaced by a right-side `Panel` modal. It serves both create and edit. Important shape:

- **Attachment buffer** — In create mode, files picked in the form sit in a `pendingFiles: File[]` buffer. After the parent insert returns the new id, each buffered file is uploaded via `PUT /api/idea-attachments/:target/:id`. One upload failure toasts the file name and continues — the parent post stays.
- **Edit mode** — Existing attachments load via `GET /api/idea-attachments?target=...&target_id=...`. Owner / admin can remove existing or add new.
- **Status gate is in the modal** — The Edit pencil shows on owned rows only when `status === 'review'`; the modal also re-checks before submit so a status change during the open session is handled gracefully.

### `Post` button in PageHeader (canonical CTA slot)

The `Post innovation` / `Post suggestion` button now lives in the `<PageHeader actions={...}>` slot — the same place every other primary CTA in the app sits (Petty Cash, Shop). Wiring uses a callback registration pattern between page and child:

```tsx
// pages/Innovations.tsx (Suggestions.tsx mirrors)
const triggerRef = useRef<(() => void) | null>(null);
const [ready, setReady] = useState(false);

<PageHeader actions={
  <button disabled={!ready} onClick={() => triggerRef.current?.()}>
    <Plus size={14} /> Post innovation
  </button>
} />

<IdeaList
  registerPostTrigger={(fn) => { triggerRef.current = fn; setReady(true); }}
  ...
/>
```

`IdeaList` calls `registerPostTrigger?.(openCreate)` once on mount; the parent button is disabled until the child reports ready. No prop-drill of state; no context. The same pattern can be reused on any page that wants its primary action exposed in the header.

### "My posts" filter

A second-row toggle pill above the status chips: clicking *My posts* filters the list to rows where `user_id === current user.id`. Client-side filter — the list endpoint is bounded at 200 rows and filtering server-side would have meant a separate `?mine=1` branch. Pill shows `(N)` when there are matches.

### `<VotersStrip>` — see who liked your post

Inside expanded view of an *owned* card (or for admins on any card), an avatars strip lazy-loads `/api/{target}s/:id/voters` and renders the first 8 voter avatars + name labels, with a `+N more` overflow chip. Pure read surface; no actions on it. Mounts only when `(isOwner || canEdit) && voteCount > 0` so the empty case is silent.

### Card grid layout

The list root changed from `<ul className="space-y-2">` to:

```tsx
<ul className="grid grid-cols-1 gap-3 sm:grid-cols-2 xl:grid-cols-3">
```

Mobile keeps single column; `sm` (≥640 px) shows two; `xl` (≥1280 px) shows three. Default `align-items: stretch` equalises card heights within a row, so the footer rail (upvote / attachment count / expand) lines up across siblings.

Card chrome got a refresh in the same pass: `rounded-2xl`, accent ring on owned rows, line-clamp-3 body always-visible, tag chips rendered with `#` prefix, header avatar + name + `You` badge.

### File deltas (this turn)

| File                                                   | Change                                                             |
| ------------------------------------------------------ | ------------------------------------------------------------------ |
| `backend/src/routes/innovations.ts`                    | +PATCH, +GET /:id/voters, vote dedup pre-check                     |
| `backend/src/routes/suggestions.ts`                    | +PATCH, +GET /:id/voters, vote dedup pre-check                     |
| `backend/src/services/points.ts`                       | `award()` opts gain `counterparty_user_id`                         |
| `frontend/src/components/IdeaList.tsx`                 | Major rewrite — SubmitPanel modal, registerPostTrigger, mineOnly, VotersStrip, card grid |
| `frontend/src/pages/Innovations.tsx`                   | Header action button + trigger registration                        |
| `frontend/src/pages/Suggestions.tsx`                   | Header action button + trigger registration                        |


---

## Idea-box CRUD + comments + soft-delete (mig 061 + 062, 2026-05-04)

> [!summary]
> Innovations and suggestions are now full social-shaped CRUD surfaces. Comments thread, dedicated detail page, optional cover image, soft-delete via `archived_at`. Admin review continues to live in the [[#Phase 2 — Award shop (mig 056)|Gamification Admin]] tabs — `PATCH /:id` no longer accepts admin overrides.

### Schema

```sql
-- 061_idea_comments.sql
CREATE TABLE idea_comments (
  id            INTEGER PRIMARY KEY AUTOINCREMENT,
  target_type   TEXT NOT NULL CHECK (target_type IN ('innovation','suggestion')),
  target_id     INTEGER NOT NULL,
  user_id       INTEGER NOT NULL REFERENCES users(id),
  body          TEXT NOT NULL,
  created_at    TEXT DEFAULT (datetime('now')),
  edited_at     TEXT,
  archived_at   TEXT
);
CREATE INDEX idx_idea_comments_target ON idea_comments(target_type, target_id, archived_at);
CREATE INDEX idx_idea_comments_user   ON idea_comments(user_id);

-- 062_idea_archive.sql
ALTER TABLE innovations ADD COLUMN archived_at TEXT;
ALTER TABLE suggestions ADD COLUMN archived_at TEXT;
```

Comments do not award points — they are a social signal only. Soft-archive on the parent rows preserves R2 attachment bytes and ledger `ref_id` references; a future janitor cron can purge `archived_at < now() - 90 days` if storage becomes a real number.

### Endpoints (`/api/idea-comments`)

| Method   | Path     | Gate                                | Notes                                                      |
| -------- | -------- | ----------------------------------- | ---------------------------------------------------------- |
| `GET`    | `/`      | auth                                | `?target=innovation&target_id=N` returns active comments   |
| `POST`   | `/`      | auth                                | `{ target, target_id, body }`. 2 000-char body cap          |
| `PATCH`  | `/:id`   | owner only, while not archived      | `{ body }`. Sets `edited_at`                               |
| `DELETE` | `/:id`   | owner OR `*`                        | Soft-archive via `archived_at`                             |

Parent SELECTs gain two new subqueries:

| Subquery                     | What it returns                                                  |
| ---------------------------- | ---------------------------------------------------------------- |
| `comment_count`              | `COUNT(*)` of `idea_comments` where `archived_at IS NULL`        |
| `cover_attachment_id`        | First non-archived `idea_attachments.id` (used as the post cover) |

`PATCH /api/innovations/:id` + `/api/suggestions/:id` are now strict owner-only-while-`review`. Admins do not edit other users' posts; review actions live in the admin console (status decision, decline reason).

`DELETE /api/innovations/:id` + `/api/suggestions/:id` — owner OR `*` admin, soft-archive. `archived_at IS NULL` filter applied to all list / detail SELECTs.

### Idea attachments — image-only filter (2026-05-04)

`PUT /api/idea-attachments/:target/:id` — extension allow-list reduced to `png / jpg / jpeg / webp / heic / gif`; rejects content-types not starting with `image/`. Pictures only — there is no general-purpose attachment surface on idea posts. The cover image is **optional** at submit (an interim shape briefly required it but did not ship).

### Frontend — IdeaDetail page + X-style cards

`pages/IdeaDetail.tsx` — new dedicated post page at `/innovations/:id` and `/suggestions/:id`. Uses `DetailLayout` chrome (consistent breadcrumb + back behaviour with Orders / Projects / Trips). Layout reads top-down:

```
[avatar 44] [name + "You" + timestamp + decided-by]   [status badge]
Body
#tag #tag
[Cover image — full-bleed, optional]
[Decline reason callout if declined]
N Likes · M Comments
─────────────────────────
[Like (lg)]  [Comments → #anchor]
[●●●●] Jane and 12 others liked this
─────────────────────────
COMMENTS thread (auto-focuses composer when arrived via the comment chip on a card)
```

`DetailLayout.actions` slot exposes a dot menu with `Edit` (owner-while-review) and `Delete` (owner OR admin) via `RowActionsMenu`. The decision panel that previously sat inline on the detail page is gone.

`components/IdeaList.tsx` `IdeaRow` — list cards became thin teasers wrapping a `<Link>` to the detail page. Hierarchy: header → title → body (line-clamp-3, always visible on the card) → tags → optional cover image → `N Likes · M Comments` stats row. Action rail outside the link: inline `<UpvoteButton>` + comment-count chip (also a link) + `View →` affordance.

New shared primitives, all exported from `components/IdeaList.tsx`:

| Component                | Used by                                         |
| ------------------------ | ----------------------------------------------- |
| `<UpvoteButton size>`    | Card (`md`, h-9) + Detail page rail (`lg`, h-11) |
| `<IdeaCover>`            | Card cover slot + Detail page + PhotoPicker existing-image preview |
| `<VotersStrip>`          | Compact "[avatars] Jane and 12 others liked this" |
| `<IdeaComments>`         | Detail page; auto-focuses composer when `autoFocus` set |
| `<StatusBadge>`          | Card byline + Detail page byline                |
| `<SubmitPanel>`          | Create from list / Edit from detail             |
| `<PhotoPicker>`          | Inside SubmitPanel — image-only, optional       |

### Points abuse hardening (2026-05-04)

Three fixes shipped together against the audit's open vectors:

| Fix | What changed |
| --- | --- |
| **Streak: distinct counterparties** | `services/points.ts::recomputeWeeklyStreaks` now `COUNT(DISTINCT counterparty_user_id)` instead of raw row count. One persistent voter no longer single-handedly qualifies an author's streak — threshold becomes "N distinct people gifted/upvoted me", not "N events". |
| **Per-author daily upvote cap** | Both vote handlers gate the `awardPoints(... upvote_received ...)` call on a rolling-24h `COUNT(*)` from `point_transactions` for that author. Default cap 20 (= 100 pts/day max from upvotes). Settings key `points.upvote_daily_cap_per_author`. The vote row still inserts; only the points credit is gated. |
| **`adminAdjust` records `acted_by`** | `services/points.ts::adminAdjust` now takes `acted_by` and writes it to `counterparty_user_id`. Activity feed surfaces "Adjusted by <admin name>" automatically because the existing transaction list already joins `counterparty_user_id` to `users`. |

Out of scope (explicitly not fixed in this pass): two-user gift loops (existing monthly gifting reset is the soft brake) and worker-level rate limiting (per-day cap removes the points-earning incentive — raw vote spam without rewards is just noise).

See [[Decisions#Idea soft-delete vs hard-delete]], [[Decisions#Admin cannot edit other users' posts]], [[Decisions#Photo on idea-box posts is optional, image-only]], [[Decisions#Streak metric: distinct counterparties + per-author daily upvote cap + admin_adjust acted_by]].
