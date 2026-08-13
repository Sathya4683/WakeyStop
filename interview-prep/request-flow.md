# Request Flows

This file walks through the **four** flows an interviewer is most likely to ask
about. Each one shows the actual files, the order of calls, and the failure
cases that matter.

## Flow 1 — Arming an alarm ("create alarm")

```mermaid
sequenceDiagram
  participant U as User
  participant E as EditAlarmScreen.tsx
  participant Z as useAlarms (zustand)
  participant R as repo.upsertAlarm
  participant AS as AsyncStorage
  participant Eng as engine.reconcileWatching
  participant Loc as expo-location
  participant OS as Android OS

  U->>E: tap "+ New alarm" → pick place → slider → time pickers → "Add alarm"
  E->>Z: upsert(alarm)
  Z->>R: upsertAlarm(alarm)
  R->>AS: setJSON(KEYS.alarms, alarms)  + emit EVT_ALARMS_CHANGED
  Z->>Eng: reconcileWatching()
  Eng->>R: loadAlarms()
  R-->>Eng: Alarm[] (now contains the new one)
  Eng->>Loc: getForegroundPermissionsAsync / getBackgroundPermissionsAsync
  Loc-->>Eng: granted?
  Eng->>Loc: startGeofencingAsync(GEOFENCE_TASK, regions)
  Loc->>OS: register N geofences
  Eng->>Loc: startLocationUpdatesAsync(LOCATION_TASK, profile, foregroundService)
  Loc->>OS: foreground service started, persistent notif posted
  Z-->>E: set({ alarms })  ← UI re-renders
```

**Files in this flow**

- `app/(drawer)/(tabs)/alarms.tsx` / `App.tsx` → navigates to `EditAlarm`
  (`HomeScreen` `onPress` on the FAB).
- `src/screens/EditAlarmScreen.tsx` — collects place, label, radius, repeat,
  sound, vibrate, window. Validates `canSave = destination && windowSet &&
  !windowInvalid`.
- `src/storage/stores.ts` `useAlarms.upsert` — calls repo + `reconcileWatching`.
- `src/storage/repo.ts` `upsertAlarm` — `loadAlarms`, find index or `unshift`,
  `saveAlarms`, emit event.
- `src/storage/persist.ts` `setJSON` → `AsyncStorage.setItem(KEYS.alarms, ...)`.
- `src/services/engine.ts` `reconcileWatching` — registers geofences +
  foreground service.
- `src/services/notifications.ts` `prepareNotifications` — called from
  `bootstrap()` to create the channel and category.

**Important failure cases**

- **No foreground permission.** `reconcileWatching` calls `stopWatchers()`
  and returns; the alarm is saved but won't fire in the background. The
  Home screen surfaces a banner.
- **No background permission.** Same path.
- **`startGeofencingAsync` throws.** Caught with `console.warn`; the
  foreground service still runs (the foreground service is the timely path;
  geofences are the safety net).
- **OS rejects the foreground service** (e.g. notification permission
  revoked). `startLocationUpdatesAsync` throws; logged; UI continues.
- **Process is killed between `saveAlarms` and `reconcileWatching`.**
  `bootstrap()` on the next launch re-registers everything.

## Flow 2 — Arrival triggers a ring

```mermaid
sequenceDiagram
  participant OS as Android OS
  participant T as TaskManager
  participant Eng as engine.handleLocationFixes
  participant R as repo
  participant AS as AsyncStorage
  participant Trg as engine.triggerAlarm
  participant Notif as notifications.presentRingNotification
  participant Snd as sound.startRinging
  participant Re as reRingTimer
  participant UI as RingingScreen / Notification

  OS->>T: location batch (foreground service) OR geofence ENTER
  T->>Eng: handleLocationFixes / handleGeofenceEvent
  Eng->>R: loadAlarms() (filtered to watchable)
  loop each watchable alarm
    Eng->>Eng: d = haversine(fix.coords, alarm.destination)
    alt d <= radiusMeters and isRingable and not inside and not lastTriggeredAt<90s
      Eng->>Trg: triggerAlarm(id, d)
      Trg->>R: patchAlarm(id, {inside:true, lastTriggeredAt: now, enabled: alarm.repeat})
      Trg->>R: setRinging({alarmId, startedAt: now})
      Trg->>Notif: presentRingNotification(alarm, d)
      Notif->>UI: high-importance sticky notification (action buttons)
      Trg->>Snd: startRinging({sound, vibrate})
      Snd->>UI: looping audio + Vibration pattern
      Trg->>Re: startReRingLoop(alarmId)  -- reposts every 30 s, max 10 times
    else
      Eng->>R: patchAlarm({inside}) only when crossing hysteresis band
    end
  end
  Eng->>Eng: maybe re-promote sampling profile
```

**Idempotency (the part to highlight)**

Three layers of guard, so the same arrival cannot ring twice:

1. `alarm.inside` — set true on the first trigger; short-circuits the next.
2. `RETRIGGER_GUARD_MS = 90_000` — even if `inside` got cleared by mistake
   (e.g. exit hysteresis tripped after the ring started), we won't re-ring
   for 90 s.
3. `isRingable(alarm)` — outside the active-hours window or already
   completed for today, the trigger is suppressed entirely.

**Files in this flow**

- `src/background/tasks.ts` — `TaskManager.defineTask(LOCATION_TASK, ...)`
  and `TaskManager.defineTask(GEOFENCE_TASK, ...)`.
- `src/services/engine.ts` — `handleLocationFixes`, `handleGeofenceEvent`,
  `triggerAlarm`, `startReRingLoop`.
- `src/storage/repo.ts` — `loadAlarms`, `patchAlarm`, `getRinging`,
  `setRinging`.
