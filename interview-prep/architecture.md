# Architecture

## Layering

The codebase is laid out in clear concentric layers. Each layer only talks to
the layer immediately below it (with one exception noted below).

```
┌──────────────────────────────────────────────────────────────┐
│  Screens (src/screens/*.tsx)         UI, navigation, gestures│
│  • HomeScreen / EditAlarmScreen / RingingScreen / Settings   │
│  • OnboardingScreen                                           │
├──────────────────────────────────────────────────────────────┤
│  Components (src/components/*.tsx, components/*.tsx)         │
│  • AlarmCard, BottomSheet, RingMark, TimeSelector, SearchBar  │
│  • CustomTabBar, themed-view/text, parallax-scroll-view      │
├──────────────────────────────────────────────────────────────┤
│  Zustand stores (src/storage/stores.ts)                      │
│  • useAlarms, useSettings, useRecentPlaces                    │
│  • Subscribe to DeviceEventEmitter events from the repo       │
├──────────────────────────────────────────────────────────────┤
│  Service layer (src/services/*.ts)    ─── engine, permissions│
│  • engine.ts (brain) · notifications · sound · geocoding     │
├──────────────────────────────────────────────────────────────┤
│  Background tasks (src/background/tasks.ts)                  │
│  • Defines LOCATION_TASK, GEOFENCE_TASK, notification actions│
├──────────────────────────────────────────────────────────────┤
│  Persistence (src/storage/persist.ts + repo.ts)              │
│  • Typed AsyncStorage gateway + repository                    │
├──────────────────────────────────────────────────────────────┤
│  Lib / types (src/lib/*.ts, src/types/index.ts)              │
│  • geo, time, id · Alarm / Place / AppSettings               │
├──────────────────────────────────────────────────────────────┤
│  Native / OS                                                   │
│  • expo-location · expo-task-manager · expo-notifications    │
│  • expo-audio · AsyncStorage (RNC) · MapLibre                 │
└──────────────────────────────────────────────────────────────�
```

The **one cross-layer exception** is that screens call `engine.handleLocationFixes`
inline (`HomeScreen.tsx` uses `Location.watchPositionAsync` and feeds each fix
straight into the engine). That's deliberate — it gives the foreground an
extra trigger path and live distance display, without round-tripping through
the AsyncStorage repo.

## File map

```
index.ts                     registers the root component; imports background/tasks FIRST
App.tsx                      hydrates stores → bootstrap() → renders stack
src/
  background/
    tasks.ts                 TaskManager.defineTask for LOCATION_TASK & GEOFENCE_TASK
                             + notification-action button listener
  services/
    engine.ts                reconcile loop, profile ladder, trigger, dismiss, bootstrap
    permissions.ts           snapshot fg+bg+notif, request helpers, deep-links
    notifications.ts         Android channel "alarm-v1", category "wakeystop-ring"
    sound.ts                 looping expo-audio player + Vibration
    geocoding.ts             Nominatim search + reverse (the only HTTP)
  storage/
    persist.ts               getJSON / setJSON / remove + KEYS constants
    repo.ts                  loadAlarms, upsertAlarm, patchAlarm, deleteAlarm,
                             getRinging, setRinging, loadSettings, saveSettings,
                             loadRecentPlaces, rememberPlace
                             emits EVT_ALARMS_CHANGED / EVT_RINGING_CHANGED
    stores.ts                zustand stores, subscribes to repo events
  types/
    index.ts                 Alarm, Place, AppSettings, GeocodeResult, defaults
  lib/
    geo.ts                   distanceMeters, formatDistance, circlePolygon, zoomForRadius
    time.ts                  minutesNow, todayKey, isWindowActive, minutesUntilWindow
    id.ts                    newId() — short unique id
  screens/
    HomeScreen.tsx           list of alarms + live distances + foreground watcher
    EditAlarmScreen.tsx      map + slider + active-hours picker + save
    RingingScreen.tsx        full-screen ring UI
    SettingsScreen.tsx       perms, battery-opt link, danger zone
    OnboardingScreen.tsx     first-run
  components/
    BottomSheet.tsx          dockable sheet used by EditAlarmScreen
    RingMark.tsx             amber concentric rings brand mark
    ui.tsx                   Button, Chip, Row, SectionLabel, Screen
    AlarmCard.tsx            row used in the list
  theme/index.ts             colors, radii, spacing, type tokens
  navigation/index.ts        RootStackParamList types, MAP_STYLE_URL
assets/sounds/alarm.wav      bundled alarm sound (required by audio attribute)
docs/                        ARCHITECTURE.md, TROUBLESHOOTING.md
```

