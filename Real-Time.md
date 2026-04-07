# Real-Time Updates & Notifications

Technical reference for the SSE live data streaming, toast notifications, web notifications, and push notification systems.

---

## Overview

Four notification layers deliver updates to users:

| Layer | Transport | When Active | Persistence |
|-------|-----------|-------------|-------------|
| SSE Live Data | Server-Sent Events | Page is open | Continuous |
| Sonner Toasts | In-app (React) | Event transition | Until dismissed |
| Web Notifications | Browser Notification API | Tab backgrounded | OS notification |
| Push Notifications | Web Push API | Browser closed | OS notification |

---

## SSE Pipeline

```mermaid
graph TD
    WORKER["Worker Thread<br/><small>polls every 10-15s</small>"] --> UPDATE["POST /api/h1/update<br/><small>updateStatus() + updateSeason()</small>"]
    UPDATE --> NOTIFY["pg NOTIFY campaign_update<br/><small>src/update/notifyClient.mjs</small>"]
    NOTIFY --> MANAGER["SSE Manager<br/><small>src/shared/utils/sse/sseManager.mjs</small>"]
    MANAGER --> QUERY["getCampaign() + computeMapState()"]
    QUERY --> STREAM["GET /api/h1/stream<br/><small>text/event-stream</small>"]
    STREAM --> HOOK["useLiveData hook<br/><small>src/shared/hooks/useLiveData.mjs</small>"]
    HOOK --> RENDER["React state replacement<br/><small>DashboardClient re-renders</small>"]
    HOOK --> DETECT["detectChanges()<br/><small>client-side diff</small>"]
    DETECT --> TOAST["Sonner Toast"]
    DETECT --> WEBNOTI["Web Notification<br/><small>leader tab only</small>"]

    style WORKER fill:#1a1a2e,stroke:#a855f7,color:#c084fc
    style UPDATE fill:#1a1a2e,stroke:#a855f7,color:#c084fc
    style NOTIFY fill:#0f1a0f,stroke:#22c55e,color:#4ade80
    style MANAGER fill:#1e293b,stroke:#3b82f6,color:#60a5fa
    style QUERY fill:#1e293b,stroke:#3b82f6,color:#60a5fa
    style STREAM fill:#1e293b,stroke:#3b82f6,color:#60a5fa
    style HOOK fill:#164e63,stroke:#06b6d4,color:#22d3ee
    style RENDER fill:#164e63,stroke:#06b6d4,color:#22d3ee
    style DETECT fill:#164e63,stroke:#06b6d4,color:#22d3ee
    style TOAST fill:#1c1917,stroke:#f59e0b,color:#fbbf24
    style WEBNOTI fill:#1c1917,stroke:#f59e0b,color:#fbbf24
```

### Why SSE over WebSocket

The dashboard is read-only — data flows one direction (server → client). SSE fits this perfectly:

- Works natively in Next.js Route Handlers (no separate server)
- Built-in reconnection via the browser `EventSource` API
- No WebSocket upgrade handshake or proxy configuration needed
- Plain HTTP — works through every reverse proxy and Docker setup

### Postgres LISTEN/NOTIFY

The worker thread calls `/api/h1/update` via HTTP. The SSE manager runs in the main Next.js process. `LISTEN/NOTIFY` bridges them through PostgreSQL:

