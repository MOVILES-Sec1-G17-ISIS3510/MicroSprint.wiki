# Sprint 1 – Solution Context and Design

**Course:** ISIS-3510 Construcción de Aplicaciones Móviles  
**Team Name:**  
**Team Members:**  
**Repository Link:**  
**Date:**  

---

# 1. Problem Description and Proposed Solution

## 1.1 Selected Problem

- **Who is affected:** University students (particularly at Universidad de los Andes) who want to practice sports on campus — including casual players, competitive athletes, student instructors, and event organizers.

- **What is the problem:** Many university students struggle to find peers to play sports with on campus due to a lack of easy, centralized ways to connect with others who share their interests. Coordinating schedules, finding players on short notice, and organizing events are all done through fragmented, informal channels (WhatsApp groups, word-of-mouth, Instagram), leading to frustration, wasted time, and missed opportunities for physical activity and community building.

- **Why it is relevant:** Physical activity, social connection, and mental well-being are essential for student life. The current friction discourages students from staying active, organizing events, or exploring less popular sports (e.g., table tennis). It also affects tournament management, coaching coordination, and overall student engagement with the university's sports infrastructure.

- **Current alternatives (if any):** Students currently rely on WhatsApp group chats, Instagram DMs, word-of-mouth, Excel spreadsheets for event management, and manual Nequi/DaviPlata transfers for payments. These are fragmented, inefficient, and prone to information loss, last-minute cancellations, and coordination failures.

## 1.2 Proposed Solution

- **What the mobile application does:** The app brings down barriers between students by connecting them through sports-focused dynamics that encourage community creation and help integrate students with their university's sports infrastructure.

- **Main functionality:**
  - **Clans (Sport Communities):** Students can create and join communities dedicated to specific sports or activities, with centralized communication feeds.
  - **Matchmaking & Ranking:** A data-driven system that ranks students and matches them with peers of similar skill levels, reducing frustration from mismatched expectations.
  - **Events & Challenges:** Students can discover, create, and join sport events and challenges published in the community feed, with participant confirmation and waitlists.
  - **Coaching Marketplace:** Students can offer or request coaching services from high-ranking peers or affiliated instructors.
  - **Smart Recommendations:** AI-powered suggestions for activities based on available time, location, user profile, and performance data.
  - **Live Tournament Management:** Real-time brackets, automated notifications, and split-payment registration for team events.

- **Target users:** University students — casual athletes, competitive players, student sports instructors, and event/tournament organizers.

## 1.3 Revenue Model

- **Freemium model** with tiered access:
  - *Free tier:* Basic community access, event discovery, match scheduling, and standard matchmaking.
  - *Premium tier (subscription):* Advanced analytics and performance insights (AI-based technique analysis, personalized training feedback), priority matchmaking, unlimited challenge creation, and enhanced profile visibility.
- **Commission-based coaching:** A small commission on coaching sessions booked through the platform.
- **Sponsored events & ads:** University departments, sports brands, or local businesses can sponsor tournaments, challenges, or place targeted ads within the app's event feed.

## 1.4 Value Proposition

- **What value does the solution provide?** It eliminates the coordination chaos that currently prevents students from being active. By centralizing communication, matchmaking, event management, coaching, and payments into a single platform, the app transforms fragmented and frustrating sports coordination into a seamless, community-driven experience.

- **Why is it better than existing alternatives?** Unlike WhatsApp groups (where messages get lost), Excel spreadsheets (offline, manual), or Instagram (limited reach), this app is purpose-built for campus sports. It offers real-time matchmaking by skill level, live tournament brackets, automated reminders, split payments, and AI-powered activity recommendations — none of which exist in any current alternative.

- **Why would users adopt it?** Because it directly solves daily pain points validated through user research: last-minute cancellations, inability to find partners for niche sports, the captain's financial risk in team registration, time wasted coordinating across multiple chat channels, and the lack of objective feedback during training. It makes being active easy, social, and fun — exactly what students want but currently can't achieve.

---

# 2. PAS (Problem Analysis Structure)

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
|**P11:**|**A11:**|**S11:**|
|**P12:**|**A12:**|**S12:**|

>Feedback: The PAS are well built and show how the app will solve the described problems but there had to be at least 12 PAS, only 10 are included

# 3. Context Canvas

<p align="center">
  <img width="919" alt="Context Canvas" src="https://raw.githubusercontent.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/main/images/ConntextCanva.png" />
</p>

> Feedback: The enviromental conditions  are not well made, a short and clearly defined time gap is not an enviromental condition. The enviromental condition reflects where the user will need to use the app such as a basement, outside the university, etc.

---

