# WakeyWakeyStop — Backend Interview Prep

This folder is a focused prep pack for explaining **WakeyWakeyStop** in a backend interview.

> **Important framing.** WakeyWakeyStop is a React Native / Expo SDK 54 mobile app
> that runs **entirely on-device** — no accounts, no API keys, no backend server.
> In interview terms the "backend" is the on-device service layer (`src/services/`),
> the persistence layer (`src/storage/`), the background-task system, and the
> integrations with the OS (Location, Notifications, Tasks, Audio). Almost all of
> the concepts that matter — idempotency, race conditions, transactions,
> reconciliation, retries, OS-level constraints, "what if the process dies" —
> still apply.

## How to use this

Read in this order (≈ 2–3 h total):

1. `project-overview.md` — what it is, 30 s / 1 min / 2 min pitch, stack.
2. `architecture.md` — components, layering, key files.
3. `request-flow.md` — the four flows an interviewer will likely ask about.
4. `database.md` — AsyncStorage schema, data model, DBMS concepts in play.
5. `api-and-backend.md` — service layer + OS APIs + the one HTTP service.
6. `aws-and-infrastructure.md` — there's no AWS, but there is EAS, OS scheduling,
   push tokens, map tiles — covered.
7. `security-performance.md` — permissions, idempotency, profiling, OS limits.
8. `project-specific-questions.md` — questions an interviewer will actually ask.
9. `backend-fundamentals.md` + `dbms-interview.md` — the general knowledge this
   project tests.
10. `system-design.md` — "scale this 10×" / "what if the OS kills you" / etc.
11. `mock-interview.md` — a 30-question realistic interview.

## What this project is *not*

- It is **not** a Node / Spring / Django / Go backend. There is no server.
- It is **not** a multi-user system. There is no auth, no DB server.
- It is **not** real-time in the multi-user sense. "Real-time" here means
  the foreground location stream delivers fixes every 8 s in the "near" profile.

## What this project *is* good interview material for

- **Idempotency** under duplicate triggers (geofence ENTER + foreground fix).
- **Process death / OS kill / reboot** recovery (`bootstrap()`).
- **Persistence schema design** for an embedded, versioned key-value store.
- **Reconciliation** between in-memory state and OS-registered resources
  (geofences, foreground service, notifications).
- **Adaptive resource use** (sampling profile ladder `idle → far → mid → near`).
- **Permissions as a feature**, not an afterthought.
- **No-backend architecture decisions** and their trade-offs.

## Repo entry points (when an interviewer asks "where is X?")

| Concept                         | File                                   |
| ------------------------------- | -------------------------------------- |
| App boot / hydration            | `App.tsx`                              |
| Background-task registration    | `index.ts` + `src/background/tasks.ts` |
| Core engine / reconciliation    | `src/services/engine.ts`               |
| Sound                           | `src/services/sound.ts`                |
| Permissions                     | `src/services/permissions.ts`          |
| Search / reverse geocode (HTTP) | `src/services/geocoding.ts`            |
| Notifications (channels/cat.)   | `src/services/notifications.ts`        |
| Storage gateway                 | `src/storage/persist.ts`               |
| Repository                      | `src/storage/repo.ts`                  |
| Zustand stores (UI state)       | `src/storage/stores.ts`                |
| Domain types                    | `src/types/index.ts`                   |
| Geo math                        | `src/lib/geo.ts`                       |
| Time/window math                | `src/lib/time.ts`                      |

## Conventions used in this folder

- **Actually used in this project** — labelled with **(used)**.
- **General concept relevant to the project** — labelled with **(concept)**.
- **Possible improvement / not currently present** — labelled with **(improvement)**.
