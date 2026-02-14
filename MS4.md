# MS4: Mobile Apps Analytics & Problem Definition
---

## 1. Problem & Solution Overview

### Selected Problem Description

Many university students struggle to find peers to play sports with on campus due to a lack of easy ways to connect with others who share their interests. This creates barriers for finding sport peers and organizing sport events, leading to frustration and a lack of community engagement in sports activities.

### Proposed Solution Description

The proposed solution is a mobile application that brings down the barriers between students by connecting them through different dynamics that encourage community creation and help integrate students with the university's sports infrastructure. The app allows students to create communities (Clans) dedicated to specific sports, find events and matches, and offers a ranking and matchmaking system to connect players of similar skill levels. It also enables students to offer or request coaching services, enhancing the overall sports experience on campus.

---

## 2. Analytics Persona


<img width="847" height="908" alt="image" src="https://github.com/user-attachments/assets/94f4edbe-53e8-49c3-a299-47e9a0c6bd63" />


---

## 3. PAS Diagram (Problems-Alternative-Solutions)

| Problem | Alternative | Solution |
| :--- | :--- | :--- |
| **P1: Communication Chaos** - Important class information gets lost in chaotic WhatsApp groups, and the instructor is overwhelmed by answering the same questions repeatedly via DMs. | **A1: Manual Chat Management** - Instructor creates separate WhatsApp groups for each class, pins messages, or answers students one-by-one in personal DMs. | **S1: Dedicated Clan Feeds** - A centralized communication channel within the app for sports communities (Clans) where announcements are pinned, schedules are clear, and Q&A is public, separating teaching from personal chats. |
| **P2: Low Commitment & Coordination** - Instructor struggles to find reliable participants; students sign up but don't show up (high churn), and coordinating time slots across multiple individual schedules is a logistical nightmare. | **A2: Broadcasts & Spreadsheets** - Promoting classes on Instagram Stories (limited reach) and managing registrations/attendance manually in Excel/paper or simple broadcast lists. | **S2: Class Management & Matchmaking** - A feature to publish class slots where students sign up officially. The app handles reminders, tracks attendance, and allows the instructor to showcase their profile to a broader, interested audience. |
| **P3: Tournament Result Chaos** - During tournaments, nobody knows exactly when the next match is or who is winning. Brackets are updated slowly, leading to forfeits (W.O.) because teams didn't know their playtime. | **A3: Spreadsheets & Whiteboard Photos** - Organizers manage brackets on Excel (offline) and send blurry photos of a whiteboard via WhatsApp. Players constantly text the organizer asking *"¿A qué hora jugamos?"*. | **S3: Live Brackets & Match Center** - Real-time digital brackets that update instantly after a match score is input. Teams receive automated notifications with their next opponent, field number, and time slot. |
| **P4: The Captain's Financial Risk** - To register a team, one person (the captain) usually has to pay the full fee upfront and then chase teammates to get paid back, risking their own money if someone ghosts. | **A4: Nequi Screenshots & Notebooks** - The captain keeps a manual checklist in a notebook or phone notes, asking for Nequi screenshots one by one and constantly reminding debtors in private chats. | **S4: Split-Payment Registration** - The team registration is only "confirmed" once every member has paid their individual share directly through the app. The captain doesn't have to front the money for everyone. |
| **P5: Exhausting Sport Event Organization** - Students that have the initiative to organize sport events like football matches tend to waste a lot of time and energy in coordinating schedules and checking availability with all the participants while being exposed to unexpected cancellations. | **A5: Manual Workarounds** - Texting via group chats; calling or texting participants; sending pools with possible schedules. | **S5: Centralized communities** - Sport events published in the app's sport communities that allow having a wider diffusion and quick participant confirmation with a waitlist in case of cancellations.|
|**P6: Boring and Repetitive Workouts** -- Due to a lack of time or information it is difficult to design varied training sessions. This can lead to repetitive workouts that can cause mental boredom and elevate the risk of quitting due to a lack of motivation. | **A6: Personal Investigation** -- Students tend the spend a lot of time searching through social media and the internet for inspiration. This can be overwhelming and demands a lot of careful planning before even starting to exercise. |**S6: Recommended challenges** -- Students can select challenges proposed by the community or generated by AI. This helps finding different and structured practice proposals while also improving motivation by providing gamified benchmarks (e.g community rankings).|
|**P7: Decreasing Motivation in Individual and Group Sports** --After initial enthusiasm, students often lose consistency in training or participation due to lack of visible progress, structured goals, or meaningful feedback. | **A7: Unorganized Progress Tracking** -- Students track progress mentally or through disconnected apps. There is no integrated system linking performance, social interaction and competition. |**S7: Smart Feedback & Community-Driven Competition** -- Students can get data-based sport recommendations that translate performance metrics into useful athletic feedback. At the same time, it connects students with new people of similar performance levels and enables friendly competition.|
|**P8: Mismatched Expectations Due to Subjective Skill Descriptions** --In campus sports communities, students often describe their skill level or performance subjectively. This creates mismatched expectations when joining matches, training groups, or competitions, leading to frustration and reduced trust within the community. | **A8: Self Descriptions & Informal Validation** --Students typically describe their skill level subjectively (“advanced”, “intermediate”, “rookie”) or they rely on reputation and word-of-mouth within their social circles. |**S8: Fact-Based Sport Connections and Insights** --Performance data is collected from student's sport activities, allowing the construction of recommendations and insights based on objective metrics rather than subjective self-descriptions.|
|**P9: Inefficient Use of Short Time Gaps for Physical Activity** --Students have free time between classes but waste it deciding what to do, checking availability, or doubting if the activity will be worth the time. As a result, they often remain inactive despite wanting to exercise. | **A9: Spontaneous and Unstructured Decisions** --Students improvise: they walk around campus, check if friends are free, go to the gym without a plan, or simply scroll on their phones while deciding. |**S9: Time-Adaptive Activity Recommendations** --The app suggests optimized activities (running session, quick football match, or calisthenics routine) based on available time, location, and user profile. It provides an immediate actionable plan, reducing decision time and increasing activity adoption.|
|**P10: Lack of Objective Feedback During Independent Training** --Students practicing alone (running or calisthenics) do not know whether they are improving, training correctly, or risking injury due to poor technique or inappropriate intensity. | **A10: Self-Perception and Generic Online Content** --Students rely on how they “feel”, watch random tutorial videos, or imitate others without personalized evaluation. Feedback is delayed, subjective, or nonexistent. |**S10: AI-Based Performance and Technique Analysis** --The app analyzes biometric data (pace, heart rate) for runners and posture videos for calisthenics users to provide personalized feedback, repetition recommendations, and technique corrections based on actual performance data.|

