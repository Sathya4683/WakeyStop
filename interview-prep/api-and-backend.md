# API & "Backend" Layer

WakeyWakeyStop has **one** outbound HTTP call. The "backend" is the
on-device service layer + OS APIs. This file covers both.

## 1. The one HTTP service — Nominatim

```mermaid
sequenceDiagram
  participant UI as EditAlarmScreen
  participant Geo as services/geocoding.ts
  participant OS as fetch (RN)
  participant N as nominatim.openstreetmap.org

  UI->>Geo: searchPlaces(query, { signal, near? })  (debounced 450ms in UI)
  Geo->>N: GET /search?q=...&format=jsonv2&limit=7&addressdetails=0&viewbox=...
  N-->>Geo: NominatimItem[]  (display_name, lat, lon)
  Geo-->>UI: GeocodeResult[]

  UI->>Geo: reverseGeocode(lat, lon)  (on map tap, in background)
  Geo->>N: GET /reverse?lat=...&lon=...&format=jsonv2&zoom=16
  N-->>Geo: NominatimItem
  Geo-->>UI: GeocodeResult | null
```

**Endpoint base:** `https://nominatim.openstreetmap.org`

| Endpoint | Used for                | Caller-side concerns |
| -------- | ----------------------- | -------------------- |
| `/search?q=&format=jsonv2&limit=7&addressdetails=0&viewbox=` | Place search | Debounced by UI; abortable via `AbortSignal`; `near` biases the viewbox |
| `/reverse?lat=&lon=&format=jsonv2&zoom=16` | Pin naming | Best-effort; null result keeps the pin |

**Headers (set in `geocoding.ts`):**

```ts
{
  'User-Agent': 'WakeyStop/1.0 (open-source location alarm; android)',
  Accept: 'application/json',
}
```

**Why a `User-Agent`?** Nominatim's [usage policy](https://operations.osmfoundation.org/policies/nominatim/)
requires an identifying header. Following the policy is what keeps the
keyless access available — heavy use without identification gets blocked.

### Endpoint contracts (in detail)

#### `GET /search`

| Query param       | Value          | Why                                                  |
| ----------------- | -------------- | ---------------------------------------------------- |
| `q`               | user input     | The query                                            |
| `format`          | `jsonv2`       | Stable JSON shape                                    |
| `limit`           | `7`            | Reasonable for a phone list                          |
| `addressdetails`  | `0`            | We don't need the structured address breakdown       |
| `viewbox`         | (optional)     | Soft bias near the user (left, top, right, bottom of a 4°×4° box centred on the user) |

**Response (per item):**

```ts
interface NominatimItem {
  display_name: string;
  name?: string;
  lat: string;        // parsed to float in the adapter
  lon: string;
}
```

**Adapter maps to:** `GeocodeResult { name, address, latitude, longitude }`.

#### `GET /reverse`

| Query param  | Value     |
| ------------ | --------- |
| `lat`, `lon` | number    |
| `format`     | `jsonv2`  |
| `zoom`       | `16`      |

**Response:** same shape. Errors (`it.error`) and missing
`display_name` are mapped to `null` so the UI can keep a bare pin.

### Error handling

- `searchPlaces`: throws `new Error(\`Search failed (${res.status})\`)`.
  The caller (`EditAlarmScreen`) catches it and shows
  *"Search is unreachable. Check your connection, or drop a pin on the
  map."* The pin drop path doesn't depend on the network.
- `reverseGeocode`: catches all errors and returns `null`. The pin still
  gets placed; the address is filled in later when the network call
  resolves.
- Cancellation: `AbortController.signal` — the UI's debounce effect
  aborts the previous `fetch` when the user types again.

### Rate limiting and abuse

The caller does not implement rate-limiting. Nominatim enforces an
absolute 1 req/s per IP via its own infra; the UI's 450 ms debounce is the
only client-side courtesy. **(decision, accepted trade-off)**

## 2. OS APIs as "endpoints"

Treating each OS subsystem as an endpoint:

### `expo-location` (the core)

| "Endpoint"                          | Used by                | Failure mode                          |
| ----------------------------------- | ---------------------- | ------------------------------------- |
| `getForegroundPermissionsAsync()`   | engine, permissions, screens | Rarely throws; returns a snapshot     |
| `getBackgroundPermissionsAsync()`   | engine, permissions, screens | Same                                   |
| `requestForegroundPermissionsAsync()`| permissions service    | User can decline                      |
| `requestBackgroundPermissionsAsync()`| permissions service   | Android 11+ goes to settings page     |
| `getLastKnownPositionAsync()`       | engine, HomeScreen, EditAlarm | Returns null on cold cache           |
| `getCurrentPositionAsync()`         | EditAlarm (one-shot)   | Throws on no permission               |
| `watchPositionAsync(opts, cb)`      | HomeScreen (foreground watcher) | Returns subscription; `.remove()` on unmount |
| `startGeofencingAsync(task, regions)` | engine.reconcileWatching | Throws if too many regions / no perm |
| `stopGeofencingAsync(task)`         | engine.stopWatchers    | Idempotent                            |
| `startLocationUpdatesAsync(task, opts)` | engine.startStream  | Throws if no foreground-service permission |
| `stopLocationUpdatesAsync(task)`    | engine.stopWatchers    | Idempotent                            |
| `hasStartedLocationUpdatesAsync(task)` | engine.startStream  | Used to skip a no-op restart          |

