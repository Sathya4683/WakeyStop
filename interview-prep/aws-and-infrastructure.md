# AWS / Infrastructure

> **Important:** This project does **not** use AWS or any cloud account it
> controls. There is no S3, Lambda, EC2, RDS, API Gateway, Cognito, SNS, or
> SQS. There is no backend at all. The closest things to "infrastructure"
> are Expo EAS (build/OTA), public keyless services (Nominatim, OpenFreeMap),
> and the OS-level delivery mechanisms (Android geofencing, notification
> channels, foreground services). This file covers all of those, plus the
> AWS-style questions an interviewer might ask anyway and how to answer
> them honestly.

## 1. What is actually present

```mermaid
flowchart LR
  Dev[Developer] -->|git push| GH[GitHub]
  GH -->|EAS Build trigger| EAS[Expo EAS Build servers]
  EAS -->|APK/AAB| PS[Play Store]
  EAS -. OTA updates .-> Device
  Device -->|HTTPS GET| Nom[Nominatim public API]
  Device -->|HTTPS GET tile vectors| OFM[OpenFreeMap public CDN]
  Device -->|OS APIs| Android[Android OS<br/>Location, Notifications, Audio, TaskManager]
  Device -->|OS APIs| iOS[iOS<br/>same set, where supported]
```

| Service / dependency         | Owner            | What it does                                                  |
| ---------------------------- | ---------------- | ------------------------------------------------------------- |
| **Expo EAS Build**           | Expo / 404       | Builds Android APKs; project ID `ace0a152-98bf-4046-a3a3-ada1603fd8d6` |
| **GitHub**                   | The user         | Source hosting; PRs                                           |
| **Google Play**              | Google           | Distribution                                                  |
| **Nominatim**                | OSM Foundation   | Public-keyless geocoding                                      |
| **OpenFreeMap**              | OpenFreeMap project | Public-keyless vector map tiles                             |
| **Android OS services**      | Google           | Location, Notifications, TaskManager, Audio, Battery, etc.   |
| **Apple iOS**                | Apple            | Same set, where Expo supports it                              |

## 2. Expo EAS Build — what it is and why it matters

EAS is Expo's managed build service. It takes the project (`app.json`,
`package.json`, `eas.json`) and produces signed installable artifacts.

### `eas.json` (used)

```json
{
  "cli": { "version": ">= 18.4.0", "appVersionSource": "remote" },
  "build": {
    "development": { "developmentClient": true, "distribution": "internal", "android": { "buildType": "apk" } },
    "preview":     { "distribution": "internal", "android": { "buildType": "apk" } },
    "production":  { "autoIncrement": true, "android": { "buildType": "apk" } }
  },
  "submit": { "production": {} }
}
```

### Concepts that show up in interviews

| EAS concept              | What it does                                       | This project                                  |
| ------------------------ | -------------------------------------------------- | --------------------------------------------- |
| Build profile            | A named bundle of build options                    | `development` / `preview` / `production`     |
| Distribution             | `internal` vs store                                | Internal for dev/preview; store for production|
| Development client       | A debug build that loads updates                   | `developmentClient: true`                    |
| Auto-increment version   | Bump `version` on every production build           | `autoIncrement: true`                         |
| `appVersionSource`       | Where the build picks the version from             | `remote` (Play Console)                       |
| EAS Update (OTA)         | Push JS-only updates without a store release       | Configured in `app.json`; not used currently  |
| Submit                   | Hand the artifact to Play Console / App Store       | `submit.production: {}`                       |

### Why EAS and not self-hosted CI?

- React Native's native build toolchain (Gradle + Android SDK) is heavy;
  EAS hosts it.
- Managed signing keys for Play.
- Tight integration with `app.json` plugins (e.g. `expo-location`,
  `expo-splash-screen`).

### Failure modes

- A plugin version mismatch breaks the build. Fix: pin plugin versions in
  `package.json`.
- `appVersionSource: "remote"` requires `eas submit:configure` to have
  fetched a version once.
