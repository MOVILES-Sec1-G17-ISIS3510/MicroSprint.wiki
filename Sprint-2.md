# Sprint 2 - App Implementation

**Course:** ISIS-3510: Construccion de Aplicaciones Moviles  
**Team Number:** 17  
**Team Members:** Andres Charry, Sebastian Rodriguez, Juan Cardenas, Santiago Prieto, Julian Gonzalez, Juan Hernandez  
**Repository Flutter:** https://github.com/MOVILES-Sec1-G17-ISIS3510/UniandesSport-Flutter.git

**Repository Kotlin:** https://github.com/MOVILES-Sec1-G17-ISIS3510/uniandesSports-Kotlin

**Kanban:** https://github.com/orgs/MOVILES-Sec1-G17-ISIS3510/projects/4/views/1

**Deadline:** March 14th, 2025

---

# 1. Business Questions (BQs)

> All implemented BQs are drawn from the full list defined in the Sprint 1 deliverable. Each BQ is implemented in the analytics system as part of the pipeline described in Section 2.

| ID  | Business Question                                                                                                         | Type   | Rationale                                                                                                                                                                                                                                                                              |
| :-- | :------------------------------------------------------------------------------------------------------------------------ | :----- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| BQ1 | What is the daily count of unique users interacting with each specific sport category (Soccer, Running, etc.)?            | Type 1 | This is a core telemetry question that monitors the health and reach of the platform across disciplines. It detects low-traffic categories that may require UI/UX or marketing adjustments and ensures server resources are allocated efficiently to the most demanded sports modules. |
| BQ2 | What is the daily count of successful event registrations across all sport categories?                                    | Type 1 | Monitors the total success signals from the enrollment flow. A sudden drop in registrations serves as an immediate alert of backend failures or UX friction in the registration process.                                                                                               |
| BQ3 | What is the most frequently scheduled sport by the user in their training and coaching history?                           | Type 2 | Identifies each student's primary discipline from historical activity logs. Allows the system to prioritize sport-specific content in the home feed, reducing visual noise and increasing engagement probability.                                                                      |
| BQ4 | What is the conversion percentage of automated notifications into effective tournament registrations?                     | Type 2 | Measures the success rate of the recommendation engine. Helps determine the overall impact of automated nudges on user commitment and enables optimization of notification triggers.                                                                                                   |
| BQ5 | How much time has elapsed since the last coaching or tutoring session for users with an upcoming tournament or challenge? | Type 2 | Identifies readiness gaps before competitions. Allows the platform to proactively suggest coaching services, improving competitive performance and coaching resource utilization.                                                                                                      |
| BQ6 | What is the available capacity of upcoming tournaments within the sport categories the user interacts with most? - What is the available capacity of upcoming tournaments within the user's main sports?| Type 2 | Cross-references user interest with real-time event availability to prevent exclusion due to full occupancy. Triggers urgency-based notifications only for users with demonstrated intent.                                                                                             |

> **Note:** No feedback was received from Sprint 1 that required changes to the BQ list. The questions above are implemented as-is from the Sprint 1 deliverable.

---

# 2. Analytics Pipeline

## Diagram

<p align="center">
  <img width="600" alt="Analytics pipeline" src="https://raw.githubusercontent.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/main/images/datapipeline.drawio.png" />
</p>

## Pipeline Description

The pipeline implemented in Sprint 2 is oriented toward real-time personalization using Firebase, rather than a batch BI export. It operates across three zones:

**Zone 1 - Client Side (Flutter App)**  
The app captures relevant user interactions across the Play and Home flows - sport searches, event creation, registration, and cancellation - and executes operations against Firestore and Cloud Functions via HTTPS.

**Zone 2 - Firebase Backend (Firestore + Cloud Functions)**  
Firestore stores user profiles and sport events. Cloud Functions apply personalization business rules that update each user's `inferredPreferences` map by sport:

- Event creation -> increases affinity for the creator's sport
- Registration -> increases affinity for the registered event's sport
- Cancellation -> decreases affinity for the cancelled event's sport
- Sport search -> registers an additional affinity signal
- Inactivity -> applies a periodic penalty to decay stale preferences
- Past events -> deactivated automatically by a scheduled function

These rules feed the personalization engine without relying on external batch processing.

