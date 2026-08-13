# Project Overview — WakeyWakeyStop

> Tagline (from `README.md`): **"Alarms that ring by place, not time."**

## What it does

A mobile alarm app for people falling asleep on buses, trains, and long rides.
Instead of picking a time, you pick a **destination on the map** and a **wake
distance**. The app watches your location in the background and rings the alarm
when you are within that distance of the destination — even if the bus is late,
even if the app was killed, even if the screen is off.

Key user-visible behaviours (all **(used)** unless marked):

- One-time and repeating alarms.
- Active-hours window (e.g. only between 5 pm and 6 pm).
- Adaptive precision — the app uses cheap sampling 300 km away and tight
  sampling in the final few kilometres.
- Snooze ("Remind me in 5 min") and dismiss from the notification action buttons.
- Search destinations (Nominatim) or drop a pin on the map.
- Recents, settings, battery-optimization deep link.
- Full recovery after reboot, OS kill, or process death.

## Stack (all **(used)**)

| Layer                | Choice                                                |
| -------------------- | ----------------------------------------------------- |
| Framework            | React Native 0.81.5, React 19.1, **Expo SDK 54**      |
| Language             | TypeScript (~5.9)                                     |
| Navigation           | `expo-router` (file-based), stack + drawer + tabs     |
| State (UI)           | `zustand` v5                                          |
| Persistence          | `@react-native-async-storage/async-storage`           |
| Maps                 | MapLibre (`@maplibre/maplibre-react-native`)          |
| Map tiles            | OpenFreeMap (vector, keyless, served from public CDN) |
| Search / geocoding   | OpenStreetMap **Nominatim** (`nominatim.openstreetmap.org`) |
| Location             | `expo-location` (foreground + background geofencing)  |
| Background tasks     | `expo-task-manager` + `expo-background-fetch`         |
| Notifications        | `expo-notifications` (channels + categories + actions) |
| Sound                | `expo-audio` (looping in-app)                         |
| Vibration            | `react-native` `Vibration` API                        |
| New Architecture     | `newArchEnabled: true` (Fabric + TurboModules)        |
| Build / distribution | Expo **EAS Build** (`eas.json`)                       |
| Project ID (EAS)     | `ace0a152-98bf-4046-a3a3-ada1603fd8d6`                |

> There is **no** database server, **no** auth provider, **no** queue server,
> **no** push-notification backend (Expo's free tier is used only for builds,
> not notifications), **no** S3 / Lambda / RDS / API Gateway. Everything is
> on-device.

## Architecture at a glance

```mermaid
flowchart TD
  subgraph Device
    UI[Screens<br/>HomeScreen / EditAlarmScreen / RingingScreen / SettingsScreen]
    Stores[Zustand stores<br/>useAlarms · useSettings · useRecentPlaces]
    Repo[Repository<br/>src/storage/repo.ts]
    AS[(AsyncStorage<br/>5 keyed JSON blobs)]
    Engine[Engine<br/>src/services/engine.ts]
    Tasks[Background Tasks<br/>expo-task-manager]
    OSLoc[expo-location<br/>Geofence API + Foreground Service]
    OSNotif[expo-notifications<br/>channel + category + actions]
    OSAudio[expo-audio<br/>looping player]
    Map[MapLibre + OpenFreeMap]
  end
  N[(Nominatim<br/>nominatim.openstreetmap.org)]
  EAS[(Expo EAS<br/>build & OTA)]

  UI --> Stores
  Stores --> Repo
  Repo <--> AS
  UI <--> Engine
  Engine --> OSLoc
  Engine --> OSNotif
  Engine --> OSAudio
  Tasks --> Engine
  OSLoc --> Tasks
  OSNotif --> Tasks
  UI --> Map
  UI -->|search / reverse| N
  EAS -.builds.-> Device
```

## Major components

- **`App.tsx`** — top-level component. Hydrates Zustand stores from AsyncStorage,
  calls `bootstrap()` (register OS watchers, repair ringing state), wires up
  notification-response → navigation.
- **`src/services/engine.ts`** — the brain. Two cooperating watcher mechanisms,
  adaptive sampling profile ladder, ring trigger, idempotency guard, dismiss.
