# Sprint 2 Deliverable

## 1. Business Questions (BQs)

[cite_start]_Lista de todas las preguntas de negocio que se implementarán en este sprint[cite: 13, 78]. [cite_start]Estas deben ser parte de la lista que se hizo en el entregable del Sprint 1[cite: 79]._

| ID  | Pregunta de Negocio (BQ)   | Tipo         | Justificación (Rationale)                |
| :-- | :------------------------- | :----------- | :--------------------------------------- |
| BQ1 | [Escribe tu pregunta aquí] | [Ej. Tipo 2] | [Justificación de por qué es importante] |
| BQ2 | [Escribe tu pregunta aquí] | [Ej. Tipo 2] | [Justificación de por qué es importante] |

> [cite_start]**Nota:** Si recibimos comentarios/feedback sobre esto en el sprint anterior y tuvimos que cambiar algunas preguntas, [dejar el comentario explicativo aquí][cite: 81].

---

## 2. Analytics Pipeline

**Diagram:**

<p align="center">
  <img width="600" alt="Analytics pipeline" src="https://raw.githubusercontent.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/main/images/datapipeline.drawio.png" />
</p>

**Pipeline Description:**
The analytics pipeline is structured in three continuous phases, from capture to visualization. First, on the client side, the Firebase SDK tracks user events and interactions on the mobile device, sending them to Google Cloud Platform. There, Google Analytics receives the information and stores it in the BigQuery Data Lake. Subsequently, through scheduled queries, this raw data is transformed and aggregated into tables of processed data. Finally, at the business intelligence layer, Looker Studio uses the processed data to create interactive dashboards, allowing the analytics persona to answer business questions.

---

## 3. Architectural Design (AD)

_Diseño completo de la arquitectura que muestra los diagramas, patrones de arquitectura y diseño, y tácticas que vamos a utilizar[cite: 17, 85]._

**Diagramas de Arquitectura:**
![Diagrama de Arquitectura 1](URL_DE_TU_IMAGEN_AQUI)
_(Se pueden usar tantos diagramas como sean necesarios [cite: 86])._

**Decisiones de Diseño y Justificación (Rationale):**

> **Importante:** Todo artefacto debe tener una justificación que ayude al lector a entender el diagrama. Un diagrama sin justificación no será válido[cite: 87, 88].

- **Sport Events Feature (Play View):**
  - **MVVC**: The funcionality is divided into three layes (Model, View and View Model) for separating responsabilites and improving maintainability. In this case, the ViewModel manages businness logic and states, View draws the UI and Model has the representation of data.
  - **Singleton Pattern**: It only exists one instance of EventsRepository for using a single point of access and avoiding creating unnecesary instances in the different components that use FireStore. The dependency injection is simplified with Provider.
  - **Repository Pattern**: The conection to firebase is managed by the EventsRepository. This separates documents and querys from the logic used in the feature.
  - **Encapsulation tactic**: The different widgets and controllers have encapsuled logic and states that can only be changed through exposed methods. This reduces coupling and improves reusability ( e.g in the case of UI components like event cards or chips).