## Key files in detail

### `src/services/engine.ts` — the brain

The most important file in the codebase. Four responsibilities:

1. **`reconcileWatching()`** — the reconcile loop. Computes desired OS state
   from current alarms and applies it. Idempotent.
2. **`handleLocationFixes()`** / **`handleGeofenceEvent()`** — trigger paths.
   Both call `triggerAlarm()` with idempotency guards.
3. **`triggerAlarm()`** / **`dismissRinging()`** — the ring lifecycle.
4. **`bootstrap()`** — recovery. Cold start + foreground.

### `src/storage/repo.ts` — the repository

The only module that knows the AsyncStorage key strings (delegated to
`persist.ts`'s `KEYS`). Pure async functions; no in-memory cache (the Zustand
stores are the cache). Emits `DeviceEventEmitter` events on writes so the UI
can refresh without polling.

### `src/storage/stores.ts` — UI-side state

Three zustand stores. Their action methods wrap repo calls and (where needed)
call `engine.reconcileWatching()`. They also subscribe to the
`DeviceEventEmitter` events so writes from the background-task JS context
show up in the UI.

### `src/background/tasks.ts` — must be imported before the React tree

`TaskManager.defineTask` requires global registration; if you import
`App.tsx` first, the task functions aren't registered yet and the OS will
throw at runtime when it tries to deliver an event. `index.ts` enforces
this ordering with a comment.

## Important technical decisions

- **Why a "service layer" in a mobile app?** (decision) It isolates the rules
  (when to ring, when to reconcile) from the UI (lists, cards) and from the
  storage (JSON shapes). Both the foreground UI process and the headless
  background-task JS context import the same service code, so the rules are
  applied identically in both.
- **Why Zustand?** (decision) Smaller API surface than Redux; works with
  the same code in both processes; lets screens subscribe to specific
  slices to avoid re-rendering the whole tree.
- **Why AsyncStorage rather than SQLite / MMKV?** (decision) Five small
  JSON blobs, sub-millisecond reads on modern Android, no migrations to
  write. A key-value store is enough; a relational store would be more
  code than benefit at this scale. The version suffix (`*.v1`) gives a
  migration hook when a future shape needs it.
- **Why `DeviceEventEmitter`?** (decision) Cross-process pub/sub inside the
  same JS bundle. AsyncStorage writes happen in the background-task context
  sometimes; the UI store needs to know.
- **Why `newArchEnabled: true`?** (decision) Required for `react-native-reanimated`
  4 / `react-native-worklets` 0.5; both ship only as Fabric/TurboModule
  modules. Trade-off: slightly larger APK, slightly faster startup, more
  work for libraries that haven't migrated yet.

## Failure modes the architecture addresses

| Failure mode                                  | Where it's addressed                  |
| --------------------------------------------- | -------------------------------------- |
| Process death mid-ring                        | `bootstrap()` reposts the notification + restarts sound |
| Reboot (drops Android geofences)              | `bootstrap()` → `reconcileWatching()` re-registers them |
| OS culls the app to save battery              | Foreground service + `isAndroidForegroundServiceEnabled` |
| Geofence delayed by doze                      | Foreground-service stream is the timely path |
| Duplicate trigger (geofence + fix ENTER)      | `alarm.inside` flag + `RETRIGGER_GUARD_MS = 90_000` |
| User toggles alarm off then back on same day  | `toggle()` clears `inside` and `lastCompletedDay` |
| User grants then revokes permission           | `reconcileWatching()` checks permissions and `stopWatchers()` if denied |
| Network down during Nominatim search          | `searchPlaces()` rejects; UI surfaces friendly error; pin still works |
| Stale `inside` flag stuck `true`              | Re-arm via `radiusMeters * 1.25` exit hysteresis |
| `reRingTimer` survives past user dismiss      | `stopReRingLoop()` is called inside `dismissRinging()` |
