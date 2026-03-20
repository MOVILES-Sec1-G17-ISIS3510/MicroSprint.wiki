# Sprint 2 – App Implementation
 
**Course:** ISIS-3510: Construcción de Aplicaciones Móviles
**Team Name:** [Nombre del equipo]
**Team Members:** Andrés Charry, Sebastian Rodriguez, Juan Cardenas, Santiago Prieto, Julian Gonzalez, Juan Hernandez
**Repository Link:** [Link al repositorio]
**Deadline:** March 14th, 2025
 
---
 
# 1. Business Questions (BQs)
 
> All implemented BQs are drawn from the full list defined in the Sprint 1 deliverable. Each BQ is implemented in the analytics system as part of the pipeline described in Section 2.
 
| ID | Business Question | Type | Rationale |
| :--- | :--- | :--- | :--- |
| BQ1 | What is the daily count of unique users interacting with each specific sport category (Soccer, Running, etc.)? | Type 1 | This is a core telemetry question that monitors the health and reach of the platform across disciplines. It detects low-traffic categories that may require UI/UX or marketing adjustments and ensures server resources are allocated efficiently to the most demanded sports modules. |
| BQ2 | What is the daily count of successful event registrations across all sport categories? | Type 1 | Monitors the total success signals from the enrollment flow. A sudden drop in registrations serves as an immediate alert of backend failures or UX friction in the registration process. |
| BQ3 | What is the most frequently scheduled sport by the user in their training and coaching history? | Type 2 | Identifies each student's primary discipline from historical activity logs. Allows the system to prioritize sport-specific content in the home feed, reducing visual noise and increasing engagement probability. |
| BQ4 | What is the conversion percentage of automated notifications into effective tournament registrations? | Type 2 | Measures the success rate of the recommendation engine. Helps determine the overall impact of automated nudges on user commitment and enables optimization of notification triggers. |
| BQ5 | How much time has elapsed since the last coaching or tutoring session for users with an upcoming tournament or challenge? | Type 2 | Identifies "readiness gaps" before competitions. Allows the platform to proactively suggest coaching services, improving competitive performance and coaching resource utilization. |
| BQ6 | What is the available capacity of upcoming tournaments within the sport categories the user interacts with most? | Type 2 | Cross-references user interest with real-time event availability to prevent exclusion due to full occupancy. Triggers urgency-based notifications only for users with demonstrated intent. |
 
> **Note:** No feedback was received from Sprint 1 that required changes to the BQ list. The questions above are implemented as-is from the Sprint 1 deliverable.
 
---
 
# 2. Analytics Pipeline
 
## Diagram
 
<p align="center">
  <img width="600" alt="Analytics pipeline" src="https://raw.githubusercontent.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/main/images/datapipeline.drawio.png" />
</p>
 
## Pipeline Description
 
The analytics pipeline is structured in **three continuous phases**, from data capture to business visualization:
 
**Phase 1 — Client-Side Capture**
On the mobile device, the **Firebase SDK** is integrated into both the Flutter and Kotlin implementations. Every relevant user interaction — sport category views, event registrations, notification clicks, match joins, coaching bookings — triggers a structured telemetry event that is sent to Google Cloud Platform in real time. Events follow a consistent schema to ensure downstream consistency.
 
**Phase 2 — Storage and Transformation**
**Google Analytics** receives the raw event stream and stores it in a **BigQuery Data Lake**. Scheduled SQL queries run periodically to transform and aggregate the raw event data into clean, processed tables. Each processed table corresponds to a specific business question domain (e.g., daily active users by sport, registration counts, coaching readiness gaps).
 
**Phase 3 — Business Intelligence and Visualization**
**Looker Studio** connects to the processed BigQuery tables and generates **interactive dashboards** that allow the Analytics Persona to monitor and answer each implemented BQ. Dashboards are organized by question type (Type 1 telemetry, Type 2 user behavior) and refresh automatically as new data is processed.
 
```
[Mobile App (Flutter / Kotlin)]
        │
        │  Firebase SDK — structured event logs
        ▼
[Google Analytics]
        │
        │  Raw event stream
        ▼
[BigQuery — Data Lake]
        │
        │  Scheduled transformation queries
        ▼
[BigQuery — Processed Tables]
        │
        │  Live connection
        ▼
[Looker Studio — Interactive Dashboards]
        │
        ▼
[Analytics Persona — BQ Answers]
```
 
---
 
# 3. Architectural Design (AD)
 
> All architecture diagrams are accompanied by a rationale explaining the design decisions. A diagram without rationale is not valid per course guidelines.
 
## 3.1 General Architecture Diagram
 
