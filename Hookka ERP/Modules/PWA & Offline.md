---
tags: [hookka, module, pwa, offline]
updated: 2026-04-27
---

# PWA & Offline

> [!summary]
> The whole SPA is an installable PWA, shipped 2026-04-27 (commit `f1f53f8`). Built with `vite-plugin-pwa@^1.2.0` + Workbox runtime caching. Service worker auto-updates with a "New version available · Reload" prompt. API calls are NetworkFirst with a 4s timeout, falling back to cache so the [[Worker Stations|worker view]] and public tracker survive shop-floor wifi drops.

## What works today

- ✅ **Installable** on Android/iOS/desktop (Chrome, Edge, Safari).
- ✅ **Standalone mode** — no browser chrome; raisin-black status bar on iOS.
- ✅ **Offline shell** — bundle precached (~93 entries, ~1.8 MB).
- ✅ **API NetworkFirst with 4s timeout** — falls back to cache when offline.
- ✅ **R2 file CacheFirst** — product images, signatures cached for 30 days.
- ✅ **Auto-update** — new SW installs in background; user clicks "Reload" on the prompt.
- ✅ **60-min update poll** during long sessions (e.g. shop-floor shifts).
- ✅ **Offline indicator** — `WifiOff` badge bottom-right when `navigator.onLine` is false.

## What doesn't (yet)

- ❌ **Offline mutations** — tap-Done from the worker view requires network. Failures show the toast, no queue.
- ❌ **Push notifications** — manifest is set up but no push wiring. On the [[Roadmap]].
- ❌ **Background sync** — when wifi returns, no automatic retry. User has to tap again.

## Files

| File                                        | Role                                                  |
| ------------------------------------------- | ----------------------------------------------------- |
| `frontend/vite.config.ts`                   | `VitePWA` plugin config + Workbox runtime caching     |
| `frontend/pwa-assets.config.ts`             | Brand-padded icon generation                          |
| `frontend/index.html`                       | iOS standalone meta tags + manifest link              |
| `frontend/src/components/PwaUpdatePrompt.tsx` | Three-state UI: offline / ready / update-available  |
| `frontend/src/main.tsx`                     | Mounts `<PwaUpdatePrompt />` alongside `<App />`      |
| `frontend/src/vite-env.d.ts`                | `vite-plugin-pwa/client` + `/react` references        |
| `frontend/public/pwa-*.png`                 | Generated icon set (committed)                        |

## Manifest

```ts
manifest: {
  name: "Hookka ERP",
  short_name: "Hookka",
  description: "Hookka Industries shop-floor + office ERP — sales orders, production tracking, finished-goods scanning.",
  theme_color: "#1f1d1b",
  background_color: "#1f1d1b",
  display: "standalone",
  orientation: "any",
  scope: "/",
  start_url: "/",
  lang: "en-MY",
  icons: [
    { src: "pwa-64x64.png",              sizes: "64x64",   type: "image/png" },
    { src: "pwa-192x192.png",            sizes: "192x192", type: "image/png" },
    { src: "pwa-512x512.png",            sizes: "512x512", type: "image/png" },
    { src: "maskable-icon-512x512.png",  sizes: "512x512", type: "image/png", purpose: "maskable" },
  ],
}
```

## Workbox runtime caching

```ts
runtimeCaching: [
  {
    // API: network-first with short timeout, fall back to cache
    urlPattern: /^https:\/\/hookka-erp-api(-production)?\.houzs-erp\.workers\.dev\/api\//,
    handler: "NetworkFirst",
    options: {
      cacheName: "hookka-api-cache",
      networkTimeoutSeconds: 4,
      expiration: { maxEntries: 120, maxAgeSeconds: 86400 /* 1 day */ },
      cacheableResponse: { statuses: [0, 200] },
    },
  },
  {
    // R2 files: immutable, cache aggressively
    urlPattern: /^https:\/\/hookka-erp-api(-production)?\.houzs-erp\.workers\.dev\/files\//,
    handler: "CacheFirst",
    options: {
      cacheName: "hookka-files-cache",
      expiration: { maxEntries: 200, maxAgeSeconds: 60*60*24*30 /* 30 days */ },
      cacheableResponse: { statuses: [0, 200] },
    },
  },
  // Google Fonts (CSS + WOFF2) — separate strategies
]
```

`navigateFallback: "/index.html"` — SPA routes resolve to the shell.
`navigateFallbackDenylist: [/^\/api\//, /^\/files\//, /^\/track\//]` — don't hijack auth-gated or dynamic routes.

## Update flow

```mermaid
sequenceDiagram
    User->>Browser: opens Hookka
    Browser->>Worker: load page (SW takes over)
    note over Browser,SW: Service worker checks for updates
    SW->>Worker: HEAD /sw.js
    Worker-->>SW: new hash → new build available
    SW->>SW: download + precache new bundle
    SW->>UI: needRefresh=true
    UI->>User: "New version available · Reload"
    User->>UI: clicks Reload
    UI->>SW: skipWaiting + reload
    Browser->>Browser: refreshed on new bundle
```

`useRegisterSW` from `virtual:pwa-register/react` powers the prompt. The 60-minute interval poll is added in `onRegisteredSW` so long-running tabs eventually pick up new deploys.

## Three states the prompt renders

```tsx
{!online       && /* WifiOff "Offline — using cache" */}
{offlineReady  && /* green dot "Ready for offline use" — auto-dismiss 5s */}
{needRefresh   && /* taupe pulse "New version available · Reload" */}
```

Bottom-right floating panel, raisin-black with status-coloured borders.

## Icons

Generated via `@vite-pwa/assets-generator` from `frontend/public/hookka_logo.png` (the source 2038×907 wide-format logo).

`pwa-assets.config.ts` pads with raisin-black for the maskable preset (20% padding) and the Apple touch preset (15%) so adaptive-icon crops on Android stay clean and the iOS icon doesn't bleed off.

To regenerate after a logo change:

```bash
cd frontend
npx pwa-assets-generator
```

Outputs (committed):
- `pwa-64x64.png`, `pwa-192x192.png`, `pwa-512x512.png`
- `maskable-icon-512x512.png`
- `apple-touch-icon-180x180.png`
- `favicon.ico`

## Build output

```
PWA v1.2.0
mode      generateSW
precache  93 entries (1843.26 KiB)
files     dist/sw.js, dist/manifest.webmanifest, dist/registerSW.js
```

## Install prompt

- **Android Chrome**: shows "Install app" in the address bar / overflow menu.
- **iOS Safari**: Share → "Add to Home Screen". Read the docs once if you haven't seen it.
- **Desktop Chrome / Edge**: install icon in URL bar.

## Why a PWA, specifically

- Shop-floor workers carry phones, not laptops. Standalone-mode Hookka feels like an app.
- Patchy wifi at the factory + warehouse — NetworkFirst with cache fallback keeps the worker view + tracker functioning.
- Avoids a native build pipeline + app-store review for an internal tool.
- Same URL works for office desktop + phone, with the same auth.

See [[Decisions#ADR-008]].

## What to test after major frontend changes

1. **Build clean**: `cd frontend && npm run build` — verify the `precache` count and total KiB look reasonable.
2. **Install in Chrome**: open the deployed Pages URL → install → confirm standalone window opens to `start_url`.
3. **Offline test**: DevTools → Network → Offline. Reload the dashboard. The shell should load + the cached API data should render.
4. **Update test**: deploy → return to a tab that's been idle > 60 min → verify the "New version available" prompt appears.

See also: [[Architecture]] · [[Tech Stack]] · [[Decisions#ADR-008]]
