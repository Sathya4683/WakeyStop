# Project-Specific Interview Questions

These are the questions an interviewer is most likely to ask about
**this specific project**. Organised by difficulty. The "Strong answer"
column is concise but complete — read it before the interview so you
don't have to reconstruct it under pressure.

## Basic — you should definitely know these

### Q1. What does the app do?

**What a good answer should cover:** one-sentence product pitch,
primary user, what makes it different from a clock alarm.

**Strong answer:** WakeyWakeyStop is a mobile alarm that rings by
*place*, not time. You pick a destination on a map and a wake distance;
when you are within that radius (and inside the active hours window)
the app plays a loud looping alarm and posts a sticky notification. It's
for people falling asleep on buses, trains, and long rides — anyone who
can't trust an arrival time.

**Follow-ups:** how is this different from a regular alarm? → A regular
alarm needs an arrival time you can't know; this app reacts to your
position.

### Q2. What is the tech stack?

**What a good answer should cover:** RN/Expo, language, state, storage,
maps, location, notifications, build.

**Strong answer:** Expo SDK 54 on React Native 0.81 with the New
Architecture enabled. TypeScript throughout. UI state is in three
Zustand stores that mirror five versioned JSON blobs in AsyncStorage.
The map is MapLibre with OpenFreeMap vector tiles (no API key);
destination search is OpenStreetMap Nominatim. Location uses
`expo-location` (geofences + foreground-service stream). Background
tasks use `expo-task-manager`. Notifications and sound use
`expo-notifications` and `expo-audio`. Build and OTA go through EAS.

**Follow-up:** Why Expo instead of bare RN? → Expo SDK 54 has the
plugins I need (`expo-location`, `expo-notifications`, `expo-audio`,
`expo-task-manager`), and EAS means I don't manage the Gradle toolchain.

### Q3. Where is the database? Is there a backend?

**Strong answer:** No backend, no DB server. All persistent state is
in AsyncStorage on the device — five JSON blobs under versioned keys
(`wakeystop.alarms.v1`, etc.). The "service layer" in `src/services/`
runs both in the UI process and in a headless background-task JS
context. The only outbound HTTP call is to Nominatim for search.

**Follow-up:** Why no backend? → Privacy (locations never leave the
device), operational simplicity, and the only feature that needed the
network (search) is satisfied by a public keyless service.

### Q4. Walk me through what happens when the user arms an alarm.

**Strong answer:** EditAlarmScreen collects the place (tap or search),
the radius slider value, the active-hours window, and the toggles. On
save, the screen calls `useAlarms.upsert(alarm)`, which goes through
`repo.upsertAlarm` (writes JSON, emits a `DeviceEventEmitter` event),
then calls `engine.reconcileWatching()`. Reconcile checks the foreground
+ background permissions, registers one geofence per enabled alarm via
`Location.startGeofencingAsync`, and starts a foreground-service
location stream with the right adaptive profile (idle, far, mid, or
near based on the user's current distance to the nearest active
alarm).

**Follow-up:** What if there's no background permission? → Reconcile
calls `stopWatchers` and returns; the alarm is saved but won't fire
while the app is backgrounded. The Home screen surfaces a banner.

### Q5. How does the alarm actually fire?

**Strong answer:** Two delivery channels both call `engine.triggerAlarm`.
The OS geofence delivers an ENTER event to the registered task; the
foreground-service location stream delivers a batch of fixes to its
task. Both call the same engine functions; both are idempotent. The
trigger sets `inside: true` on the alarm, marks `lastTriggeredAt`,
posts a sticky high-importance notification with action buttons, starts
looping audio, and starts a re-ring timer (every 30 s, max 10 times).

**Follow-up:** What if both fire for the same arrival? → The second is
short-circuited by the `inside` flag and the 90 s `lastTriggeredAt`
window.

### Q6. Why two delivery channels?

**Strong answer:** OS geofences are the cheap wake-up — they survive
backgrounding and cost almost no battery, but on Android their delivery
can be delayed by minutes when the device is stationary or dozing. For
someone asleep on a train, that delay is unacceptable. The
foreground-service location stream is the timely channel — the
foreground service also keeps the JS runtime alive so the in-app
ringing experience (looping sound, full-screen UI, vibration) can run
without a separate process. Both are needed; both feed the same
engine.