- **NOTIFY side:** Dedicated `pg.Client` in the update route fires `NOTIFY campaign_update` after each successful update cycle
- **LISTEN side:** SSE manager holds a persistent `pg.Client` connection with `LISTEN campaign_update`
- Neither goes through Prisma (Prisma doesn't support LISTEN/NOTIFY)

### SSE Manager

Source: [`src/shared/utils/sse/sseManager.mjs`](https://github.com/elfensky/helldivers.bot/blob/develop/src/shared/utils/sse/sseManager.mjs)

Singleton (stored on `globalThis.__sseManager`) with:

| Feature | Detail |
|---------|--------|
| Dedup guard | Skip re-query if NOTIFY arrives within 1s |
| Connection limits | 5 per IP, 500 total (429 when exceeded) |
| Heartbeat | `:keepalive` comment every 15s |
| Reconnection | Exponential backoff 1s → 30s max |
| Health flag | SSE route returns 503 when LISTEN is down |
| Graceful shutdown | SIGTERM closes all connections |

### SSE Route Handler

Source: [`src/app/api/h1/stream/route.js`](https://github.com/elfensky/helldivers.bot/blob/develop/src/app/api/h1/stream/route.js)

- `GET` returning `ReadableStream` with `Content-Type: text/event-stream`
- No authentication (public data, same as homepage)
- Headers: `Cache-Control: no-cache, no-store`, `X-Accel-Buffering: no`
- `export const dynamic = 'force-dynamic'`

### Client Hook

Source: [`src/shared/hooks/useLiveData.mjs`](https://github.com/elfensky/helldivers.bot/blob/develop/src/shared/hooks/useLiveData.mjs)

Returns `{ data, mapState, status, prevData, isLeader }`.

#### Architecture: useSyncExternalStore + Module-Level Singleton

SSE data lives outside React in a module-level store object. React pulls snapshots via `useSyncExternalStore` when it is safe to render — it never pushes updates into the Fiber queue. This eliminates a crash (`Cannot read properties of null (reading 'enqueueModel')`) caused by `startTransition` injecting state updates during RSC Flight stream processing on client-side navigation.

```
Old: SSE message → startTransition(setState) → PUSH into React queue → crash during Flight stream
New: SSE message → update JS variable → emit() → React PULLS when ready → no collision
```

Why not `useState` + `useEffect`? The `startTransition(() => setState(...))` pattern pushes an update into React's concurrent work queue. If an SSE message arrives while React is parsing an RSC Flight stream (during navigation), the scheduler tries to interleave the update with the mid-construction Flight model — which is null. `useSyncExternalStore` avoids this because React's scheduler knows not to pull snapshots during Flight processing.

#### Lifecycle

| Event | Behavior |
|-------|----------|
| First subscriber mounts | `connect()` opens EventSource, `setupLeader()` starts election |
| Last subscriber unmounts | `disconnect()` closes EventSource, resets store, notifies listeners |
| EventSource auto-reconnects | `onopen` resets `isFirstMessage` flag — first message is silent baseline |
| Malformed SSE message | `JSON.parse` failure caught — silently dropped, handler stays alive |

#### Data Fallback Chain

```
snapshot.data ?? initialData ?? cachedState ?? null
     ↑               ↑              ↑
  live SSE     server-rendered   localStorage
```

#### Leader Election

BroadcastChannel-based random-timeout election ensures only one tab fires Web Notifications:

1. Each tab sets a random timeout (0–500ms)
2. First to fire claims leadership via `postMessage({ type: 'leader-claim' })`
3. Other tabs cancel their timeouts
4. If a leader receives another tab's claim, it yields and re-enters the election (prevents dual-leader race)

#### Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| `useSyncExternalStore` over `useState` | Prevents tearing in concurrent renders and Flight stream collision |
| Module-level singleton over component-scoped | Single EventSource shared across all consumers; survives remounts |
| `Object.freeze(INITIAL_STORE)` | Guarantees `getServerSnapshot` returns stable reference for hydration |
| `isFirstMessage` reset in `onopen` | Handles both initial connect and auto-reconnect; prevents false change detection |
| `try/catch` around `JSON.parse` | Malformed messages don't kill the handler permanently |
| `emit()` in `disconnect()` | Fulfills store contract — listeners must be notified of all state changes |

---

## Change Detection

Source: [`src/shared/utils/game/detectChanges.mjs`](https://github.com/elfensky/helldivers.bot/blob/develop/src/shared/utils/game/detectChanges.mjs)

Pure function shared by client (LiveToasts) and server (pushNotifier).

| Transition | Detection | Toast Type |
|-----------|-----------|------------|
| Campaign started | New `event_id` appears | Default |
| Campaign won | `active` → `success` | Success (green) |
| Campaign lost | `active` → `fail` | Error (red) |

Events matched by both `event_id` and `type` (defend/attack).

---

## Toast Notifications

Source: [`src/features/notifications/LiveToasts.jsx`](https://github.com/elfensky/helldivers.bot/blob/develop/src/features/notifications/LiveToasts.jsx)

Two notification modes:

1. **Catch-up toasts** — on page load, shows an 8-second "in progress" toast for each active event so returning visitors know what's happening.
2. **Transition toasts** — persistent (`duration: Infinity`) toasts when events start, are won, or are lost (via `detectChanges`).

Styling:
- Right-side accent line with faction color (`--color-faction-bugs`, etc.)
- Pulsing glow animation matching contested region `card-glow`
- Positioned bottom-right via Sonner's `<Toaster>`, co-located inside `LiveToasts`

> **Why co-located?** The `<Toaster>` component must live in the same client component as `toast()` calls. Rendering `<Toaster>` from a server component (e.g. the root layout) creates a separate client chunk with its own `ToastState` singleton — toasts dispatched from other client components never reach it.
>
> The component also uses `'use no memo'` to opt out of the React Compiler, which otherwise merges the two `useEffect` hooks and breaks the catch-up toast.

---

## Push Notifications

### Push Pipeline

```mermaid
graph TD
    UPDATE["POST /api/h1/update"] --> CHECK["checkAndNotify()<br/><small>fire-and-forget</small>"]
    CHECK --> DETECT["detectChanges()<br/><small>server-side diff</small>"]
    DETECT --> QUERY["Query push_subscription table"]
    QUERY --> PUSH["web-push fan-out<br/><small>max 50 concurrent</small>"]
    PUSH --> SW["Service Worker<br/><small>push event handler</small>"]
    SW --> NOTI["showNotification()"]

    style UPDATE fill:#1a1a2e,stroke:#a855f7,color:#c084fc
    style CHECK fill:#1a1a2e,stroke:#a855f7,color:#c084fc
    style DETECT fill:#164e63,stroke:#06b6d4,color:#22d3ee
    style QUERY fill:#0f1a0f,stroke:#22c55e,color:#4ade80
    style PUSH fill:#1c1917,stroke:#f59e0b,color:#fbbf24
    style SW fill:#1c1917,stroke:#f59e0b,color:#fbbf24
    style NOTI fill:#1c1917,stroke:#f59e0b,color:#fbbf24
```

### Push Notifier

Source: [`src/update/pushNotifier.mjs`](https://github.com/elfensky/helldivers.bot/blob/develop/src/update/pushNotifier.mjs)

- Runs after `updateStatus()` as fire-and-forget (non-blocking)
- Keeps previous events in memory (resets on server restart — misses at most one transition)
- Concurrency-limited fan-out (max 50 simultaneous web-push requests)
- Auto-cleans stale subscriptions on 410/404 responses

#### Payload Schema

```json
{
  "title": "Bugs attack event started",
  "body": "Season 142",
  "icon": "/icons/faction0.webp",
  "badge": "/favicons/favicon-96x96.png",
  "tag": "event-58291",
  "renotify": true
}
```

| Field | Source | Fallback |
|-------|--------|----------|
| `icon` | Faction webp (`/icons/faction{N}.webp`) | `/icons/superearth.webp` |
| `badge` | Hardcoded | `/favicons/favicon-96x96.png` |
| `tag` | `event-{event_id}` — groups same-event notifications | Omitted if no `event_id` |
| `renotify` | `true` when tag is present — re-alerts on status change | Omitted if no tag |

Notifications for the same event (e.g., started → won) **replace** each other via matching `tag`, with `renotify: true` ensuring the user is re-alerted.

### Admin Debug Buttons

Source: [`src/features/admin/SendTestNotification.jsx`](https://github.com/elfensky/helldivers.bot/blob/develop/src/features/admin/SendTestNotification.jsx), [`src/features/admin/actions.mjs`](https://github.com/elfensky/helldivers.bot/blob/develop/src/features/admin/actions.mjs)

Two debug buttons in the admin dashboard System Overview header:

| Button | What it tests | Mechanism |
|--------|--------------|-----------|
| **Test Push** | Push pipeline end-to-end | Server action → `sendWithConcurrencyLimit` → all subscribers |
| **Test Toast** | Sonner toast layer | Client-side `toast()` with faction-colored styling |

The Test Push action requires admin role (defense in depth — server action self-authenticates) and has a 10-second client-side cooldown after success. Stale subscriptions are cleaned as a side effect.

### Subscription API

Source: [`src/app/api/notifications/subscribe/route.js`](https://github.com/elfensky/helldivers.bot/blob/develop/src/app/api/notifications/subscribe/route.js)

| Method | Purpose | Validation |
|--------|---------|-----------|
| POST | Upsert subscription | Zod: endpoint URL max 2048, keys base64 max 256 |
| DELETE | Remove subscription | Requires `endpoint` in body |

### VAPID Configuration

Push notifications are **optional**. If any VAPID key is missing, push notifications are silently disabled — `ensureVapid()` returns `false` and `NotificationToggle` skips subscription.

Generate keys: `npx web-push generate-vapid-keys`

| Variable | Required | Purpose |
|----------|----------|---------|
| `VAPID_PUBLIC_KEY` | No (all-or-none) | Server-side public key |
| `VAPID_PRIVATE_KEY` | No | Server-side private key |
| `VAPID_SUBJECT` | No | Contact identifier (use `mailto:` email) |
| `NEXT_PUBLIC_VAPID_PUBLIC_KEY` | No | Client-side public key (same value) |

---

## Service Worker

Source: [`public/sw.js`](https://github.com/elfensky/helldivers.bot/blob/develop/public/sw.js)

Hand-written service worker (no Serwist/Workbox) handling five concerns:

| Handler | Purpose |
|---------|---------|
| `install` | Precache 15 shell assets (fonts, icons, badge favicon, logo, galaxy SVG, manifest). Does **not** call `skipWaiting()` |
| `activate` | Clean old caches, call `clients.claim()` |
| `message` | Listen for `{ type: 'SKIP_WAITING' }` from client → call `skipWaiting()` |
| `fetch` | Network-first for navigation; stale-while-revalidate for assets; **skips** `/api/*` |
| `push` | Parse payload, validate `icon`/`badge` same-origin, pass `tag`/`renotify` to `showNotification()` |
| `notificationclick` | Focus existing tab or open new one |

Registered via `ServiceWorkerRegister` client component in root layout.

### Caching Strategy

```mermaid
graph LR
    REQ["Incoming Request"] --> CHECK{"request.mode?"}
    CHECK -->|navigate| NF["Network-First"]
    CHECK -->|other GET| SWR["Stale-While-Revalidate"]
    CHECK -->|"/api/*"| BYPASS["Bypass SW"]

    NF --> NET1["Try network"]
    NET1 -->|success| CACHE1["Cache response + return"]
    NET1 -->|fail| FALLBACK["Return cached HTML<br/>or 503 Offline"]

    SWR --> CACHED["Return cached if exists"]
    CACHED --> BG["Background: fetch + update cache"]
    SWR -->|no cache| NET2["Fetch from network"]

    style REQ fill:#1e293b,stroke:#3b82f6,color:#60a5fa
    style CHECK fill:#1a1a2e,stroke:#a855f7,color:#c084fc
    style NF fill:#164e63,stroke:#06b6d4,color:#22d3ee
    style SWR fill:#164e63,stroke:#06b6d4,color:#22d3ee
    style BYPASS fill:#1c1917,stroke:#f59e0b,color:#fbbf24
    style NET1 fill:#0f1a0f,stroke:#22c55e,color:#4ade80
    style NET2 fill:#0f1a0f,stroke:#22c55e,color:#4ade80
    style CACHE1 fill:#0f1a0f,stroke:#22c55e,color:#4ade80
    style CACHED fill:#0f1a0f,stroke:#22c55e,color:#4ade80
    style BG fill:#0f1a0f,stroke:#22c55e,color:#4ade80
    style FALLBACK fill:#2d1b1b,stroke:#ef4444,color:#f87171
```

**Why network-first for HTML:** Next.js HTML documents reference content-hashed `_next/static/chunks/abc123.js` URLs. Serving cached HTML from a previous deploy would reference chunk URLs that no longer exist on the server, causing broken JavaScript.

### Precached Shell Assets

```
/, /icon.svg, /apple-icon.png, /site.webmanifest,
/fonts/insignia.regular.otf,
/icons/superearth.webp, /icons/faction0-3.webp,
/icons/attack.webp, /icons/defend.webp,
/images/logo.webp, /svgs/galaxy.svg
```

> **Maintenance note:** If you add icons or static assets to `public/`, update the `SHELL_ASSETS` array in `sw.js`.

---

## PWA Update Lifecycle

When a new service worker is deployed, the app uses a controlled two-phase update flow instead of immediately activating the new version.

### Update Flow

```mermaid
sequenceDiagram
    participant Browser
    participant NewSW as New Service Worker
    participant Client as ServiceWorkerRegister
    participant User

    Browser->>NewSW: Download new sw.js
    NewSW->>NewSW: install event (cache shell)
    NewSW->>NewSW: Enter 'waiting' state
    Browser->>Client: registration.waiting detected
    Client->>User: Sonner toast "App update available" [Reload]
    Client->>Client: Store deadline = now + 30min

    alt User clicks Reload
        User->>Client: Click action
    else 30 minutes elapsed (visibility check)
        Client->>Client: visibilitychange → deadline passed
    end

    Client->>NewSW: postMessage({ type: 'SKIP_WAITING' })
    NewSW->>NewSW: skipWaiting() → activate
    Browser->>Client: controllerchange event (all tabs)
    Client->>Browser: window.location.reload()
```

### Design Decisions

| Decision | Rationale |
|----------|-----------|
| No immediate `skipWaiting()` | Prevents mid-session disruption while users view live SSE data |
| Visibility-based deadline | iOS Safari suspends `setTimeout` in background tabs; storing a deadline timestamp and checking on `visibilitychange` is reliable |
| Boolean guard on `controllerchange` | Prevents reload loops on first-ever SW install (where there's no "old" controller) |
| Multi-tab reload | `controllerchange` fires in all tabs simultaneously — correct for a dashboard app |
| SSE safety | API routes bypass SW entirely; page reload creates a fresh `EventSource` |

### First Deploy Migration

Existing users with the old SW (which calls `skipWaiting()` immediately) will see the new SW activate instantly — a one-time migration. After that, all users have the controlled update flow.

---

## PWA Metadata

Source: [`src/app/site.webmanifest`](https://github.com/elfensky/helldivers.bot/blob/develop/src/app/site.webmanifest)

| Property | Value | Purpose |
|----------|-------|---------|
| `display` | `standalone` | App launches without browser chrome |
| `orientation` | `portrait` | Mobile-first dashboard layout |
| `start_url` | `/` | Required for Chrome install prompt |
| `short_name` | `HD Bot` | Home screen label (under 12-char limit) |
| `theme_color` | `#282828` | Colors browser chrome |
| `background_color` | `#282828` | Splash screen background |
| Icon purpose | `any maskable` | Works in both standard and adaptive contexts |

### Layout Metadata (`src/app/layout.jsx`)

- `manifest: '/site.webmanifest'` — links manifest in `<head>`
- `themeColor: '#282828'` — `<meta name="theme-color">`
- `appleWebApp: { capable, statusBarStyle: 'black-translucent' }` — iOS standalone mode
- 20 portrait `apple-touch-startup-image` links for iOS splash screens

### Offline Behavior

When offline, the app loads the cached shell and displays last known war data:

1. **Shell**: SW serves cached HTML + assets → app renders visually complete
2. **Data**: `useLiveData` hook falls back to `localStorage` cache (`hd1-live-cache`)
3. **Status**: `ConnectionStatus` shows red "Offline" indicator
4. **Timestamps**: "Last updated X ago" shows data staleness

---

## Database

### push_subscription

| Column | Type | Notes |
|--------|------|-------|
| `id` | Int | Auto-increment PK |
| `endpoint` | String | Unique push endpoint URL |
| `keys_p256dh` | String | ECDH public key |
| `keys_auth` | String | Auth secret |
| `created_at` | DateTime | Default `now()` |

---

## Key Files

| File | Role |
|------|------|
| `src/update/notifyClient.mjs` | pg.Client for NOTIFY |
| `src/shared/utils/sse/sseManager.mjs` | LISTEN + broadcast manager |
| `src/app/api/h1/stream/route.js` | SSE endpoint |
| `src/shared/hooks/useLiveData.mjs` | EventSource hook + leader election |
| `src/shared/utils/game/detectChanges.mjs` | Event transition detection |
| `src/features/notifications/LiveToasts.jsx` | Sonner `<Toaster>` host + catch-up & transition toasts + Web Notifications |
| `src/features/notifications/NotificationToggle.jsx` | Combined notification + push toggle |
| `src/features/dashboard/ConnectionStatus.jsx` | Live/reconnecting/offline indicator |
| `src/update/pushNotifier.mjs` | Server-side push fan-out |
| `src/app/api/notifications/subscribe/route.js` | Push subscription CRUD |
| `public/sw.js` | Service worker (caching + push + controlled updates) |
| `src/app/site.webmanifest` | PWA manifest (install, icons, orientation) |
| `public/splash/*.png` | iOS splash screens (20 portrait images) |

---

## Cross-references

- See [[Data-Flow]] for the update pipeline that triggers SSE notifications.
- See [[API-Reference]] for the `/api/h1/stream` and `/api/notifications/subscribe` endpoints.
- See [[Database-Schema]] for the `push_subscription` table definition.