**Zone 3 - In-App Consumption (Home Recommendations)**  
The Home screen queries the user's `inferredPreferences` and prioritizes active events by highest sport affinity, excluding events the user created or already joined. A diversity tactic is applied to ensure variety across sport categories. Recommendations refresh on each screen load and support direct registration from the card.

> **Clarification:** A full export to BigQuery and Looker dashboards for BI consumption is not evidenced in this repository for Sprint 2. The pipeline currently runs end-to-end within the Firebase ecosystem.

---

# 3. Architectural Design (AD)

> All diagrams must be accompanied by a rationale. A diagram without rationale is not valid per course guidelines.

## General Architecture Pattern

<p align="center">
  <img width="700" alt="General Architecture Diagram" src="https://github.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/blob/main/images/general_architecture.svg" />
</p>

**Rationale:**  
The solution follows a client-managed-backend architecture built on Firebase:

- Flutter as the cross-platform mobile client (iOS and Android)
- Firebase Authentication for session management and access control
- Cloud Firestore for persistent storage of user profiles, sport events, and inferred preferences
- Cloud Functions for personalization business rules and scheduled maintenance tasks (past event deactivation, inactivity penalties)

This architecture eliminates the need to manage custom servers, scales automatically under event load (relevant to QS-12), and centralizes personalization logic in the backend without requiring a dedicated ML infrastructure.

## Flutter Design Patterns

### Feature Architecture - Sport Events (Play View)

<p align="center">
  <img width="700" alt="Play View Architecture" src="https://github.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/blob/main/images/play_view_architecture.svg" />
</p>

**Design Patterns and Tactics Applied:**

- **Repository Pattern:** All Firestore interactions and Cloud Function calls within the events domain are encapsulated in `EventsRepository`. Presentation layers never reference Firestore directly; they request data and trigger operations exclusively through the repository interface.
- **Presentation State in UI:** The Play screen manages filter state, search state, and registration results using `StatefulWidget` and `Future`-based rendering.
- **Transactional Integrity:** User registration for an event uses a Firestore transaction that validates event existence, checks duplicate registration, and verifies available capacity before confirming.
- **Separation of Concerns:** UI components, domain models (`SportEvent`, participant maps), data access (`EventsRepository`), and personalization rules (Cloud Functions) are maintained as independent layers with clearly defined interfaces.

### Feature Architecture - User Authentication

<p align="center">
  <img width="700" alt="Authentication Architecture" src="https://github.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/blob/main/images/auth_architecture.svg" />
</p>

**Design Patterns and Tactics Applied:**

- **Repository Pattern:** `AuthRepository` encapsulates all Firebase Authentication calls and Firestore profile operations, translating Firebase-specific exceptions into domain-level errors.
- **Controller + Provider:** `AuthController` manages loading state, error messages, and login/register operations. `ChangeNotifier` with Provider propagates state changes reactively.
- **Reactive Session Gate:** `AuthGate` listens to Firebase `authStateChanges` and automatically navigates users based on authenticated/unauthenticated state.
- **Profile Bootstrap on Registration:** On successful registration, `AuthRepository` creates a Firestore user document containing role, semester, academic program, primary sport, and an initialized `inferredPreferences` map.

> **Note:** The current Flutter implementation supports email/password authentication. A Google Sign-In flow is not evidenced in this repository for Sprint 2.

### Feature Architecture - Smart Features (Personalized Event Recommendations)

<p align="center">
  <img width="700" alt="Smart Features Architecture" src="https://github.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/blob/main/images/smart_features_architecture.svg" />
</p>

**Design Patterns and Tactics Applied:**

- **Rule-Based Personalization:** Cloud Functions implement explicit scoring rules that adjust each user's `inferredPreferences` map based on behavioral signals (creation, registration, cancellation, search, inactivity).
- **Scoring-Driven Ranking:** The Home recommendation query retrieves top sport preferences by score, then fetches active events in those categories ordered by score and recency.
- **Diversity Tactic:** Final recommendation selection enforces variety across sport categories.
- **Exclusion Filters:** Events created by the user or already joined are excluded from recommendations at query time.

### Feature Architecture - Home View

