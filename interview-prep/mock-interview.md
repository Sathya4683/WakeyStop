# Mock Interview — WakeyWakeyStop

A realistic 30-question mock interview based on this project. Read each
question, formulate your answer, then reveal the strong answer and the
likely follow-up.

Format per question:

```
Q. ...
What interviewer is testing: ...
What I should mention: ...
Strong concise answer: ...
Likely follow-up: ...
```

---

## Project understanding (5)

### Q1. Tell me about this project.

**What interviewer is testing:** can you pitch the product in plain
language and locate the interesting technical bits?

**What I should mention:** the product (alarm-by-place), the user
(napping commuter), the technical differentiator (two cooperating
delivery channels — OS geofence + foreground-service stream — with
adaptive sampling), and the on-device / no-backend stance.

**Strong concise answer:** WakeyWakeyStop is a mobile alarm app that
rings when you *arrive* somewhere, not at a fixed time. The user picks
a destination on a map, sets a wake distance, and arms the alarm; the
app watches their location and rings as they get close. The
interesting technical part is the dual delivery — Android's fused
geofencing (cheap wake-up, survives backgrounding) plus an adaptive
foreground-service location stream (timely, keeps the JS runtime
alive for the ringing experience). It's entirely on-device: no
backend, no accounts, AsyncStorage for state.

**Likely follow-up:** Why on-device and not server-side?

### Q2. Walk me through the data model.

**What interviewer is testing:** can you sketch a schema for an
on-device key-value store with the same clarity as a SQL schema?

**What I should mention:** five versioned keys (`wakeystop.alarms.v1`
etc.), the entities (`Alarm`, `Place`, `AppSettings`, `RingingState`,
`StoredProfile`), the embed of `Place` into `Alarm` (denormalised),
the `inside` flag for idempotency.

**Strong concise answer:** Five versioned JSON blobs in AsyncStorage.
The biggest is `alarms.v1`, an array of `Alarm` records; each alarm
embeds a `Place` (lat/lng/optional name/optional address) — there's
no separate places table because a place has no lifecycle of its own.
`RingingState` is a tiny recovery record (`alarmId` + `startedAt`)
so `bootstrap` can repair a mid-ring process death. `trackingProfile`
caches the last adaptive sampling profile to avoid churning the
foreground-service notification.

**Likely follow-up:** How would you migrate the schema?

### Q3. What's the most interesting part of the codebase?

**What interviewer is testing:** can you identify and explain a
non-trivial design decision?

**What I should mention:** `engine.reconcileWatching()` — the
idempotent loop that keeps OS resources in sync with alarm state.

**Strong concise answer:** `reconcileWatching()` in
`src/services/engine.ts`. It's an idempotent function that computes
the desired OS state from the current alarms list and applies it:
check permissions; if there are no enabled alarms, stop everything;
otherwise register one geofence per alarm and start a foreground-
service location stream with the right adaptive profile. It's called
after every alarm mutation, on cold start, on app foreground, and
from inside the geofence handler — so it doubles as the recovery
path. The same function being both "the normal flow" and "the
recovery flow" is what makes the OS-resilience cheap.

**Likely follow-up:** What happens if it's called twice concurrently?

### Q4. How is idempotency handled?

**What interviewer is testing:** do you understand the trigger path
deeply enough to explain why a duplicate event can't ring twice?

**What I should mention:** the three layers — `inside` flag, 90 s
`lastTriggeredAt` window, and `isRingable` window check.

**Strong concise answer:** Three layers, all in `triggerAlarm`. The
`inside` flag is set on the first trigger and short-circuits the
next. The `lastTriggeredAt` window adds 90 s of grace in case
`inside` was cleared. And `isRingable` checks the active-hours
window and the "already completed for today" flag — so a duplicate
trigger outside the window is suppressed entirely. This means a
simultaneous geofence-ENTER and foreground-fix-ENTER for the same
arrival can fire twice, but only the first one rings.

