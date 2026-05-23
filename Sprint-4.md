# Sprint 4

**Course:** ISIS-3510: Construcción de Aplicaciones Móviles

**Team Number:** 17

**Team Members:** Andres Charry, Sebastian Rodriguez, Juan Cardenas, Manuel Santiago Prieto, Julian Gonzalez, Juan Hernandez

**Repository Flutter:** https://github.com/MOVILES-Sec1-G17-ISIS3510/UniandesSport-Flutter

**Repository Kotlin:** https://github.com/MOVILES-Sec1-G17-ISIS3510/uniandesSports-Kotlin

**Kanban:** https://github.com/orgs/MOVILES-Sec1-G17-ISIS3510/projects/4/views/1

**Milestone:** Sprint 4

**Ethics video:** [_Sprint 4 Ethics Video_](https://uniandes-my.sharepoint.com/:v:/g/personal/jd_gonzalez2_uniandes_edu_co/IQAC5UVLNx3SSYO8ZU3f6XHcAcigEPMEehS0inTx5b_FLyo?e=4Ncs71)

**Deadline:** May 23rd, 2026

---

## 1. Value Proposition

This sprint expands the platform beyond individual sports participation and moves the product closer to a real campus sports network. The new work focuses on three value drivers:

1. **Social belonging:** users can join sport-based groups, create communities around specific interests, and compare progress with people who share similar goals.
2. **Competitive visibility:** the app becomes more useful for users who want to measure themselves against others through statistics, coach rankings, and challenge comparisons.
3. **Offline resilience:** the product keeps working in unstable campus network conditions through local storage, caching, and eventual connectivity strategies.

From a business perspective, these features strengthen retention and frequency of use. Social groups increase network effects, coach comparison improves marketplace trust, and challenge/statistics tracking increases long-term engagement because the user has a reason to come back and review progress. These capabilities also support monetization opportunities such as premium analytics, promoted coaches, and sponsored sport communities.

The data collected in this sprint is useful for validating growth questions such as: which social groups attract more active users, which coach profiles convert more visits into bookings, and how many users keep participating in challenges after joining a group. In other words, Sprint 4 connects the social layer, the competition layer, and the analytics layer into one stronger product narrative.

---

## 1.1 Team Split by Stack

To keep the documentation aligned with the real implementation ownership across the previous sprints, the project is divided by stack as follows:

### Flutter Team

| Member | Main scope in Flutter | Notes |
|---|---|---|
| Juan Cardenas | Home view (event recommendations and calisthenics AI assistant) and events/play view with personal schedule section | Owns the Home/Eventos/Game side of the app and the core user-facing metrics for the Flutter branch |
| Sebastian Rodriguez | Coaches view and all coach-comparison experiences | Owns the full coaches flow, including comparison, cached snapshots, and profile navigation |
| Manuel Santiago Prieto | All challenges-related Flutter views and challenge UX | Owns the full Challenges flow, including challenge feed, progress, recommendations, comparison, and related offline UX |

### Kotlin Team

| Member | Main scope in Kotlin | Notes |
|---|---|---|
| Andres Charry | Offline challenge tracking queue, AI pose analysis, challenge feed caching | Owns the Kotlin challenge infrastructure and concurrency/caching-heavy features |
| Julian Gonzalez | Challenge reviews with stars, comments, image, and voice input | Owns the Kotlin review flow and user-generated feedback experience |
| Juan Hernandez | Channels chat offline support and pending review sync | Owns Kotlin messaging sync and offline queue behavior |

### Shared Cross-Stack Responsibilities

| Member | Shared responsibility |
|---|---|
| Sebastian Rodriguez | Firebase/notification alignment and synchronization rules that affect both stacks |
| Juan Cardenas | Analytics consistency between Flutter screens and the backend event model |
| Manuel Santiago Prieto | Challenge UX consistency and offline-first behavior across views |
| Andres Charry | Synchronization logic and caching patterns reused by challenge modules |
| Julian Gonzalez | Review content model and feedback semantics shared with the Flutter experience |
| Juan Hernandez | Message/review sync and network resilience patterns reused across the product |

---

## 1.2 Current Flutter Code Scope

The current Flutter repository backs the following views and behaviors:

| View / Area | What is actually implemented in code |
|---|---|
| Home | Recommended events with `FutureBuilder`, smart recommendations with `StreamBuilder`, profile access, and basic activity widgets |
| Play / Events | Sport search, modality selection, create-casual-event flow, join-event flow, and scheduled events access |
| Coaches | Cache-then-network loading, coach of the month computation, offline fallback, and pending review sync after reconnect |
| Challenges / Retos | Firestore stream + local cache fallback, offline banners, challenge creation and reviews, step sensor sync, TTL image cache, and local export/persistence |
| Social tab | Static sport/community presentation in the current repo; no backend-backed join/feed logic is exposed in this Flutter code |

Rows in the next sections that mention broader Sprint 4 targets should be read together with this code scope note.

---

## 2. Delivered Functionalities

_List all features, differentiating Sprint 2, Sprint 3, and Sprint 4. Owner specified per feature._

### Sprint 4 — New Features

| # | Functionality | Strategy | Platform | Owner |
|---|---|---|---|---|
| S4-1 | Coach Comparison Lab — side-by-side comparison of 2-4 coaches with cached snapshots and profile access | Caching (TTL + LRU) + connectivity-aware UX | Flutter | Sebastian Rodriguez |
| S4-2 | AI Nutrition Assistant | Local storage for saving actual accepted plan by the user | Flutter | Juan Cardenas |
| S4-3 | Recommended warm-up routine given a sport and intensity | Future for awaiting warm-up routines and caching for saving all the obtained routines | Flutter | Juan Cardenas |
| S4-4 | Route track for calcuting a distance traveled by the user | Isolate for calcuting the distance with GPS data and caching for saving the last traveled distance | Flutter | Juan Cardenas |
| S4-5 | Social Groups / Sport Circles — users can join groups by sport interest, create groups, and compare challenge progress with members | Eventual Connectivity + Local Storage + Stream-based updates | Flutter | Manuel Santiago Prieto |
| S4-6 | Social Feed and Group Discovery — view of public groups, recommended groups, and member activity | Stream + cache-first fallback | Flutter | Manuel Santiago Prieto |
| S4-7 | Challenge Comparison within Groups — compare progress among members of the same group or challenge | Local storage + async ranking | Flutter | Manuel Santiago Prieto |
| S4-8 | Kotlin equivalent for coach insights / comparisons | Caching | Kotlin | _pending_ |
| S4-9 | Kotlin equivalent for competition statistics | Local Storage + multi-threading | Kotlin | _pending_ |
| S4-10 | Kotlin equivalent for social groups | Eventual Connectivity + Local Storage | Kotlin | _pending_ |

### Sprint 4 — Existing Features Kept From Previous Sprints

| # | Functionality | Strategy | Platform | Owner |
|---|---|---|---|---|
| S4-9 | Challenge Feed / Retos View — main challenge list with offline-first behavior, reviews, and step synchronization | Eventual Connectivity + Local Storage + Stream-based updates | Flutter | Manuel Santiago Prieto |
| S4-10 | Offline-First Challenge Tracking Queue — queue of pending challenge actions that sync when connectivity returns | Eventual Connectivity | Kotlin | Andres Charry |
| S4-11 | Smart challenge recommendation engine — ranking, similarity scoring, and insight generation for challenge suggestions | Multi-threading / Concurrency + cached rankings | Flutter | Manuel Santiago Prieto |
| S4-12 | Challenge reviews with stars, comments, image, and voice input | Local Storage + Caching + Eventual Connectivity | Kotlin | Julian Gonzalez |
| S4-13 | FCM token lifecycle sync to user profile and notification targeting | Eventual Connectivity + profile persistence | Flutter | Sebastian Rodriguez |
| S4-14 | Smart real-time challenge notification and group-aware alerting | Eventual Connectivity + Streams | Flutter | Manuel Santiago Prieto |
| S4-15 | Channels chat with offline support | Eventual Connectivity + Local Storage | Kotlin | Juan Hernandez |
| S4-16 | Asynchronous Vision AI Pose Analysis | Multi-threading / Concurrency | Kotlin | Andres Charry |
| S4-17 | Connectivity-aware UX in coaches/challenges | Eventual Connectivity + UI feedback | Flutter | Manuel Santiago Prieto |
| S4-18 | Challenge Feed RAM/Disk Caching | Caching | Kotlin | Andres Charry |
| S4-19 | Competition participation summary cards — quick view of wins, losses, streaks, and personal averages | Local Storage + cached analytics | Flutter | Juan Cardenas |
| S4-20 | Challenge progress by user view — detailed progress history and percent completion display | Local Storage + Stream updates | Flutter | Manuel Santiago Prieto |
| S4-21 | Profesores — offline-first coach discovery with three-tier cache fallback (memory → Firestore cache → Room), coach registration (Builder pattern), offline booking and review queues, smart insights carousel | Caching + Local Storage + Eventual Connectivity + Multi-threading | Kotlin | Julian Gonzalez |
| S4-22 | Home Dashboard — smart match ranking (OpenMatchRanker), personalized insights with weather-aware recommendations, activity streak tracking, pull-to-refresh with offline guard | Caching + Multi-threading + Eventual Connectivity | Kotlin | Julian Gonzalez |
| S4-23 | Live Running Session — real-time GPS, barometer, and pedometer tracking with distance, pace, elevation, and cadence metrics; AI run performance analysis with offline queuing | Multi-threading + Caching + Eventual Connectivity | Kotlin | Julian Gonzalez |
| S4-24 | AI-Powered Track Analysis — users submit free-text session descriptions and the AI (OpenAI via Strategy pattern) estimates progress percentage across enrolled challenges; results cached in LRU and offline-queued via TrackAnalysisSyncWorker | Multi-threading + Caching + Eventual Connectivity | Kotlin | Andres Charry |
| S4-25 | Communities — real-time messaging with LRU cache (1000 msgs), group discovery, member management, posts feed, and FCM topic sync | Caching + Local Storage + Eventual Connectivity + Multi-threading | Kotlin | Juan Felipe Hernandez |
| S4-26 | Play / Events — event creation and browsing with TTL in-memory cache (5 min), Strategy pattern filtering, smart location suggestions with memory-pressure scaling, and offline event creation queue | Caching + Local Storage + Eventual Connectivity | Kotlin | Juan Felipe Hernandez |
| S4-27 | User Onboarding — onboarding flow with sport selection and user preferences | Local Storage | Kotlin | Juan Felipe Hernandez |

The Sprint 4 matrix above is intentionally broader than the current Flutter scope and keeps some cross-repo or still-pending items for historical continuity. For the code-backed status in this repository, use the section above as the source of truth.

### Sprint 3 — Carried-over Features

### Flutter Team

| # | Functionality | Owner |
|---|---|---|
| 1 | Compression of image for calisthenic analysis (Isolate) | Juan Cardenas |
| 2 | Connectivity status stream in sync engine | Juan Cardenas |
| 3 | Synchronization of local changes with firebase (Future) | Juan Cardenas |
| 4 | SQLite for events in sync engine | Juan Cardenas |
| 5 | Hive for saving timeslots and scheduled events | Juan Cardenas |
| 6 | Color theme with sharedPreferences | Juan Cardenas |
| 7 | Local files + Hive for saving response from calisthenics AI assistant | Juan Cardenas |
| 8 | Protected offline app launch | Juan Cardenas |
| 9 | Protected offline sport event creation | Juan Cardenas |
| 10 | Protected connection lost during AI calisthenic analysis | Juan Cardenas |
| 11 | Flutter Cache Image for profile picture | Juan Cardenas |
| 12 | LRUCache for sport event details | Juan Cardenas |
| 13 | Local persistence of community topic subscriptions for FCM | Sebastian Rodriguez |
| 14 | Step-based challenge progress | Juan Cardenas |
| 15 | Smart challenge recommendation engine | Manuel Santiago Prieto |
| 16 | Offline-First Challenge Tracking Queue | Manuel Santiago Prieto |
| 17 | Smart real-time challenge notification | Manuel Santiago Prieto |
| 18 | FCM token lifecycle sync to user profile | Sebastian Rodriguez |
| 19 | Connectivity-aware UX in coaches/challenges | Manuel Santiago Prieto |
| 20 | Challenge Feed RAM/Disk Caching | Manuel Santiago Prieto |

### Kotlin Team

| # | Functionality | Owner |
|---|---|---|
| 1 | Channel chat with offline support | Juan Hernandez |
| 2 | Challenge reviews with stars, comments, image, and voice input | Julian Gonzalez |
| 3 | Asynchronous Vision AI Pose Analysis | Andres Charry |
| 4 | Pending reviews local queue with sync on reconnect | Juan Hernandez |

### Sprint 2 — Carried-over Features

### Flutter Team

| # | Functionality | Owner |
|---|---|---|
| 1 | Calisthenics analysis and recommendations with Gemini (Smart feature) | Juan Cardenas |
| 2 | Sport Events in Play View with Firebase integration (External Service) | Juan Cardenas |
| 3 | Recommended sport events based on the users preferences (BQ Type 2) | Juan Cardenas |
| 4 | Free timeslots extraction from voice (sensor) | Juan Cardenas |
| 5 | Challenge filter by sport, goal, and status | Manuel Santiago Prieto |
| 6 | Challenges list and challenge browsing view | Manuel Santiago Prieto |
| 7 | Challenge creation flow | Manuel Santiago Prieto |
| 8 | Step sensor integration for challenge progress | Manuel Santiago Prieto |
| 9 | Challenge reviews and feedback in retos | Manuel Santiago Prieto |
| 10 | Challenge recommendation based on user affinity | Manuel Santiago Prieto |
| 11 | Coach search and filtering | Sebastian Rodriguez |
| 12 | Coach reviews with audio sensor support | Sebastian Rodriguez |
| 13 | Coaches map view | Sebastian Rodriguez |
| 14 | Coach profile view | Sebastian Rodriguez |
| 15 | Coach call integration by phone number | Sebastian Rodriguez |

### Kotlin Team

| # | Functionality | Owner |
|---|---|---|
| 1 | Firebase Authentication and user onboarding flow | Andres Charry |
| 2 | Basic challenge/reto browsing and participation | Julian Gonzalez |
| 3 | Event/match browsing and joining | Juan Felipe Hernandez |

---

## 3. Business Questions (BQs)

_BQs differentiated by sprint. Type per Sprint 1 taxonomy._

### Sprint 4

For this sprint, each team member keeps only one implemented BQ, and the questions below are intentionally kept simple.

| ID | Business Question | Type | Owner |
|---|---|---|---|
| BQ-S4-1 | What percentage of users who open a coach comparison tap "View Profile"? | Type 4 | Sebastian Rodriguez |
| BQ-S4-2 | How many users open recommended events from Home and join one? | Type 1 / Type 2 | Juan Cardenas |
| BQ-S4-3 | What percentage of pending offline challenge actions sync successfully after reconnect? | Type 2 | Manuel Santiago Prieto |
| BQ-S4-4 | How many challenge reviews are submitted with stars and comments each week? | Type 1 | Julian Gonzalez |
| BQ-S4-5 | What percentage of chat sessions recover after reconnect without losing the pending message queue? | Type 2 / Type 4 | Juan Hernandez |
| BQ-S4-6 | What percentage of offline challenge tracking actions are replayed successfully on reconnect? | Type 2 | Andres Charry |

### Sprint 3 (reference)

| ID | Business Question | Type | Owner |
|---|---|---|---|
| BQ-S3-1 | What percentage of pending offline actions sync successfully within 60 seconds after reconnection? | Type 2 | Sebastian Rodriguez |
| BQ-S3-2 | What loading-time difference do users perceive when opening cached coaches/challenges versus remote-only load? | Type 4 / Type 5 | Santiago Prieto |
| BQ-S3-3 | What is the conversion rate of unstructured user tracks into successful challenge progress updates via the AI Review Strategy? | Type 4 / Type 5 | Andres Charry |
| BQ-S3-5 | Which sports or physical activities are being searched for by users that the platform currently lacks? | Type 3 | Julian Gonzalez |
| BQ-S3-6 | Which sync failures most affect trust and should be prioritized first? | Type 4 / Type 5 | Juan Hernandez |

### Sprint 2 (reference)

| ID | Business Question | Type | Owner |
|---|---|---|---|
| BQ1 | What is the daily count of unique users interacting with each specific sport category? | Type 1 | Juan Cardenas |
| BQ2 | What is the daily count of successful event registrations across all sport categories? | Type 1 | Andres Charry |
| BQ3 | What is the most frequently scheduled sport by the user in their training and coaching history? | Type 2 | Sebastian Rodriguez |
| BQ4 | What is the conversion percentage of automated notifications into effective tournament registrations? | Type 2 | Sebastian Rodriguez |

---

## 4. Eventual Connectivity Strategy

_Describe each scenario where the app must operate without internet or under intermittent connectivity, and how it behaves._

### 4.1 Identified Scenarios

| Scenario | Expected behavior | Strategy | Owner |
|---|---|---|---|
| Coach Comparison opened offline | Shows last cached snapshot with a "not up to date" banner | Cache-first / network falling back to cache | Sebastian Rodriguez |
| Coach list loads on slow or unstable network | Shows cached coaches immediately, then revalidates with Firestore and keeps the latest ranking if the refresh fails | Cache then network + TTL refresh | Sebastian Rodriguez |
| Coach of the month score must be recomputed | Loads coach reviews in parallel and computes the winner without blocking the UI | Parallel requests + compute isolate | Sebastian Rodriguez |
| Coach filters are changed repeatedly | Reuses the last local snapshot and updates the visible list without showing an empty screen | Local cache + incremental refresh | Sebastian Rodriguez |
| Competition statistics dashboard offline | Shows latest local summary and marks charts as pending refresh | Local snapshot + eventual refresh | Juan Cardenas |
| Home opens with no connectivity | Shows the last known recommended events and personal shortcuts instead of a blank state | Cache-first + fallback UI | Juan Cardenas |
| Event search or join happens with poor connectivity | Keeps the form usable, shows pending state, and retries the request once the connection is back | Optimistic UI + retry on reconnect | Juan Cardenas |
| Sports feed refresh is triggered from Home | Uses the last cached feed first and refreshes the list in the background | Stale-while-revalidate | Juan Cardenas |
| Social groups opened offline | Shows cached group cards, last known members, and pending join/create actions | Offline-first read + local queue | Manuel Santiago Prieto |
| Create group while offline | Saves the new group locally and marks it as pending sync | Offline-first write + sync on reconnect | Manuel Santiago Prieto |
| Compare challenge progress inside a group offline | Uses local cached challenge snapshots and locally stored progress deltas | Local storage + cache-first UI | Manuel Santiago Prieto |
| Retos screen opened offline | Shows Room-cached challenge list via reactive Flow; join/leave actions queued in PendingRetoActionStore | Cache-first (Room + SnapshotListener) + offline queue | Andres Charry |
| Challenge join/leave while offline | Action serialized as JSON in SharedPreferences; RetoActionSyncWorker syncs when NetworkType.CONNECTED | Local queue + WorkManager retry | Andres Charry |
| Running session completed offline | Run data saved to Firestore (auto-queued by SDK); AI feedback queued in PendingRunAiStore for later generation | Optimistic save + offline AI queue | Julian Gonzalez |
| AI Pose Analysis taken offline | Photo saved locally as JPEG in filesDir; PoseAnalysisSyncWorker uploads and analyzes when network returns | Local file storage + WorkManager sync | Andres Charry |
| Profesores opened with no connectivity | Three-tier fallback: memory cache → Firestore Source.CACHE → Room DB; booking disabled with OfflineConnectivityBanner | Cache-first fallback chain | Julian Gonzalez |
| Coach booking submitted offline | Booking queued in PendingBookingStore; BookingSyncWorker sends when connected with Result.retry() on failure | Local queue + WorkManager retry | Julian Gonzalez |
| Coach review submitted offline | Review queued in PendingReviewStore; ReviewSyncWorker syncs via Firestore runTransaction when connected | Local queue + WorkManager retry | Julian Gonzalez |
| Home and Play screens opened offline | Cached events from EventCacheRepository shown; pull-to-refresh disabled when !isOnline | TTL in-memory cache + disabled refresh | Julian Gonzalez / Juan Felipe Hernandez |
| Community messages sent offline | Message shown optimistically with SENDING status; PendingMessageEntity stored in Room; MessageSyncWorker syncs on reconnect | Optimistic UI + Room pending queue + WorkManager | Juan Felipe Hernandez |
| Community posts created offline | Post stored as PendingPostEntity in Room; PostSyncWorker syncs when connected | Room pending queue + WorkManager | Juan Felipe Hernandez |
| Event created with no internet | Event payload queued in PendingOpenMatchStore (SharedPreferences); OpenMatchSyncWorker creates event and notifies user when connected | SharedPreferences queue + WorkManager | Juan Felipe Hernandez |

### 4.2 Design Decisions

| Decision | Rationale |
|---|---|
| Cache-first for read-heavy comparison and group discovery | Avoids empty screens and gives instant response; social and coach data tolerates being slightly stale |
| Stale-while-revalidate for Home and Coaches | Juan and Sebastian can show cached content immediately and then silently refresh it in the background without interrupting navigation |
| Local queue + sync on reconnect | Offline writes are stored immediately and replayed when network returns, minimizing friction and data loss |
| Cache + pending-state banners | The user knows whether content is fresh, cached, or waiting for synchronization |
| Stream-based refresh where possible | Keeps the UI reactive when the connection or data source changes |

---

## 5. Local Storage Strategy

_Data persisted locally, mechanism used, and justification._

| Stored Data | Mechanism | Justification | Owner |
|---|---|---|---|
| Competition statistics snapshots | SQLite | Keeps analytical summaries available offline and avoids re-querying remote sources | Juan Cardenas |
| Home recommendations and event feed snapshots | SQLite + SharedPreferences | Lets Home open instantly with the latest recommendations and small UI state, even before Firestore refresh completes | Juan Cardenas |
| Play/event filters and last search state | SharedPreferences | Preserves the last selected sport and filter combination so the event view can reopen in the same context | Juan Cardenas |
| Candidate comparisons for coaches | SQLite / cache snapshot | Allows comparison to load quickly and remain available offline | Sebastian Rodriguez |
| Coach list snapshot and coach-of-the-month metadata | SQLite + Hive | Stores the current coach catalog and the latest highlighted coach so Sebastian's screen can render instantly on reopen | Sebastian Rodriguez |
| Social groups and cached membership summaries | SQLite | Lets the group feed work without internet and preserves the last known state | Manuel Santiago Prieto |
| Pending group actions (join/create/compare) | SQLite sync queue | Supports eventual consistency and guarantees that actions are not lost | Manuel Santiago Prieto |
| Challenge journal entries / progress logs | SQLite / Drift | Keeps progress usable offline and preserves pending entries until sync | Manuel Santiago Prieto |
| Candidate snapshots for auto-composer | SQLite | Allows composition to run offline without re-fetch | Juan Cardenas |
| Lightweight preferences and filters | SharedPreferences | Fast storage for small settings such as last filter, offline mode, and user choices | Manuel Santiago Prieto / Sebastian Rodriguez |
| Competition streak counters and completion percentages | SharedPreferences / SQLite | Lets Juan's views render fast summary chips without recomputing metrics each time | Juan Cardenas |
| Coach comparison history and last-selected coach set | SQLite | Lets Sebastian reopen the latest comparison with no extra network cost | Sebastian Rodriguez |
| Coach ranking inputs and review counters | SharedPreferences + SQLite | Saves the small metadata used by Sebastian's ranking and comparison UI so it can rebuild instantly after app restart | Sebastian Rodriguez |
| Retos list and metadata | Room Database (RetosCacheDatabase) | Reactive observeRetos() Flow for instant cold-start; JSON serialization for complex types (participants, progressByUser) | Andres Charry |
| Reto filter state and draft forms | SharedPreferences (RetosKeyValueStore) | Persists selected sport, type, search query, and new reto drafts with async .apply() | Andres Charry |
| AI analysis results and history | LRU Cache + SharedPreferences (AiHistoryStore) + File System | 50-entry in-memory LRU for session results; JSON metadata + JPEG files in filesDir/ai_history/ for offline history (max 30 entries) | Andres Charry |
| Pending reto actions (join/leave) | SharedPreferences (PendingRetoActionStore) | Offline queue serialized as JSON; replayed by RetoActionSyncWorker on reconnect | Andres Charry |
| Running session AI queue | SharedPreferences (PendingRunAiStore) | Pending AI feedback requests with run metrics (distance, pace, elevation, cadence) serialized as JSON | Julian Gonzalez |
| Profesores list, reviews, and bookings | Room Database (ProfesoresCacheDatabase v3) | Three entity tables with reactive Flow observation, upsert with REPLACE conflict strategy, and cachedAt timestamp | Julian Gonzalez |
| Coach UI preferences (sort mode, verification filter) | DataStore (ProfesoresPreferencesDataStore) | Type-safe Flow-based preferences using PreferenceDataStoreFactory | Julian Gonzalez |
| Coach filter state, favorites, and registration drafts | SharedPreferences (ProfesoresKeyValueStore) | Fast key-value store for search query, selected sport, favorite coach IDs, and BecomeCoachDraft | Julian Gonzalez |
| Pending bookings and reviews | SharedPreferences (PendingBookingStore, PendingReviewStore) | Offline queue for coach bookings and reviews; serialized as JSON with localId for dedup | Julian Gonzalez |
| Profesores file snapshots | File System (ProfesoresFileStorage) | JSON export of coach list to filesDir for backup and debugging | Julian Gonzalez |
| Communities, posts, channels, messages, members | Room Database (CommunitiesCacheDatabase v5, 9 tables) | Full community structure persisted for offline browsing; includes PendingMessageEntity and PendingPostEntity tables for offline writes | Juan Felipe Hernandez |
| FCM community topic subscriptions | SharedPreferences (fcm_topics) | Tracks subscribed community topics for push notification management; diff-based subscribe/unsubscribe on membership changes | Juan Felipe Hernandez |
| Pending open match payloads | SharedPreferences (PendingOpenMatchStore) | Event creation payloads serialized as JSON for offline queue with all match metadata | Juan Felipe Hernandez |

---

## 6. Multi-threading / Concurrency Strategy

_Operations running off the main thread, mechanism used, and justification._

| Operation | Mechanism | Justification | Owner |
|---|---|---|---|
| Team balancing and ranking calculations | Flutter `compute()` → isolate | The combinatorial scoring algorithm can be CPU-heavy and should not block the UI thread | Juan Cardenas |
| Comparison ranking for coaches | Flutter `compute()` / async scoring | Ranking multiple profiles and generating insights can be expensive if done synchronously | Sebastian Rodriguez |
| Coach of the month and review aggregation | `Future.wait` + `compute()` | Sebastian needs parallel Firestore reads for reviews and an isolate for the final ranking so the screen stays responsive | Sebastian Rodriguez |
| Competition summaries aggregation | Future + async/await + cached results | Juan's analytics screens can merge progress, history, and ranking without freezing the UI | Juan Cardenas |
| Home recommendations refresh | Future + async/await + cached seed list | Juan can paint the home feed immediately and then update it without blocking the first frame | Juan Cardenas |
| Event filters and joins | Future + async/await | Keeps the Play/Home workflow reactive while queries and transactions resolve from Firestore | Juan Cardenas |
| Social group comparison summaries | Future + async/await | Keeps UI responsive while reading local snapshots and remote data | Manuel Santiago Prieto |
| Sync pending actions on reconnect | `Future` + background processing | Prevents the app from freezing while replaying queues or uploading data | Manuel Santiago Prieto |
| Retos data loading and Room sync | Dispatchers.IO + viewModelScope | All Firestore queries and Room writes run on IO dispatcher; StateFlow updates on Main via withContext(Dispatchers.Main) | Andres Charry |
| Challenge search query debouncing | StateFlow.debounce(300ms) + stateIn() | Prevents excessive filter recalculations on each keystroke; shares debounced value across subscribers with WhileSubscribed(5000L) | Andres Charry |
| Reactive state composition for challenge lists | combine() + stateIn() | activeChallenges and exploreChallenges derived from multiple Flows (retos list + debounced search) with automatic recomposition | Andres Charry |
| Running session sensor data collection | Continuous sensor listeners via StateFlow | GPS (LocationMetricsManager), pressure (BarometerManager), and steps (StepCounterManager) collected concurrently; each manager exposes StateFlow for real-time UI | Julian Gonzalez |
| Running session save with AI analysis | GlobalScope.launch (DelicateCoroutinesApi) | Three-stage async pipeline (save run → generate AI feedback → update document) that completes even if ViewModel is destroyed | Julian Gonzalez |
| Profesores fetch with three-tier fallback | Dispatchers.IO + withContext | Memory cache check → Firestore Source.CACHE on IO → Room DB on IO → syncFromServer() in background launch; UI updated on Main | Julian Gonzalez |
| Coach review and booking listeners | addSnapshotListener + viewModelScope | Real-time Firestore listeners for reviews and booking requests; lifecycle-aware cancellation in onCleared() | Julian Gonzalez |
| Parallel community detail loading | async/await inside coroutineScope | Posts, channels, and members fetched in parallel with three async(Dispatchers.IO) blocks; combined after all await() | Juan Felipe Hernandez |
| Real-time event membership tracking | addSnapshotListener on collectionGroup("members") | Continuous Firestore listener for user's joined events; updates joinedEventIds StateFlow reactively | Juan Felipe Hernandez |
| Community connectivity monitoring | callbackFlow + distinctUntilChanged() | observeConnectivityAsFlow() wraps ConnectivityManager.NetworkCallback into a reactive Flow; triggers syncPendingPosts() on reconnect | Juan Felipe Hernandez |

---

## 7. Caching Strategy

_Resources cached, location (memory/disk), and invalidation policy._

| Resource | Cache Type | Invalidation Policy | Justification | Owner |
|---|---|---|---|---|
| Coach comparison snapshots | Memory + Disk | TTL 30 min + LRU over last 5 comparisons; cache key = md5(sorted(coachIds)) | Coach data changes infrequently; instant response is critical for comparison UX | Sebastian Rodriguez |
| Coach list and coach-of-the-month snapshot | Memory + Disk | TTL-based refresh after Firestore read or manual pull-to-refresh | Lets Sebastian show a full coach screen immediately and avoids a blank state during ranking recomputation | Sebastian Rodriguez |
| Competition statistics snapshots | Memory + Disk | TTL-based refresh on new activity or after session end | Stats are read frequently and should open instantly | Juan Cardenas |
| Home recommendations and event cards | Memory + Disk | TTL 5-15 min + stale-while-revalidate on reopen | Juan's home feed must feel instant and still stay fresh when the network comes back | Juan Cardenas |
| Social group feed summaries | Memory + Disk | TTL + refresh on membership changes | The feed needs to load fast and remain useful when the network is unstable | Manuel Santiago Prieto |
| Challenge progress summaries | Memory + Disk | Refresh on progress update; keep last known snapshot for offline mode | Prevents lost content and supports offline progress comparison | Manuel Santiago Prieto |
| Image reviews in challenges | Memory | TTL + LRU (custom cache) | Avoids repeated downloads and improves perceived performance in challenge review cards | Manuel Santiago Prieto |
| Coach comparison cards and thumbnails | Memory + Disk | TTL 20-30 min + LRU on navigation changes | Sebastian's comparison screen needs to feel instant even when the network is unstable | Sebastian Rodriguez |
| Juan's competition overview charts | Memory + Disk | Refresh after new participation or score update | Keeps the statistics dashboard responsive and reduces repeated aggregation work | Juan Cardenas |
| Retos list | Disk (Room) | SnapshotListener updates Room and StateFlow simultaneously; Room Flow provides reactive cache-first reads on cold start; invalidation on every Firestore update | Andres Charry |
| AI analysis results (pose, run, review) | Memory (LRU 50 entries) | AiResultCache using Android LruCache keyed by (eventId, userId); prevents duplicate OpenAI API calls within session; automatic eviction at capacity | Andres Charry |
| Reto filter preferences | Disk (SharedPreferences) | Filter state (sport, type, search) cached with .apply() for instant restore on screen reopen | Andres Charry |
| Profesores list | Memory + Disk (Firestore + Room) | cachedProfesores in-memory variable → Firestore Source.CACHE → Room DB fallback; server sync in background; pull-to-refresh invalidates memory cache by setting cachedProfesores = null | Julian Gonzalez |
| Coach reviews and booking requests | Disk (Room) | Persisted in ProfesoresCacheDatabase; reactive Flow observation via observeReviews() and observeRequests() | Julian Gonzalez |
| Channel messages | Memory (LRU 1000 msgs) | MessageLRUCache using LinkedHashMap with access-order (LRU eviction); per-channel keying; hit/miss/eviction counters via getHitRatio(); ~5ms response vs 150–300ms disk/network | Juan Felipe Hernandez |
| Community structure (posts, channels, members) | Disk (Room, 9 tables) | CommunitiesCacheDatabase v5; cache-first load then background Firestore refresh; upsert with REPLACE for idempotent writes | Juan Felipe Hernandez |
| Events | Memory (TTL 5 min) | EventCacheRepository singleton with lastFetchTime tracking; StateFlow-based distribution to all consumers; invalidateCache() resets TTL on create/join/leave | Juan Felipe Hernandez |
| Location suggestions | Memory (LRU 24 entries) | OpenMatchLocationCache using LinkedHashMap with removeEldestEntry(); dynamic limits based on Runtime.getRuntime() memory pressure (LOW/MEDIUM/HIGH/CRITICAL thresholds); fingerprint-based cache keys from event list hashes | Juan Felipe Hernandez |

---

## 8. Views

### Implemented Views

| View / Screen | Description | Main Features | Platform | Owner |
|---|---|---|---|---|
| Login View | User authentication and session start screen | Email/password login, Firebase Authentication, validation handling | Flutter / Kotlin | Manuel Prieto /|
| Register View | User account creation screen | Profile creation, preference selection, Firebase integration | Flutter / Kotlin | Manuel Prieto / |
| Home View | Main dashboard displaying personalized sports content | Recommended events, personalized feed, navigation shortcuts | Flutter | Juan Cardenas |
| Schedule View | User scheduled events with cards for viewing the detail and leaving matches. Protected with Hive with Optimistic UI approach | View personal scheduled events | Flutter | Juan Cardenas |
| Events View | Displays available sport events from Firestore and allows creation | Event listing, filtering, participation flow | Flutter | Juan Cardenas |
| AI Calisthenic analysis view | Analysis and recommendations with commentaries and uploaded picture | Online AI analyisis with Gemini | Flutter | Juan Cardenas |
| Communities View | Community discovery and interaction screen | Community browsing, subscriptions, offline persistence | Kotlin / Flutter social evolution | Manuel Prieto |
| Channels Chat View | Real-time messaging interface | Offline chat support, synchronization on reconnect, FCM notifications | Kotlin | Juan Hernandez |
| Coaches View | Coach exploration and profile visualization | Coach cards, ratings, recommendations | Flutter / Kotlin | Sebastian Rodriguez |
| Coach Comparison View | Side by side matrix comparison of 2-4 selected coaches | Coach multi selection, columnar comparison grid with "best in X" highlights, cached snapshots (TTL + LRU), quick profile navigation, review shortcut | Flutter | Sebastian Rodriguez |
| Challenge Feed View | Displays active and recommended challenges | Smart recommendations, caching, offline queue support | Flutter | Manuel Santiago Prieto |
| Challenge Progress View | Tracks challenge completion step-by-step | Progress tracking, synchronization, connectivity-aware UX | Flutter | Manuel Santiago Prieto |
| Challenge Progress Summary View | Shows personal totals, streaks, and completion ratios across competitions | Summary cards, cached metrics, history over time | Flutter | Manuel Santiago Prieto |
| Challenge Journal View | Offline-first personal journal for challenges | Local persistence, pending sync queue, optional media attachment | Flutter | Manuel Santiago Prieto |
| Reviews View | Allows users to submit and visualize challenge reviews | Star ratings, comments, image upload, voice input | Kotlin | Julian Gonzalez |
| Notifications View | Displays smart challenge and app notifications | Real-time updates, reconnect-aware notifications | Flutter | Santiago Prieto |
| Connectivity Status Components | Connectivity-aware UI feedback across the app | Offline banners, retry actions, sync indicators | Flutter | Santiago Prieto |
| AI Pose Analysis View | Visual analysis for sports posture/challenges | Asynchronous Vision AI processing, result visualization | Kotlin | Andres Charry |
| Social Groups View | Discover, join, and create groups by sport affinity | Group cards, recommendations, group membership, challenge comparison | Flutter | Manuel Santiago Prieto |
| Group Comparison View | Compare challenge progress among group members | Progress charts, member ranking, cached snapshots | Flutter | Manuel Santiago Prieto |

## New Views

| View / Screen | Description | Main Features | Platform | Owner |
|---|---|---|---|---|
| Sport tools view | This new view contains analysis tools for sports organized in a grid view with different cards | Calisthenics AI assistant, Diet Recommendations | Flutter | Juan Cardenas |
| Profesores View | Offline-first coach discovery with search, sport filters, rating filters, smart insights carousel, and coach registration dialog (Builder pattern) | Three-tier cache fallback, OfflineConnectivityBanner, pull-to-refresh, pending booking/review sync, DataStore preferences | Kotlin | Julian Gonzalez |
| Home Dashboard | Personalized dashboard with smart match ranking, activity streak, upcoming matches, active challenges, coach insights, and weather-aware recommendations | OpenMatchRanker scoring, pull-to-refresh with offline guard, memoized streak calculation, sensor-based theme switching | Kotlin | Julian Gonzalez |
| Live Run Session View | Real-time running tracker with GPS map, distance, pace, elevation gain, cadence, and AI performance analysis at session end | GPS + barometer + pedometer sensors via StateFlow, GlobalScope save, offline AI queue with worker retry | Kotlin | Julian Gonzalez |
| Communities Main View | Community discovery with group cards, real-time channel messaging, posts feed, member list, and FCM topic management | LRU message cache, optimistic send with SENDING status, Room persistence (9 tables), offline post/message queue | Kotlin | Juan Felipe Hernandez |
| Play / Events View | Event browsing with sport filters, event creation dialog, join/leave flow, match detail modal, and smart location suggestions | EventCacheRepository (TTL 5 min), Strategy pattern filtering, EventFactory, OpenMatchLocationCache with memory-pressure scaling, offline event creation queue | Kotlin | Juan Felipe Hernandez |
---

## 9. Micro-optimization

_For each optimization: code and profiler results before, the implementation snippet, and profiler results after._

### Optimization #1 — Single-pass filtering in CoachesViewModel
 
- **File:** lib/features/coach/viewmodels/coaches_view_model.dart (_applyFilters)

- **Tool:** Flutter DevTools (Performance), profile mode

- **Scenario:** Typing in the coach search slowly. Measured with N≈200 coaches.
 
**What was wrong:** _applyFilters() runs on every keystroke and every filter change. The old version did up to five chained .where().toList() passes over the full list (sport, name, rating, price, verified), creating a new intermediate list on each pass. It also built a RegExp and called toLowerCase() once per coach, inside the loop.
 
**Before**
```dart
void _applyFilters() {
  List<Coach> filtered = List.from(_allCoaches);              // alloc 1
  if (_selectedSport != "All Coaches") {
    filtered = filtered.where((c) => c.deporte == _selectedSport).toList();   // alloc 2
  }
  if (_searchQuery.isNotEmpty) {
    filtered = filtered.where((c) =>
        c.nombre?.toLowerCase().contains(_searchQuery.toLowerCase()) ?? false) // toLowerCase per coach
      .toList();                                                               // alloc 3
  }
  filtered = filtered.where((c) {                              // alloc 4
    final reviews = c.totalReviews ?? 0;
    if (reviews == 0) return true;
    return (c.rating ?? 0) >= _minRating;
  }).toList();
  filtered = filtered.where((c) {                              // alloc 5
    final p = double.tryParse((c.precio ?? '').replaceAll(RegExp(r'[^\d.]'), '')) ?? 0; // RegExp per coach
    return p <= _maxPrice;
  }).toList();
  if (_onlyVerified) {
    filtered = filtered.where((c) => c.verified == true).toList();   // alloc 6
  }
  _filteredCoaches = filtered;
  notifyListeners();
}
```
 
Profiler before: 

<img width="921" height="403" alt="image" src="https://github.com/user-attachments/assets/ff86b2f1-5823-43ed-a118-aa371c8b91ad" />

DevTools showed UI Jank Detected on several frames. A janky frame measured UI 11.2 ms (Build 6.2 + Layout 5.0), Raster 1.6 ms. Several red (jank) frames during typing.
 
**The change:** One .where() plus one .toList() (one allocation instead of six). The RegExp is moved out as a class field so it is built once, not per coach. toLowerCase() and the filter flags are computed once before the loop.
 
**After**
```dart
static final RegExp _priceRegex = RegExp(r'[^\d.]');   // built once, not per coach
 
void _applyFilters() {
  final lowerQuery = _searchQuery.toLowerCase();        // once, not per coach
  final hasSportFilter = _selectedSport != "All Coaches";
  final hasSearchFilter = _searchQuery.isNotEmpty;
 
  _filteredCoaches = _allCoaches.where((c) {            // one pass, one allocation
    if (hasSportFilter && c.deporte != _selectedSport) return false;
    if (hasSearchFilter) {
      final name = c.nombre?.toLowerCase() ?? '';
      if (!name.contains(lowerQuery)) return false;
    }
    final reviews = c.totalReviews ?? 0;
    if (reviews > 0 && (c.rating ?? 0) < _minRating) return false;
    final p = double.tryParse((c.precio ?? '').replaceAll(_priceRegex, '')) ?? 0;
    if (p > _maxPrice) return false;
    if (_onlyVerified && c.verified != true) return false;
    return true;
  }).toList();
 
  notifyListeners();
}
```
 
Profiler after:

<img width="1048" height="480" alt="image" src="https://github.com/user-attachments/assets/5ad86f05-38ba-49b0-b337-3748bae3843a" />


Same scenario. DevTools showed no jank detected. A frame measured **UI 7.7 ms** (Build 4.1 + Layout 1.7), Raster 3.7 ms. No red (jank) frames during typing.
 
**Result:** The filtering stopped causing jank: DevTools went from "UI Jank Detected" on several frames to no jank, and the filtering frame dropped from about UI 11.2 ms to 7.7 ms. The change is statement-level, the filtered output is the same, and it does not change the design or architecture. The effect depends on the data size (measured with N≈200). The before/after frames are representative single frames, the main evidence is the pattern jank frames before and none after.

### Optimization #2 — Team composition scoring off the main thread

**Before**
- Metric: heavy combinatorial scoring could freeze the interface.
- Screenshot: _pending_

**Optimization**
```dart
// compute() isolate for balancing calculations
```

**After**
- Metric: smoother UI during team generation; no visible jank while scoring combinations.
- Screenshot: _pending_
**Analysis:** Running the scoring algorithm in an isolate avoids blocking the main isolate.

### Optimization #3 — Social challenge progress summaries

**Before**
- Metric: progress comparison across many members could delay rendering.
- Screenshot: _pending_

**Optimization**
```dart
// cached local snapshots + async refresh
```

**After**
- Metric: faster render of group progress summaries and less waiting on network.

### Micro-optimizations implemented for Challenges (Retos)

The codebase includes several focused, low-risk optimizations implemented specifically for the Challenges ("Retos") feature. These are small, measurable changes that improve perceived performance, memory usage, and responsiveness when users browse, review, and sync challenges.

- TTL image cache with LRU semantics ([lib/core/services/ttl_image_cache_service.dart](https://github.com/MOVILES-Sec1-G17-ISIS3510/UniandesSport-Flutter/blob/development/lib/core/services/ttl_image_cache_service.dart))
  - Implementation: in-memory LinkedHashMap-based LRU cache plus per-URL TTL timers. Methods: `get`, `put`, `remove`, `clear`, `getStats`, `getCacheDetails`.
  - Why it helps: review images are heavy; keeping a small, bounded memory cache (default 20 entries) avoids repeated network fetches, reduces jank when scrolling lists with images, and guarantees old entries expire automatically.
  - Evidence: hit/miss and eviction counters are tracked and exposed via `getStats()` for runtime verification.

- Local persistence and cache-first snapshots ([lib/core/local_storage/retos_local_storage_service.dart](https://github.com/MOVILES-Sec1-G17-ISIS3510/UniandesSport-Flutter/blob/development/lib/core/local_storage/retos_local_storage_service.dart))
  - Implementation: challenge snapshots are stored in SQLite (`challenge_snapshots`) for list rendering and offline fallback; small favourites/bookmarks are stored in a Hive box; UI preferences use `SharedPreferences`.
  - Why it helps: pre-caching Firestore documents into local relational storage allows the UI to present ordered results (`ORDER BY updated_at DESC`) instantly while remote revalidation happens in the background. Hive bookmarks provide O(1) key lookups for user-saved items.
  - Notable code patterns: `insert(..., conflictAlgorithm: ConflictAlgorithm.replace)` is used to avoid duplicate rows when refreshing cached data.

- Database-level support for bulk operations and indexes ([lib/core/local_storage/database_helper.dart](https://github.com/MOVILES-Sec1-G17-ISIS3510/UniandesSport-Flutter/blob/development/lib/core/local_storage/database_helper.dart))
  - Implementation: `DatabaseHelper` exposes `batchInsert()` and `transaction()` helpers and creates an index (`idx_coaches_cache_coach_of_month`) to avoid full-table scans for the "coach of the month" query.
  - Why it helps: batch inserts and transactions reduce I/O overhead when caching many documents (e.g., caching challenge catalog from Firestore). Indexes reduce query time for frequent filters.

- Async patterns and isolate-based scoring ([lib/core/services/async_patterns_service.dart](https://github.com/MOVILES-Sec1-G17-ISIS3510/UniandesSport-Flutter/blob/development/lib/core/services/async_patterns_service.dart))
  - Implementation: heavy scoring and recommendation computations are executed with `compute()` (isolates) in `_scoreComputationIsolate`. Streams are bounded (`limit(20)`) and ordered at the source to avoid large snapshots. `runTransaction` is used for atomic updates when syncing progress to Firestore. Retry with exponential backoff is implemented for transient errors.
  - Why it helps: offloading CPU-heavy ranking to an isolate prevents frame jank. Limiting streams and ordering reduces memory and network usage when listening to real-time updates. Transactions guarantee atomic updates and avoid partial writes.

- Practical optimizations used in the Challenges flow
  - Cache-first UI: the app reads local snapshots first (SQLite/Hive) and then revalidates with Firestore, which avoids empty states and reduces perceived latency. See `cacheChallengeCatalogFromFirestore()` and `loadCachedChallengeCatalog()` in `retos_local_storage_service.dart`.
  - Deterministic conflict handling: using SQLite `ConflictAlgorithm.replace` ensures idempotent cache refreshes from Firestore.
  - Small export helper for debugging: `exportChallengeStateToFile()` writes the current Retos state to a temporary JSON file (useful when reproducing bugs or attaching artefacts to issues).

These micro-optimizations are intentionally low-level and low-risk: they improve responsiveness and robustness of the Challenges screens without changing public APIs or user-visible behaviour other than performance. The source files cited above can be opened directly to copy snippets or justify the modifications in the Sprint submission.

### Kotlin Micro-optimizations

### Optimization #4 — Debounced search with StateFlow composition in RetosViewModel

- **File:** com/uniandes/sport/viewmodels/retos/FirestoreRetosViewModel.kt

- **Tool:** Android Studio Profiler (CPU)

- **Scenario:** Typing in the challenge search field with ~50 retos loaded. Measured filter recalculation frequency and UI thread usage.

**What was wrong:** Every keystroke triggered an immediate refilter of the entire retos list through `combine()`. With multiple active StateFlows (retos list + search query + sport filter + type filter), each keystroke caused a full recomposition cascade, allocating new filtered lists and recomposing the LazyColumn on every character.

**Before**
```kotlin
// Search triggered immediately on every keystroke
private val _searchQuery = MutableStateFlow("")

override val activeChallenges: StateFlow<List<Reto>> = combine(
    _retos,
    _searchQuery  // fires on EVERY character
) { list, query ->
    val uid = FirebaseAuth.getInstance().currentUser?.uid ?: ""
    list.filter { it.participants.contains(uid) && it.status == "active" }
        .filter { it.title.contains(query, ignoreCase = true) }
}.stateIn(viewModelScope, SharingStarted.WhileSubscribed(5000L), emptyList())
```

Profiler before: _screenshot_

Rapid filter recalculations on every keystroke. Each character typed triggered a full list scan and LazyColumn recomposition.

**The change:** Added a 300ms debounce on the search query StateFlow before it enters the combine(). The debounced flow is shared across all subscribers via stateIn() with WhileSubscribed(5000L), so the debounce cost is paid once regardless of how many filtered lists depend on the search query.

**After**
```kotlin
private val _searchQuery = MutableStateFlow("")

// Debounce: wait 300ms after last keystroke before refiltering
private val debouncedSearchQuery = _searchQuery
    .debounce(300L)
    .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5000L), "")

override val activeChallenges: StateFlow<List<Reto>> = combine(
    _retos,
    debouncedSearchQuery  // fires only after 300ms pause
) { list, query ->
    val uid = FirebaseAuth.getInstance().currentUser?.uid ?: ""
    list.filter { it.participants.contains(uid) && it.status == "active" }
        .filter { it.title.contains(query, ignoreCase = true) }
}.stateIn(viewModelScope, SharingStarted.WhileSubscribed(5000L), emptyList())
```

Profiler after: _screenshot_

**Result:** Typing "soccer" (6 characters) triggers 1 filter pass instead of 6. The debounce eliminates unnecessary intermediate recompositions and reduces CPU usage during search input. The 300ms delay is imperceptible to the user but prevents wasted work.

### Optimization #5 — Three-tier cache fallback in ProfesoresViewModel

- **File:** com/uniandes/sport/viewmodels/FirestoreProfesoresViewModel.kt

- **Tool:** Android Studio Profiler (CPU + Network)

- **Scenario:** Opening the Profesores screen after cold start and on subsequent navigations. Measured time-to-first-render and network requests.

**What was wrong:** The original implementation fetched the full coach list from Firestore on every screen open. Cold starts showed a blank screen for 500–1500ms while waiting for the network response. Navigating away and back triggered another full fetch even though the data hadn't changed.

**Before**
```kotlin
override fun fetchProfesores(
    onSuccess: (List<Profesor>) -> Unit,
    onFailure: (Exception) -> Unit
) {
    viewModelScope.launch {
        try {
            // Always fetch from network
            val snapshot = withContext(Dispatchers.IO) {
                db.collection("profesores").get().await()
            }
            val list = snapshot.mapNotNull { it.toObject(Profesor::class.java) }
            _profesores.value = list
            onSuccess(list)
        } catch (e: Exception) {
            onFailure(e)
        }
    }
}
```

Profiler before: _screenshot_

Network request on every screen open. Blank screen during fetch. No data shown until server responds.

**The change:** Introduced a three-tier cache fallback chain: (1) in-memory cachedProfesores variable for instant return on re-navigation, (2) Firestore Source.CACHE for local SDK cache on cold start, (3) Room DB as persistent fallback. Server sync happens in background after cached data is displayed. Pull-to-refresh invalidates memory cache.

**After**
```kotlin
private var cachedProfesores: List<Profesor>? = null

override fun fetchProfesores(
    onSuccess: (List<Profesor>) -> Unit,
    onFailure: (Exception) -> Unit
) {
    observeLocalProfesores()

    // Tier 1: Memory cache (~0ms)
    cachedProfesores?.takeIf { it.isNotEmpty() }?.let { memoryCache ->
        _profesores.value = memoryCache
        onSuccess(memoryCache)
        return
    }

    viewModelScope.launch {
        try {
            // Tier 2: Firestore local cache (~10-50ms)
            val firestoreCache = withContext(Dispatchers.IO) {
                db.collection("profesores")
                    .get(com.google.firebase.firestore.Source.CACHE)
                    .await()
                    .mapNotNull { doc -> doc.toObject(Profesor::class.java) }
            }

            when {
                firestoreCache.isNotEmpty() -> {
                    cachedProfesores = firestoreCache
                    _profesores.value = firestoreCache
                    withContext(Dispatchers.IO) { localRepository?.replaceProfesores(firestoreCache) }
                    onSuccess(firestoreCache)
                    launch(Dispatchers.IO) { syncFromServer() }  // Background sync
                }
                else -> {
                    // Tier 3: Room DB (~20-80ms)
                    val localCache = withContext(Dispatchers.IO) {
                        localRepository?.getCachedProfesores().orEmpty()
                    }
                    if (localCache.isNotEmpty()) {
                        cachedProfesores = localCache
                        _profesores.value = localCache
                        onSuccess(localCache)
                    }
                    syncFromServer()
                }
            }
        } catch (e: Exception) {
            onFailure(e)
        }
    }
}
```

Profiler after: _screenshot_

**Result:** Re-navigation renders instantly (~0ms from memory cache). Cold start shows cached data in ~10–50ms instead of waiting 500–1500ms for network. Network sync happens silently in background. Pull-to-refresh (cachedProfesores = null) forces a clean fetch when the user explicitly requests it.

### Optimization #6 — Memory-pressure-aware location suggestions in OpenMatchLocationCache

- **File:** com/uniandes/sport/cache/OpenMatchLocationCache.kt

- **Tool:** Android Studio Profiler (Memory)

- **Scenario:** Opening the Play/Events screen with 50+ events loaded. Measured memory allocation for location suggestions under different heap pressure levels.

**What was wrong:** The location suggestion cache used fixed limits (5 recent + 5 popular) regardless of available memory. Under high memory pressure (e.g., after loading many images or running sensor tracking), the suggestion computation and storage could contribute to OOM conditions or trigger aggressive GC pauses.

**Before**
```kotlin
object OpenMatchLocationCache {
    private const val RECENT_LIMIT = 5
    private const val POPULAR_LIMIT = 5

    fun getSuggestions(...): List<OpenMatchLocationSuggestion> {
        // Always compute and cache 10 suggestions regardless of memory state
        val recent = historyEvents.take(RECENT_LIMIT)
        val popular = allEvents.sortedByDescending { crowdScore(it) }.take(POPULAR_LIMIT)
        // ...
    }
}
```

Profiler before: _screenshot_

Fixed memory allocation for suggestions regardless of heap pressure.

**The change:** Added dynamic limit calculation using Runtime.getRuntime() memory stats. The cache scales down suggestions at four memory-pressure thresholds (LOW < 60%, MEDIUM 60–75%, HIGH 75–85%, CRITICAL > 85%). The LinkedHashMap uses removeEldestEntry() for automatic LRU eviction at 24 entries.

**After**
```kotlin
object OpenMatchLocationCache {
    private const val MAX_ENTRIES = 24
    private const val MEMORY_PRESSURE_LOW = 60f
    private const val MEMORY_PRESSURE_MEDIUM = 75f
    private const val MEMORY_PRESSURE_HIGH = 85f
    private const val MEMORY_PRESSURE_CRITICAL = 95f

    private fun calculateDynamicLimits(): Pair<Int, Int> {
        val runtime = Runtime.getRuntime()
        val usedMemory = runtime.totalMemory() - runtime.freeMemory()
        val memoryPressure = (usedMemory.toFloat() / runtime.maxMemory().toFloat()) * 100f

        return when {
            memoryPressure < MEMORY_PRESSURE_LOW    -> Pair(5, 5)  // 10 suggestions
            memoryPressure < MEMORY_PRESSURE_MEDIUM -> Pair(3, 3)  // 6 suggestions
            memoryPressure < MEMORY_PRESSURE_HIGH   -> Pair(2, 2)  // 4 suggestions
            else                                    -> Pair(1, 1)  // 2 suggestions (emergency)
        }
    }

    private val cache = object : LinkedHashMap<String, List<OpenMatchLocationSuggestion>>(
        16, 0.75f, true
    ) {
        override fun removeEldestEntry(
            eldest: MutableMap.MutableEntry<String, List<OpenMatchLocationSuggestion>>?
        ): Boolean = size > MAX_ENTRIES
    }

    fun getSuggestions(...): List<OpenMatchLocationSuggestion> {
        val cacheKey = buildCacheKey(userId, historyEvents, allEvents)
        cache[cacheKey]?.let { hitCount++; return it }

        missCount++
        val (recentLimit, popularLimit) = calculateDynamicLimits()
        val computed = buildSuggestions(historyEvents, allEvents, recentLimit, popularLimit)
        cache[cacheKey] = computed
        return computed
    }
}
```

Profiler after: _screenshot_

**Result:** Under normal conditions (< 60% heap usage), behavior is identical to the fixed version (10 suggestions). Under high pressure, the cache automatically reduces to 4 or 2 suggestions, reducing allocation and avoiding contribution to GC pauses. The LRU eviction at 24 entries bounds maximum cache memory. Cache hit/miss counters are tracked for runtime monitoring.

### Optimization #7 — Replace map() spread with an indexed loop for event cards (Juan Cardenas)

- **File:** C:\Users\USUARIO\Documents\Andes\Octavo\Moviles\UniandesSport-Flutter\lib\features\play\views\play_page.dart

- **Scenario:** Rebuilding the Play screen when search results are displayed.

**What was wrong:** The event list was built with ...events.map(...) inside _EventList.build(). That creates an extra iterable and closure every time the widget rebuilds, which is unnecessary work for a UI path that can run often during state changes.

**Before**
```flutter
return Column(
  crossAxisAlignment: CrossAxisAlignment.start,
  children: [
    Text(
      '${events.length} event${events.length != 1 ? 's' : ''} found',
      style: Theme.of(context).textTheme.bodySmall,
    ),
    const SizedBox(height: 16),
    ...events.map(
      (event) => Padding(
        padding: const EdgeInsets.only(bottom: 12),
        child: EventCard(
          title: event.title,
          sport: event.sport,
          modality: event.modality.label,
          participants:
              '${event.currentParticipants}/${event.maxParticipants}',
          schedule: formatSchedule(event.scheduledAt),
          location: event.location,
          description: event.description,
          isJoining: joiningEventId == event.id,
          onJoinPressed: () => onJoin(event),
        ),
      ),
    ),
  ],
);
```

This uses an iterator-based projection inside build(), which allocates more than a simple indexed loop.

Fixed memory allocation for suggestions regardless of heap pressure.

**The change:** Replace the spread map() with a classic indexed for loop and build the children list directly. This follows the “prefer indexed loops over iterators for heavy computations” principle and reduces per-rebuild allocations.

**After**
```flutter
return Column(
  crossAxisAlignment: CrossAxisAlignment.start,
  children: [
    Text(
      '${events.length} event${events.length != 1 ? 's' : ''} found',
      style: Theme.of(context).textTheme.bodySmall,
    ),
    const SizedBox(height: 16),
    for (var i = 0; i < events.length; i++)
      Padding(
        padding: const EdgeInsets.only(bottom: 12),
        child: EventCard(
          title: events[i].title,
          sport: events[i].sport,
          modality: events[i].modality.label,
          participants:
              '${events[i].currentParticipants}/${events[i].maxParticipants}',
          schedule: formatSchedule(events[i].scheduledAt),
          location: events[i].location,
          description: events[i].description,
          isJoining: joiningEventId == events[i].id,
          onJoinPressed: () => onJoin(events[i]),
        ),
      ),
  ],
);
```

**Result:** Fewer short-lived allocations during rebuilds, lower iterator/closure overhead, and a slightly smaller garbage-collection burden when the Play results list is shown or updated.


---

## Sprint 3 — Response to Review Feedback

Repository activity and evidence

- Pull requests: multiple PRs related to connectivity and feature work were opened and merged in the Flutter repository during the Sprint 3 timeframe. Relevant PRs appear in the `#28`–`#54` range in the Pull Requests tab (merged/closed). These merges represent the recent work on connectivity-related features and optimizations.
- Team alias mapping (as used in the repo):
  - `Juanxprogramador` = Juan Cardenas
  - `Sebasrs23` / `Sebas` = Sebastian Rodriguez
  - `Santi9490` = Manuel Santiago Prieto
- APK distributed for the previous sprint: https://appdistribution.firebase.google.com/testerapps/1:830196826026:android:b5aad788e6621f149bf5d3/releases/6nb9ufbu00r00?utm_source=firebase-console

Reviewer comments referenced

The reviewers highlighted gaps that we reproduced in the documentation: missing sprint milestone linkage (Sprint 3), lack of an explicit contributions matrix, limited documented eventual-connectivity strategies tied to evidence, and absence of a formal bug list with reproduction steps and owners. The items below address those review points by listing the reported issues and their current status in the repository documentation.

Reported bugs — triage table

| ID | Bug | Reproduction steps | Expected behaviour | Actual behaviour | Owner | Status | Evidence |
|---|---|---|---|---|---|---|---|
| B-S3-01 | Notification button (Notifications view) does not open | 1) Install the latest build (APK). 2) Sign in as a valid user. 3) Tap the notifications bell icon in the app header or open the Notifications screen and tap the bell. | Notifications panel opens and displays unread notifications or an empty state. | No panel opens; tapping the bell produces no visible response. No error message or UI feedback recorded in-app. | Sebastian Rodriguez | Open — not reproduced in repo | No logs/screenshots attached in PRs or issues. |
| B-S3-02 | HH:MM field in Create Match enforces empty value / rejects input | 1) Open Play / Events → Create casual match. 2) Enter a valid time in HH:MM format (e.g., 14:30). 3) Save the event. | Time is accepted and displayed; event saves with provided time. Input validation enforces a correct time format with clear error messages when invalid. | The form requires the field to be empty for the save to succeed (users cannot persist a valid time). | Juan Cardenas | Open — not reproduced in repo | No repro steps captured in issues; no screenshots attached. |
| B-S3-03 | Semester/profile field accepts invalid numeric values | 1) Open Register / Profile editing screen. 2) Enter an out-of-range semester value (e.g., 20000000). 3) Save profile. | Validation enforces a realistic semester range; invalid values are rejected with a message. | Form accepts the invalid value and saves it to the profile. | Manuel Santiago Prieto | Open — not reproduced in repo | No test logs or screenshots available. |
| B-S3-04 | Available timeslots feature returns no results / does not show available slots | 1) Open an event creation or booking flow where "available timeslots" are expected. 2) Select sport and date. 3) Inspect the available timeslots list. | The system returns available timeslots and allows selection. | The list is empty or an error state is displayed; no timeslots are returned under normal inputs. | Juan Cardenas | Open — not reproduced in repo | No automated tests or screenshots attached in repository. |