The "task name" is the binding key — `wakeystop-geofence` and
`wakeystop-location` (`src/services/engine.ts`).

### `expo-task-manager`

| "Endpoint"                          | Used by                |
| ----------------------------------- | ---------------------- |
| `defineTask(name, fn)`              | `src/background/tasks.ts` (called once at module load) |
| `registerTaskAsync(name, opts)`     | Not used; tasks are defined and started via location APIs |

### `expo-notifications`

| "Endpoint"                          | Used by                |
| ----------------------------------- | ---------------------- |
| `setNotificationHandler({...})`     | `prepareNotifications` |
| `setNotificationChannelAsync(channelId, opts)` | `prepareNotifications` (Android) |
| `setNotificationCategoryAsync(catId, actions)` | `prepareNotifications` |
| `scheduleNotificationAsync(req)`    | `presentRingNotification`, `scheduleSnooze` |
| `dismissNotificationAsync(id)`      | `dismissRingNotification` |
| `cancelScheduledNotificationAsync(id)` | `dismissRingNotification`, `cancelSnooze` |
| `addNotificationResponseReceivedListener(fn)` | `App.tsx` + `src/background/tasks.ts` |
| `getLastNotificationResponseAsync()`| `App.tsx` (cold-start tap) |
| `getPermissionsAsync()`             | permissions service    |

### `expo-audio`

| "Endpoint"                          | Used by                |
| ----------------------------------- | ---------------------- |
| `setAudioModeAsync(opts)`           | `startRinging`         |
| `createAudioPlayer(src)`            | `startRinging`         |
| `player.play() / pause() / remove()`| `startRinging`, `stopSound` |
| `player.loop = true; player.volume = 1` | `startRinging`     |

### `Vibration` (RN core)

| "Endpoint"              | Used by                              |
| ----------------------- | ------------------------------------ |
| `Vibration.vibrate(pattern, repeat=true)` | `startRinging`        |
| `Vibration.cancel()`    | `stopRinging`                        |

The pattern `VIBRATION_PATTERN = [0, 600, 350, 600, 350, 900]` is shared
between the in-app vibration, the notification channel vibration, and the
snooze notification.

## 3. Service layer API

The service layer is what UI and background tasks both call. The shapes:

### `services/engine.ts`

```ts
export const GEOFENCE_TASK = 'wakeystop-geofence';
export const LOCATION_TASK = 'wakeystop-location';

export async function reconcileWatching(): Promise<void>
export async function handleLocationFixes(locations: LocationObject[]): Promise<void>
export async function handleGeofenceEvent(
  eventType: GeofencingEventType,
  region: LocationRegion,
): Promise<void>
export async function triggerAlarm(alarmId: string, distance?: number): Promise<void>
export async function dismissRinging(opts?: { snoozeMinutes?: number }): Promise<void>
export async function bootstrap(): Promise<void>
```

### `services/permissions.ts`

```ts
export interface PermissionSnapshot {
  foreground: boolean;
  background: boolean;
  notifications: boolean;
  reliable: boolean;        // foreground && background && notifications
}

export async function getPermissionSnapshot(): Promise<PermissionSnapshot>
export async function requestForegroundLocation(): Promise<boolean>
export async function requestBackgroundLocation(): Promise<boolean>
export async function requestNotifications(): Promise<boolean>
export function openAppSettings(): void
export async function openBatteryOptimizationSettings(): Promise<void>
```

### `services/notifications.ts`

```ts
export const ALARM_CHANNEL_ID = 'alarm-v1'
export const ALARM_CATEGORY = 'wakeystop-ring'
export const ACTION_DISMISS = 'dismiss'
export const ACTION_SNOOZE = 'snooze'
export const VIBRATION_PATTERN = [0, 600, 350, 600, 350, 900]

export async function prepareNotifications(): Promise<void>
export async function presentRingNotification(alarm: Alarm, distanceMeters?: number): Promise<void>
export async function dismissRingNotification(alarmId: string): Promise<void>
export async function scheduleSnooze(alarm: Alarm, minutes: number): Promise<void>
export async function cancelSnooze(alarmId: string): Promise<void>
```

### `services/sound.ts`