**Likely follow-up:** What's the failure mode if `inside` gets stuck
true?

### Q5. How does the app handle process death?

**What interviewer is testing:** can you describe recovery from the
OS killing you?

**What I should mention:** `bootstrap()` on cold start and
`AppState === 'active'`; mid-ring recovery via `RingingState`; the
15-minute staleness window.

**Strong concise answer:** `bootstrap()` runs on every cold start and
when the app returns to foreground. It calls `prepareNotifications`,
reads `RingingState`, and either resumes an in-progress ring or
dismisses one that's stale (more than 15 minutes old). Then it calls
`reconcileWatching()` to re-register all OS resources that the OS
may have dropped on reboot — Android, for instance, drops
registered geofences on reboot.

**Likely follow-up:** What specifically does the OS drop on reboot?

---

## Backend fundamentals (5)

### Q6. What's the difference between authentication and authorization?

**What interviewer is testing:** do you know the basics even though
this app has neither?

**What I should mention:** definitions, then "neither applies here,
but the equivalent is OS permissions".

**Strong concise answer:** Authentication is "who you are";
authorization is "what you can do". This app has neither — single-
user, on-device, no account. The closest thing to authorization is
the `reliable` permission snapshot (foreground ∧ background ∧
notifications); without all three, the alarm won't work reliably.

**Likely follow-up:** If you added multi-device, where would auth
live?

### Q7. What does idempotent mean? Where do you use it?

**What interviewer is testing:** the term and how to apply it.

**What I should mention:** definition; `reconcileWatching`,
`triggerAlarm`, `prepareNotifications`, `upsertAlarm`.

**Strong concise answer:** Idempotent = the same operation applied N
times produces the same end state as applied once. Used in three
places: `reconcileWatching` can be called any number of times with
the same alarms list and the OS state ends up the same; `triggerAlarm`
is guarded by the `inside` flag and 90 s window; `prepareNotifications`
short-circuits on a `prepared` flag.

**Likely follow-up:** How would you make `POST /payments` idempotent?

### Q8. How would you cache Nominatim responses?

**What interviewer is testing:** can you design a small cache
without over-engineering?

**What I should mention:** in-memory LRU keyed by query string; TTL
to bound staleness; not persisted across launches today.

**Strong concise answer:** An in-memory LRU keyed by query string
(normalised — lowercase + trim), capped at ~50 entries with a TTL of
~10 minutes. Reverse-geocode can use a similar cache keyed by
`(lat, lng)` rounded to 3 decimals (~100 m granularity). I'd persist
both to AsyncStorage across launches so a returning user sees faster
search.

**Likely follow-up:** What if the same place has two names?

### Q9. Explain ACID. Where do you have it in this app?

**What interviewer is testing:** know the acronym and how to map it
onto the codebase.

**What I should mention:** A, C, I, D definitions; AsyncStorage
gives A+C+D per key; I is weak between processes.

**Strong concise answer:** Atomicity, Consistency, Isolation,
Durability. AsyncStorage gives atomic single-key writes (the
underlying SQLite is a write-ahead-logged database), consistency
(single-threaded access), and durability (committed data survives
process death). Isolation between the UI process and the
background-task JS context is OS-mediated file locking — last-write-
wins. There's no cross-key atomicity: `triggerAlarm` does a
`patchAlarm` followed by `setRinging`; a crash between the two
leaves the system slightly inconsistent until `bootstrap` next runs.

**Likely follow-up:** How would you fix that?

### Q10. Explain the difference between SQL and NoSQL. Which is this?

**What interviewer is testing:** know both and pick one.

**What I should mention:** schema vs schema-less, joins vs no
joins, transactions vs eventual consistency; this app is NoSQL by
design.

**Strong concise answer:** SQL has a stable schema, joins, ACID
transactions, and is optimised for vertical scale; NoSQL has a
flexible schema, no joins (or limited), weaker consistency, and is
optimised for horizontal scale. This app is NoSQL by design — five
small JSON blobs, no joins, no aggregations, no ad-hoc reads.

