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
> List all features delivered in this sprint, including those carried over from Sprint 2. Focus on architecture strategies (Caching, Concurrency, Connectivity, Local Storage).

| # | Functionality | Status | Owner |
|---|---|---|---|
| 1 | Channel chat with offline support (cache read + pending message queue) | ✅ Done | Juan Hernandez |
| 2 | Automatic synchronization on reconnect (WorkManager + Firebase) | ✅ Done | Juan Cardenas |
| 3 | Local persistence of community topic subscriptions for FCM notifications | ✅ Done | Sebastian Rodriguez |
| 4 | Step-based challenge progress (permission + sensor baseline + sync flow) | ✅ Done | Juan Cardenas |
| 5 | Smart challenge recommendation engine (scoring + explainable reason) | ✅ Done | Sebastian Rodriguez |
| **6** | **Offline-First Challenge Tracking Queue (Eventual Connectivity & Local Storage)** | **✅ Done** | **Andres Charry** |
| 7 | Challenge reviews with stars, comments, optional image, and voice input | ✅ Done | Julian Gonzalez |
| 8 | Smart real-time challenge notification on creation (Cloud Functions + FCM targeting) | ✅ Done | Santiago Prieto |
| 9 | FCM token lifecycle sync to user profile (initial token + refresh updates) | ✅ Done | Sebastian Rodriguez |
| **10** | **Asynchronous Vision AI Pose Analysis (Multi-threading & LRU Caching)** | **✅ Done** | **Andres Charry** |
| 11 | Pending reviews local queue with sync on reconnect (offline-first write) | ✅ Done | Juan Hernandez |
| 12 | Connectivity-aware UX in coaches/challenges (offline banner + sync feedback) | ✅ Done | Santiago Prieto |
| **13** | **Challenge Feed RAM/Disk Caching (Network falling back to cache strategy)** | **✅ Done** | **Andres Charry** |

---

## 2. Business Questions (BQs)
> One BQ per group member. These must be different from Sprint 2 BQs.

| # | Question | Type | Owner |
|---|---|---|---|
| **1** | **What is the conversion rate of unstructured user tracks (voice/text) into successful challenge progress updates via the AI Review Strategy?** | **Engineering / UX** | **Andres Charry** |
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

#### Scenario 2 - Community post with delayed reconnection
- **Description:** The user creates a post or comment from the community view while offline.
- **Expected behavior:** The action is confirmed immediately with a **`Pending sync`** state, stored locally, and retried in the background when connectivity is restored.

#### Scenario 3 - Submitting a Track Record for Challenge Progress while Offline (Andres Charry)
- **Description:** The user finishes a workout in an area with poor signal and tries to use the AI "Track Record" feature to update their challenge progress.
- **Expected behavior:** Applying the **Cache then network** strategy. The app avoids *Anti-pattern #1 (Blocked App)* and *Anti-pattern #9 (Unexpected background result)*. The UI immediately shows a "Syncing..." state. The track text is queued locally using SharedPreferences/Room. Once the connection is restored, the track is processed in the background and a notification informs the user that their progress was successfully updated. 

#### Scenario 4 - Calisthenics Pose Analysis with no Connection (Andres Charry)
- **Description:** The user takes a photo of their calisthenics pose and requests AI feedback, but the device loses internet connectivity.
- **Expected behavior:** Applying the **Network Only** strategy (since the heavy OpenAI Vision model strictly runs in the cloud). To avoid *Anti-pattern #3 (Non-informative message)* and *Anti-pattern #8 (Unclear behavior)*, the app explicitly warns the user immediately: *"No internet connection. The AI needs the cloud to analyze your pose. Please try again later."* The image is **not** queued for later to prevent excessive local storage consumption and potential OOM errors.

### 3.2 Design Decisions
> Justify why you chose this strategy (e.g., local queue + sync on reconnect, optimistic updates, cache-first, etc.).

| Decision | Rationale |
|---|---|
| Local queue + optimistic updates + sync on reconnect | Offline writes are stored immediately and replayed when network returns, minimizing user friction and data loss. |
| Cache-first for read-heavy modules (chat/challenges) | Prevents empty screens and improves perceived performance under unstable networks. |
| Network-only with explicit feedback for AI Vision | Prevents excessive memory/storage usage for heavy media that strictly requires cloud processing, avoiding silent failures. |
| Retry policy with idempotent operations + transactional server updates | Reduces duplicates/conflicts and preserves consistency during concurrent sync and participation updates. |

---

## 4. Local Storage Strategy
> Describe what data is persisted locally, which mechanism is used (Room, SharedPreferences, DataStore, files), and why.

| Stored Data | Mechanism | Justification |
|---|---|---|
| Pending channel messages | Room database | Keeps messaging usable offline and preserves pending sends until replay. |
| **Offline Challenge Progress Queue (Tracks)** | **SharedPreferences / DataStore** | **Stores user text/voice tracks locally when offline. Written asynchronously using `.apply()` to prevent blocking the Main Thread until network recovery.** *(Andres Charry)* |
| **Temporary Pose Photos for AI Analysis** | **App-specific internal files** | **Prevents exposing temporary user media to other apps. Avoids bloating external storage.** *(Andres Charry)* |
| FCM topic subscriptions | SharedPreferences | Persists notification preferences across app restarts with low overhead. |
| Pending reviews queue (coach/challenge) | SharedPreferences (JSON queue) | Supports eventual consistency for offline user-generated content. |