# 4. Personas

---

## Persona 1 – Julian Martinez

- **Age:** 22 years old
- **Occupation:** Systems Engineering Student
- **Context:** Julian is a student living in Chapinero, Bogotá. He loves technology and uses sports to relax after long days of studying code. He tries to play soccer or tennis often, but he gets frustrated because it is very hard to coordinate schedules with his friends on WhatsApp.
- **Goals:**
  - Play sports at least twice a week to stay calm and healthy.
  - Improve his tennis skills (especially his backhand) so he doesn't look like a beginner.
  - Find a group of reliable friends who don't cancel plans.
  - Find affordable coaches without joining an expensive club.
- **Frustrations:**
  - Friends cancelling matches at the last minute.
  - The stress of organizing 9 other people and collecting money.
  - Feeling embarrassed when playing with strangers because he isn't very good yet.
  - He doesn't know where to find good, cheap instructors; the info is hard to find.
- **Motivations:**
  - He needs a break from university stress.
  - He wants to feel confident and proud of his skills.
  - He likes meeting new people outside of his classes.
  - He just wants things to work easily without hassle.
- **Technology Usage:**
  - Always has his smartphone in his hand.
  - Uses Nequi or DaviPlata for everything; never carries cash.
  - Uses WhatsApp to talk to everyone and Instagram to find things.
  - If an app is slow or confusing, he stops using it immediately.

<p align="center">
  <img width="600" alt="Persona 1 - Julian Martinez" src="https://github.com/user-attachments/assets/8c221e8e-92ae-4abe-920c-74ab2f82515e" />
</p>

---

## Persona 2 – Daniel Torres

- **Age:** 22 years old
- **Occupation:** Undergraduate student and student sports instructor
- **Context:** Daniel is a university student at Universidad de los Andes who is passionate about sports and enjoys teaching others. He often organizes informal training sessions with classmates but struggles to find consistent participants and tools to manage activities efficiently.
- **Goals:** Share his sports knowledge and help others improve, Stay active and avoid boredom during free time, Build a community around sports, Gain leadership and teaching experience
- **Frustrations:** Difficulty finding students interested in learning, Participants cancel or show low commitment, Hard to coordinate schedules and organize sessions, Lack of a platform to promote his skills
- **Motivations:** Enjoys teaching and mentoring others, Wants recognition for his abilities, Likes social interaction and teamwork, Feels fulfilled when helping others improve
- **Technology Usage:** Frequently uses mobile apps and social media, Uses messaging apps like WhatsApp to organize activities, Comfortable using scheduling and event planning tools, Uses smartphone as main device and laptop for planning

<p align="center">
  <img width="600" alt="Persona 2 - Daniel Torres" src="https://raw.githubusercontent.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/main/images/PersonaMap.instructor.png" />
</p>

---

## Persona 3 – Sofia Castañeda

- **Age:** 20 years old
- **Occupation:** Fourth semester student of Chemical Engineering in Bogotá, Colombia.
- **Context:** She is a university student who seeks to organize massive events (such as tournaments) and unite the student community, but feels overwhelmed by the lack of efficient tools to manage hundreds of people manually.
- **Goals:** Her primary objectives are to centralize all event-related information to avoid data fragmentation and to successfully unite the university community. Additionally, she specifically seeks a way to easily group students so they can complete teams, ensuring that no one is left out due to a lack of coordination.
- **Frustrations:** Sofia's main frustrations stem from the logistical "madness" of using a disconnected mix of Excel, Outlook, forms, and WhatsApp to track registrations. She is exhausted by the need to spam chat groups or stop people in hallways to coordinate teams. Furthermore, she experiences a deep sense of helplessness when her human capacity isn't enough to handle the volume of interested students, leading to a constant fear of having empty tournament slots.
- **Motivations:** She is driven by the desire to manage large-scale events smoothly and without the high levels of stress she currently experiences. Sofia is motivated by the vision of seeing a packed tournament and the satisfaction of creating real friendships among her peers. She specifically wants to see talent and social energy being used productively rather than being wasted on phones.
- **Technology Usage:** In terms of technology, Sofia is a user of an iPhone 15 and a laptop. She possesses high proficiency in social media platforms like Instagram and WhatsApp for outreach and communication. While she has basic knowledge of Excel, she finds it highly inefficient for large-scale management. This makes her very willing to experiment with new or improvised methods to bring order to the logistical chaos she faces.

<p align="center">
  <img width="600" alt="Persona 3 - Sofia Castañeda" src="https://github.com/user-attachments/assets/ec4c8856-ba90-4fb9-8895-2ece26ff4481" />
</p>

