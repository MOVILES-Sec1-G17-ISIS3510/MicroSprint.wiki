# Sprint 2 Deliverable

## 1. Business Questions (BQs)
[cite_start]*Lista de todas las preguntas de negocio que se implementarán en este sprint[cite: 13, 78]. [cite_start]Estas deben ser parte de la lista que se hizo en el entregable del Sprint 1[cite: 79].*

| ID | Pregunta de Negocio (BQ) | Tipo | Justificación (Rationale) |
| :--- | :--- | :--- | :--- |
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
*Diseño completo de la arquitectura que muestra los diagramas, patrones de arquitectura y diseño, y tácticas que vamos a utilizar[cite: 17, 85].*

**Diagramas de Arquitectura:**
![Diagrama de Arquitectura 1](URL_DE_TU_IMAGEN_AQUI)
*(Se pueden usar tantos diagramas como sean necesarios [cite: 86]).*

**Decisiones de Diseño y Justificación (Rationale):**
> ⚠️ **Importante:** Todo artefacto debe tener una justificación que ayude al lector a entender el diagrama. Un diagrama sin justificación no será válido[cite: 87, 88].

* **Sport Events Feature (Play View):**
    * **MVVC**: The funcionality is divided into three layes (Model, View and View Model) for separating responsabilites and improving maintainability. In this case, the ViewModel manages businness logic and states, View draws the UI and Model has the representation of data.
    * **Singleton Pattern**: It only exists one instance of EventsRepository for using a single point of access and avoiding creating unnecesary instances in the different components that use FireStore. The dependency injection is simplified with Provider.
    * **Repository Pattern**: The conection to firebase is managed by the EventsRepository. This separates documents and querys from the logic used in the feature.
    * **Encapsulation tactic**: The different widgets and controllers have encapsuled logic and states that can only be changed through exposed methods. This reduces coupling and improves reusability ( e.g in the case of UI components like event cards or chips).
---

## 4. List of Implemented Features (IF)

* [cite_start]✅ **Sensores:** [Describe la funcionalidad que usa al menos un sensor del teléfono [cite: 25, 120]].
* [cite_start]✅ **Preguntas Tipo 2:** [Describe la funcionalidad que responde a preguntas tipo 2 [cite: 26, 122]].
* [cite_start]✅ **Context-Aware:** [Describe la funcionalidad que es consciente del contexto [cite: 27, 124]].
* **Smart Feature:**
    * **Recommended Events:** Given the preferences and interactions of a user the backend builds a set of inferred preferences that is used for recommending active sport events to the user in the home section. This funcionality uses data from interactions related to sport events for personalizing the recommended events each user gets.

* [cite_start]✅ **Autenticación:** [Describe la funcionalidad que permite la autenticación de usuarios [cite: 30, 128]].
* **External Services:**
    * **Play View:** Allows the user to search and register to a sport event given a modality (casual or tournament) and a sport. Also, the user can create a sport event. This funcionality gets and sends information to firebase and updates a row in the sport events storage when registering a user.

[cite_start]*(Nota interna para el equipo: Si tu subgrupo es de 2 personas, pueden elegir entre implementar la funcionalidad de sensores o la de context-aware [cite: 132]).*