---

## 5. Multi-threading / Concurrency Strategy
> Describe which operations run in the background, which mechanism is used (Coroutines, WorkManager, ExecutorService, etc.), and why.

| Operation | Mechanism | Justification |
|---|---|---|
| Sync pending messages/reviews on connectivity recovery | WorkManager + Coroutines / async queue replay | Reliable deferred execution, even after app background/termination. |
| **AI Vision Encoding & API Consumption (OpenAI)** | **Kotlin `Coroutines` (`Dispatchers.IO`)** | **Prevents ANRs. Encoding Bitmaps to Base64 and waiting for the AI can take 3-6s; running it on `Dispatchers.IO` keeps the Main Thread free. `StateFlow` safely posts the results back to the UI.** *(Andres Charry)* |
| API consumption and Firestore operations in Flutter | `Future` + `async/await` | Keeps Flutter UI thread responsive. |
| Challenge ranking/scoring and media preprocessing | Isolates (Flutter) / worker thread | Offloads CPU-heavy work to reduce jank. |

---

## 6. Caching Strategy
> Describe what resources are cached, where (memory / disk), and the invalidation policy used.

| Resource | Cache Type | Invalidation Policy | Justification |
|---|---|---|---|
| Recent channel messages | Memory (`LruCache`) + Disk (Room) | Short in-memory TTL (5-10 min), disk retained until successful refresh/sync | Fast navigation + offline resilience. |
| **Calisthenics Pose Photos (Bitmaps)** | **Memory (`LruCache`)** | **LRU (Least Recently Used) eviction** | **Prevents Out-Of-Memory (OOM) exceptions by strictly bounding the memory used by heavy Bitmaps before they are sent to the AI.** *(Andres Charry)* |
| **Challenges Feed (Retos)** | **Memory + Disk (Firestore cache)** | **Event-driven (Snapshot Listeners)** | **Implements a *Network falling back to cache* strategy. Ensures the user sees their last known challenges instantly, avoiding empty screens (Anti-pattern 4).** *(Andres Charry)* |
| Lightweight configuration/catalogs | Disk (SharedPreferences/DataStore) | Refresh on app/version/config changes | Efficient persistence for small frequently-read data. |

---

## 7. Git Flow Evidence
> Include screenshots of the Kanban board, milestones, issues, and merge requests used throughout the sprint.

**Kotlin**
- Kanban board with Sprint 3 columns and issue movement
<img width="1918" height="969" alt="image" src="https://github.com/user-attachments/assets/ca13c5f7-29f6-41be-9318-5292b922c52d" />

- Linked issues and PRs per delivered functionality
<img width="1919" height="927" alt="image" src="https://github.com/user-attachments/assets/bba3c8df-f339-4809-a92c-aa1007b85cda" />
<img width="1919" height="967" alt="image" src="https://github.com/user-attachments/assets/c5b0151e-3b2f-4d94-b72d-8958c9fe28ec" />

- Merge history with reviewers and branch policy evidence
<img width="379" height="701" alt="image" src="https://github.com/user-attachments/assets/9101f1bf-317c-4821-a697-761a4a28976a" />


**Flutter**
- Kanban board with Sprint 3 columns and issue movement
<p align="center">
  <img alt="Flutter Issues" src="https://github.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/blob/main/images/Sprint3/flutterissues.png" style="max-width:100%; height:auto; display:block; margin:12px auto;" />
<p align="center">
  <img alt="Git Projects" src="https://github.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/blob/main/images/Sprint3/usegitprojects.png" style="max-width:100%; height:auto; display:block; margin:12px auto;" />

- Linked issues and PRs per delivered functionality
<p align="center">
  <img alt="Flutter PR 1" src="https://github.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/blob/main/images/Sprint3/flutterpullrequest.png" style="max-width:100%; height:auto; display:block; margin:12px auto;" />

<p align="center">
  <img alt="Flutter PR 2" src="https://github.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/blob/main/images/Sprint3/flutterpullrequest2.png" style="max-width:100%; height:auto; display:block; margin:12px auto;" />

<p align="center">
  <img alt="Flutter PR 3" src="https://github.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/blob/main/images/Sprint3/flutterpullrequest3.png" style="max-width:100%; height:auto; display:block; margin:12px auto;" />

- Merge history with reviewers and branch policy evidence

<p align="center">
  <img alt="Flutter Branches" src="https://github.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/blob/main/images/Sprint3/flutterbranches.png" style="max-width:100%; height:auto; display:block; margin:12px auto;" />

<p align="center">
  <img alt="Flutter History 1" src="https://github.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/blob/main/images/Sprint3/flutterhistoryofbranches.png" style="max-width:100%; height:auto; display:block; margin:12px auto;" />

<p align="center">
  <img alt="Flutter History 2" src="https://github.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/blob/main/images/Sprint3/flutterhistoryofbranches2.png" style="max-width:100%; height:auto; display:block; margin:12px auto;" />