<p align="center">
  <img width="700" alt="General Architecture Diagram" src="[INSERT_ARCHITECTURE_DIAGRAM_URL_HERE]" />
</p>
 
**Rationale:** The app follows a **client–backend separation** with Firebase as the primary backend-as-a-service. The mobile clients (Flutter for iOS/Android, Kotlin for Android) communicate with Firestore for persistent data, Firebase Authentication for identity management, Firebase Storage for media uploads (calisthenics videos/photos), and Google Analytics for telemetry. This architecture was chosen because it eliminates the need to manage custom servers, scales automatically under event load (relevant to QS-12), and integrates natively with the analytics pipeline defined in Section 2.
 
---
 
## 3.2 Feature Architecture — Sport Events (Play View)
 
<p align="center">
  <img width="700" alt="Play View Architecture" src="[INSERT_PLAY_ARCHITECTURE_DIAGRAM_URL_HERE]" />
</p>
 
**Design Patterns and Tactics Applied:**
 
- **MVVM (Model–View–ViewModel):** The Play feature is divided into three layers with clear responsibilities. The **ViewModel** manages business logic and UI state (e.g., filtering matches by sport, handling registration state). The **View** is responsible exclusively for rendering the UI (match cards, sport filter chips, FAB). The **Model** holds data representations (SportEvent, MatchRegistration). This separation makes the feature independently testable and maintainable as new sports or modalities are added.
 
- **Singleton Pattern (EventsRepository):** A single instance of `EventsRepository` is created and shared across all components that need access to Firestore. This prevents duplicate connections, ensures a consistent data state across the Play, Home, and Social views, and simplifies dependency injection using Provider. If multiple instances were allowed, each would maintain its own listener, causing redundant network calls and inconsistent UI states.
 
- **Repository Pattern:** All Firestore interactions — queries for open matches, registrations, event creation — are encapsulated in `EventsRepository`. ViewModels never reference Firestore directly; they request data through the repository interface. This decouples the data source from the business logic, making it straightforward to swap Firestore for a different backend or add a local cache layer without touching the ViewModel or View code.
 
- **Encapsulation Tactic:** Individual widgets and controllers expose only the methods necessary for external interaction, hiding their internal state. For example, an `EventCard` widget exposes an `onJoin` callback but manages its own loading and error states internally. This reduces coupling between components, improves reusability across Home and Play screens, and simplifies testing.
 
---
 
## 3.3 Feature Architecture — User Authentication
 
<p align="center">
  <img width="700" alt="Authentication Architecture" src="[INSERT_AUTH_DIAGRAM_URL_HERE]" />
</p>
 
**Design Patterns and Tactics Applied:**
 
- **MVVM:** The `AuthViewModel` holds the authentication state (logged in, loading, error) and exposes login/logout/register methods. Views observe the state and update reactively without containing any authentication logic.
 
- **Firebase Authentication Integration:** Email/password and Google Sign-In are handled through the Firebase Auth SDK. The `AuthRepository` wraps Firebase calls and translates Firebase exceptions into domain-level errors that the ViewModel can interpret without coupling to Firebase-specific types.
 
- **Observer Pattern:** The ViewModel listens to Firebase's `authStateChanges` stream. Any change in authentication state — login, logout, token expiry — automatically propagates to the UI without requiring polling or manual state management.
 
---
 
## 3.4 Feature Architecture — Smart Features (Running, Calisthenics, NFC Football)
 
<p align="center">
  <img width="700" alt="Smart Features Architecture" src="[INSERT_SMART_FEATURES_DIAGRAM_URL_HERE]" />
</p>
 
**Design Patterns and Tactics Applied:**
 
- **Strategy Pattern (Smart Feature Dispatcher):** Each smart feature (Running Analysis, NFC Football Recommendations, Calisthenics AI Feedback) implements a shared `SmartFeatureStrategy` interface. The dispatcher selects the appropriate strategy based on the user's active sport context. This allows new smart features to be added without modifying existing ones.
 
- **Sensor Abstraction Layer:** GPS (for running), NFC reader, and camera (for calisthenics video upload) are accessed through abstracted service classes rather than called directly from ViewModels. This isolates platform-specific sensor APIs and makes the feature portable between Flutter and Kotlin implementations.
 
- **Offline-First with Local Cache (QS-04, QS-07):** Running session data and calisthenics exercise logs are first written to a local SQLite/Room cache. A background sync service uploads them to Firestore when connectivity is restored. This ensures no data is lost during offline workouts or low-battery situations.
 
---
 
## 3.5 Feature Architecture — Context-Aware Recommendations (Home View)
 
<p align="center">
  <img width="700" alt="Context-Aware Architecture" src="[INSERT_CONTEXT_DIAGRAM_URL_HERE]" />
</p>
 