<p align="center">
  <img width="700" alt="Home Architecture" src="https://github.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/blob/main/images/home_view_architecture.svg" />
</p>

**Design Patterns and Tactics Applied:**

- **Reactive UI with Async Data:** Recommended events are loaded asynchronously and rendered reactively with `FutureBuilder`.
- **Card-Based Composition:** Home content is organized as independent widget sections.
- **Personalization-Driven Content:** Recommended events are generated from each user's `inferredPreferences` profile.

> **Note:** The Quick Activity section in the current Flutter implementation is rendered with static interface content. Live integration with GPS/time sensors is not evidenced in this repository for Sprint 2 and is scoped for a future iteration.

## Kotlin design patterns

### Cross-Cutting Kotlin Patterns

The Kotlin app uses MVVM with reactive state and interface-based ViewModel contracts across tabs.

```mermaid
flowchart LR
  UI[Compose Screen]
  VMIF[ViewModel Interface]
  VMFB[Firestore ViewModel]
  VMDummy[Dummy ViewModel]
  Data[Firebase and/or Room]

  UI --> VMIF
  VMIF --> VMFB
  VMIF --> VMDummy
  VMFB --> Data
```

### Play Feature (Kotlin) - Implemented Architecture

**What it solves:** defines a reactive and performant flow for listing, filtering, joining, and creating sport events in the Play tab.

**Rationale:** the current Kotlin implementation combines maintainability and runtime efficiency: screens consume reactive state from a ViewModel contract, filtering logic is encapsulated as strategies, event creation is centralized through a factory, UI formatting is adapted from domain models, and reads are optimized through cache with TTL.

```mermaid
flowchart LR
  UI[PlayScreen] --> VMIF[PlayViewModelInterface]
  VMIF --> VM[FirestorePlayViewModel]
  VM --> Cache[EventCacheRepository]
  Cache --> FS[Firestore events]
  VM --> Strat[EventFilterStrategy]
  VM --> Factory[EventFactory]
  UI --> Adapter[EventUIAdapter]
```

**Design patterns and tactics implemented in Play (Kotlin):**

- **MVVM + Observer:** `PlayScreen` consumes `events`, `isLoading`, and `selectedSport` via `collectAsState` from `PlayViewModelInterface`.
- **Strategy Pattern:** filter behavior is selected dynamically with `AllActiveEventsStrategy` and `SportFilterStrategy` via `EventFilterStrategy`.
- **Factory Method:** event creation is centralized in `EventFactory.createEvent(...)`, ensuring consistent defaults (timestamps, status, creator as first participant).
- **Adapter (and UI formatting layer):** `EventUIAdapter` transforms raw `Event` data into UI-ready values (`formattedDate`, participants fraction, `isFull`).
- **Cache Proxy / Repository with TTL:** `EventCacheRepository` avoids redundant Firestore reads and supports invalidation after writes.
- **Transactional Integrity:** `joinEvent(...)` uses Firestore `runTransaction` to validate capacity and prevent duplicate participants.

Used in screens:

- `PlayScreen`

### 1. MVVM + Observer (StateFlow)

**What it solves:** separates UI rendering from business logic and keeps screens reactive through `collectAsState`.

**Rationale:** this pattern improves maintainability and testability by isolating presentation logic in ViewModels and keeping Compose screens focused on rendering. It also reduces UI inconsistency because StateFlow propagates a single source of truth.

```mermaid
flowchart LR
  Screen[Compose Screen] --> VMInterface[ViewModel Interface]
  VMInterface --> VMImpl[Firestore or Dummy ViewModel]
  VMImpl --> State[StateFlow]
  State --> Screen
```

Used in screens:

- `CommunitiesMainScreen`
- `CommunityDetailModal`
- `RetosScreen`
- `ProfesoresScreen`

### 2. Strategy via Interface Contract (Dependency Inversion)

**What it solves:** screens depend on abstractions, not concrete data providers, enabling test/demo swaps (`Firestore` vs `Dummy`).

**Rationale:** depending on interfaces lowers coupling and enables replacement of implementations without changing screen code. This supports faster testing, easier prototyping, and cleaner long-term evolution of data access logic.

```mermaid
flowchart TB
  UI[Screen] --> IF[ViewModel Interface]
  IF --> FB[Firestore Implementation]
  IF --> DM[Dummy Implementation]
```

