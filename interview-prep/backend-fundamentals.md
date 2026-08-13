# Backend Fundamentals

This file is the **general** backend knowledge an interviewer expects for
this project. It's deliberately short — just enough to refresh the
concepts that map onto this codebase.

## REST and HTTP

**REST** is an architectural style: stateless client-server,
resource-oriented URLs, uniform interface (HTTP verbs + status codes).

In this project:

- The single HTTP call (`/search` and `/reverse` on Nominatim) is
  resource-oriented and stateless — REST.
- Everything else is OS API calls (Location, Notifications, Tasks, Audio)
  — not REST, but the same HTTP vocabulary applies conceptually.

### HTTP methods

| Method | Meaning             | Used here                                              |
| ------ | ------------------- | ------------------------------------------------------ |
| GET    | Read a resource     | `GET /search?q=...`, `GET /reverse?lat=...&lon=...`    |
| POST   | Create / trigger    | Not used (Nominatim doesn't accept POST)               |
| PUT    | Replace             | Not used                                                |
| PATCH  | Partial update      | Not used                                                |
| DELETE | Remove              | Not used                                                |

### HTTP status codes (what you'd see)

| Code  | Meaning          | Handled how                              |
| ----- | ---------------- | ---------------------------------------- |
| 200   | OK               | Parse JSON; map to `GeocodeResult`       |
| 4xx   | Client error     | `!res.ok` → throw → UI surfaces error    |
| 5xx   | Server error     | Same; UI surfaces error                  |
| 429   | Too Many Requests | Same; Nominatim-specific                 |

### Request/response structure

This project always uses `JSON` (Nominatim is JSON-only via
`format=jsonv2`). The request is `URLSearchParams`; the response is
parsed as a typed array via `as NominatimItem[]`.

### Validation

- Server-side validation is Nominatim's responsibility; we validate the
  client side by trimming, min-length, and aborting stale requests.
- TypeScript on the client enforces response shape (with a manual cast
  after parsing — Nominatim is an open API, not a typed contract).

## Authentication and authorization

**Authentication** = who you are. **Authorization** = what you can do.

In this project:

- **Authentication:** none. Single-user, on-device.
- **Authorization:** none. Single-user, on-device.

The concepts still matter — the foreground service, the notification
channel, the geofence list are all "authorized" by the OS based on the
permissions the user granted in-app. The
`PermissionSnapshot.reliable` flag is the closest thing to an
authorization check.

In a server-side system the equivalent would be:

- JWT or session cookies (authentication)
- Role-based or scope-based checks (authorization)
- Per-request middleware (logging, validation, error normalization)

## Middleware

In Express/Fastify/Koa terms, middleware is a chain of functions that
process the request before/after the handler. In this project:

- The closest pattern is the **single typed gateway** to AsyncStorage
  (`persist.ts`) — every read/write goes through it, and it's the
  natural place to add migration, schema-version dispatch, or encryption.
- `prepareNotifications()` is a **side-effecting middleware** for the
  notification subsystem — idempotent, run at boot, ensures the channel
  exists before any code tries to use it.

In a real backend:

```ts
// pseudo-code
app.use(authMiddleware);          // who are you
app.use(rateLimitMiddleware);     // how often
app.use(loggingMiddleware);       // observability
app.post('/alarms', validate, handler);  // scoped to the handler
```

## Idempotency

**Idempotent** = doing the same operation multiple times produces the
same result. Critical for:

- Network calls that may be retried (POST /payments).
- Trigger paths that may fire from multiple sources (this app's
  geofence + foreground fix both firing).

How this app enforces idempotency:

- `reconcileWatching` — running it 10 times with the same alarms list
  produces the same OS state.
- `triggerAlarm` — guards via `alarm.inside` + 90 s `lastTriggeredAt`.
- `prepareNotifications` — `prepared` flag.
- `upsertAlarm` — `findIndex` then either replace or `unshift`; same
  end state for same input.

In a real backend:

- `PUT` is naturally idempotent (replaces).
- `POST` is not; idempotency keys (Stripe-style) or dedup tables are
  needed.
- HTTP clients should retry POSTs on 5xx with the same idempotency
  key.

## Caching

**Caching** = storing the result of an expensive operation so future
requests are faster.

In this app:

- Zustand stores cache the parsed `Alarm[]` (the expensive operation is
  `AsyncStorage.getItem + JSON.parse`; cached for the lifetime of the
  process).
- The `StoredProfile` cache in `engine.ts` prevents a foreground-service
  restart on every fix.
- The OS itself caches `getLastKnownPositionAsync`.

Cache invalidation:

- The `DeviceEventEmitter` events from `repo` invalidate the Zustand
  cache.
- The `StoredProfile` cache is updated atomically with the OS restart.

In a real backend:

- CDN → origin cache (`Cache-Control` headers, ETag).
- In-memory cache (Redis) → DB.
- HTTP `Vary` for content negotiation.

## Queues

**Queue** = a buffer between producers and consumers, decoupling them
and absorbing spikes.

This app has no queue. The closest analog is the **`reRingTimer`** —
it buffers re-notifications across time, decoupling "the alarm
fired" from "the notification is showing". A real backend queue would
be:

- SQS / Pub/Sub between API and worker.
- Kafka for stream processing.
- A DB table used as a queue (poor-man's queue, common in
  small systems).

If you wanted to add a queue to this app — say, to batch Nominatim
requests — the right tool would be `expo-task-manager` (already
loaded) plus a small in-memory queue with debouncing.

## Retries

**Retry** = try the same operation again after a failure.

In this app:

- No retries on Nominatim. The UI's debounce + abort is the only
  retry mechanism.
- The OS retries geofence delivery automatically.
- The foreground service retries its own start (`startStream`'s
  restart logic).

In a real backend:

- Exponential backoff with jitter.
- Max retries + dead-letter queue.
- Idempotency keys so a retried POST doesn't double-charge.
- Different strategies for transient vs permanent errors.

## Timeouts

**Timeout** = give up after a while.

In this app:

- No client-side timeout on Nominatim (relies on Nominatim's own).
- `AbortController` cancels stale requests when the user types again.

In a real backend:

- Per-request timeout (e.g. 5 s).
- Per-dependency timeouts (DB, downstream services).
- Connection timeouts vs read timeouts — different layers.

## Observability

**Observability** = logs + metrics + traces.

In this app:

- **Logs:** `console.warn('[engine] ...')`. No aggregation, no search,
  no retention beyond the device.
- **Metrics:** none.
- **Traces:** none.

**(improvement)** A real production app would add:

- Sentry or Bugsnag for JS errors.
- A privacy-respecting analytics tool for product metrics (alarms
  armed per day, geofence ENTER rate, etc.).
- A debug-only verbose-log flag.

In a real backend:

- Structured JSON logs to a central store.
- Metrics to Prometheus / CloudWatch / Datadog.
- Distributed traces to X-Ray / Jaeger / Tempo.
- Error rates, latency percentiles, saturation metrics.

## CORS

**CORS** = Cross-Origin Resource Sharing. Browser-side; not applicable
to a mobile app.

## CSRF

**CSRF** = Cross-Site Request Forgery. Browser-side; not applicable
without cookies/sessions.

## XSS

**XSS** = Cross-Site Scripting. Browser-side; not applicable without
HTML rendering. React Native primitives render all text safely.

## SQL injection

Not applicable — no SQL.

## Networking — basics that show up in interviews

### TCP vs UDP

- **TCP** — reliable, ordered, stream-oriented. What HTTP, HTTPS, and
  almost all APIs use.
- **UDP** — best-effort, datagram. Used for DNS, video/voice, gaming.

This app uses TCP (Nominatim over HTTPS).

### HTTP / HTTPS

- HTTP/1.1 — text-based, one request per connection (or keep-alive).
- HTTP/2 — multiplexed streams, header compression.
- HTTP/3 — over QUIC (UDP-based), faster connection setup.
- HTTPS = HTTP + TLS. Required for any sensitive data; required by
  Nominatim.

### DNS

Resolves `nominatim.openstreetmap.org` to an IP. Done by the OS; the
app doesn't configure DNS.

### TLS

Negotiated by `fetch` on HTTPS URLs. The app doesn't manage certs or
pinners — trust is delegated to the OS.

### Reverse proxies

Not used. Nominatim is contacted directly.

### Load balancing

Not applicable (single endpoint, low traffic per user).

## OS basics relevant to backend

### Processes vs threads

- A **process** is an isolated execution environment. React Native apps
  run in one process (mostly).
- A **thread** is a lightweight execution unit within a process. JS is
  single-threaded; native modules may use worker threads.

This app's "two processes" is the UI process and a foreground-service
process — they share AsyncStorage but not memory.

### Memory

- Alarms list: a few KB.
- Audio player: a single instance.
- Map tiles: cached by MapLibre.

### Concurrency and race conditions

The JS event loop is single-threaded; "concurrency" is interleaving on
the event loop. Race conditions arise when two async operations
interleave in unexpected ways — see `security-performance.md` §Race
conditions.

### Locks

Not used. The "lock" is the `inside` flag and the timestamp guard
inside `triggerAlarm`.