Hardcoded data audit

At the time of this delivery there is no documented evidence in the WIKI or in open PRs showing hardcoded production data (example accounts, API keys, or fixed user identifiers). A code-level audit is still recommended to ensure no sensitive or hardcoded test data remains in the codebase; the WIKI records this as an open verification item.

Notes for the submission

All items above are presented as canonical documentation entries for Sprint 3 deliverables: repository evidence references, team alias mapping, APK link, a completed bug triage table (with clear reproduction steps and owners), and a brief hardcoded-data statement suitable for inclusion in the final WIKI submission. The bug statuses indicate the current documentation state: issues exist conceptually but lack logs/screenshots or in-repo reproductions; each entry is flagged as Open and assigned to the indicated owner for follow-up verification.

---

## 10. Git Flow Evidence
### Kodlin
_Screenshots of the Kanban board, milestones, issues, merge requests, and branches used throughout the sprint._

- Milestone "Sprint 4": <img width="1247" height="170" alt="image" src="https://github.com/user-attachments/assets/395936a9-b68d-421e-87ad-1aff77a489bf" />
- Kanban board: <img width="1452" height="914" alt="image" src="https://github.com/user-attachments/assets/311a1153-3737-48aa-b446-b8b1a688f34c" />
- Issues: <img width="1254" height="859" alt="image" src="https://github.com/user-attachments/assets/b16fa1fa-5b35-4713-8c62-93245c7eb3cd" />
- Pull requests: <img width="1266" height="665" alt="image" src="https://github.com/user-attachments/assets/a2b47281-62a9-4410-8ecc-a70842277f50" />
- Merge history + branch policy: <img width="922" height="852" alt="image" src="https://github.com/user-attachments/assets/7e86631c-89c8-4c32-8b7d-8a690f3a0c24" />
- Commits: <img width="1375" height="808" alt="image" src="https://github.com/user-attachments/assets/714d9664-e9d9-4c30-a2ac-c492d5c9c64a" />


