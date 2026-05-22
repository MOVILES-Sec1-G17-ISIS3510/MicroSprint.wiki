# Sprint 4
 
**Course:** ISIS-3510: Construcción de Aplicaciones Móviles

**Team Number:** 17

**Team Members:** Andres Charry, Sebastian Rodriguez, Juan Cardenas, Manuel Santiago Prieto, Julian Gonzalez, Juan Hernandez

**Repository Flutter:** https://github.com/MOVILES-Sec1-G17-ISIS3510/UniandesSport-Flutter

**Repository Kotlin:** https://github.com/MOVILES-Sec1-G17-ISIS3510/uniandesSports-Kotlin

**Kanban:** https://github.com/orgs/MOVILES-Sec1-G17-ISIS3510/projects/4/views/1

**Milestone:** Sprint 4

**Ethics video:** _pendiente_

**Deadline:** May 23rd, 2026
 
## 1. Value Proposition
 
_Justify the value proposition based on implemented features, business questions, the proposed revenue model, and collected data._
 
_pendiente — 1-2 párrafos conectando: features que sustentan el valor · BQs que lo validan · modelo de ingresos · datos recolectados._
 
## 2. Delivered Functionalities
 
_List all features, differentiating Sprint 2, Sprint 3, and Sprint 4. Owner specified per feature._
 
### Sprint 4 — New Features
 
| # | Functionality | Strategy | Platform | Owner |
|---|---|---|---|---|
| S4-1 | Coach Comparison Lab — side-by-side comparison of 2-4 coaches with cached snapshots | Caching (TTL + LRU) | Flutter | Sebastian Rodriguez |
| S4-2 | Team Auto-Composer — balanced team composition via combinatorial scoring | Multi-threading (compute()) | Flutter | Juan Cardenas |
| S4-3 | Challenge Journal — offline-first challenge progress log | Local Storage | Flutter | Manuel |
| S4-4 | _Kotlin equivalent — caching_ | Caching | Kotlin | _pendiente_ |
| S4-5 | _Kotlin equivalent — multi-threading_ | Multi-threading | Kotlin | _pendiente_ |
| S4-6 | _Kotlin equivalent — local storage_ | Local Storage | Kotlin | _pendiente_ |
 
### Sprint 3 — Carried-over Features
 
| # | Functionality | Owner |
|---|---|---|
| 1 | Channel chat with offline support | Juan Hernandez |
| 2 | Automatic synchronization on reconnect | Juan Cardenas |
| 3 | Local persistence of community topic subscriptions for FCM | Sebastian Rodriguez |
| 4 | Step-based challenge progress | Juan Cardenas |
| 5 | Smart challenge recommendation engine | Sebastian Rodriguez |
| 6 | Offline-First Challenge Tracking Queue | Andres Charry |
| 7 | Challenge reviews with stars, comments, image, and voice input | Julian Gonzalez |
| 8 | Smart real-time challenge notification | Santiago Prieto |
| 9 | FCM token lifecycle sync to user profile | Sebastian Rodriguez |
| 10 | Asynchronous Vision AI Pose Analysis | Andres Charry |
| 11 | Pending reviews local queue with sync on reconnect | Juan Hernandez |
| 12 | Connectivity-aware UX in coaches/challenges | Santiago Prieto |
| 13 | Challenge Feed RAM/Disk Caching | Andres Charry |
 
### Sprint 2 — Carried-over Features
 
| # | Functionality | Owner |
|---|---|---|
| 1 | Firebase Authentication — Email/Password + Profile Creation | _pendiente_ |
| 2 | Sport Events — Play View (Firestore) | Juan Cardenas |
| 3 | Recommended Events — Home View | Santiago Prieto |
| 4 | Cloud Functions for Preference Inference | _pendiente_ |
| 5 | Communities / Channels / Challenges / Coaches / Wall (Kotlin) | _pendiente_ |
 
## 3. Business Questions (BQs)
 
_BQs differentiated by sprint. Type per Sprint 1 taxonomy._
 
### Sprint 4
 