>Feedback: It is really nice that you not only included the persona diagram but also a brief explanation for each persona.


---

## Analytics Persona

<p align="center">
  <img width="847" alt="Analytics Persona" src="https://github.com/user-attachments/assets/94f4edbe-53e8-49c3-a299-47e9a0c6bd63" />
</p>

>Feedback: The persona is included and well explained. The persona shows why it is important to have analytics in the app.

---

# 5. Empathy Maps


---

## Empathy Map – User 1
- **User profile:** She is an athlete who gives sports classes using WhatsApp and Instagram, but her messages often get lost in group chats. She spends extra time repeating information and managing everything manually, which causes frustration and stress while trying to balance teaching with her own training.

<p align="center">
  <img width="600" alt="Empathy Map 1" src="https://github.com/user-attachments/assets/06eacd07-8f2b-4588-8cf0-8a4c1fb913be" />
</p>

---

## Empathy Map – User 2
- **User profile:** A university event organizer who is overwhelmed by managing many registrations and the sheer scale of creating a tournament.

<p align="center">
  <img width="600" alt="Empathy Map 2" src="https://github.com/user-attachments/assets/e9d58ed9-01b6-48b7-ad15-a00d64c20e1d" />
</p>

---

## Empathy Map – User 3
- **User profile:** Frustrated student that struggles to find peers for practicing sports.

<p align="center">
  <img width="680" alt="Empathy Map 3" src="https://github.com/user-attachments/assets/2a2aa3f7-7fa0-4bf4-b019-2df6b750caaf" />
</p>

---

## Empathy Map – User 4
- **User profile:** Bored student looking to do sports in his free time.

<p align="center">
  <img width="600" alt="Empathy Map 4" src="https://raw.githubusercontent.com/JuanXProgramador/Moviles/main/images/Empathy_map_bored.png" />
</p>

---

## Empathy Map – User 5
- **User profile:** A student who has recently joined the university tennis team and is currently in a preparation phase, trying to train consistently, coordinate practice sessions, and improve her level while balancing academic responsibilities and the pressure of being ready for their first official competition.

<p align="center">
  <img width="680" alt="Empathy Map 5" src="https://github.com/user-attachments/assets/1f6aa368-0287-4aab-b360-17ae5646f749" />
</p>

>Feedback: The format is well structured.  The empathy maps are complete and give meaningful insights of the users that will use the app.

---

# 6. Business Questions (14 Total)

## Type 1 Questions (2 Questions)
1. **Daily Active Users (DAU) by Sport:** What is the daily count of unique users interacting with each specific sport category (Soccer, Running, etc.)?

**Justification:**

2. _(pending)_

## Type 2 Questions (4 Questions)
3. What is the average time between consecutive coaching sessions?

**Justification:** This question is classified as Type 2 (Direct user experience improvement) because it focuses on understanding the user's natural booking cycle to enhance engagement without being intrusive. By calculating the average time gap between sessions, the app can identify the precise moment a student is likely to need a follow-up. This insight allows the system to send personalized, timely push notifications.

4. How many sport event recommendations are opened by the users weekly?

**Justification:** This question is classified as Type 2 (Direct user experience improvement) because it focuses on how users interact with a specific feature of the app (event recommendations) and helps evaluate its effectiveness in engaging users. By measuring how often recommendations are opened, we can see if the feature is relevant and attractive and make improvements to enhance personalization, visibility, or content quality, improving the user experience.

5. Which factors during a football match (number of participants, duration, location, or skill level) are associated with higher post-match satisfaction ratings?

**Justification:** This question is classified as Type 2 because it focuses directly on improving the user experience rather than measuring technical performance or business growth. To answer it, the app would collect data such as match characteristics (number of participants, duration, location, skill level) and user satisfaction ratings after the match. By analyzing the relationship between these variables, the team can identify which conditions lead to better user experiences. The purpose of this question is not to create new features or predict long-term business metrics, but to refine how matches are organized and recommended in order to increase user satisfaction.

6. How does user activity fluctuate throughout the academic semester phases?

**Justification:** This question is classified as Type 2 (Direct user experience improvement) because it focuses on optimizing the scheduling of events to match the students' real-life availability. By analyzing activity trends across different moments of the academic calendar (e.g., midterms, finals, break weeks), the Sports Center Coordinator can identify "high-stress" and "valley" periods.

## Type 3 Questions (4 Questions)
7. Which top missing functionalities or sports are users searching for the most?

**Justification:** This question is classified as Type 3 (New or updated features) because it uses behavioral data to drive the product roadmap. Instead of guessing what to build next, the team analyzes the "search friction" — specifically terms that return zero results. This provides direct evidence of market demand within the student population.