**Likely follow-up:** When would you switch to SQLite?

---

## DBMS (5)

### Q11. What indexes would you add if alarms grew to thousands?

**What interviewer is testing:** can you translate index theory to
this schema?

**What I should mention:** `(id)` for upserts; `(enabled, inside)`
for the watchable+ringable filter; nothing on lat/lng because the
geofence list is the OS's index.

**Strong concise answer:** Two. A unique index on `id` to make
`patchAlarm` and `upsertAlarm` O(1) instead of linear-scan. And a
partial covering index on `(enabled, inside)` to make the "watchable
and ringable" filter O(log n). The OS geofence list is the index for
spatial proximity; the database doesn't need to repeat that.

**Likely follow-up:** What about indexes on `destination.lat` /
`destination.lng`?

### Q12. What's a covering index? Where would you use one here?

**What interviewer is testing:** index theory beyond B-trees.

**What I should mention:** index that includes all columns the query
needs; would help a hypothetical "list all enabled alarms with
current distance" query.

**Strong concise answer:** A covering index includes all the columns
the query references, so the DB can answer from the index alone
without fetching the row. Here, a "give me all enabled alarms that
are NOT inside and have an active window" query would benefit from a
covering index on `(enabled, inside, window_start, window_end)` —
the planner could satisfy the filter from the index.

**Likely follow-up:** What's the cost of a wider index?

### Q13. How would you migrate the schema from `v1` to `v2`?

**What interviewer is testing:** schema versioning discipline.

**What I should mention:** new key with `.v2`; read both; transform;
write v2; delete v1.

**Strong concise answer:** Add `wakeystop.alarms.v2`; on first read
of v2, also read v1, transform inline, write v2, delete v1. The
inline migration in the current `loadAlarms` (for pre-window
alarms) is the same pattern but doesn't move keys — it stays in v1
and patches in place. A real v1→v2 migration would be one-shot and
delete the old key.

**Likely follow-up:** What if the migration runs concurrently with
a write?

### Q14. Explain the difference between isolation levels.

**What interviewer is testing:** transaction theory.

**What I should mention:** read uncommitted / read committed /
repeatable read / serializable; SQLite's default is serializable.

**Strong concise answer:** Read uncommitted allows dirty reads;
read committed prevents them; repeatable read prevents
non-repeatable reads; serializable prevents phantoms and is the
strongest. SQLite uses serializable by default for write
transactions (a single writer lock). AsyncStorage inherits this.

**Likely follow-up:** What does PostgreSQL default to?

### Q15. What's eventual consistency? Does it apply here?

**What interviewer is testing:** distributed-systems literacy.

**What I should mention:** replicas converge over time; trade-off
availability over strong consistency; not really applicable since
there's only one device.

**Strong concise answer:** Eventual consistency is a model where
replicas converge to the same value given enough time without
guarantees about *when*. It's a trade-off for availability and
partition tolerance in distributed systems. This app is single-
device — eventual consistency doesn't apply; we have a single
SQLite file with serializable writes. But the read-modify-write
pattern in `repo` is "eventually consistent" between the UI process
and the background-task process: a write from one is visible to the
other once the SQLite commit completes, which is essentially
immediate but technically not synchronised.

**Likely follow-up:** When would you choose eventual consistency
over strong consistency?

---

## Project-specific deep (5)

### Q16. Why two delivery channels? Why not just geofences?

**What interviewer is testing:** do you understand the OS-level
trade-off?

**What I should mention:** geofences are cheap but can be delayed
by minutes when dozing; the foreground service is the timely path
and keeps the JS runtime alive.