- A signing-key change invalidates past APKs.

## 3. Android OS services — the real "infrastructure"

This is where most of the runtime happens. In interview terms, these are
the "managed services" the app depends on.

### Foreground service

`Location.startLocationUpdatesAsync(..., { foregroundService: {...} })`
spawns a sticky, user-visible Android foreground service. The OS shows a
persistent notification ("WakeyStop is watching your trip"). Trade-offs:

- **Pro:** keeps the JS runtime alive so the ringing experience works;
  timely fixes; bypasses doze.
- **Con:** Android 14+ requires explicit `foregroundServiceType` in the
  manifest; the plugin config sets
  `isAndroidForegroundServiceEnabled: true`.
- **Con:** battery cost if sampling is too aggressive — that's why the
  profile ladder exists.

### Fused-geofencing service

The OS maintains a separate index of registered regions; transition events
are delivered to the registered task. Quotas:

- Android: hundreds of regions per app (typically ~100 active is safe);
  20-entry limit per app on some OEMs.
- iOS: 20 regions per app, monitored simultaneously.

This app registers **one region per enabled alarm**. With dozens of
alarms the system caps the list; the engine doesn't try to handle that
explicitly — `Location.startGeofencingAsync` may throw, which is caught.

### Notification channel

`Notifications.setNotificationChannelAsync(ALARM_CHANNEL_ID, {...})`
creates a channel with `importance: MAX`, the bundled `alarm.wav` sound,
`audioAttributes.usage = ALARM`, `bypassDnd: true`,
`lockscreenVisibility: PUBLIC`. The user can later mute the channel in
system settings — that mute survives any future app update.

### TaskManager

`TaskManager.defineTask(LOCATION_TASK, ...)` and
`TaskManager.defineTask(GEOFENCE_TASK, ...)` register the headless JS
contexts. They are not "background workers" in the cloud sense — they
share the same JS bundle and run in a stripped-down JS context inside the
app process.

### Battery optimisation

`IntentLauncher.startActivityAsync(IGNORE_BATTERY_OPTIMIZATION_SETTINGS)`
opens the OS battery-optimization list so the user can exempt WakeyStop.
Without that exemption, the foreground service may be throttled.

## 4. Public, keyless services

### Nominatim

- **Provider:** OSM Foundation, operated by volunteers.
- **Endpoint:** `https://nominatim.openstreetmap.org`
- **Cost:** Free, keyless.
- **Rate limits:** 1 req/s per IP, no API key.
- **Compliance:** Must send a real `User-Agent`. Heavy use without
  identification gets blocked.
- **Failure modes:** IP-based rate limit; downtime is rare; data quality
  is community-driven.

### OpenFreeMap

- **Provider:** OpenFreeMap project (hosted vector tiles).
- **Endpoint:** Public CDN.
- **Cost:** Free, keyless.
- **Format:** Vector tiles (`.pbf`) consumed by MapLibre.
- **Trade-off vs Google Maps:** No key required, no quota, but no Google
  Places integration and less polished POI data.

## 5. AWS-style questions an interviewer might still ask

### "Where is your server?"

> There isn't one. Map tiles and geocoding come from public, keyless
> services. Everything else — alarms, settings, recent places — is stored
> in AsyncStorage on the device. There is no account system, no API
> gateway, no DynamoDB, no S3, no Lambda.

### "Why not AWS?"

> This is a single-user, on-device app. A server would add operational
> cost and a privacy story (the user's locations would have to leave the
> device) without enabling anything the user actually needs. The single
> feature that needed the network — destination search — is satisfied
> by a public, keyless geocoder. The single feature that needed
> map tiles — the map view — is satisfied by a public, keyless vector
> tile CDN.

### "How would you add a backend?"