- **MVVM Architecture (App-Wide):**
  - **Architecture Diagram:**

  ```mermaid
  flowchart TB
      %% Presentation
      subgraph P["Presentation Layer (Jetpack Compose)"]
          UI1["Auth Screens"]
          UI2["Main Tabs / Play / Social / Coaching / Wall"]
          UI3["Feature Screens"]
      end

      %% ViewModel
      subgraph VM["ViewModel Layer (MVVM)"]
          AVM["AuthViewModel"]
          FVM["Feature ViewModels"]
          LVM["LogViewModel"]
      end

      %% Data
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

      %% Flow: UI -> VM
      UI1 --> AVM
      UI2 --> FVM
      UI3 --> FVM
      UI2 --> LVM

      %% Flow: VM -> Local
      FVM --> DAO
      DAO --> ROOM
      ROOM --> FVM

      %% Flow: VM -> Remote
      AVM --> AUTH
      FVM --> FS
      FVM --> ST
      FVM --> FCM
      LVM --> AN
      FS --> FVM
  ```

  - **MVVM Flow:**

  ```mermaid
  flowchart LR
      U["User<br/>Interaction"]
      V["View<br/>(Compose)"]
      VM["ViewModel<br/>(StateFlow)"]
      M["Model<br/>(Data)"]

      U -->|click, input| V
      V -->|observeState| VM
      VM -->|update UI| V
      V -->|call function| VM
      VM -->|business logic| M
      M -->|state change| VM
  ```

  - **Pattern**: Model-View-ViewModel separates the application into three independent layers for better maintainability and testability.
  - **Implementation**: Jetpack Compose handles the View layer (UI rendering). ViewModels (e.g., `FirestoreCommunitiesViewModel`, `AuthViewModel`) manage reactive state via `StateFlow` and business logic. Models represent data entities (Community, Post, User, etc.) with Firebase Firestore as the remote source of truth.
  - **StateFlow Reactivity**: When ViewModel state changes, UI automatically re-renders without manual refresh logic. This keeps UI always synchronized with business logic.
  - **Benefits**: Improved code reusability, easier unit testing of ViewModels in isolation, and scalability across multiple features.

- **DAO + Room Cache Architecture:**
  - **Room Database Structure:**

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

  - **Cache-First Data Flow:**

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
      VM-->>UI: emit state → render cached

      Note over VM: Background: Refresh from cloud
      VM->>FS: fetch fresh data
      FS-->>VM: latest data
      VM->>DAO: insertOrUpdate()
      DAO->>Room: UPDATE table
      VM-->>UI: emit updated state → re-render
  ```

  - **Repository + DAO Pattern**: ViewModels use a Repository layer that abstracts data sources. Each data entity has a corresponding DAO (Data Access Object) interface that centralizes SQL queries and CRUD operations (`@Query`, `@Insert`, `@Update`, `@Delete`).
  - **Cache-First Strategy**: Every data-driven feature reads from Room SQLite cache first (immediate response), then fetches fresh data from Firestore in the background and updates the cache. This ensures excellent UX even on slow or unstable connections.
  - **Type-Safe Access**: DAOs use Room annotations for compile-time query verification. Bugs in SQL queries are caught at build time, not runtime.
  - **Separation of Concerns**: DAO handles data persistence logic. ViewModels handle business logic. UI handles rendering. Each layer has a single responsibility.
  - **Benefits**: Improved scalability, maintainability, offline-first capability, and reduced network bandwidth usage.

## 4. List of Implemented Features (IF)

- [cite_start]**Sensores:** [Describe la funcionalidad que usa al menos un sensor del teléfono [cite: 25, 120]].
- [cite_start]**Preguntas Tipo 2:** [Describe la funcionalidad que responde a preguntas tipo 2 [cite: 26, 122]].
- [cite_start]**Context-Aware:** [Describe la funcionalidad que es consciente del contexto [cite: 27, 124]].
- **Smart Feature:**
  - **Recommended Events:** Given the preferences and interactions of a user the backend builds a set of inferred preferences that is used for recommending active sport events to the user in the home section. This funcionality uses data from interactions related to sport events for personalizing the recommended events each user gets.

- [cite_start]**Autenticación:** [Describe la funcionalidad que permite la autenticación de usuarios [cite: 30, 128]].
- **External Services:**
  - **Play View:** Allows the user to search and register to a sport event given a modality (casual or tournament) and a sport. Also, the user can create a sport event. This funcionality gets and sends information to firebase and updates a row in the sport events storage when registering a user.

[cite_start]_(Nota interna para el equipo: Si tu subgrupo es de 2 personas, pueden elegir entre implementar la funcionalidad de sensores o la de context-aware [cite: 132])._