- `src/services/notifications.ts` — `presentRingNotification`,
  `prepareNotifications`.
- `src/services/sound.ts` — `startRinging`, `setAudioModeAsync`,
  `createAudioPlayer(ALARM_SOURCE)`.
- `src/screens/HomeScreen.tsx` — also feeds `handleLocationFixes([loc])`
  from the foreground `Location.watchPositionAsync` for live distance display
  *and* a backup trigger path when background permission is missing.
- `App.tsx` — `useEffect` on `ringingAlarmId` → `goToRinging()`.
- `App.tsx` — notification-response listener (DEFAULT_ACTION_IDENTIFIER)
  navigates to Ringing if the tapped notification id starts with `ring-`.

**Important failure cases**

- **Geofence ENTER and location fix ENTER race.** Both call `triggerAlarm`
  for the same alarm. The first sets `inside=true`; the second short-circuits
  on the guard.
- **Process dies mid-ring.** `bootstrap()` reads `getRinging()`. If
  `startedAt` was more than 15 min ago, calls `dismissRinging()` (we assume
  the user already missed it). Otherwise it restarts the sound and the
  notification stays posted.
- **Notification permission was revoked since the alarm was armed.**
  `triggerAlarm` doesn't depend on it; the in-app sound + Vibration will
  fire, but the OS-level lock-screen notification may not.
- **`reRingTimer` keeps firing after dismissal.** `stopReRingLoop()` is the
  first thing `dismissRinging` does.

## Flow 3 — Dismissing (or snoozing)

```mermaid
sequenceDiagram
  participant U as User (notification action OR screen tap)
  participant T as background/tasks OR App.tsx
  participant Eng as engine.dismissRinging
  participant R as repo
  participant Notif as notifications
  participant Snd as sound.stopRinging

  alt Notification action button (Dismiss / Snooze)
    U->>T: tap action button (headless context)
    T->>Eng: dismissRinging({snoozeMinutes: 5} if snooze)
  else In-app tap on RingingScreen
    U->>App.tsx: navigate to Ringing → tap button
    App.tsx->>Eng: dismissRinging({snoozeMinutes})
  end

  Eng->>Eng: stopReRingLoop()
  Eng->>Snd: stopRinging()
  Eng->>Notif: dismissRingNotification(alarmId)
  alt snooze
    Eng->>Notif: scheduleSnooze(alarm, minutes)
    Notif->>Notif: scheduleNotificationAsync (TIME_INTERVAL)
  else plain dismiss
    Eng->>Notif: cancelSnooze(alarm.id)
    opt repeat alarm
      Eng->>R: patchAlarm({lastCompletedDay: todayKey()})
    end
  end
  Eng->>R: setRinging(null)  + emit EVT_RINGING_CHANGED
  Eng->>Eng: reconcileWatching()  -- clean OS state
```

**Why two paths?**

The notification action buttons ("Dismiss" / "Remind me in 5 min") fire even
when the JS context is running only because the foreground service keeps it
alive. `src/background/tasks.ts` registers a *module-scope*
`Notifications.addNotificationResponseReceivedListener` so the buttons work
even before the React tree mounts.

The plain tap on the notification body (DEFAULT_ACTION_IDENTIFIER) is left
for the UI layer (`App.tsx`), which calls `goToRinging()`.

## Flow 4 — App launch / foreground (`bootstrap`)

```mermaid
sequenceDiagram
  participant OS as Android OS
  participant App as App.tsx
  participant St as zustand stores
  participant R as repo
  participant Eng as engine.bootstrap

  OS->>App: process start (cold)
  App->>App: SplashScreen.preventAutoHideAsync
  par hydrate
    App->>St: hydrateAlarms()
    St->>R: loadAlarms() + getRinging()
    App->>St: hydrateSettings()
    St->>R: loadSettings()
    App->>St: hydratePlaces()
    St->>R: loadRecentPlaces()
  end
  App->>Eng: bootstrap()
  Eng->>Eng: prepareNotifications() (idempotent)
  Eng->>R: getRinging()
  alt ringing exists
    alt startedAt > 15 min ago
      Eng->>Eng: dismissRinging()  -- assume missed
    else
      Eng->>Eng: startRinging({sound, vibrate})  -- resume
    end
  end
  Eng->>Eng: reconcileWatching()  -- re-register geofences, foreground service
  App->>App: SplashScreen.hideAsync()
  App-->>OS: UI ready
```

**The same `bootstrap()` is called on `AppState === 'active'`** so any change
since the app was last visible (permission grant, reboot, OS cull) is repaired
on the next foreground.

## What an interviewer might drill into

- "Why does `handleLocationFixes` re-load alarms twice?" — first to evaluate,
  then again to recompute the adaptive profile. Avoids holding a stale
  `Alarm[]` across async I/O. (Trade-off: an extra read; benefit: correctness
  when `patchAlarm` ran in between.)
- "Why is the re-ring timer capped at 10?" — to prevent an un-cancelled timer
  from posting notifications forever if `dismissRinging` never runs.
- "Why a 90-second retrigger guard instead of, say, 30?" — long enough that
  geofence + fix ENTER races are absorbed, short enough that a true re-entry
  (you left, came back) within a few minutes is still useful.
- "Why does `startStream` rate-limit to 45 s for the same profile id?" —
  avoids churning the foreground-service notification text on every fix.
- "Why are `idle`, `far`, `mid`, `near` the only profiles?" — battery
  research. Each step trades 10× more fixes for tighter accuracy.
- "Why a `viewbox` bias in Nominatim?" — Nominatim returns global results;
  biasing near the user makes the search feel "local".
