# Sprint 2 - App Implementation

**Course:** ISIS-3510: Construccion de Aplicaciones Moviles  
**Team Number:** 17  
**Team Members:** Andres Charry, Sebastian Rodriguez, Juan Cardenas, Santiago Prieto, Julian Gonzalez, Juan Hernandez  
**Repository Flutter:** https://github.com/MOVILES-Sec1-G17-ISIS3510/UniandesSport-Flutter.git 
**Repository Kodlin:** https://github.com/MOVILES-Sec1-G17-ISIS3510/UniadesSport-Kotlin.git 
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
| BQ6 | What is the available capacity of upcoming tournaments within the sport categories the user interacts with most?          | Type 2 | Cross-references user interest with real-time event availability to prevent exclusion due to full occupancy. Triggers urgency-based notifications only for users with demonstrated intent.                                                                                             |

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

## 3.1 General Architecture Diagram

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

---

## 3.2 Feature Architecture - Sport Events (Play View)

<p align="center">
  <img width="700" alt="Play View Architecture" src="https://github.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/blob/main/images/play_view_architecture.svg" />
</p>

**Design Patterns and Tactics Applied:**

- **Repository Pattern:** All Firestore interactions and Cloud Function calls within the events domain are encapsulated in `EventsRepository`. Presentation layers never reference Firestore directly; they request data and trigger operations exclusively through the repository interface.
- **Presentation State in UI:** The Play screen manages filter state, search state, and registration results using `StatefulWidget` and `Future`-based rendering.
- **Transactional Integrity:** User registration for an event uses a Firestore transaction that validates event existence, checks duplicate registration, and verifies available capacity before confirming.
- **Separation of Concerns:** UI components, domain models (`SportEvent`, participant maps), data access (`EventsRepository`), and personalization rules (Cloud Functions) are maintained as independent layers with clearly defined interfaces.

---

## 3.3 Feature Architecture - User Authentication

<p align="center">
  <img width="700" alt="Authentication Architecture" src="https://github.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/blob/main/images/auth_architecture.svg" />
</p>

**Design Patterns and Tactics Applied:**

- **Repository Pattern:** `AuthRepository` encapsulates all Firebase Authentication calls and Firestore profile operations, translating Firebase-specific exceptions into domain-level errors.
- **Controller + Provider:** `AuthController` manages loading state, error messages, and login/register operations. `ChangeNotifier` with Provider propagates state changes reactively.
- **Reactive Session Gate:** `AuthGate` listens to Firebase `authStateChanges` and automatically navigates users based on authenticated/unauthenticated state.
- **Profile Bootstrap on Registration:** On successful registration, `AuthRepository` creates a Firestore user document containing role, semester, academic program, primary sport, and an initialized `inferredPreferences` map.

> **Note:** The current Flutter implementation supports email/password authentication. A Google Sign-In flow is not evidenced in this repository for Sprint 2.

---

## 3.4 Feature Architecture - Smart Features (Personalized Event Recommendations)

<p align="center">
  <img width="700" alt="Smart Features Architecture" src="https://github.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/blob/main/images/smart_features_architecture.svg" />
</p>

**Design Patterns and Tactics Applied:**

- **Rule-Based Personalization:** Cloud Functions implement explicit scoring rules that adjust each user's `inferredPreferences` map based on behavioral signals (creation, registration, cancellation, search, inactivity).
- **Scoring-Driven Ranking:** The Home recommendation query retrieves top sport preferences by score, then fetches active events in those categories ordered by score and recency.
- **Diversity Tactic:** Final recommendation selection enforces variety across sport categories.
- **Exclusion Filters:** Events created by the user or already joined are excluded from recommendations at query time.

---

## 3.5 Feature Architecture - Home View

<p align="center">
  <img width="700" alt="Home Architecture" src="https://github.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/blob/main/images/home_view_architecture.svg" />
</p>

**Design Patterns and Tactics Applied:**

- **Reactive UI with Async Data:** Recommended events are loaded asynchronously and rendered reactively with `FutureBuilder`.
- **Card-Based Composition:** Home content is organized as independent widget sections.
- **Personalization-Driven Content:** Recommended events are generated from each user's `inferredPreferences` profile.

> **Note:** The Quick Activity section in the current Flutter implementation is rendered with static interface content. Live integration with GPS/time sensors is not evidenced in this repository for Sprint 2 and is scoped for a future iteration.

---

## 3.6 MVVM + DAO (General Architectural Pattern)

### 3.6.1 MVVM Architecture (App-Wide)

```mermaid
flowchart TB
    subgraph P["Presentation Layer (Jetpack Compose)"]
        UI1["Auth Screens"]
        UI2["Main Tabs / Play / Social / Coaching / Wall"]
        UI3["Feature Screens"]
    end

    subgraph VM["ViewModel Layer (MVVM)"]
        AVM["AuthViewModel"]
        FVM["Feature ViewModels"]
        LVM["LogViewModel"]
    end

    subgraph D["Data Layer"]
        direction TB
        subgraph LOCAL["Local Data (Room Cache)"]
            DAO["Feature DAOs"]
            ROOM["Room Database (SQLite)"]
        end
        subgraph REMOTE["Remote Data (Firebase)"]
            AUTH["Firebase Auth"]
            FS["Firestore"]
            ST["Firebase Storage"]
            FCM["Firebase Messaging (Push)"]
            AN["Firebase Analytics / Crashlytics"]
        end
    end

    UI1 --> AVM
    UI2 --> FVM
    UI3 --> FVM
    UI2 --> LVM

    FVM --> DAO
    DAO --> ROOM
    ROOM --> FVM

    AVM --> AUTH
    FVM --> FS
    FVM --> ST
    FVM --> FCM
    LVM --> AN
    FS --> FVM
```