- **`src/services/notifications.ts`** — Android `alarm-v1` channel (max
  importance, alarm-stream audio usage, bypass-DND), `wakeystop-ring` category
  with Dismiss + Snooze action buttons, presentRingNotification + snooze.
- **`src/services/sound.ts`** — looping `expo-audio` player; vibration.
- **`src/services/permissions.ts`** — uniform snapshot of fg + bg location +
  notifications; deep-link to OS settings and battery-optimization list.
- **`src/services/geocoding.ts`** — Nominatim search + reverse, debounced by
  caller, viewbox-bias near user, identifying `User-Agent` header.
- **`src/storage/persist.ts`** — single typed gateway to AsyncStorage
  (`getJSON` / `setJSON` / `remove`); the keys constants.
- **`src/storage/repo.ts`** — repository. `loadAlarms`, `upsertAlarm`,
  `patchAlarm`, `deleteAlarm`, `getRinging`, `setRinging`, `loadSettings`,
  `saveSettings`, `loadRecentPlaces`, `rememberPlace`. Emits
  `DeviceEventEmitter` events so the UI can refresh.
- **`src/storage/stores.ts`** — Zustand stores; subscriptions on the
  `DeviceEventEmitter` events from the repo so background-task writes propagate
  to the UI.
- **`src/background/tasks.ts`** — registers `LOCATION_TASK` and `GEOFENCE_TASK`
  with `expo-task-manager` and the notification-action listener. **Must** be
  imported before the React tree mounts (done in `index.ts`).
- **`src/types/index.ts`** — `Alarm`, `Place`, `AppSettings`, defaults,
  radius presets.
- **`src/lib/geo.ts`** — Haversine distance, GeoJSON circle polygon, zoom
  helper, "1.2 km" formatting.
- **`src/lib/time.ts`** — minutes-since-midnight, window math (incl.
  midnight-wrapping), `formatMinutes` / `formatWindow`.
- **`src/lib/id.ts`** — short collision-resistant id (`Date.now().toString(36) +
  Math.random().toString(36).slice(2,10)`).

## How the components interact (one paragraph)

UI screens read from Zustand stores, which mirror `AsyncStorage` via the
repository. When the user creates / toggles / deletes an alarm, the store calls
the repo (which writes JSON and emits a `DeviceEventEmitter` event) and then
calls `engine.reconcileWatching()` so the OS geofence list and foreground
service always match the current alarm list. Independently, `expo-task-manager`
runs the registered tasks whenever the OS delivers a geofence transition or a
batch of location fixes — those tasks call `engine.handleGeofenceEvent` /
`engine.handleLocationFixes`, which read the same AsyncStorage repo. So the
UI and the background-task JS contexts share one source of truth.

## Important technical decisions

- **No backend.** (used) Map tiles and geocoding are public, keyless, and used
  under their published terms. The user's positions never leave the device.
- **Foreground service, not just geofence.** (used) Android geofences can be
  delayed by minutes when stationary / dozing; for an asleep passenger this
  is unacceptable. A foreground location service with a user-visible
  notification runs while an alarm is armed.
- **Adaptive sampling.** (used) `idle → far → mid → near` ladder keeps battery
  cost flat for long journeys.
- **Dual trigger mechanism with idempotency.** (used) Geofence ENTER and
  foreground-fix ENTER can both fire for the same arrival; the engine guards
  with `alarm.inside` and a 90 s `lastTriggeredAt` window.
- **Idempotent `reconcileWatching()`.** (used) Same function is called after
  every alarm mutation, on cold start, on app foreground, and from inside the
  geofence handler. It computes the desired state and applies it; it is safe
  to call many times.
- **Schema versioning in keys.** (used) Keys are `wakeystop.alarms.v1` etc.
  Migration logic exists in `loadAlarms` for the pre-window field shape.
- **AsyncStorage as the only persistent store.** (used) Single typed gateway
  (`persist.ts`) is the only thing that knows key strings — everything else
  reads/writes JSON through it.
- **New Architecture (`newArchEnabled: true`).** (used) The app uses Fabric and
  TurboModules via `react-native-reanimated` 4 and `react-native-worklets`.
  This is the Expo SDK 54 default.

## 30-second explanation