> Honest answer: only if a real product requirement forces it. The two
> realistic candidates are (a) multi-device sync — which would mean a
> server with a per-user auth (Cognito), a per-user store (DynamoDB or
> Aurora), a sync protocol (WebSocket or push), and conflict resolution;
> (b) push-notification delivery to the user even when the OS has killed
> the app — which would mean FCM / APNs and a token registry. (b) is
> what most "alarm apps" do; this app explicitly avoids it by keeping
> the foreground service alive.

### "If you were on AWS, what services would you use?"

- **Auth:** Cognito User Pools (Google + Apple sign-in).
- **Storage:** DynamoDB (single-table design: `userId` PK, `SK` like
  `ALARM#<id>`, `RECENT#<place>`, `RINGING#<alarmId>`); or Aurora
  PostgreSQL if you want SQL.
- **Notifications:** SNS topics → APNs (iOS) / FCM (Android).
- **Background processing:** Lambda + SQS for the geofence evaluation
  server-side (would only make sense if you also lifted tracking
  server-side — which conflicts with the privacy design).
- **Map tiles:** still OpenFreeMap / Mapbox / HERE; not an AWS service
  per se.
- **Secrets:** SSM Parameter Store or Secrets Manager.
- **Observability:** CloudWatch + X-Ray.

### "What's the cost model if you went server-side?"

- Cognito: free up to 50k MAU.
- DynamoDB on-demand: ~$1.25 / million writes; alarms are tiny.
- Lambda: sub-cent per invocation if cheap.
- SNS push: $0.50 per million.
- The biggest cost would be bandwidth to FCM/APNs (free) and the
  dev-time cost of running and monitoring it.

## 6. Observability in this project

There is no observability backend. Failures are logged with
`console.warn('[engine] ...')`. This is a known gap. **(improvement)**

A real production app would add:

- An error reporter (Sentry, Bugsnag) for JS errors.
- Custom events (alarm-armed, alarm-rang, search-failed) in an analytics
  tool — with consent, since this app explicitly avoids collecting
  user-level analytics today.

## 7. CI / CD

- **Source control:** GitHub.
- **CI:** No CI workflow file is committed. Builds happen on demand via
  `eas build --profile production`.
- **CD:** Play Console via `eas submit` (`eas.json`'s
  `submit.production: {}`).

## 8. Disaster recovery

- **Data loss on the device** = no recovery; all state is on-device and
  not backed up. **(improvement)** A future export-to-file flow would
  close this.
- **Process death** = recovered by `bootstrap()`.
- **Reboot** = recovered by `bootstrap()`.
- **App uninstall** = unrecoverable.

## 9. Security in the infra layer

See `security-performance.md`. Briefly:

- No secrets in the bundle (no API keys).
- No outbound network call except the public Nominatim (which carries
  the user's typed query, not their position).
- Map tiles are public; no auth.
- EAS manages signing keys; the developer never holds them in plaintext.

## 10. Summary table

| AWS / cloud concept       | Present here?     | Why / why not                                          |
| ------------------------- | ----------------- | ------------------------------------------------------ |
| EC2 / Beanstalk / ECS     | No                | No server                                              |
| Lambda                    | No                | No server                                              |
| S3                        | No                | No uploads                                             |
| RDS / DynamoDB            | No                | State is on-device                                     |
| API Gateway               | No                | One public endpoint, called directly                   |
| Cognito / IAM             | No                | No accounts                                            |
| SQS / SNS                 | No                | No queues / topics                                     |
| CloudFront / Route 53     | No                | Static Expo client config                              |
| CloudWatch / X-Ray        | No                | Only `console.warn`                                    |
| Secrets Manager           | No                | No secrets in the bundle                               |
| KMS                       | No                | No server-side crypto                                  |
| FCM / APNs                | No                | Foreground service keeps the app alive instead         |
| EAS                       | **Yes**           | Build + (potential) OTA                               |
| Android OS services       | **Yes**           | Foreground service, geofencing, notification channel   |
| Nominatim                 | **Yes**           | Public keyless geocoding                               |
| OpenFreeMap               | **Yes**           | Public keyless vector tiles                            |