```mermaid
flowchart LR
    U["User Interaction"]
    V["View (Compose)"]
    VM["ViewModel (StateFlow)"]
    M["Model (Data)"]

    U -->|input| V
    V -->|observe| VM
    VM -->|state update| V
    V -->|actions| VM
    VM -->|business logic| M
    M -->|changes| VM
```

**Rationale:**  
MVVM separates rendering, state/business logic, and data concerns. This improves maintainability, testability, and feature scalability. `StateFlow` keeps UI synchronized with state changes without manual refresh logic.

### 3.6.2 DAO + Room Cache Pattern (General)

```mermaid
flowchart TB
    subgraph ROOM["Room Database (SQLite)"]
        TABLE1["Communities Table"]
        TABLE2["Posts Table"]
        TABLE3["Messages Table"]
        TABLE4["Members Table"]
    end

    subgraph DAOS["DAO Interfaces"]
        DAO1["CommunitiesDao"]
        DAO2["PostsDao"]
        DAO3["MessagesDao"]
        DAO4["MembersDao"]
    end

    TABLE1 --> DAO1
    TABLE2 --> DAO2
    TABLE3 --> DAO3
    TABLE4 --> DAO4
```

```mermaid
sequenceDiagram
    participant UI as Compose Screen
    participant VM as ViewModel
    participant DAO as Feature DAO
    participant Room as Room SQLite
    participant FS as Firestore

    UI->>VM: loadData(id)
    VM->>DAO: query(id)
    DAO->>Room: SELECT * FROM table
    Room-->>DAO: cached data
    DAO-->>VM: Flow<Data>
    VM-->>UI: render cached state

    Note over VM: Background refresh
    VM->>FS: fetch fresh data
    FS-->>VM: latest data
    VM->>DAO: insertOrUpdate()
    DAO->>Room: UPDATE table
    VM-->>UI: emit updated state
```

**Rationale:**  
DAO interfaces centralize local persistence operations and keep SQL concerns out of UI/business layers. Combined with cache-first reads from Room and background sync from Firestore, this pattern improves perceived performance, resilience under unstable connectivity, and long-term maintainability.

---

# 4. List of Implemented Features (IF)

> This list reflects the features observable in the current repository. Status annotations clarify what is fully implemented vs. scoped for a future sprint.

---

### Authentication

**Feature: Firebase Authentication - Email/Password + Profile Creation**

Users can register and sign in using email and password via Firebase Authentication. On registration, a Firestore user document is created containing role, semester, academic program, primary sport, and an initialized `inferredPreferences` map. All protected features sit behind a reactive `AuthGate` that redirects unauthenticated users to the login screen automatically.

---

### External Services

**Feature: Sport Events - Play View (Firestore Integration)**

The Play screen fetches active sport events from Firestore and allows users to filter by sport and modality. From the results list, users can:

- Join an event (Firestore transaction validates capacity and duplicate registration)
- Create a casual event (form writes to `sport_events`)
- Receive explicit feedback in the UI for registration and creation results

---

### Smart Feature

**Feature: Recommended Events - Home View (Preference-Based Personalization)**

The Home screen recommended events section queries `inferredPreferences` and surfaces active events ranked by sport affinity. Events created by the user or already joined are excluded. A diversity tactic ensures variety across categories. Recommendations refresh on each screen load and support direct registration from the card.

---

### Rule-Based Personalization Backend

**Feature: Cloud Functions for Preference Inference and Maintenance**

Implemented Cloud Functions include:

- `onEventCreated`
- `onUserRegistered` / `onUserCancelled`
- `onSportSearched`
- `decayInactivePreferences` (scheduled)
- `deactivatePastEvents` (scheduled)

---

### Context-Aware (Baseline Implemented - Full Integration Pending)

**Feature: Quick Activity Section - Home View**

A Quick Activity section exists in Home with contextual messaging. The current implementation uses static interface content. Integration with live device sensors (GPS location, time-of-day) is scoped for the next iteration.

---

### Sensors (Scoped for Next Iteration)

**Feature: NFC-Based Match Check-In**

NFC-based attendance registration is not evidenced in the current Flutter repository for Sprint 2 and is scoped for a future sprint or the parallel Kotlin implementation.

---

# 5. Team Member Contributions

| Member              | Sprint 2 Contributions                                                                                              |
| ------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Andres Charry       | BQ definition and telemetry tracking strategy; general architecture documentation                                   |
| Sebastian Rodriguez | Analytics and personalization pipeline design; Play View architecture documentation                                 |
| Juan Cardenas       | Flutter implementation - Play View: event search, creation, and Firestore registration with transactional integrity |
| Santiago Prieto     | Flutter implementation - Home View: recommended events section, Quick Activity UI, and main navigation shell        |
| Julian Gonzalez     | Social/UX component support; technical wiki documentation and formatting                                            |
| Juan Hernandez      | User profile and role implementation; personalization logic support aligned with BQ3 and BQ6                        |