| ID | Business Question | Type | Owner |
|---|---|---|---|
| BQ-S4-1 | What percentage of users who open a coach comparison tap "View Profile" or "Add Review", and which column position has the highest conversion rate? | _Type ?_ | Sebastian Rodriguez |
| BQ-S4-2 | What is the average balance score of auto-composed teams, and how does it compare to manual "first-come" composition from Sprint 2? | _Type ?_ | Juan Cardenas |
| BQ-S4-3 | What percentage of journal entries created offline sync successfully within X seconds after reconnection? | _Type ?_ | Manuel |
| BQ-S4-4 | _Kotlin BQ_ | _Type ?_ | _pendiente_ |
| BQ-S4-5 | _Kotlin BQ_ | _Type ?_ | _pendiente_ |
| BQ-S4-6 | _Kotlin BQ_ | _Type ?_ | _pendiente_ |
 
### Sprint 3 (reference)
 
_pendiente — 6 BQs de S3 con su tipo numérico._
 
### Sprint 2 (reference)
 
_pendiente — BQ1-BQ6 de S2 (Type 1 / Type 2)._
 
## 4. Eventual Connectivity Strategy
 
_Describe each scenario where the app must operate without internet or under intermittent connectivity, and how it behaves._
 
### 4.1 Identified Scenarios
 
| Scenario | Expected behavior | Strategy | Owner |
|---|---|---|---|
| Coach Comparison opened offline | Shows last cached snapshot with a "not up to date" banner | Cache-first / network-falling-back-to-cache | Sebastian Rodriguez |
| Team Auto-Composer offline | Runs composition over cached candidate snapshot; queues "auto-compose pending"; fires push on reconnect | Local queue + sync on reconnect | Juan Cardenas |
| Challenge Journal entry offline | Entry saved locally as "Pending sync"; replayed when network returns | Offline-first write + sync on reconnect | Manuel |
| _Kotlin scenarios_ | _pendiente_ | _pendiente_ | _pendiente_ |
 
### 4.2 Design Decisions
 
| Decision | Rationale |
|---|---|
| Cache-first for read-heavy comparison | Avoids empty screens and gives instant response; coach data tolerates being slightly stale |
| Local queue + sync on reconnect | Offline writes are stored immediately and replayed on reconnect, minimizing friction and data loss |
| _pendiente_ | _pendiente_ |
 
## 5. Local Storage Strategy
 
_Data persisted locally, mechanism used, and justification._
 
| Stored Data | Mechanism | Justification | Owner |
|---|---|---|---|
| Challenge journal entries (notes, %, date, optional photo) | SQLite / Drift (challenge_journal_entries) | Keeps progress usable offline and preserves pending entries until sync | Manuel |
| Candidate snapshots for auto-composer | SQLite | Allows composition to run offline without re-fetch | Juan Cardenas |
| _Kotlin persisted data_ | _pendiente_ | _pendiente_ | _pendiente_ |
 
## 6. Multi-threading / Concurrency Strategy
 
_Operations running off the main thread, mechanism used, and justification._
 
| Operation | Mechanism | Justification | Owner |
|---|---|---|---|
| Team balancing (~15,504 combinations × 5 scoring dimensions) | Flutter compute() → isolate (_balanceTeamsIsolate) | The combinatorial O(C(N,K)) algorithm would block the UI thread if synchronous; the isolate keeps it free and responsive | Juan Cardenas |
| _Kotlin heavy operation_ | Dispatchers.Default + withContext | _pendiente_ | _pendiente_ |
 
## 7. Caching Strategy
 
_Resources cached, location (memory/disk), and invalidation policy._
 
| Resource | Cache Type | Invalidation Policy | Justification | Owner |
|---|---|---|---|---|
| Coach comparison snapshots | Memory + Disk | TTL 30 min + LRU over last 5 comparisons; cache key = md5(sorted(coachIds)) | Coach data changes infrequently; instant response is critical for comparison UX | Sebastian Rodriguez |
| _Kotlin cached resource_ | _pendiente_ | _pendiente_ | _pendiente_ | _pendiente_ |

## 8. Implemented Views