---

## 4. Context Canvas


<p align='center'>
<img width="919" height="880" alt="image" src="https://github.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/blob/main/images/ConntextCanva.png" />
<p/>
---

## 5. Business Questions

### Type 1 (1 Question)

1. **Daily Active Users (DAU) by Sport:** What is the daily count of unique users interacting with each specific sport category (Soccer, Running, etc.)?

**Justification**:

### Type 2 (4 Questions)

1. What is the average time between consecutive coaching sessions?
This question is classified as Type 2 (Direct user experience improvement) because it focuses on understanding the user's natural booking cycle to enhance engagement without being intrusive. By calculating the average time gap between sessions, the app can identify the precise moment a student is likely to need a follow-up. This insight allows the system to send personalized, timely push notifications

2. How many sport event reccomendations are opened by the users weekly?

**Justification**: This question is classified as Type 2 (Direct user experience improvement) because it focuses on how users interact with a specific feature of the app (event recommendations) and helps evaluate its effectiveness in engaging users. By measuring how often recommendations are opened, we can see if the feature is relevant and attractive and make improvements to enhance personalization, visibility, or content quality, improving the user experience.
 
3. Which factors during a football match (number of participants, duration, location, or skill level) are associated with higher post-match satisfaction ratings? 

**Justification**:
This question is classified as Type 2 because it focuses directly on improving the user experience rather than measuring technical performance or business growth. To answer it, the app would collect data such as match characteristics (number of participants, duration, location, skill level) and user satisfaction ratings after the match. By analyzing the relationship between these variables, the team can identify which conditions lead to better user experiences. The purpose of this question is not to create new features or predict long-term business metrics, but to refine how matches are organized and recommended in order to increase user satisfaction.

