# System Design — Project-Specific

This file answers the "scale this / break this / improve this" questions
an interviewer is most likely to ask about WakeyWakeyStop. Each question
includes a strong answer with reasoning + trade-offs.

## 1. "How would you scale this to 10× the users?"

**What the question really asks:** is there a backend? Where would the
load go? What's the bottleneck?

**Strong answer:** There is no backend, so per-user scaling is the
metric, not aggregate QPS. 10× users = 10× more devices, each running
the same on-device code; per-device cost is unchanged. The only
shared resources are public:

- **Nominatim** — currently at ~1 req/s per IP; 10× users from the same
  IP would exceed that. Real users are distributed; the rate limit is
  per IP not global.
- **OpenFreeMap** — CDN-served; scales with traffic; the team behind
  OpenFreeMap pays the bill.

The on-device bottleneck per user would be:

- **Geofence quota** (~100 regions). Beyond that, `startGeofencingAsync`
  rejects; the engine catches and continues with the foreground
  stream only.
- **Foreground service battery cost** at high sampling rates. Mitigated
  by the profile ladder.

**Trade-off:** there's nothing to "scale" in the classical sense. The
on-device cost per user is roughly O(N) in the number of alarms; the
OS caps at ~100. Beyond that, we'd need to drop the most distant
alarm when over quota.

## 2. "What if the database becomes the bottleneck?"

**What the question really asks:** the "database" is AsyncStorage on the
device. What would actually break?

**Strong answer:** AsyncStorage is single-process, single-writer SQLite.
It is not the bottleneck at this scale. If the alarms list grew to
thousands:

- **Reads:** every fix does a linear scan; ~1000 alarms × Haversine ×
  8 s cadence = ~125 comparisons per second — still fine.
- **Writes:** each mutation is a full read-modify-write of the alarms
  blob. With thousands of alarms, that's a few KB per write; SQLite
  can absorb thousands per second.
- **The real bottleneck** would be the OS geofence quota, not the DB.

**If we needed to scale:** move the alarms blob to SQLite with a proper
schema (`alarms(id, destination_lat, destination_lng, radius, ...)`)
and an index on `(enabled, inside)`. The repository interface stays
the same; the implementation changes.

## 3. "What if an external service goes down?"

**What the question really asks:** how do you degrade gracefully?

**Strong answer:** Three scenarios.

- **Nominatim down:** the search box errors with a friendly message;
  the user can drop a pin on the map instead. The map itself doesn't
  need Nominatim. Reverse-geocode returns null and the pin stays
  unnamed.
- **OpenFreeMap down:** the map shows blank tiles. The rest of the app
  works (alarm list, ring, dismiss) — geofencing and the foreground
  stream are OS-local.
- **Foreground service / OS location subsystem down:** the engine
  catches the throw and the geofence-only path keeps running. If
  that's also down, alarms simply don't ring — the user sees the
  persistent notification and the active-count in the Home screen
  but no triggers.

**Trade-off:** the map is the most exposed dependency. A fallback to a
cached tile (or a built-in list of common POIs) would be an
improvement.

## 4. "Where would you introduce caching?"

**Already in place:**

- Zustand stores cache the parsed alarms list.
- The `StoredProfile` cache prevents foreground-service restarts.
- The OS caches `getLastKnownPositionAsync`.
- MapLibre caches vector tiles.

**Where I'd add caching:**

- **Nominatim responses** — a small in-memory LRU keyed by query
  string, capped at ~50 entries. The same search repeated by a user
  (e.g. "Chennai Central" twice in one minute) shouldn't hit the
  network twice.
- **Reverse-geocode** — keyed by `(lat, lng)` rounded to ~3 decimals
  (~100 m granularity). The pin drop is a common action; the result
  is cacheable.
- **(Improvement)** Persist both caches to AsyncStorage across
  launches.

## 5. "Where would you introduce a queue?"

**Already in place (sort of):**

- The `reRingTimer` is a single-slot queue of re-notifications,
  rate-limited to 30 s and capped at 10.

**Where I'd add a real queue:**

- **Search debounce** could become a small in-memory queue if we ever
  need more sophisticated back-pressure (e.g. cancel-and-retry).
- **Re-ring** is already a queue; if we ever need to handle multiple
  simultaneous alarms, a FIFO queue per alarm would be the structure.
- **(Improvement)** If we added an opt-in cloud sync, an outbox queue
  of pending mutations (`AsyncStorage` → server) with retry would be
  the right pattern.

## 6. "How would you make this more reliable?"

**Strong answer:** Three layers.

**Per-device reliability (already strong):**

- `bootstrap()` runs on cold start and foreground.
- Idempotent `reconcileWatching`.
- Three-layer idempotency in `triggerAlarm`.

**Multi-device reliability (would require a server):**

- Outbox queue of pending mutations; per-device vector clocks for
  conflict resolution.
- Server-side CRDT or last-write-wins per alarm.

**Cross-cutting reliability improvements:**

- **Schema-versioned keys** for forward-compatibility.
- **Atomic multi-key writes** via AsyncStorage `multiSet` in
  `triggerAlarm` and `dismissRinging` (closes the gap where ringing
  state could become inconsistent).
