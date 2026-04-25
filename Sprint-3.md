# Sprint 3

**Course:** ISIS-3510: Mobile Application Development

**Team Number:** 17

**Team Members:** Andres Charry, Sebastian Rodriguez, Juan Cardenas, Santiago Prieto, Julian Gonzalez, Juan Hernandez

**Repository Flutter:** https://github.com/MOVILES-Sec1-G17-ISIS3510/UniandesSport-Flutter.git

**Repository Kotlin:** https://github.com/MOVILES-Sec1-G17-ISIS3510/uniandesSports-Kotlin

**Kanban:** https://github.com/orgs/MOVILES-Sec1-G17-ISIS3510/projects/4/views/1

**Deadline:** April 25th, 2025

---

## 1. Delivered Functionalities
> List all features delivered in this sprint, including those carried over from Sprint 2.

| # | Functionality | Status | Owner |
|---|---|---|---|
| 1 | Channel chat with offline support (cache read + pending message queue) | ✅ Done | Juan Hernandez |
| 2 | Automatic synchronization on reconnect (WorkManager + Firebase) | ✅ Done | Juan Cardenas |
| 3 | Local persistence of community topic subscriptions for FCM notifications | ✅ Done | Sebastian Rodriguez |
| 4 | Step-based challenge progress (permission + sensor baseline + sync flow) | ✅ Done | Juan Cardenas |
| 5 | Smart challenge recommendation engine (scoring + explainable reason) | ✅ Done | Sebastian Rodriguez |
| 6 | Top-rated challenges section (rating quality + confidence weighting) | ✅ Done | Andres Charry |
| 7 | Challenge reviews with stars, comments, optional image, and voice input | ✅ Done | Julian Gonzalez |
| 8 | Smart real-time challenge notification on creation (Cloud Functions + FCM targeting) | ✅ Done | Santiago Prieto |
| 9 | FCM token lifecycle sync to user profile (initial token + refresh updates) | ✅ Done | Sebastian Rodriguez |
| 10 | Coaches offline fallback using local cache | ✅ Done | Andres Charry |
| 11 | Pending reviews local queue with sync on reconnect (offline-first write) | ✅ Done | Juan Hernandez |
| 12 | Connectivity-aware UX in coaches/challenges (offline banner + sync feedback) | ✅ Done | Santiago Prieto |

---

## 2. Business Questions (BQs)
> One BQ per group member. These must be different from Sprint 2 BQs.

| # | Question | Type | Owner |
|---|---|---|---|
| 1 | How does offline-capable chat and coaches cache affect 7-day retention? | Product | Andres Charry |
| 2 | What percentage of pending offline actions (messages/reviews) sync successfully within 60 seconds after reconnection? | Engineering | Sebastian Rodriguez |
| 3 | What percentage of users keep push notifications enabled 14 days after first grant? | Growth | Juan Cardenas |
| 4 | What loading-time difference do users perceive when opening cached coaches/challenges versus remote-only load? | UX | Santiago Prieto |
| 5 | Which challenge content type (manual vs steps-based) drives higher interaction and completion under intermittent connectivity? | Business | Julian Gonzalez |
| 6 | Which sync failures (token, queue replay, transaction conflicts, permissions) most affect trust and should be prioritized first? | Reliability | Juan Hernandez |

---

## 3. Eventual Connectivity Strategy

### 3.1 Identified Scenarios
> Describe each scenario where the app must operate without internet access or under intermittent connectivity. Show how the app behaves in each case.

#### Scenario 1 - Channel chat while offline
- **Description:** The user opens a community channel after losing internet connection, or loses connectivity while already inside the channel. The chat must continue showing cached messages from Room, and the composer must remain available.
- **Expected behavior:** A yellow **"Trying to reconnect"** banner appears. The composer stays enabled, and outgoing messages are stored locally as pending until synchronization is possible.
- **Evidence (screenshot / screen recording):**

<p align="center">
  <img alt="Channel offline banner" src="https://github.com/user-attachments/assets/e13223ec-927c-44e3-aecc-25d43e4e9fc4" style="max-width:100%; height:auto; display:block; margin:12px auto;" />
  <img alt="Channel reconnect banner" src="https://github.com/user-attachments/assets/5c621441-e28c-4168-8190-12a78468e13b" style="max-width:100%; height:auto; display:block; margin:12px auto;" />
</p>

#### Scenario 2 - Community post with delayed reconnection
- **Description:** The user creates a post or comment from the community view while offline.
- **Expected behavior:** The action is confirmed immediately with a **`Pending sync`** state, stored locally, and retried in the background when connectivity is restored. If backend validation fails, it is marked as **`Sync error`** with a manual retry option.
- **Evidence:** Screenshot of **`Pending sync`** state in the feed + screenshot of transition to **`Published`** after reconnection.

#### Scenario 3 - Coaches and challenge interactions under intermittent connectivity
- **Description:** The user opens Coaches without internet, submits a review offline, or syncs challenge progress while the network is unstable.
- **Expected behavior:** Cached coaches are rendered from local storage, pending reviews are queued locally, and challenge progress sync retries safely once connectivity is restored.
- **Evidence:** Offline coaches banner, pending review queue state, and successful retry sync after reconnection.

### 3.2 Design Decisions
> Justify why you chose this strategy (e.g., local queue + sync on reconnect, optimistic updates, cache-first, etc.).