4.How does user activity fluctuate throughout the academic semester phases?

Justification:
This question is classified as Type 2 (Direct user experience improvement) because it focuses on optimizing the scheduling of events to match the students' real-life availability. By analyzing activity trends across different moments of the academic calendar (e.g., midterms, finals, break weeks), the Sports Center Coordinator can identify "high-stress" and "valley" periods. This insight allows for strategic planning—avoiding conflict with academic obligations and concentrating major tournaments when students are most receptive—thereby reducing friction, maximizing attendance, and significantly enhancing the overall user experience of the service.

### Type 3 (3 Preguntas)

1. Which top missing functionalities or sports are users searching for the most?

Justification:
This question is classified as Type 3 (New or updated features) because it uses behavioral data to drive the product roadmap. Instead of guessing what to build next, the team analyzes the "search friction"—specifically terms that return zero results. This provides direct evidence of market demand within the student population.

2. Do users who receive performance-based recommendations (lineup suggestions, running pair suggestions, calisthenics feedback) participate in more sport activities than those who do not?

**Justification**: This question is classified as Type 3 (New or updated features) because it evaluates the impact of a specific feature (performance-based recommendations). It helps determine whether this functionality increases participation in sports activities, providing evidence to decide whether the feature should be maintained, improved, scaled, or potentially redesigned based on its measurable effect on engagement.

3. Users that can propose or participate in sport events and challenges of sports different from those included in the app (i.e football, running, calisthenics) tend to use more those features?

**Justification**: This question is classified as Type 3 because it evaluates the impact of a specific functionality (the ability to create or join events and challenges for non-core sports). It analyzes whether access to this feature influences engagement levels, helping determine if the feature adds value, should be expanded, refined, or deprioritized based on its measurable effect on usage.

### Type 4 (1 Pregunta)

1. How does app usage vary across the university faculties?

**Justification**: This question can be classified as Type 4 (Benefits from data) because it goes beyond simply measuring usage and enables strategic decision making based on behavioral patterns across faculties. By analyzing how app usage varies, the university can identify participation gaps, detect inequities in engagement and uncover opportunities for targeted interventions, ensuring that sports initiatives are aligned with actual demand and institutional goals such as equity and student well-being.

### Type 5 (1 Pregunta)

1. How often do users who join a running session participate again within the same week?

**Justification**:
This question is classified as Type 5 because it combines multiple analytical dimensions. First, it requires telemetry data (Type 1), such as user IDs, timestamps of participation, and session records, in order to measure frequency and recurrence. Second, it relates to direct user experience improvement (Type 2), since recurring participation indicates that users found value and satisfaction in the running session. If participation does not repeat, it may signal issues in the experience that need improvement. Finally, it provides strategic business insight (Type 4), as repeated participation is directly linked to user retention and long-term engagement, which are essential for the sustainability of the app. Because it integrates telemetry, UX evaluation, and retention analysis, this question is a combination of types and is therefore classified as Type 5.

---

## 6. VD Map (Value-Driven Map)

*> Debe mostrar las 10 preguntas de negocio definidas arriba. Las fuentes de datos deben ser obtenibles mediante la solución o ser públicas.*
<img width="1024" height="572" alt="image" src="https://github.com/user-attachments/assets/d25669dc-4676-48b3-9341-1e448052cea4" />


---