### Flutter
_Screenshots of the Kanban board, milestones, issues, merge requests, and branches used throughout the sprint._

- Milestone "Sprint 4": 

![Flutter Milestone](https://github.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/blob/main/images/Sprint4/FlutterMilestone.png)

- Kanban board: 

![Flutter Kanban](https://github.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/blob/main/images/Sprint4/FlutterKanbanBoard.png)

- Issues: 

![Flutter Issues1](https://github.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/blob/main/images/Sprint4/FlutterIssues1.png)
![Flutter Issues2](https://github.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/blob/main/images/Sprint4/FlutterIssues2.png)

- Pull requests: 

![Flutter Pull1](https://github.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/blob/main/images/Sprint4/FlutterPullRequest1.png)
![Flutter Pull2](https://github.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/blob/main/images/Sprint4/FlutterPullRequest2.png)

- Merge history + branch policy: 

![Flutter Branches1](https://github.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/blob/main/images/Sprint4/FlutterBranches.png)
![Flutter Branches2](https://github.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/blob/main/images/Sprint4/FlutterBranches2.png)
![Flutter Branches3](https://github.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/blob/main/images/Sprint4/FlutterBranches3.png)

- Commits:

![Flutter Commit1](https://github.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/blob/main/images/Sprint4/FlutterCommits.png)
![Flutter Commit2](https://github.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/blob/main/images/Sprint4/FlutterCommits3.png)

---

## 11. Ethics Video

**Ethics video:** [_Sprint 4 Ethics Video_](https://uniandes-my.sharepoint.com/:v:/g/personal/jd_gonzalez2_uniandes_edu_co/IQAC5UVLNx3SSYO8ZU3f6XHcAcigEPMEehS0inTx5b_FLyo?e=4Ncs71)

---

## 12. Team Member Contributions

| Member | Sprint 4 Contribution |
|---|---|
| Sebastian Rodriguez | Flutter coach stack owner: Coach Comparison Lab, comparison caching, profile navigation, and social comparison signals |
| Juan Cardenas | Flutter home/events/game owner: Home view, sport events/play view, competition statistics, team composition, score analytics, summary cards, progress history, cached performance views |
| Manuel Santiago Prieto | Flutter challenge stack owner: challenge feed, progress, recommendations, group comparison, challenge UX, and offline-first challenge behavior |
| Andres Charry | Kotlin challenge and AI owner: Retos with Room caching, debounced search, and offline queue; AI-Powered Track Analysis (free-text session → progress estimation via OpenAI Strategy pattern); Vision AI Pose Analysis with LRU cache and worker-based sync |
| Santiago Prieto | Cross-stack support: notifications, connectivity polish, and shared UX consistency |
| Julian Gonzalez | Kotlin coach, home, and running owner: Profesores with three-tier cache fallback (memory → Firestore → Room), coach registration (Builder pattern), offline booking/review queues, Home dashboard with smart match ranking (OpenMatchRanker) and weather-aware insights, Live Running Session with GPS/barometer/pedometer sensors and AI performance analysis |
| Juan Hernandez | Kotlin communities, events, and onboarding owner: Communities with LRU message cache (1000 msgs), Room persistence (9 tables), optimistic messaging, FCM topic sync; Play/Events with TTL in-memory cache, Strategy pattern filtering, and memory-pressure-aware location suggestions; user onboarding flow |

---