**Strong concise answer:** Geofences are the cheap wake-up —
near-zero battery cost and they survive backgrounding — but on
Android their delivery can be delayed by minutes when the device
is stationary or dozing. For someone asleep on a train, that delay
is unacceptable. The foreground-service location stream is the
timely channel. As a bonus, the foreground service keeps the JS
runtime alive so the in-app ringing experience (looping sound, full-
screen UI, vibration) can run without a separate process. Both are
needed; the `inside` flag + 90 s window makes the duplicates
harmless.

**Likely follow-up:** Why is the foreground service battery
expensive enough to need an adaptive profile?

### Q17. How does `reconcileWatching` differ from a typical "service
that does one thing"?

**What interviewer is testing:** can you see the architecture
beneath the function?

**What I should mention:** the function is idempotent, called from
many paths, doubles as the recovery function.

**Strong concise answer:** Most services have a single entry point
and a clear caller; this one is invoked from at least four places
— after every alarm mutation, on cold start, on app foreground,
and from inside the geofence handler — and is idempotent enough
that those four callers don't coordinate. The function does both
the normal-path work and the recovery-path work: registering OS
resources when the app is healthy *and* re-registering them when
the OS has dropped them. That dual role is what makes the
recovery story cheap.

**Likely follow-up:** What if the four callers fire at the same time?

### Q18. Explain the adaptive sampling profile ladder.

**What interviewer is testing:** do you understand the
battery/accuracy trade-off?

**What I should mention:** four profiles, distance-band thresholds,
why the boundaries are 15 km and 2.5 km.

**Strong concise answer:** Four profiles — `idle` (no active
window), `far` (gap > 15 km), `mid` (gap > 2.5 km), `near` (gap
≤ 2.5 km). Each profile has its own accuracy (`Low`, `Balanced`,
`Balanced`, `High`) and time/distance intervals. The thresholds
are chosen so the user pays tight precision only in the last few
kilometres. A 300 km journey with `near`-profile sampling the whole
way would be wasteful; with the ladder, the first 285 km is `far`
(2-minute cadence, 1 km distance) and the cost stays low.

**Likely follow-up:** Why those specific boundaries?

### Q19. What does "background permission" mean on Android?

**What interviewer is testing:** do you understand the OS
permission model?

**What I should mention:** "Allow all the time" vs "Allow only
while using"; Android 11+ removed the in-app dialog; the
`ACCESS_BACKGROUND_LOCATION` permission; the deep-link to settings.

**Strong concise answer:** On Android, location has two
permissions — `ACCESS_FINE_LOCATION` (while using the app) and
`ACCESS_BACKGROUND_LOCATION` (when the app is in the background).
Starting with Android 11, the OS no longer shows an in-app dialog
for background location; it routes the user to the app's settings
page. Our `requestBackgroundLocation()` function triggers that
flow, and the Settings screen offers a deep-link button. The
`reliable` permission snapshot returns `false` until the user
picks "Allow all the time".

**Likely follow-up:** Why did Android 11 change this?

### Q20. Why is the trigger notification `sticky: true` and
`autoDismiss: false`?

**What interviewer is testing:** notification channel semantics.

**What I should mention:** alarms shouldn't be dismissable by a
single swipe; the channel handles dismissal; the action buttons
explicitly call `dismissRinging`.

**Strong concise answer:** An alarm notification must remain
visible until the user explicitly takes an action (Dismiss or
Snooze); it must not vanish on a casual swipe. `sticky: true` +
`autoDismiss: false` enforces that. The action buttons fire
`dismissRinging` which calls `dismissRingNotification` to
actually clear it. The `categoryIdentifier: 'wakeystop-ring'`
attaches the action buttons; the channel's
`lockscreenVisibility: PUBLIC` lets the notification show on the
lock screen.

**Likely follow-up:** What happens if the user denies the channel?

---

## AWS / infrastructure (3)

### Q21. Where is your server? Why isn't there one?

**What interviewer is testing:** can you defend the no-backend
choice?

**What I should mention:** privacy, operational simplicity, the
single feature that needs the network (search) is satisfied by a
public keyless service.

