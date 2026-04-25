# Sprint 3

**Course:** ISIS-3510: Mobile Application Development  
**Team Number:** 17  
**Team Members:** Andres Charry, Sebastian Rodriguez, Juan Cardenas, Santiago Prieto, Julian Gonzalez, Juan Hernandez  
**Repository Flutter:** https://github.com/MOVILES-Sec1-G17-ISIS3510/UniandesSport-Flutter.git  
**Repository Kotlin:** https://github.com/MOVILES-Sec1-G17-ISIS3510/uniandesSports-Kotlin  
**Kanban:** https://github.com/orgs/MOVILES-Sec1-G17-ISIS3510/projects/4/views/1  
**Deadline:** April 25th, 2025  

## 1. Delivered Functionalities

> List all features delivered in this sprint, including those carried over from Sprint 2.

| # | Functionality | Status | Owner |
|---|---|---|---|
| 1 | Channel chat with offline support (cache read + pending message queue) | ✅ Done | Juan Hernandez |
| 2 | Automatic synchronization on reconnect (WorkManager + Firebase) | ✅ Done | Juan Cardenas |
| 3 | Local persistence of community topic subscriptions for FCM notifications | ✅ Done | Sebastian Rodriguez |

---

## 2. Business Questions (BQs)

> One BQ per group member. These must be different from Sprint 2 BQs.

| # | Question | Type | Owner |
|---|---|---|---|
| 1 | How does chat offline mode impact weekly active user retention? | Product | Andres Charry |
| 2 | What percentage of pending messages sync successfully within 30 seconds after reconnection? | Engineering | Sebastian Rodriguez |
| 3 | What percentage of users keep community notifications enabled after 2 weeks? | Growth | Juan Cardenas |
| 4 | What loading-time difference do users perceive when opening channels with local cache vs. without cache? | UX | Santiago Prieto |
| 5 | What type of channel content drives higher interaction under intermittent connectivity? | Business | Julian Gonzalez |
| 6 | Which synchronization errors impact user trust the most, and how should they be prioritized? | Reliability | Juan Hernandez |

---

## 3. Eventual Connectivity Strategy

### 3.1 Identified Scenarios

> Describe each scenario where the app must operate without internet access or under intermittent connectivity. Show how the app behaves in each case.

#### Scenario 1 - Channel chat while offline

- **Description:** The user opens a community channel after losing internet connection, or loses connectivity while already inside the channel. The chat must continue showing the latest cached messages from Room, and the composer must remain available so the user can keep writing and sending messages.
- **Expected behavior:** A yellow **"Trying to reconnect"** banner appears below the message list with a loading indicator. The message composer stays enabled, and any new message sent by the user is stored locally as a pending message until synchronization is possible.
- **Evidence (screenshot / screen recording):**
<p align="center">
  <img alt="Channel offline banner" src="https://github.com/user-attachments/assets/e13223ec-927c-44e3-aecc-25d43e4e9fc4" style="max-width:100%; height:auto; display:block; margin:12px auto;" />
  <img alt="Channel reconnect banner" src="https://github.com/user-attachments/assets/5c621441-e28c-4168-8190-12a78468e13b" style="max-width:100%; height:auto; display:block; margin:12px auto;" />
</p>

#### Scenario 2 - Community post with delayed reconnection

- **Description:** The user creates a post or comment from the community view while offline.
- **Expected behavior:** The action is confirmed immediately with a **`Pending sync`** state, stored in local persistence, and retried in the background when connectivity is restored. If backend validation fails, it is marked as **`Sync error`** with a manual retry option.
- **Evidence:** Screenshot of **`Pending sync`** state in the feed + screenshot of transition to **`Published`** after reconnection.

### 3.2 Design Decisions

> Justify why you chose this strategy (e.g., local queue + sync on reconnect, optimistic updates, cache-first, etc.).

| Decision | Rationale |
|---|---|
| Local queue + optimistic updates + sync on reconnect | When users send messages offline, the app stores them in Room as pending and renders them immediately. After connectivity recovery, WorkManager syncs the queue with Firebase and refreshes the channel with server-confirmed data. |
| Connectivity-aware UI states | Prevents empty-screen anti-patterns by explicitly showing network-loss states while keeping non-blocking features available. |
| Retry policy with idempotent operations | Automatic retries reduce data loss and duplicates by using local identifiers and server acknowledgment for eventual consistency. |

---

## 4. Local Storage Strategy

> Describe what data is persisted locally, which mechanism is used (Room, SharedPreferences, DataStore, files), and why.

| Stored Data | Mechanism | Justification |
|---|---|---|
| Pending channel messages | Room database | Keeps app data available offline and stores pending messages until synchronization is possible. |
| FCM topic subscriptions | SharedPreferences | Restores community topic subscriptions across app launches without requiring a full database. |
| Latest channel messages and metadata | Room database | Enables offline channel access and reduces initial read latency. |
| Offline UX flags (last network state, last successful sync) | SharedPreferences / DataStore | Supports user feedback and incremental refresh decisions with low overhead. |
| Temporary post attachments (images) | App-specific files | Preserves files in internal storage until sync completes or content is discarded. |

---

## 5. Multi-threading / Concurrency Strategy

> Describe which operations run in the background, which mechanism is used (Coroutines, WorkManager, ExecutorService, etc.), and why.

| Operation | Mechanism | Justification |
|---|---|---|
| Sync pending messages on connectivity recovery | WorkManager + Coroutines (Kotlin) | Provides reliable deferred execution even if the app is closed, without blocking the UI thread. |
| Room reads/writes for chat and feed | Coroutines (`Dispatchers.IO`) | Moves I/O off the main thread and prevents ANR issues. |
| API consumption in Flutter | `Future` + `async/await` | Keeps the render thread responsive in Flutter's single-threaded model. |
| Image loading and preprocessing | Isolates (Flutter) / native worker thread | Reduces scroll lag and improves list rendering performance. |

---

## 6. Caching Strategy

> Describe what resources are cached, where (memory / disk), and the invalidation policy used.

| Resource | Cache Type | Invalidation Policy | Justification |
|---|---|---|---|
| Recent channel messages | Memory (`LruCache`) + Disk (Room) | Short in-memory TTL (5-10 min), disk persistence until next sync | Delivers fast navigation and offline resilience. |
| Profile and post images | Memory + Disk | LRU eviction under memory pressure, disk cap (~50MB) | Reduces network usage and improves loading times. |
| Lightweight configuration and catalogs | Disk (SharedPreferences/DataStore) | On-demand refresh when new version is detected | Suitable for small, frequently accessed persistent data. |
| Hybrid lookup flow | Memory -> Disk -> Network | If missing in memory, read disk; if missing on disk, fetch from network and asynchronously persist in both caches | Balances speed, offline robustness, and eventual consistency. |

---

## 7. Git Flow Evidence

> Include screenshots of the Kanban board, milestones, issues, and merge requests used throughout the sprint.

*(Add images here)*