## Intermediate — testing whether you actually understand the implementation

### Q7. What is `reconcileWatching`?

**Strong answer:** It's the idempotent loop that brings the OS
watchers in line with the current alarm list. It loads the alarms,
checks permissions, and either `stopWatchers` (if there are no enabled
alarms or no permissions) or starts the right geofence list and
foreground-service stream. It's called after every alarm mutation, on
cold start, on app foreground, and from inside the geofence handler —
so it doubles as the recovery path after process death, OS kill, or
reboot.

**Follow-up:** Why call it from inside the geofence handler? → An ENTER
event is a chance to promote the stream to a tighter profile if the
window just opened; reconcile re-evaluates everything.

### Q8. How do you handle idempotency in the trigger path?

**Strong answer:** Three layers:
1. `alarm.inside` — set to `true` on the first trigger; the next call
   short-circuits on `if (alarm.inside) return`.
2. `RETRIGGER_GUARD_MS = 90_000` — even if `inside` was cleared, we
   won't re-ring within 90 s.
3. `isRingable(alarm)` — outside the active-hours window or already
   dismissed for today, the trigger is suppressed entirely.

This means a simultaneous geofence-ENTER and fix-ENTER for the same
arrival cannot double-ring.

### Q9. What happens when the OS kills the app?

**Strong answer:** `bootstrap()` runs on every cold start and on
`AppState === 'active'`. It calls `prepareNotifications` to ensure the
channel exists, reads the ringing state, and either dismisses a stale
ring (started more than 15 min ago — assume the user already missed it)
or resumes the in-app sound. Then it calls `reconcileWatching()` to
re-register all OS resources that the OS may have dropped.

**Follow-up:** What specifically does the OS drop on reboot? → Android
drops registered geofences on reboot. The foreground-service
notification is also gone. `bootstrap` re-registers both.

### Q10. Walk me through the snooze flow.

**Strong answer:** "Remind me in 5 min" is a notification action button
with `actionIdentifier === ACTION_SNOOZE`. The listener in
`src/background/tasks.ts` calls `engine.dismissRinging({ snoozeMinutes:
5 })`. That stops the re-ring loop and the audio, dismisses the ring
notification, schedules a one-shot `TIME_INTERVAL` notification via
`scheduleSnooze`, clears `setRinging`, and calls `reconcileWatching()`.
The snooze notification fires the standard channel sound after 5 min.

**Follow-up:** What if the user dismisses normally during the snooze
window? → `dismissRinging` cancels the scheduled snooze via
`cancelSnooze`. If the alarm was repeating, it marks `lastCompletedDay`
so it doesn't fire again today.

### Q11. Why is the foreground-service notification text rate-limited?

**Strong answer:** Updating the persistent notification's text causes
the OS to redraw it (and on some OEM Android skins, plays a small
animation). Updating it on every fix would be churn. The engine
compares the desired profile id and text against the stored profile;
it only restarts the stream when the profile id changed, or when the
text changed and the last set was more than 45 s ago.

**Follow-up:** What's the trade-off? → Up to 45 s of stale text. The
user is asleep and looking at a notification text change every minute
would be jarring; the trade-off favours stillness.

### Q12. Why is `recentPlaces` capped at 6?