Used in screens:

- `CommunitiesMainScreen`
- `CommunityDetailModal`
- `RetosScreen`
- `ProfesoresScreen`

### 3. DAO + Cache-First (Room)

**What it solves:** fast first paint from local cache and background sync from Firestore for Social data.

**Rationale:** local-first reads improve perceived performance and user experience under unstable networks, while background synchronization preserves data freshness. Separating persistence in DAO keeps SQL concerns outside UI and domain flows.

```mermaid
sequenceDiagram
  participant UI as Community Screens
  participant VM as FirestoreCommunitiesViewModel
  participant DAO as CommunitiesCacheDao
  participant FS as Firestore

  UI->>VM: load data
  VM->>DAO: read cache
  DAO-->>VM: cached data
  VM-->>UI: render fast
  VM->>FS: fetch fresh
  VM->>DAO: update cache
  VM-->>UI: refresh state
```

Used in screens:

- `CommunitiesMainScreen`
- `CommunityDetailModal`

### 4. Strategy Pattern (Retos)

**What it solves:** encapsulates progress calculation logic so it can change without touching card UI.

**Rationale:** encapsulating calculation rules in a strategy class avoids duplicating progress logic in UI components and allows future extension (different progress formulas per challenge type) with minimal impact.

```mermaid
flowchart LR
  Card[ChallengeCard] --> Strategy[ProgressStrategy]
  Strategy --> Default[DefaultProgressStrategy]
```

Used in screens:

- `RetosScreen`

### 5. Factory Method (Retos)

**What it solves:** centralizes challenge creation rules for different challenge types.

**Rationale:** challenge construction logic is concentrated in creator classes, which improves consistency and prevents invalid object initialization across the app. It also simplifies adding new challenge variants.

```mermaid
flowchart LR
  Creator[RetoCreator] --> Individual[IndividualRetoCreator]
  Creator --> Team[TeamRetoCreator]
  Individual --> Reto[Reto]
  Team --> Reto
```

Used in screens:

- `RetosScreen`

### 6. Builder Pattern (Profes)

**What it solves:** creates complex `Profesor` objects step-by-step and enforces required fields/rules before submit.

**Rationale:** a builder makes multi-field object creation explicit and safer by validating required inputs before object creation. This reduces errors in form flows and preserves domain invariants for new coach profiles.

```mermaid
flowchart LR
  Screen[ProfesoresScreen] --> Builder[ProfesorBuilder]
  Builder --> Coach[Profesor]
  Coach --> VM[ProfesoresViewModel]
```

Used in screens:

- `ProfesoresScreen`

---

# 4. List of Implemented Features (IF)

> This list reflects the features observable in the current repository. Status annotations clarify what is fully implemented vs. scoped for a future sprint.

### Authentication

**Feature: Firebase Authentication - Email/Password + Profile Creation**

Users can register and sign in using email and password via Firebase Authentication. On registration, a Firestore user document is created containing role, semester, academic program, primary sport, and an initialized `inferredPreferences` map. All protected features sit behind a reactive `AuthGate` that redirects unauthenticated users to the login screen automatically.

### External Services

**Feature: Sport Events - Play View (Firestore Integration)**

The Play screen fetches active sport events from Firestore and allows users to filter by sport and modality. From the results list, users can:

- Join an event (Firestore transaction validates capacity and duplicate registration)
- Create a casual event (form writes to `sport_events`)
- Receive explicit feedback in the UI for registration and creation results

### Smart Feature

**Feature: Recommended Events - Home View (Preference-Based Personalization)**

The Home screen recommended events section queries `inferredPreferences` and surfaces active events ranked by sport affinity. Events created by the user or already joined are excluded. A diversity tactic ensures variety across categories. Recommendations refresh on each screen load and support direct registration from the card.

### Rule-Based Personalization Backend

**Feature: Cloud Functions for Preference Inference and Maintenance**

Implemented Cloud Functions include:

- `onEventCreated`
- `onUserRegistered` / `onUserCancelled`
- `onSportSearched`
- `decayInactivePreferences` (scheduled)
- `deactivatePastEvents` (scheduled)

### Context-Aware (Baseline Implemented - Full Integration Pending)