```ts
export async function startRinging(opts: { sound: boolean; vibrate: boolean }): Promise<void>
export function stopRinging(): void
```

### `services/geocoding.ts`

```ts
export async function searchPlaces(
  query: string,
  opts?: { signal?: AbortSignal; near?: { latitude: number; longitude: number } },
): Promise<GeocodeResult[]>
export async function reverseGeocode(
  latitude: number,
  longitude: number,
  signal?: AbortSignal,
): Promise<GeocodeResult | null>
```

## 4. HTTP fundamentals in this project

| Concept          | How it shows up                                                            |
| ---------------- | -------------------------------------------------------------------------- |
| HTTP method      | `GET` only                                                                 |
| Status codes     | `!res.ok` (any non-2xx) → error; specific 200 handling for `reverse`        |
| Headers          | Identifying `User-Agent` per Nominatim policy                              |
| Query params     | `URLSearchParams` — no manual string concatenation                         |
| Request body     | n/a (GET only)                                                             |
| Response shape   | JSON parsed once at the boundary                                          |
| Cancellation     | `AbortSignal` → `fetch`; UI aborts on every keystroke                      |
| Debounce         | 450 ms `setTimeout` in `EditAlarmScreen`                                   |
| Retry            | None — caller retries via UI                                             |
| Timeout          | None — relies on Nominatim's own timeouts                                |
| Caching          | None at this layer                                                          |
| Pagination       | `limit=7` — Nominatim caps anyway                                         |

## 5. Middleware / interceptor pattern

There is no middleware in the strict sense. The closest things:

- **`prepareNotifications()`** is an idempotent side-effect at module init
  (called from `App.tsx`'s `bootstrap()` and from
  `src/background/tasks.ts` at module scope — so the channel exists before
  any task tries to post to it).
- **`getJSON()`** is a tiny "read-or-fallback" middleware around
  `AsyncStorage.getItem` — catches parse errors and returns the fallback.
- **`setJSON()`** is a tiny `JSON.stringify` + `setItem` wrapper.
- **`searchPlaces` / `reverseGeocode`** add headers and parse the response
  shape — the only "outbound request interceptor".

## 6. Authentication / authorisation

**None.** (decision) No accounts, no API keys. Nominatim is keyless and
identifies the app via `User-Agent`. Map tiles are public, served from
OpenFreeMap's CDN.

This is a deliberate trade-off (see `security-performance.md`).

## 7. Pagination, rate limiting, versioning

- **Pagination:** Nominatim's `limit=7`. The UI scrolls the list; no
  infinite scroll.
- **Rate limiting:** UI's 450 ms debounce; Nominatim's own 1 req/s cap.
- **API versioning:** None — Nominatim has a stable `/search` and
  `/reverse`. `format=jsonv2` is the version flag in the URL itself.

## 8. Error handling philosophy

- **Engine paths never throw to the OS.** Every OS call in
  `engine.ts` is wrapped in try/catch with a `console.warn` and a graceful
  fallback (`reconcileWatching` continues, `startStream` continues,
  `triggerAlarm` is idempotent so a partial failure doesn't double-ring).
- **Network calls degrade gracefully.** If Nominatim is down, the user
  can still drop a pin on the map and arm an alarm. If Nominatim returns
  no results, the list is empty — no crash.
- **Audio failures don't break ringing.** `startRinging`'s try/catch
  around the audio player means a missing bundled file or a denied audio
  session just means no looping sound; the notification channel sound
  still rings.
- **Permission failures are surfaced, not silenced.** The Home screen
  shows a banner when `perms.reliable === false`. The Settings screen
  offers deep-links to fix.

## 9. Validation

- **Slider bounds:** `MIN_RADIUS = 200`, `MAX_RADIUS = 10000` enforced by
  the `<Slider>` props.
- **Time window:** `canSave = !!destination && windowSet && !windowInvalid`
  where `windowInvalid` means `windowStart === windowEnd`.
- **Place choice:** must be non-null (`destination` must exist).
- **Alarm id:** generated by `newId()`, never accepted from user input.
- **Geocoding inputs:** `query.trim().length < 3` → no request. Coordinates
  from map taps come from `lngLat` and are passed as `parseFloat(it.lat)`
  / `parseFloat(it.lon)` on the way back from Nominatim.

## 10. What an interviewer might ask

- "Where do you do input validation?" — Slider props, `canSave` checks,
  `searchPlaces` abort on empty query.
- "What HTTP status codes do you handle?" — `!res.ok` is the only
  branch; specific 200 handling for `reverse`.
- "Do you retry failed requests?" — No. The user can type again.
- "What does idempotent mean in your context?" — `reconcileWatching` can
  be called any number of times with the same alarms list and the same
  end state results; `triggerAlarm` will not ring twice for the same
  arrival.
- "Where is your auth?" — There isn't one. That's a feature: no
  credentials to leak.