<html>
<body>
<!--StartFragment--><html><head></head><body><h2>8. Implemented Views</h2>
View / Screen | Description | Main Features | Platform | Owner
-- | -- | -- | -- | --
Login View | User authentication and session start screen | Email/password login, Firebase Authentication, validation handling | Flutter / Kotlin | pendiente
Register View | User account creation screen | Profile creation, preference selection, Firebase integration | Flutter / Kotlin | pendiente
Home View | Main dashboard displaying personalized sports content | Recommended events, personalized feed, navigation shortcuts | Flutter | Santiago Prieto
Events View | Displays available sport events from Firestore | Event listing, filtering, participation flow | Flutter | Juan Cardenas
Communities View | Community discovery and interaction screen | Community browsing, subscriptions, offline persistence | Kotlin | pendiente
Channels Chat View | Real-time messaging interface | Offline chat support, synchronization on reconnect, FCM notifications | Flutter | Juan Hernandez
Coaches View | Coach exploration and profile visualization | Coach cards, ratings, recommendations | Flutter / Kotlin | pendiente
Coach Comparison Lab View | Side-by-side comparison interface for coaches | Cached comparison snapshots, profile access, review shortcuts | Flutter | Sebastian Rodriguez
Challenges Feed View | Displays active and recommended challenges | Smart recommendations, caching, offline queue support | Flutter | Sebastian Rodriguez / Andres Charry
Challenge Progress View | Tracks challenge completion step-by-step | Progress tracking, synchronization, connectivity-aware UX | Flutter | Juan Cardenas
Challenge Journal View | Offline-first personal journal for challenges | Local persistence, pending sync queue, optional media attachment | Flutter | Manuel
Team Auto-Composer View | Automatic balanced team creation interface | Team balancing algorithm, isolate processing, cached candidates | Flutter | Juan Cardenas
Reviews View | Allows users to submit and visualize challenge reviews | Star ratings, comments, image upload, voice input | Flutter | Julian Gonzalez
Notifications View | Displays smart challenge and app notifications | Real-time updates, reconnect-aware notifications | Flutter | Santiago Prieto
Connectivity Status Components | Connectivity-aware UI feedback across the app | Offline banners, retry actions, sync indicators | Flutter | Santiago Prieto
AI Pose Analysis View | Visual analysis for sports posture/challenges | Asynchronous Vision AI processing, result visualization | Flutter | Andres Charry

</body></html><!--EndFragment-->
</body>
</html>
 
## 9. Micro-optimization
 
_For each optimization: code and profiler results before, the implementation snippet, and profiler results after._
 
### Optimization #1 — _title_
 
**Profiling tool:** Flutter DevTools _version_ · Device: _device_
 
**Before**
- Metric: _baseline value_
- _screenshot_
```dart
// código antes
```
 
**Optimization**
```dart
// snippet del cambio
```
 
**After**
- Metric: _optimized value_
- _screenshot_
**Analysis:** _delta cuantitativo + por qué funcionó_
 
### Optimization #2 — _title_
 
_Before / Optimization / After / Analysis_
 
### Optimization #3 — _title_
 
_Before / Optimization / After / Analysis_
 
## 10. Git Flow Evidence
 
_Screenshots of the Kanban board, milestones, issues, merge requests, and branches used throughout the sprint._
 
- Milestone "Sprint 4": _screenshot_
- Kanban board: _screenshot_
- Issues: _screenshot_
- Pull requests: _screenshot_
- Merge history + branch policy: _screenshot_
- Commits: _screenshot_
## 11. Ethics Video
 
_pendiente_ — Sprint 4 Ethics Reflection
 
## 12. Team Member Contributions
 
| Member | Sprint 4 Contribution |
|---|---|
| Sebastian Rodriguez | Coach Comparison Lab (caching TTL+LRU) |
| Juan Cardenas | Team Auto-Composer (multi-threading isolate) |
| Manuel | Challenge Journal (local storage offline-first) |
| Andres Charry | _pendiente_ |
| Santiago Prieto | _pendiente_ |
| Julian Gonzalez | _pendiente_ |
| Juan Hernandez | _pendiente_ |