---
tags: [houzs, concept, realtime, polling]
updated: 2026-04-27
---

# Polling Strategy

> [!abstract] Idea in one sentence
> Polling is fine when you don't have many concurrent users and your hot endpoints are cheap. We do, and they are. WebSockets stay in the toolkit for later.

## Cadence cheat sheet

| Surface              | Interval | Pause condition                |
| -------------------- | :------: | ------------------------------ |
| Notifications bell   | 30 s     | tab hidden (`visibilitychange`)|
| Project chat         | 3 s      | tab hidden + page unmounted    |
| Presence             | 30 s     | tab hidden                     |

The `visibilitychange` listener is non-negotiable. A tab open all day with a 3-second poll is 28k requests/day per user — multiply across the team and it gets expensive fast. Hidden = silent.

## Why this is cheap

Cloudflare Workers + D1 means:

- **Zero idle cost.** No server sitting open between polls.
- **Edge-cached auth.** Session lookup is one indexed hit.
- **Notification query is small.** `LIMIT 20` over a single indexed table.

The bell endpoint runs in single-digit-ms p50. Multiply by ~10 active users polling every 30s and you're at ~20 requests/min — round-off error.

## Why not WebSockets here

WebSockets win when:

- You have **hundreds** of concurrent users with a shared timeline
- You need **server-pushed** events that can't be polled cheaply
- Latency under 1s is a hard requirement

We have ~10. Chat at 3-second polling is indistinguishable from instant in real use. The complexity cost of WebSockets (connection state, reconnect logic, Cloudflare Durable Objects to fan out) outweighs the latency win.

## When we'd flip

- User count crosses ~100 active concurrent
- A new feature needs sub-second multi-user state (e.g. live whiteboard)
- Bandwidth from polling becomes measurable on the bill

Cloudflare Durable Objects give us a clean upgrade path — Workers can hold per-project Durable Object instances and broadcast to subscribed sockets. Until that's needed, we don't pay for it.

## Browser push as a sidekick

`BrowserPushSink` complements polling: when the tab is hidden but the user has granted Notification permission, the OS-level banner does the alerting. The poll resumes when they click back. Best of both — no socket, no missed message.

## See also

- [[Notifications & Chat]] — the consumer
- [[Decisions#Polling vs WebSocket]] — full ADR


---

## Concrete reference

### Polling intervals — actual values

| Surface              | Constant                          | Defined in                                |
| -------------------- | --------------------------------: | ----------------------------------------- |
| Notifications bell   | `POLL_INTERVAL_MS = 30_000`       | `frontend/src/hooks/useNotifications.tsx` |
| Project chat         | `setInterval(poll, 3000)`         | `frontend/src/pages/Projects.tsx::ProjectChat` |
| Presence             | `~30_000`                         | `frontend/src/hooks/usePresence.tsx`      |

### Visibility pause — the pattern

```ts
useEffect(() => {
  function tick() { fetchOnce(); }
  function start() {
    if (timerRef.current != null) return;
    timerRef.current = window.setInterval(tick, POLL_INTERVAL_MS);
  }
  function stop() {
    if (timerRef.current == null) return;
    clearInterval(timerRef.current);
    timerRef.current = null;
  }
  function onVis() {
    if (document.hidden) stop();
    else { fetchOnce(); start(); }
  }

  fetchOnce(); start();
  document.addEventListener("visibilitychange", onVis);
  return () => { stop(); document.removeEventListener("visibilitychange", onVis); };
}, [user?.id]);
```

Every poller in the system follows this shape. The immediate `fetchOnce()` on `visibilitychange` matters: when a user tabs back, they want fresh data instantly — not after the next interval.

### Cost napkin math

10 active users × 3,600 / 30 = **1,200 bell pollings/hour** at full attention. Cloudflare Workers' free tier handles 100k requests/day; we use ~30k/day across all polling at the current head count. A 10× growth is still inside the free tier.

Project chat at 3 s only runs while a user has a project detail page open. Realistic concurrent open-detail-pages is ~3 → ~3,600 chat polls/hour. Still negligible.

### Where this would change

- **Add a 4th poll** (e.g. live order tracking) → keep at 30 s; the cost is dominated by chat, not the bell-class endpoints
- **Cross 100 concurrent users with chat open** → start measuring; consider Durable Objects fan-out
- **A new feature needs <1 s latency between users** → that's the actual flip-to-WebSockets signal

Until then, polling stays.
