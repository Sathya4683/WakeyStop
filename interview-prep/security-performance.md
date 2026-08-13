# Security & Performance

## Security

WakeyWakeyStop is single-user, on-device, no-account. That changes the
shape of the threat model significantly — most web-backend security
controls (auth, CORS, CSRF, injection, secrets) are not applicable. The
controls that *are* applicable are around Android permissions, OS
integration boundaries, and what little network surface exists.

### Threat model summary

| Asset                                    | Threat                                                  | Control in this project                              |
| ---------------------------------------- | ------------------------------------------------------- | ---------------------------------------------------- |
| User's location                          | App exfiltrating location to a server                   | App makes no location call to a server; only typed search text to Nominatim |
| Alarm config + recent places             | Other apps reading AsyncStorage                         | Android per-app sandbox; AsyncStorage is per-app      |
| Background operation                     | Foreground service draining battery / spying            | Persistent notification shown; OS-level battery + permission controls |
| User-granted permissions                 | App abusing them                                        | Only used for documented purposes; manifest entries are minimal |
| Search query                             | Carrying more than the typed text                       | Only the query string is sent; no coordinates        |
| Map tiles                                | Tracking who fetched what                               | Public CDN; no auth                                  |
| Signing key                              | Compromised key → malicious update                      | Held in Expo EAS, not in the developer machine       |
| App reverse engineering                  | Attacker reads the bundled code                         | Standard React Native bundle exposure — no secrets to protect |
| Notification abuse                       | Sticky alarm notification that won't dismiss            | `dismissRingNotification` is the dismiss path; the action button calls `dismissRinging()` |

### Permissions

Declared in `app.json`:

**iOS (`Info.plist`):**

- `NSLocationWhenInUseUsageDescription` — "We use your location to alert
  you before your stop."
- `NSLocationAlwaysAndWhenInUseUsageDescription` — "We use background
  location to notify you even when the app is closed."

**Android (`AndroidManifest.xml` via plugin):**

- `ACCESS_FINE_LOCATION`
- `ACCESS_COARSE_LOCATION`
- `ACCESS_BACKGROUND_LOCATION`
- `POST_NOTIFICATIONS`
- `FOREGROUND_SERVICE`

The plugin (`expo-location`) also sets:

- `isAndroidBackgroundLocationEnabled: true`
- `isAndroidForegroundServiceEnabled: true`

The `expo-splash-screen` plugin controls the splash background and
adaptive-icon resources. Nothing else is requested.

### Permissions are a feature, not a checkbox

`src/services/permissions.ts`:

```ts
export async function getPermissionSnapshot(): Promise<PermissionSnapshot> {
  const [fg, bg, notif] = await Promise.all([
    Location.getForegroundPermissionsAsync(),
    Location.getBackgroundPermissionsAsync(),
    Notifications.getPermissionsAsync(),
  ]);
  const snapshot = {
    foreground: fg.granted,
    background: bg.granted,
    notifications: notif.granted,
  };
  return { ...snapshot, reliable: snapshot.foreground && snapshot.background && snapshot.notifications };
}
```

The `reliable` flag is the only thing the UI cares about: all three must
be true for a fully reliable, screen-off, dozing-user alarm.

The Home screen surfaces a banner when `reliable` is false and there's at
least one alarm. The Settings screen offers:

- "Allow all the time" deep-link (Android 11+ doesn't show an in-app
  dialog — the OS routes the user to the app's settings page).
- "Open notification settings" deep-link.
- "Battery optimization" deep-link (so the OS doesn't throttle the
  foreground service).

### Secrets and environment variables

There are no secrets in this app. There is no `.env` file. The only
configuration that resembles a key is the Google Maps API key in
`app.json` (`googleMaps.apiKey`) — but the app uses MapLibre +
OpenFreeMap, not Google Maps, so this key is **unused** in the current
code path. **(cleanup)** Removing the unused Google Maps key would
harden the bundle, since a bundled key is a tiny attack surface even if
it isn't used.

### Input validation

- Map taps produce a coordinate pair — bounded by MapLibre; no user-typed
  coordinates.
- Search query is trimmed, must be ≥ 3 chars to trigger a request.
- Time window: `canSave` enforces both endpoints are set and not equal.
- Radius: bounded by `MIN_RADIUS`/`MAX_RADIUS` at the slider level.
- Alarm label: `label.trim() || destination.name || 'Wake me here'`.

### Injection

- **SQL:** No SQL anywhere.
- **NoSQL:** No NoSQL store; AsyncStorage is just JSON.
- **HTTP:** Only the search query is sent over HTTP, and it's
  URL-encoded into a `URLSearchParams` — no string concatenation into the
  URL.
- **HTML/DOM:** No `innerHTML`, no `WebView`. React Native primitives
  render all text; no HTML parsing.
- **JS:** No `eval`, no `Function` constructor.

### CORS

Not applicable — the app is not a browser. The single HTTP call goes
from the RN `fetch` (no Origin header) to Nominatim.

### CSRF

Not applicable — no auth, no session.

### XSS

Not applicable — no WebView, no HTML rendering.

### File uploads

None. No `expo-document-picker` usage in any code path that uploads;
the dependency is declared but unused in the current code.

### Webhook verification

There are no webhooks. The OS-level "callbacks" are:

- `Location` geofence transitions — delivered by the OS to the registered
  task; no auth needed.
- `Location` location batches — same.
- `Notifications` action responses — same; `actionIdentifier` is
  validated (`ACTION_DISMISS` / `ACTION_SNOOZE`).

### IAM / cloud permissions

No IAM — no cloud account.

### Sensitive data in logs

`console.warn` is used for engine failures. It logs message strings only,
no coordinates, no alarm labels. **(used, conservative)** A more
paranoid build would strip these entirely; the current build is fine.

### Sensitive data on disk

All alarms, recent places, settings are stored in AsyncStorage on the
device. Android per-app sandbox prevents other apps from reading it. On a
rooted device or in a backup, the data is readable. **(decision)** A
future enhancement could encrypt the JSON blobs with a key derived from
the Android Keystore.

## Performance

The performance story here is mostly about **battery** (the foreground
service is always-on when an alarm is armed) and **timeliness** (the
user is asleep; latency matters).

### Adaptive sampling ladder

The most interesting performance control. From `engine.ts`:

| Profile | Accuracy       | Time (ms) | Distance (m) | Triggered when          |
| ------- | -------------- | --------- | ------------ | ----------------------- |
| `idle`  | `Low`          | 900 000   | 500          | No window is currently active |
| `far`   | `Balanced`     | 120 000   | 1000         | nearest gap > 15 km      |
| `mid`   | `Balanced`     | 30 000    | 250          | nearest gap > 2.5 km     |
| `near`  | `High`         | 8 000     | 60           | nearest gap ≤ 2.5 km     |

So a 300 km journey costs almost nothing for the first 285 km, then
ramps up sampling as the user approaches. **(decision)**

### Why two delivery channels?

- **Geofences** are the cheap wake-up — survive backgrounding, near-zero
  battery.
- **Foreground service stream** is the timely channel — geofence delivery
  on Android can be delayed by minutes when the device is stationary or
  dozing, which is unacceptable for an asleep passenger.

The engine uses both; the `inside` flag + `RETRIGGER_GUARD_MS = 90_000`
makes duplicates harmless. **(decision)**

### Where are the slow paths?

- **Nominatim search** — ~200 ms RTT in practice; UI's 450 ms debounce +
  `AbortSignal` cancellation handle typing.
- **`loadAlarms` inside hot loops** — the engine calls it twice in
  `handleLocationFixes`. Each call is a single `getItem` + `JSON.parse`,
  sub-ms for a small list. Acceptable.
- **`prepareNotifications`** — only runs once (`prepared` flag).
- **Foreground service start** — only when the profile changes (45 s
  rate-limit on text updates).
- **Map tile rendering** — MapLibre vector tiles; MapLibre handles LOD.

### Concurrency model

- **JS is single-threaded.** All async work is on the JS event loop.
- **`expo-task-manager` tasks** run in a separate JS context inside the
  same process — they do not block the UI, but they share the same
  AsyncStorage SQLite file.
- **Two processes** — the UI process and a background task process (when
  the foreground service is active). Both share AsyncStorage.
- **The foreground service** runs the JS context that defines the
  location task; while it's alive, the UI process is also alive.

### Race conditions

| Race                                                           | Resolution                                              |
| -------------------------------------------------------------- | ------------------------------------------------------- |
| Two `triggerAlarm` calls in the same tick (geofence + fix)     | `alarm.inside` flag + 90 s `lastTriggeredAt` window      |
| UI process deletes alarm while background process patches it   | Last-write-wins; `reconcileWatching` cleans up next time |
| Foreground `watchPositionAsync` and background `startLocationUpdatesAsync` both delivering fixes | `HomeScreen`'s foreground watcher also calls `handleLocationFixes`; the engine is idempotent |
| Two `reconcileWatching` calls in flight                        | Both end with the same state; idempotent                |
| User toggles alarm off then back on while inside geofence      | `toggle()` clears `inside` and `lastCompletedDay`       |
| `reRingTimer` set after `dismissRinging`                       | `stopReRingLoop()` is the first thing `dismissRinging` does |

### Memory

- Alarms list: tens of items × ~250 bytes = a few KB.
- Audio player: a single `AudioPlayer` instance, replaced on each
  `startRinging`.
- `Vibration.vibrate(pattern, true)` runs until `Vibration.cancel()`.
- Map markers: at most one pin + one circle (MapLibre handles).

### Caching

- Zustand stores cache the parsed JSON.
- `AsyncStorage` itself caches in SQLite memory.
- The `StoredProfile` cache prevents the foreground service from being
  restarted every fix.

### Network performance

- One HTTP host (Nominatim).
- One tile CDN (OpenFreeMap).
- `User-Agent` is fixed.
- No retries on Nominatim failure — let the user retry.

### What "10× traffic" means here

For a backend app this would mean 10× more RPS. For WakeyWakeyStop:

- 10× more users = 10× more AsyncStorage usage on 10× more devices; the
  per-device cost is unchanged.
- 10× more alarms per user = bigger `alarms` blob; the engine does
  N linear scans per fix, so cost grows O(N). With N ≈ 100 alarms this
  is still sub-millisecond per fix.
- 10× more simultaneous fixes per second per device: irrelevant; the
  foreground service is capped by OS limits, and the engine is idempotent.

The actual ceiling is the OS:

- **Geofences:** ~100 active regions per app (Android). Above that,
  `startGeofencingAsync` rejects.
- **Foreground service:** one per app.
- **Notification channels:** a few dozen per app.

### Performance gotchas

- `JSON.parse` on every `loadAlarms` call. For a 1 KB blob it's ~0.1 ms;
  fine. **(used)**
- No `multiGet` to batch reads — single key reads are fine here.
- `Date.now()` inside hot loops — microseconds; fine.
- `haversine` is O(1) per alarm — fine.

### "What happens at 10× traffic?"

- Per-device cost: unchanged.
- Server cost: there is no server.
- The bottleneck would become the OS geofence quota; the mitigation is
  to drop the most distant alarm when over quota.

### "Which part would become the bottleneck first?"

If users start adding dozens of alarms: `loadAlarms` + linear scans per
fix. Mitigation: an in-memory `Map<id, index>` rebuilt on each write.

If many users at once: irrelevant; per-device.

If Nominatim is down: no fallback other than a pin drop.

### "How would you improve performance?"

- Cache the parsed `Alarm[]` in a module-level variable, invalidate on
  writes.
- Use SQLite with indexes (probably overkill).
- Move Haversine to a TurboModule if it ever becomes hot.
- Pre-compute the geofence polygon as a constant (only the centre
  changes — the polygon is recomputed on every slider move).