| Decision | Rationale |
|---|---|
| Local queue + optimistic updates + sync on reconnect | Offline writes are stored immediately and replayed when network returns, minimizing user friction and data loss. |
| Cache-first for read-heavy modules (chat/coaches/challenges) | Prevents empty screens and improves perceived performance under unstable networks. |
| Connectivity-aware UI states | Keeps users informed of degraded mode without blocking core actions. |
| Retry policy with idempotent operations + transactional server updates | Reduces duplicates/conflicts and preserves consistency during concurrent sync and participation updates. |

---

## 4. Local Storage Strategy
> Describe what data is persisted locally, which mechanism is used (Room, SharedPreferences, DataStore, files), and why.

| Stored Data | Mechanism | Justification |
|---|---|---|
| Pending channel messages | Room database | Keeps messaging usable offline and preserves pending sends until replay. |
| Latest channel messages and metadata | Room database | Enables fast channel open and offline access. |
| FCM topic subscriptions | SharedPreferences | Persists notification preferences across app restarts with low overhead. |
| Cached coaches list + featured coach | SharedPreferences (JSON cache) | Lightweight local cache for fast load and offline fallback in Coaches module. |
| Pending reviews queue (coach/challenge) | SharedPreferences (JSON queue) | Supports eventual consistency for offline user-generated content. |
| Offline UX flags (network state, last successful sync, pending counts) | SharedPreferences / DataStore | Supports adaptive UI and sync diagnostics. |
| Temporary attachments (images/audio snippets) | App-specific files | Preserves media until upload/sync completes. |

---

## 5. Multi-threading / Concurrency Strategy
> Describe which operations run in the background, which mechanism is used (Coroutines, WorkManager, ExecutorService, etc.), and why.

| Operation | Mechanism | Justification |
|---|---|---|
| Sync pending messages/reviews on connectivity recovery | WorkManager + Coroutines (Kotlin) / async queue replay (Flutter) | Reliable deferred execution, even after app background/termination. |
| Room reads/writes for chat/feed | Coroutines (`Dispatchers.IO`) | Prevents main-thread blocking and ANR risk. |
| API consumption and Firestore operations in Flutter | `Future` + `async/await` | Keeps Flutter UI thread responsive. |
| Connectivity change handling | Reactive streams/subscriptions | Enables automatic retry orchestration when connection returns. |
| Challenge ranking/scoring and media preprocessing | Isolates (Flutter) / worker thread | Offloads CPU-heavy work to reduce jank. |
| Join/sync critical updates | Firestore transactions | Protects data integrity under concurrent user operations. |

---

## 6. Caching Strategy
> Describe what resources are cached, where (memory / disk), and the invalidation policy used.

| Resource | Cache Type | Invalidation Policy | Justification |
|---|---|---|---|
| Recent channel messages | Memory (`LruCache`) + Disk (Room) | Short in-memory TTL (5-10 min), disk retained until successful refresh/sync | Fast navigation + offline resilience. |
| Coaches list and featured coach | Disk (SharedPreferences JSON) + optional memory mirror | Replace on successful fetch; fallback to last valid snapshot on fetch failure | Stable offline experience in Coaches. |
| Profile and post/review images | Memory + Disk | LRU eviction under memory pressure, disk size cap (~50MB) | Lower bandwidth and faster rendering. |
| Lightweight configuration/catalogs | Disk (SharedPreferences/DataStore) | Refresh on app/version/config changes | Efficient persistence for small frequently-read data. |
| Pending write queue (messages/reviews) | Persistent disk queue | Remove only after confirmed backend acknowledgment | Guarantees eventual write completion. |
| Hybrid lookup flow | Memory → Disk → Network | Memory first, then disk, then remote refresh with async cache update | Balances speed, robustness, and freshness. |

---

## 7. Git Flow Evidence
> Include screenshots of the Kanban board, milestones, issues, and merge requests used throughout the sprint.

Kodlin
- Kanban board with Sprint 3 columns and issue movement
- Linked issues and PRs per delivered functionality
- Merge history with reviewers and branch policy evidence

Flutter
Kodlin
- Kanban board with Sprint 3 columns and issue movement
<p align="center">
  <img alt="Channel offline banner" src="https://github.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/blob/main/images/Sprint3/flutterissues.png" style="max-width:100%; height:auto; display:block; margin:12px auto;" />
<p align="center">
  <img alt="Channel offline banner" src="https://github.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/blob/main/images/Sprint3/usegitprojects.png" style="max-width:100%; height:auto; display:block; margin:12px auto;" />

- Linked issues and PRs per delivered functionality
<p align="center">
  <img alt="Channel offline banner" src="https://github.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/blob/main/images/Sprint3/flutterpullrequest.png" style="max-width:100%; height:auto; display:block; margin:12px auto;" />

<p align="center">
  <img alt="Channel offline banner" src="https://github.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/blob/main/images/Sprint3/flutterpullrequest2.png" style="max-width:100%; height:auto; display:block; margin:12px auto;" />

<p align="center">
  <img alt="Channel offline banner" src="https://github.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/blob/main/images/Sprint3/flutterpullrequest3.png" style="max-width:100%; height:auto; display:block; margin:12px auto;" />

- Merge history with reviewers and branch policy evidence

<p align="center">
  <img alt="Channel offline banner" src="https://github.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/blob/main/images/Sprint3/flutterbranches.png" style="max-width:100%; height:auto; display:block; margin:12px auto;" />

<p align="center">
  <img alt="Channel offline banner" src="https://github.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/blob/main/images/Sprint3/flutterhistoryofbranches.png" style="max-width:100%; height:auto; display:block; margin:12px auto;" />

<p align="center">
  <img alt="Channel offline banner" src="https://github.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/blob/main/images/Sprint3/flutterhistoryofbranches2.png" style="max-width:100%; height:auto; display:block; margin:12px auto;" />