**Strong concise answer:** There is no server. The only outbound
network call is to OpenStreetMap Nominatim for search and
reverse-geocode. Everything else — alarms, settings, the
foreground-service notification, the ringing — runs on the
device. The privacy benefit is significant: the user's locations
never leave the device. The operational benefit is that there is
nothing to deploy, monitor, or back up.

**Likely follow-up:** When would you add a server?

### Q22. How would you deploy this?

**What interviewer is testing:** mobile-app CI/CD literacy.

**What I should mention:** EAS Build profiles (`development`,
`preview`, `production`); Play Console via `eas submit`; signing
keys managed by EAS.

**Strong concise answer:** Expo EAS Build. Three profiles in
`eas.json` — `development` (debug build, internal distribution),
`preview` (internal APK for testing), `production` (Play Store
APK, auto-incrementing version). Build is triggered from the CLI
or via GitHub integration. Production builds are submitted to
the Play Console via `eas submit`. Signing keys are held by EAS,
not on the developer machine.

**Likely follow-up:** What about OTA updates?

### Q23. If you went server-side, what AWS services would you use?

**What interviewer is testing:** general cloud literacy.

**What I should mention:** Cognito for auth, DynamoDB or Aurora
for storage, SNS for push, Lambda + SQS for background work,
Secrets Manager for keys.

**Strong concise answer:** Cognito for per-user identity, DynamoDB
single-table (or Aurora PostgreSQL if you wanted SQL) for the
alarms store, SNS topics for push (APNs + FCM), Lambda + SQS for
background processing, Secrets Manager for any third-party keys.
The biggest cost is the dev-time operational burden — monitoring,
on-call, data retention.

**Likely follow-up:** Why DynamoDB single-table?

---

## System design / failure / scalability (3)

### Q24. How would you scale to 10× the users?

**What interviewer is testing:** can you reason about scale in a
no-backend app?

**What I should mention:** no shared infrastructure to scale;
per-device cost is unchanged; the OS caps are the real ceiling.

**Strong concise answer:** There's nothing central to scale. The
public-keyless services (Nominatim, OpenFreeMap) absorb whatever
users come; their CDN-backed tiles scale horizontally and
Nominatim's 1 req/s is per IP, not global. The on-device cost per
user is unchanged. The actual ceiling is OS-specific: ~100
geofences per app, one foreground service, ~20 notifications per
channel — beyond those, the engine falls back to foreground-only.

**Likely follow-up:** What if the user has 1000 alarms?

### Q25. What happens if Nominatim goes down?

**What interviewer is testing:** graceful degradation.

**What I should mention:** search errors with a friendly message;
pin drop still works; map still works; the alarm logic doesn't
depend on Nominatim.

**Strong concise answer:** The search box surfaces a friendly
error. The user can drop a pin on the map instead — that path
doesn't hit Nominatim for selection (only for optional naming).
Reverse-geocode returns null on any error and the pin stays
un-named until the network recovers. Geofencing, the foreground
service, and the alarm ring path are unaffected — they're OS-
local and use the bundled audio.

**Likely follow-up:** What if OpenFreeMap is also down?

### Q26. If you had a week to ship the most-impactful change, what
would it be?

**What interviewer is testing:** judgement, prioritisation.

**What I should mention:** atomic multi-key writes in `triggerAlarm`
/ `dismissRinging`; small, low-risk, closes the one known
correctness gap.

**Strong concise answer:** Atomic multi-key writes in
`triggerAlarm` and `dismissRinging` using AsyncStorage's `multiSet`.
This closes the one correctness gap I know about — the
`patchAlarm` + `setRinging` sequence can crash between the two,
leaving the system slightly inconsistent until the next
`bootstrap`. A one-line change removes a class of bugs that would
be very hard to debug after the fact. Everything else — caching,
encryption, multi-device — is bigger and more speculative.

**Likely follow-up:** What would you ship second?