> WakeyWakeyStop is a mobile alarm app that rings when you *arrive somewhere*
> instead of at a set time. You pick a destination on the map and a wake
> distance, arm the alarm, and the app uses two cooperating mechanisms — OS
> geofences for the cheap wake-up and an adaptive foreground location service
> for the precise, timely triggers — to ring a loud notification, play a
> looping alarm sound, and vibrate when you get within that radius. It runs
> entirely on-device: no accounts, no backend, AsyncStorage for state,
> public-keyless map tiles and Nominatim for search.

## 1-minute explanation

> The app is built on Expo SDK 54 / React Native 0.81 with the New
> Architecture enabled. State lives in three Zustand stores that mirror five
> versioned JSON blobs in AsyncStorage via a single typed repository. The
> interesting part is `src/services/engine.ts`: it implements an *idempotent
> reconcile loop*. Whenever an alarm is mutated, on cold start, on app
> foreground, and from inside the geofence handler, `reconcileWatching()`
> computes the desired OS state — N geofences for the current alarms plus
> one foreground-service location stream whose accuracy and cadence are
> picked from a four-tier profile ladder (`idle → far → mid → near`) based
> on the user's distance from the nearest active alarm. Location fixes and
> geofence transitions, whether delivered to the UI process or to a headless
> background-task process, both run through the same `handleLocationFixes`
> / `handleGeofenceEvent` handlers, which read the same AsyncStorage repo.
> Idempotency is enforced by an `inside` flag and a 90-second
> `lastTriggeredAt` window so a simultaneous geofence-ENTER and fix-ENTER
> cannot double-ring. Recovery from process death, reboot, or
> battery-optimization cull is `bootstrap()` — re-register channels,
> re-register geofences, repair a mid-ring interruption.

## 2-minute explanation

> WakeyWakeyStop solves a deceptively hard problem: wake me up *when I get
> there*, even if I don't know when "there" is, even if the bus is late,
> even if the app was killed by Android to save battery.
>
> The product loop is: pick a destination on a MapLibre map (tiles served
> from OpenFreeMap, no API keys), choose a wake distance (200 m to 10 km),
> set an active-hours window so morning trips don't trip the evening alarm,
> arm. The app then watches you. It does this with two cooperating OS
> mechanisms: (a) Android's fused-geofencing service — one region per armed
> alarm, near-zero battery cost, survives backgrounding; this is the safety
> net; (b) an adaptive foreground-service location stream whose profile
> (accuracy and time/distance intervals) is selected from `idle → far → mid
> → near` based on your distance to the nearest ringable alarm. The
> foreground service is needed because geofence delivery on Android can be
> delayed by minutes when the device is stationary or dozing — for someone
> asleep on a train, that delay matters. The foreground service also keeps
> the JS runtime alive so the full ringing experience (looping audio via
> `expo-audio`, the RingingScreen UI, vibration) can run.
>
> All persistent state lives in five versioned JSON blobs in AsyncStorage,
> accessed through a single typed repository (`src/storage/repo.ts`). Three
> Zustand stores mirror the data and subscribe to `DeviceEventEmitter`
> events emitted by the repo, so writes from the background-task JS context
> propagate to the UI. The trigger path is idempotent: the
> `handleLocationFixes` and `handleGeofenceEvent` handlers both call
> `triggerAlarm`, which short-circuits if `alarm.inside` is already true or
> `lastTriggeredAt` is within 90 s — duplicate triggers from the two
> delivery channels cannot double-ring.
>
> Recovery from the OS killing the process — including reboot, which drops
> Android geofences — is centralised in `bootstrap()` and runs on cold
> start, on app foreground, and is idempotent enough to also be called
> after every mutation. Permissions are a first-class concern: a snapshot
> function reports `reliable: foreground ∧ background ∧ notifications`,
> the UI surfaces a banner when that's false, and the settings screen
> deep-links to both the app settings and the OS battery-optimization list
> so the user can grant "Allow all the time" location and exempt the app
> from doze. There is no backend, no account system, no API keys: the only
> outbound network call is to OpenStreetMap's Nominatim for search and
> reverse-geocode, with a proper identifying `User-Agent` and a debounced
> caller. Build and distribution go through Expo's EAS Build.