**Strong answer:** UX decision — the list is shown in the editor as a
short hint. Six covers the typical "places I go often" set (home, work,
a couple of transit stations, a couple of friends' places). The cap is
in `repo.rememberPlace` (`MAX_RECENT = 6`); dedup is by coordinate
equality (`Math.abs > 1e-4`).

**Follow-up:** Why dedup by coordinates rather than name? → Two places
can have the same name; coordinates are the only stable identity for
an on-device point.

### Q13. Why does the engine call `loadAlarms` twice in
`handleLocationFixes`?

**Strong answer:** The first call evaluates each alarm; the second
call (after the loop) recomputes the adaptive sampling profile. Doing
the second read after the loop guarantees the second call sees any
`patchAlarm({inside: ...})` writes made during the evaluation. A
cached array could be stale.

**Follow-up:** What's the cost? → One extra `AsyncStorage.getItem` +
`JSON.parse` per fix. At 8 s cadence in the "near" profile that's ~7
extra reads per minute; sub-millisecond each. Worth the correctness.

### Q14. How is midnight-wrap handled in the active-hours window?

**Strong answer:** `isWindowActive(start, end, now)` treats the window
as a half-open interval `[start, end)`; if `start < end` it's the
simple case, otherwise the window crosses midnight and is active when
`now >= start || now < end`. `minutesUntilWindow` uses
`(start - now + 1440) % 1440` to wrap around. The user can therefore
arm an alarm for, say, 23:00–01:00 — useful for late-night trains.

**Follow-up:** What's the zero-window case? → `start === end` returns
false from `isWindowActive`; the UI surfaces the validation error
"Start and end can't be the same time."

### Q15. How does the app behave if Nominatim is down?

**Strong answer:** `searchPlaces` throws; the editor surfaces
*"Search is unreachable. Check your connection, or drop a pin on the
map."* The pin drop path doesn't depend on the network — the user can
still arm an alarm without search. `reverseGeocode` returns null on any
error and the pin stays un-named until a later call resolves.

## Follow-ups — what an interviewer might ask after your first answer

### Q16. (After Q5) What is the `reRingTimer` and why is it capped at 10?

**Strong answer:** After `triggerAlarm`, the engine schedules a
`setInterval` every 30 s that re-posts the same sticky notification.
This is a backstop for the (rare) case where the OS dismisses the
notification — the user sees it pop back up. The cap at 10 means at
most 5 minutes of re-ringing; beyond that, something is wrong and we
should not spam the notification shade. `stopReRingLoop` is the first
thing `dismissRinging` does, so a normal dismiss ends the loop
immediately.

### Q17. (After Q4) Why does `upsertAlarm` `unshift` instead of `push`?

**Strong answer:** The list in the UI shows newest first. `unshift`
adds to the front; `push` would add to the back and force a manual
sort on every read.

### Q18. (After Q7) What if `reconcileWatching` runs while another
`reconcileWatching` is already running?

**Strong answer:** The function is async and not protected by a
mutex, so a second call can begin before the first finishes. Both
compute the same desired state and apply it; the result is the same.
The OS APIs (`startGeofencingAsync`, `startLocationUpdatesAsync`) are
idempotent — calling them again with the same arguments is a no-op or
a re-registration. There is no correctness issue, just a small amount
of duplicated work.

**Follow-up:** When would this happen? → E.g. a geofence ENTER triggers
`reconcileWatching`, and at the same time a foreground fix is
delivered to the location task which also calls `reconcileWatching`
indirectly via `handleLocationFixes`. Both paths are safe.

### Q19. (After Q3) What about app updates — what happens when the
schema changes?

**Strong answer:** Every storage key carries a `.v1` suffix; if the
shape ever changes materially the app writes to `*.v2` and keeps
`*.v1` for one-shot migration. The current code has an inline
migration in `loadAlarms()` for the pre-window field shape — it gives
missing `windowStart`/`windowEnd` an all-day window inline. Future
migrations follow the same pattern but use a separate key.

**Follow-up:** What if the user updates from v0.1 to v0.2 with no
migration code? → The JSON.parse still works; fields the new code
doesn't know about are ignored; new fields the new code expects are
`undefined` and the migration fill kicks in.

### Q20. (After Q8) What if the user toggles an alarm off and back on
while still inside the radius?

**Strong answer:** `useAlarms.toggle()` calls `repo.patchAlarm(id, {
enabled, inside: false, lastCompletedDay: undefined })`. Clearing
`inside` and `lastCompletedDay` is what makes a re-arm actually work —
otherwise the idempotency guards would suppress the next ring.

## Deep but realistic — trade-offs, failure cases, scalability

### Q21. Why is the geofence registered *outside* the active window?

**Strong answer:** A transition is a free wake-up. Even if the window
isn't open yet, knowing you're inside the radius lets the engine set
`inside: true` so the alarm only rings on a genuine *arrival* during
the window — not on "already home before the window opens". And
registering it once instead of churning the list as windows open/close
is simpler. The actual ring is gated on `isRingable`.

### Q22. What if the foreground-service notification is dismissed by
the user?

**Strong answer:** The OS keeps the foreground service alive as long as
the process is alive, regardless of whether the notification was
swiped away (on modern Android — older versions varied). The location
stream continues. The trade-off: a user who actively dismisses the
notification probably wants less battery cost, not more.

**Follow-up:** What would you change? → Honour the dismiss: if the
notification is dismissed by the user, switch to a cheaper profile or
stop the foreground service entirely. **(improvement)**

### Q23. What happens if the user has hundreds of alarms?

**Strong answer:** The OS geofence quota kicks in first —
`Location.startGeofencingAsync` rejects above ~100 regions. The engine
catches the throw and continues with the foreground stream. The
`alarms` blob would also grow; each fix does a linear scan of the
enabled alarms. The cap is roughly: at 100 alarms × Haversine per
fix × 1 fix per 8 s, that's ~12 comparisons per second — trivial.

**Follow-up:** How would you scale to 1000 alarms? → Cache the parsed
`Alarm[]` in a module-level variable; index by id; consider bucketing
by geohash to avoid scanning all alarms per fix.

### Q24. Why is the `inside` hysteresis band 1.25× the radius?

**Strong answer:** `if (alarm.inside && d > alarm.radiusMeters *
1.25)` re-arms a repeating alarm when you leave the area. The 1.25×
prevents flapping at the boundary — GPS noise is typically ±10–50 m,
so a band of just the radius would constantly re-arm and suppress
itself. 1.25× gives a comfortable margin while staying meaningful
(e.g. 1 km alarm re-arms once you're beyond 1.25 km).

### Q25. What if the user is in airplane mode?

**Strong answer:** No effect on geofencing (it's OS-local). No effect
on the foreground service (it's OS-local). No effect on the alarm
sound (bundled audio). Only effect: search and reverse-geocode fail
gracefully.

### Q26. What if the device is offline (no cellular, no Wi-Fi)?

**Strong answer:** Same as airplane mode for the core alarm logic.
The user can still create, edit, arm, and trigger alarms offline.

### Q27. Why is `prepareNotifications` idempotent with a `prepared`
flag?

**Strong answer:** The function is called from `bootstrap()` on every
cold start and foreground, and also from `presentRingNotification` and
`scheduleSnooze` before posting. Calling `setNotificationChannelAsync`
twice with the same args is a no-op in the OS, but it does involve
crossing the bridge. The `prepared` flag makes it free on the second
call.

### Q28. Why no SQLite / Realm / MMKV?

**Strong answer:** AsyncStorage's per-key reads are sub-millisecond on
modern Android; the schema is five small JSON blobs; there's no join,
no aggregation, no transaction-across-keys. SQLite would add a
dependency and migration discipline for no perceptible benefit.
MMKV would be a fast key-value store with similar ergonomics; the
trade-off is mostly binary size.

**Follow-up:** When would you switch? → If the alarms list grew to
hundreds and we needed indexed lookups, or if we needed cross-key
atomic writes (we have one path that would benefit: `triggerAlarm`'s
`patchAlarm + setRinging` sequence — see database.md §5).

### Q29. What does the OS do when a foreground-service app is "idle"?

**Strong answer:** It depends on the OEM. AOSP would keep the JS
context alive; Samsung and Xiaomi may add their own doze rules. The
"battery optimization" deep-link in Settings is the mitigation — the
user exempts the app from OEM-specific throttling. The README and the
settings screen both prompt the user through this on first arm.

### Q30. How would you add multi-device sync?

**Strong answer:** Add a server with a per-user identity (Cognito or
similar), a per-user store (DynamoDB single-table or Aurora
PostgreSQL), a sync protocol (WebSocket for online devices; pull-on-
launch for offline), and conflict resolution (CRDT or last-write-wins
on per-alarm version vectors). The on-device schema stays the same;
AsyncStorage becomes a local cache of the server state. The trade-off:
the privacy story weakens — locations now transit the server — and the
operational cost is non-trivial.

### Q31. How would you make this work on iOS?

**Strong answer:** `expo-location`, `expo-notifications`, `expo-audio`,
`expo-task-manager` all work on iOS. iOS limits to 20 simultaneous
monitored regions, so the engine would need to rank and prune. iOS
does not have foreground services in the Android sense — the equivalent
is "background modes" with `location` and `audio` entitlements. The
battery-optimization step is not needed (iOS doesn't expose it). The
notification channel abstraction in `expo-notifications` is
Android-only; on iOS the equivalent is `UNNotificationCategory` with
action buttons — Expo handles the mapping.

### Q32. Why does the foreground service need a persistent notification?

**Strong answer:** Android requires it for any service marked as a
foreground service. The user must always be able to see and dismiss the
notification. We use the persistent notification as a status display
("Watching 1.2 km to Chennai Central") — that's an honest UX benefit
on top of a system requirement.

### Q33. Why doesn't the engine use FCM / APNs push?

**Strong answer:** FCM is for delivering a notification when your app
*isn't* running. Our app needs to do work in the background — wake the
JS runtime, play a sound, post a sticky notification — and the OS won't
deliver a FCM push to a killed app with the same reliability (and
requires Google Play Services). A foreground service keeps the JS
runtime alive, which is the equivalent capability, with better control
and no third-party dependency.

**Follow-up:** When would you add FCM? → Multi-device sync (someone
else arms an alarm for you) or to wake a different device (e.g. a
wearable).

## "Why?" questions — design rationale

These are the questions that test whether you actually thought about
alternatives, not just wrote the code.

### Q34. Why no account system?

**Strong answer:** No multi-device sync is needed today. An account
system would be operational cost and a privacy story (you'd need a
data retention policy). The product works without it. Adding an account
would be premature.

### Q35. Why public-keyless map tiles and geocoding?

**Strong answer:** Privacy (no API key tied to the bundle), zero
recurring cost, and the OSM/Nominatim + OpenFreeMap combination is good
enough for the use case (POI search and a vector map). The trade-off is
data quality (POIs in OSM are community-maintained) and a 1 req/s rate
limit on Nominatim — both acceptable.

### Q36. Why two delivery channels (geofence + foreground service)?

**Strong answer:** Geofences are the cheap wake-up (battery-friendly,
survive backgrounding); the foreground service is the timely wake-up
(geofences can be delayed by minutes when the device is dozing). Both
are needed because the user is asleep and a 5-minute delay is a missed
stop.

### Q37. Why an adaptive sampling profile ladder?

**Strong answer:** Battery cost is dominated by the foreground
service's sampling rate. A 300 km journey with `near`-profile sampling
the whole way would be wasteful. The ladder keeps it cheap (`idle` when
no window is open; `far` for the first 285 km; `mid` for the last 15 km;
`near` for the last 2.5 km) and the user only pays for precision when
they need it.

### Q38. Why MapLibre + OpenFreeMap instead of Google Maps?

**Strong answer:** No API key required, no quota, no billing, no privacy
implications tied to Google. The trade-off is no Google Places
integration; Nominatim covers what we need.

### Q39. Why New Architecture (`newArchEnabled: true`)?

**Strong answer:** `react-native-reanimated` 4 and `react-native-worklets`
0.5 are Fabric/TurboModule-only. The Expo SDK 54 default is New Arch
on, so this is the supported path. Trade-offs: slightly larger APK,
slightly faster startup, and any library that hasn't migrated is
incompatible.

### Q40. Why Zustand instead of Redux / Context?

**Strong answer:** Smaller API surface; no boilerplate; works the same
in the UI process and the headless background-task process; selective
subscriptions avoid re-rendering the whole tree. The trade-off vs
Redux is fewer middleware/devtools; the trade-off vs Context is
explicit subscription (no Context tearing).

### Q41. Why is the user-agent for Nominatim so specific?

**Strong answer:** Nominatim's usage policy requires a real
identifying user agent. Following the policy is what keeps the
keyless access available. The string includes the app name, version,
and platform — enough for the OSM Foundation to contact us if we
abuse the service.

### Q42. Why is the re-ring interval 30 s and the cap 10?

**Strong answer:** 30 s is long enough that a missed lock-screen
notification is re-presented before the user misses the stop; short
enough that the OS won't throttle the re-posts. 10 caps the spam at 5
minutes — beyond that the user has clearly missed the ring and more
notifications aren't helping.