- **Export-to-file** so users can back up their alarms.
- **Encrypted AsyncStorage** using a key in the Android Keystore.

## 7. "How would you handle 10× the geofence quota?"

**Strong answer:** Today: `Location.startGeofencingAsync` rejects if
the OS limit is exceeded; the engine catches and runs foreground-only.
At 10× the alarms per user (~1000), the foreground stream alone is
fine — Haversine in JS is cheap. We'd just drop the geofence
delivery path entirely.

A smarter design would prioritise geofences for the nearest N alarms
(where they pay off most) and use the foreground stream for the rest.
**(improvement)**

## 8. "What would you change for a global launch?"

- **iOS parity** — same engine, iOS-specific notification category +
  background-modes entitlement.
- **Localisation** — all user-facing strings currently in English.
- **RTL** — the UI uses flexbox, mostly OK; some hardcoded "←" arrows
  would need replacement.
- **Privacy policy + terms** — currently no user accounts, no data
  collection; document this clearly.
- **App Store / Play Store metadata** — screenshots, descriptions,
  category (Travel / Maps), age rating.
- **Crash reporting** — Sentry or Bugsnag.
- **Analytics** — privacy-respecting (no PII; no location).

## 9. "How would you add multi-user / shared alarms?"

**Strong answer:** A real product (e.g. "remind me when my partner
arrives at the airport") needs:

- **Auth:** Cognito or a similar managed IdP.
- **Per-user store:** DynamoDB single-table or Aurora PostgreSQL.
- **Sharing model:** `alarm.ownerId` + a `shares` table; recipients
  subscribe to the owner's alarm updates via WebSocket or push.
- **Push delivery:** FCM (Android) / APNs (iOS) for the recipient
  device.
- **Conflict resolution:** CRDT or last-write-wins on per-alarm
  vectors.
- **Privacy:** share only the destination's coordinates and radius,
  not the recipient's live location.

## 10. "How would you add a 'transit-aware' mode?"

**What the question really asks:** can we use the same primitives for
richer use cases?

**Strong answer:** A "wake me at my stop, but only if I'm on a moving
vehicle" mode would layer a speed check on the existing trigger:

- Compute `Δdistance / Δtime` from successive fixes.
- If speed > walking speed (~6 km/h) for N minutes, we're "in transit".
- The alarm only fires in-transit.

The engine change is one boolean predicate inside `triggerAlarm`. No
schema change. No new OS dependency.

## 11. "How would you test this?"

**Strong answer:** The codebase has no committed test suite today.
A reasonable test pyramid would be:

- **Unit (most):** `lib/time.ts`, `lib/geo.ts`, `lib/id.ts` —
  pure functions, trivial to test.
- **Unit (some):** `storage/repo.ts` with `AsyncStorage` mocked.
- **Service:** `engine.ts` with `expo-location` and the repo mocked;
  assert idempotency by calling `triggerAlarm` twice and checking the
  second is a no-op.
- **Integration:** hard to test on CI without an emulator; manual
  smoke tests on a real device for the foreground service flow.
- **E2E:** Detox or Maestro.

A practical CI step is `eslint .` (already in `package.json`); a
follow-up would be `tsc --noEmit` and a vitest/jest setup.

## 12. "What would you add to make this a SaaS?"

**Strong answer:** That's a different product. The on-device app would
become a thin client; the server would handle auth, storage, push,
and analytics. See Q9 for the shape of that.

## 13. "What if the user kills the foreground service notification?"

**Strong answer:** On modern Android (12+), dismissing the
foreground-service notification does not stop the service. The JS
context stays alive and the location stream keeps running. On older
Android or with OEM skins (Xiaomi, Samsung), the behaviour may vary;
the "battery optimization" exemption mitigates this.

**Trade-off:** an always-on persistent notification is also a UX cost.
**(improvement)** Honour the dismiss: if the user dismisses the
notification, stop the foreground service and fall back to geofences
only.

## 14. "What if Nominatim starts requiring an API key?"

**Strong answer:** Add a config layer (`app.json` → `extra.nominatimKey`,
read via `expo-constants`); thread the key through the fetch headers
or as a query parameter. The architecture doesn't change.

## 15. "Where would you add observability?"

**Strong answer:**

- **Errors:** Sentry / Bugsnag for unhandled JS exceptions. The
  `console.warn` lines would be replaced by structured events.
- **Product metrics:** an opt-in analytics tool (privacy-respecting,
  no PII): alarms armed per day, geofence ENTER rate, ring-trigger
  rate.
- **Performance:** startup time, time-to-first-fix, time-to-first-ring.
- **On-device:** a debug-only verbose-log toggle accessible via a
  long-press on the version number in Settings.

## 16. "If you had a week to ship the most-impactful change, what would it be?"

**Strong answer:** Atomic multi-key writes in `triggerAlarm` /
`dismissRinging`. This closes the one correctness gap I know about
(`database.md` §5) with a small, low-risk change, and removes a
class of "the ring notification is showing but the alarm thinks
nothing is ringing" bugs that would be very hard to debug after the
fact. Everything else — caching, encryption, multi-device — is
bigger and more speculative.
