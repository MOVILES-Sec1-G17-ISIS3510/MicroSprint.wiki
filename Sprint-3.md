# Sprint 3

**Course:** ISIS-3510: Construccion de Aplicaciones Moviles  
**Team Number:** 17  
**Team Members:** Andres Charry, Sebastian Rodriguez, Juan Cardenas, Santiago Prieto, Julian Gonzalez, Juan Hernandez  

**Repository Flutter:** https://github.com/MOVILES-Sec1-G17-ISIS3510/UniandesSport-Flutter.git

**Repository Kotlin:** https://github.com/MOVILES-Sec1-G17-ISIS3510/uniandesSports-Kotlin

**Kanban:** https://github.com/orgs/MOVILES-Sec1-G17-ISIS3510/projects/4/views/1

**Deadline:** April 25th, 2025
 
## 1. Delivered Functionalities
 
> List all features delivered in this sprint, including those carried over from Sprint 2.
 
| # | Functionality | Status | Owner |
|---|--------------|--------|-------|
| 1 | | ✅ Done | |
| 2 | | ✅ Done | |
| 3 | | ✅ Done | |
 
---
 
## 2. Business Questions (BQs)
 
> One BQ per group member. These must be different from Sprint 2 BQs.
 
| # | Question | Type | Owner |
|---|----------|------|-------|
| 1 | | | |
| 2 | | | |
 
---
 
## 3. Eventual Connectivity Strategy
 
### 3.1 Identified Scenarios
 
> Describe each scenario where the app must operate without internet access or under intermittent connectivity. Show how the app behaves in each case.
 
#### Scenario 1 – Channel chat while offline
 
- **Description:** The user opens a community channel after losing internet connection, or loses connectivity while already inside the channel. The chat must continue showing the last cached messages from Room and the composer must remain available so the user can keep writing and sending messages.
- **Expected behavior:** A yellow "Trying to reconnect" banner appears below the message list with a loading indicator. The message composer stays enabled, and any new message the user sends is stored locally as a pending message until the app can sync it.
- **Evidence (screenshot / screen recording):**
<p align="center">
	<img alt="Channel offline banner" src="https://github.com/user-attachments/assets/e13223ec-927c-44e3-aecc-25d43e4e9fc4" style="max-width:100%; height:auto; display:block; margin:12px auto;" />
	<img alt="Channel reconnect banner" src="https://github.com/user-attachments/assets/5c621441-e28c-4168-8190-12a78468e13b" style="max-width:100%; height:auto; display:block; margin:12px auto;" />
</p>


#### Scenario 2 – name

- **Description:** 
- **Expected behavior:** 
- **Evidence:** 
### 3.2 Design Decisions
 
> Justify why you chose this strategy (e.g., local queue + sync on reconnect, optimistic updates, cache-first, etc.).
 
| Decision | Rationale |
|----------|-----------|
| Local queue + optimistic updates + sync on reconnect | When the user sends a message offline, the app stores it locally in Room as a pending message and shows it immediately in the UI. Once connectivity is restored, WorkManager syncs the queued messages with Firebase and the channel is refreshed so the latest server data is visible. |
|||
|||
 
---
 
## 4. Local Storage Strategy
 
> Describe what data is persisted locally, which mechanism is used (Room, SharedPreferences, DataStore, files), and why.
 
| Stored Data | Mechanism | Justification |
|-------------|-----------|---------------|
| Pending channel messages | Room database | Keeps the latest app data available offline and stores pending messages until they can be synchronized on reconnect. |
| FCM topic subscriptions | SharedPreferences | Stores the subscribed community topics so the app can restore FCM subscriptions across launches without using a full database. |
 
---
 
## 5. Multi-threading / Concurrency Strategy
 
> Describe which operations run in the background, which mechanism is used (Coroutines, WorkManager, ExecutorService, etc.), and why.
 
| Operation | Mechanism | Justification |
|-----------|-----------|---------------|
| | | |
 
---
 
## 6. Caching Strategy
 
> Describe what resources are cached, where (memory / disk), and the invalidation policy used.
 
| Resource | Cache Type | Invalidation Policy | Justification |
|----------|-----------|---------------------|---------------|
| | | | |
 
---
 
## 7. Git Flow Evidence
 
> Include screenshots of the Kanban board, milestones, issues, and merge requests used throughout the sprint.
 
*(Add images here)*