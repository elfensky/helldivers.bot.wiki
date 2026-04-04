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

- First SSE message treated as silent baseline (no change detection against stale SSR data)
- `prevData` stored in ref (not state) to avoid extra re-renders
- BroadcastChannel leader election for Web Notifications (only leader tab fires OS notifications)
- Falls back to localStorage cache when SSR data unavailable (offline PWA)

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

- Persistent (`duration: Infinity`) until manually dismissed
- Right-side accent line with faction color (`--color-faction-bugs`, etc.)
- Pulsing glow animation matching contested region `card-glow`
- Positioned bottom-right via `<Toaster>` in root layout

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

### Subscription API

Source: [`src/app/api/notifications/subscribe/route.js`](https://github.com/elfensky/helldivers.bot/blob/develop/src/app/api/notifications/subscribe/route.js)

| Method | Purpose | Validation |
|--------|---------|-----------|
| POST | Upsert subscription | Zod: endpoint URL max 2048, keys base64 max 256 |
| DELETE | Remove subscription | Requires `endpoint` in body |

### VAPID Configuration

Generate keys: `npx web-push generate-vapid-keys`

| Variable | Purpose |
|----------|---------|
| `VAPID_PUBLIC_KEY` | Server-side public key |
| `VAPID_PRIVATE_KEY` | Server-side private key |
| `VAPID_SUBJECT` | Contact identifier (use `mailto:` email) |
| `NEXT_PUBLIC_VAPID_PUBLIC_KEY` | Client-side public key (same value) |

---

## Service Worker

Source: [`public/sw.js`](https://github.com/elfensky/helldivers.bot/blob/develop/public/sw.js)

| Handler | Purpose |
|---------|---------|
| `install` | Cache app shell (versioned cache name) |
| `fetch` | Stale-while-revalidate for shell assets; **skips** `/api/*` and SSE |
| `push` | Parse payload, show `showNotification()` |
| `notificationclick` | Focus existing tab or open new one |

Registered via `ServiceWorkerRegister` client component in root layout.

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
| `src/features/notifications/LiveToasts.jsx` | Sonner toasts + Web Notifications |
| `src/features/notifications/NotificationToggle.jsx` | Combined notification + push toggle |
| `src/features/dashboard/ConnectionStatus.jsx` | Live/reconnecting/offline indicator |
| `src/update/pushNotifier.mjs` | Server-side push fan-out |
| `src/app/api/notifications/subscribe/route.js` | Push subscription CRUD |
| `public/sw.js` | Service worker |

---

## Cross-references

- See [[Data-Flow]] for the update pipeline that triggers SSE notifications.
- See [[API-Reference]] for the `/api/h1/stream` and `/api/notifications/subscribe` endpoints.
- See [[Database-Schema]] for the `push_subscription` table definition.