**Feature: Quick Activity Section - Home View**

A Quick Activity section exists in Home with contextual messaging. The current implementation uses static interface content. Integration with live device sensors (GPS location, time-of-day) is scoped for the next iteration.

### Sensors (Scoped for Next Iteration)

**Feature: NFC-Based Match Check-In**

NFC-based attendance registration is not evidenced in the current Flutter repository for Sprint 2 and is scoped for a future sprint or the parallel Kotlin implementation.

### Social Module (Kotlin)

**Feature: Communities and Clans - Discovery, Membership, and Moderation**

The Kotlin app implements a full Communities flow in `CommunitiesMainScreen` and `CommunityDetailModal`, backed by Firestore and Room cache. Users can search/filter communities, create new communities, and join existing ones. The owner is created as admin, and member/channel counters are updated with transactional consistency.

Implemented capabilities include:

- Community creation with default `general` channel
- Join community with member count update in transaction
- Admin member removal with transactional member count decrement
- Feed announcements and comments inside each community
- Room cache for communities and recent channel messages (fast fallback render)

### Social Communication (Kotlin)

**Feature: Community Channels - Chat, Reactions, and Message History**

Inside each community, users can create channels, send messages, react with emoji, and load older messages. Reactions are persisted per user in Firestore and toggled/replaced transactionally to avoid inconsistent counts.

Implemented capabilities include:

- Channel creation with transactional `channelCount` update
- Real-time message load for selected channel
- Pagination for older messages (`loadOlderChannelMessages`)
- Emoji reactions per user with safe increment/decrement logic

### Retos Module (Kotlin)

**Feature: Challenges - Real-Time Feed, Creation, and Participation**

The Kotlin Retos tab reads from Firestore `challenges` with snapshot listeners, supports type/sport filtering, allows challenge creation, and supports joining challenges with participant/progress updates.

Implemented capabilities include:

- Real-time challenge synchronization from Firestore
- Challenge creation with authenticated `createdBy` and participant bootstrap
- Join challenge flow updating `participants`, `participantsCount`, and `progressByUser`
- Instrumented challenge actions for analytics logging

### Coaches Module (Kotlin)

**Feature: Coaches Marketplace, Reviews, and Class Booking**

The Kotlin Profesores flow allows students to browse/filter coaches, open detailed profiles, submit reviews, and initiate class booking requests. Users can also become coaches through a builder-based profile creation flow. Navigation includes class booking and coach dashboard views.

Implemented capabilities include:

- Coaches list with sport filtering
- Coach profile with reviews and rating updates
- Become-a-coach flow using `ProfesorBuilder`
- Class booking form and submission (`BookClassScreen`)
- Coach dashboard view (`CoachDashboardScreen`)

### Community Wall (Kotlin)

**Feature: Wall Feed with Text/Image Posts (Firestore + Firebase Storage)**

The Kotlin Wall screen supports publishing text and image posts. Image posts are captured from camera preview, uploaded to Firebase Storage, and then published to Firestore as tweet entries. The wall is loaded in descending timestamp order with live updates.

### Push Notifications Baseline (Kotlin)

**Feature: FCM Permission + Topic Subscription Bootstrap**

The Kotlin app requests Android notification runtime permission (API 33+) and subscribes the device to the `all` FCM topic when permission is granted. This provides the baseline notification plumbing for future targeted notification flows.

---
# 5. Ethics Video


**Video link:** [Sprint 2 Ethics Reflection – YouTube](https://youtu.be/SMr8N1QkERU)

---
# 6. Team Member Contributions

| Member              | Sprint 2 Contributions                                                                                              |
| ------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Andres Charry       | BQ definition and telemetry tracking strategy; general architecture documentation                                   |
| Sebastian Rodriguez | Analytics and personalization pipeline design; Play View architecture documentation                                 |
| Juan Cardenas       | Flutter implementation - Play View: event search, creation, and Firestore registration with transactional integrity |
| Santiago Prieto     | Flutter implementation - Home View: recommended events section, Quick Activity UI, and main navigation shell        |
| Julian Gonzalez     | Social/UX component support; technical wiki documentation and formatting                                            |
| Juan Hernandez      | User profile and role implementation; personalization logic support aligned with BQ3 and BQ6                        |