**Design Patterns and Tactics Applied:**
 
- **Context Object Pattern:** A `UserContext` object aggregates all situational data — GPS coordinates, time of day, battery level, connectivity type, and active sport preferences — into a single, immutable snapshot. This snapshot is passed to the recommendation engine on each refresh, making the feature's behavior fully reproducible and testable.
 
- **Observer + Reactive UI:** The Home ViewModel subscribes to context changes (location updates, time changes) and triggers a recommendation refresh whenever a significant context shift is detected. The View reacts to the updated recommendation list without any imperative refresh calls.
 
---
 
# 4. List of Implemented Features (IF)
 
> This section lists all features implemented in Sprint 2. All features must be completed before the Viva-Voce.
 
---
 
### ✅ Sensors
**Feature: NFC-Based Match Check-In (Play View)**
When a user arrives at a football match location, they tap their phone against an NFC tag placed at the venue. The app reads the NFC tag ID, validates it against the registered match location in Firestore, and confirms the player's attendance. The system then uses the confirmed roster to generate smart team composition recommendations (positions and team balance) based on each player's stored profile. This uses the device's **NFC sensor** and directly supports **Smart Feature 3.2** (Football Player Recommendations).
 
---
 
### ✅ Type 2 Business Questions
**Feature: Personalized Home Feed (Home View)**
The home screen displays events and challenges dynamically ordered based on BQ3 — the user's most frequently scheduled sport derived from their historical training and coaching interactions. The ViewModel queries the user's activity log from Firestore and surfaces events matching their primary sport at the top of the Recommended For You section. This answers BQ3 in real time at the individual user level and is refreshed on each app open.
 
---
 
### ✅ Context-Aware
**Feature: Quick Activity Recommendations (Home View)**
The app reads the device's **GPS location** and the current **time of day** to generate the Quick Activity section on the Home screen. It cross-references the user's location with the schedule of nearby campus facilities stored in Firestore and presents only activities that are realistically accessible given the user's available time and physical proximity. If the user is near "La Caneca" at 3:00 PM with an open 45-minute gap, the system surfaces the 5v5 match starting in 10 minutes rather than a 90-minute tournament. This feature directly implements **CAS Feature 1.3.1** from the MS7 value proposition.
 
---
 
### ✅ Smart Feature
**Feature: Recommended Events (Home View)**
Given the preferences and interactions of a user, the backend builds a set of inferred sport preferences that are used to personalize the active sport events displayed in the Home section. The system analyzes event views, registrations, and challenge completions to weight sport categories and surfaces the most relevant events for each user. This implements **Smart Feature 3.1** (Running Performance Analysis) recommendations and the general personalization engine described in BQ3.
 
---
 
### ✅ Authentication
**Feature: Firebase Authentication (Login / Register Flow)**
Users can create an account using email and password or sign in with their Google account via Firebase Authentication. On first login, the app collects the user's sport preferences (used to seed the recommendation engine) and university information. Session state is persisted across app relaunches using Firebase's built-in token management. Unauthenticated users are redirected to the login screen on any attempt to access a protected feature (event registration, community join, coaching booking).
 
---
 
### ✅ External Services
**Feature: Sport Events — Play View (Firestore Integration)**
The Play screen allows users to search for open matches filtered by sport (Soccer, Basketball, Tennis) and modality (Casual / Tournament). Available matches are fetched in real time from Firestore. Users can join an existing match (which updates the participant count atomically in Firestore) or create a new match using the creation wizard. The FAB triggers the creation flow, which writes a new document to the `sport_events` Firestore collection and notifies relevant community members via Firebase Cloud Messaging.
 
---
 
# 5. Team Member Contributions
 
| Member | Sprint 2 Contributions |
|---|---|
| Andrés Charry | BQ implementation (BQ1, BQ2); Looker Studio dashboard setup; Architecture diagram — General Architecture |
| Sebastian Rodriguez | Analytics pipeline design and BigQuery query implementation; Architecture diagram — Play View |
| Juan Cardenas | Flutter implementation — Play View (sport events, match creation, Firestore integration); Architecture diagram — Smart Features |
| Santiago Prieto | Flutter implementation — Home View (Quick Activity context-aware recommendations, personalized feed); Authentication flow |
| Julian Gonzalez | Kotlin implementation — Social View and NFC match check-in sensor feature; Architecture diagram — Authentication |
| Juan Hernandez | Kotlin implementation — Profes View and User Profile; BQ implementation (BQ3, BQ4); Architecture diagram — Context-Aware |
[cite_start]*(Nota interna para el equipo: Si tu subgrupo es de 2 personas, pueden elegir entre implementar la funcionalidad de sensores o la de context-aware [cite: 132]).*