8. Do users who receive performance-based recommendations (lineup suggestions, running pair suggestions, calisthenics feedback) participate in more sport activities than those who do not?

**Justification:** This question is classified as Type 3 (New or updated features) because it evaluates the impact of a specific feature (performance-based recommendations). It helps determine whether this functionality increases participation in sports activities, providing evidence to decide whether the feature should be maintained, improved, scaled, or potentially redesigned based on its measurable effect on engagement.

9. Do users that can propose or participate in sport events and challenges of sports different from those included in the app (i.e., football, running, calisthenics) tend to use those features more?

**Justification:** This question is classified as Type 3 because it evaluates the impact of a specific functionality (the ability to create or join events and challenges for non-core sports). It analyzes whether access to this feature influences engagement levels, helping determine if the feature adds value, should be expanded, refined, or deprioritized based on its measurable effect on usage.

10. _(pending)_

## Type 4 Questions (2 Questions)
11. How does app usage vary across the university faculties?

**Justification:** This question can be classified as Type 4 (Benefits from data) because it goes beyond simply measuring usage and enables strategic decision making based on behavioral patterns across faculties. By analyzing how app usage varies, the university can identify participation gaps, detect inequities in engagement and uncover opportunities for targeted interventions, ensuring that sports initiatives are aligned with actual demand and institutional goals such as equity and student well-being.

12. _(pending)_

## Type 5 Questions (2 Questions)
13. How often do users who join a running session participate again within the same week?

**Justification:** This question is classified as Type 5 because it combines multiple analytical dimensions. First, it requires telemetry data (Type 1), such as user IDs, timestamps of participation, and session records, in order to measure frequency and recurrence. Second, it relates to direct user experience improvement (Type 2), since recurring participation indicates that users found value and satisfaction in the running session. Finally, it provides strategic business insight (Type 4), as repeated participation is directly linked to user retention and long-term engagement, which are essential for the sustainability of the app.

14. _(pending)_


>Feedback: Some of the business questions are not well structured, for example "Which top missing functionalities or sports are users searching for the most?" on this question how can an user know what functionality is missing. There are other questions that do not correspond to the correct type, for example "How does user activity fluctuate throughout the academic semester phases?" that question is classified as type 2 but how would a notification work in this scenario. There are other questions that are missing the justification and the format of the answer is not the same for all the business questions. Everything in the wiki must be in english. While AI can be used to improve grammar and writing quality, the answers should be properly refined. Please avoid copy-pasting and make sure to adapt the content to your own analysis.

---

# 7. VD Map

<p align="center">
  <img width="100%" alt="VD Map" src="https://github.com/user-attachments/assets/203d13c6-e926-40f3-85d1-65ed3e80a108" />
</p>

>Feedback: It is not necessary to have that much DB. The flow of the information inside of the VD is not very clear

## 7.1 Data Sources
Explain:
- Which data comes from the app
- Which data is public
- How data is collected

## 7.2 Justification of Questions
Brief explanation of why each question is relevant for the business.

---

# 8. Functional Scenarios (FS)

> Use book framework: User Action – System Response – Execution Context  
> Include required number according to team size.

---

## FS-01: [Scenario Name]

- User Action:
- System Response:
- Execution Context:

---

## FS-02: [Scenario Name]

...

---

# 9. Quality Scenarios (QS)

> Use book framework:
> - Scenario Name
> - Quality Attribute
> - App Status & Context
> - Change in Context
> - System Reaction

---

## QS-01: [Scenario Name]

- Quality Attribute:
- App Status & Context:
- Change in Context:
- System Reaction:

---

## QS-02: [Scenario Name]

...

---

# 10. Design Decisions Justification

## 10.1 VD Map Decisions
Explain reasoning behind:
- Selected business questions
- Selected data sources

## 10.2 Personas, PAS and Context Canvas Decisions
Explain:
- Why these personas?
- Why these problems?
- Why this context?

## 10.3 Functional & Quality Scenarios Decisions
Explain:
- Why these scenarios?
- How they support the solution?

## 10.4 Design Process (DP) Evidence
Describe:
- Observations made
- Artifacts used
- How observations were transformed into design decisions

---

# 11. Repository Evidence

## 11.1 Git Flow Usage
- Branch strategy:
- Merge strategy:
- Evidence of contributions:

## 11.2 Issue Management
- Issues created:
- Milestones:
- Kanban board usage:

---

# 12. Ethics

(Include required ethical analysis according to syllabus)

---

# 13. Team Collaboration Reflection

- How tasks were distributed
- Tools used
- Challenges faced
- Improvements for next sprint