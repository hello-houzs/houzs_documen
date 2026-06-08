---
tags: [hookka, module, worker, production]
updated: 2026-04-27
---

# Worker Stations

> [!summary]
> The shop-floor surface. A worker logs in, picks a department (their station), and gets a feed of pending job cards. They mark cards `IN_PROGRESS` then `DONE` one piece at a time via the **per-piece stepper**. PWA-installable on a phone — see [[PWA & Offline]]. The point is honest per-piece timestamps, not bulk-clicking through a WO.

## Routes

| Method | Path                                          | Permission             | Notes                              |
| ------ | --------------------------------------------- | ---------------------- | ---------------------------------- |
| GET    | `/api/worker/queue?dept=FAB_CUT`              | `production.read`      | Worker's queue for one dept        |
| GET    | `/api/worker/cards/:id`                       | `production.read`      | Card detail                        |
| POST   | `/api/worker/cards/:id/start`                 | `production.write`     | PENDING → IN_PROGRESS, stamps `started_at` |
| POST   | `/api/worker/cards/:id/complete`              | `production.write`     | IN_PROGRESS → DONE, stamps `completed_at`  |
| POST   | `/api/worker/cards/:id/block`                 | `production.write`     | IN_PROGRESS → BLOCKED with reason  |

`requireAnyPermission(['production.write','worker.write'])` is the actual gate so workers with a narrow `WORKER` role can hit it without the broader ops perm.

## The per-piece stepper

Old way: a WO had a single "complete" button. Worker hit it once when all pieces were done.

Problem: bulk-click hides truth. A 12-piece WO that took 3 hours showed the same `completed_at` for every piece. Throughput dashboards lied.

New way (shipped in `55fbee8`): one card = one piece × one dept. Worker sees a list:

```
┌─────────────────────────────────────────────────────┐
│ ▣ Fab Cut          5531-CNR  ·  SO-2026-0017        │
│   Piece 1 of 4                          [▶ Start ]  │
├─────────────────────────────────────────────────────┤
│ ⏵ Fab Cut          5531-CNR  ·  SO-2026-0017        │
│   Piece 2 of 4 — started 14 min ago     [✓ Done  ]  │
├─────────────────────────────────────────────────────┤
│ ✓ Fab Cut          5531-CNR  ·  SO-2026-0017        │
│   Piece 3 of 4 — done 32 min ago                    │
└─────────────────────────────────────────────────────┘
```

Each piece is its own card with its own start/complete timestamps. The worker steps through pieces sequentially.

## QR scan — `CameraQrScanner`

Workers can scan the QR sticker on a piece (printed via [[Production#Job Card Stickers]]) instead of tapping. The scan resolves to `/worker/cards/:id` and pre-selects the card for action.

> [!info]
> A continuous-scan mode (auto-commit on each scan) was discussed, then deferred. The current model is "scan to focus, tap to confirm" — the explicit confirm tap prevents misfires when a worker is fumbling.

## UI

### `/worker` — station picker

Shown to anyone with the worker permissions. Lists the departments the user is permitted on. Picking one flips to the queue.

### `/worker/:dept` — queue

Card list as above. Pull-to-refresh. Cards grouped by SO + WO so a worker doing related pieces sees them together.

### `/worker/cards/:id` — card detail

Full card detail: SO code, customer, variant (`sku_part`, see [[Multi-Module Sofa Lines]]), notes, large `Start` / `Done` / `Block` buttons.

## Files

- `backend/src/routes/production.ts` (worker endpoints live here, not a separate file)
- `frontend/src/pages/worker/WorkerStationPicker.tsx`
- `frontend/src/pages/worker/WorkerQueue.tsx`
- `frontend/src/pages/worker/WorkerCard.tsx`
- `frontend/src/components/CameraQrScanner.tsx`

## Permissions

`WORKER` role gets:
- `production.read` (their own dept)
- `production.write` (their own dept)
- nothing else

A pure worker user (no other office perms) is auto-redirected from `/` to `/worker` on login. The redirect logic lives in `App.tsx`.

## PWA fit

The worker view is the strongest PWA use case:
- Installed on a personal phone, the worker logs in once + stays in.
- Standalone mode (no browser chrome) feels like a native app.
- Service worker keeps the queue visible even when wifi flickers.
- Offline tap-Done is queued? **Not yet** — currently online-only. On the [[Roadmap]].

See also: [[Production]] · [[Production Departments]] · [[Multi-Module Sofa Lines]] · [[PWA & Offline]]
