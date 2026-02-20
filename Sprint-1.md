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

# 3. Context Canvas

<p align="center">
  <img width="919" alt="Context Canvas" src="https://raw.githubusercontent.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/main/images/ConntextCanva.png" />
</p>

 Feedback: The enviromental conditions  are not well made, a short and clearly defined time gap is not an enviromental condition. The enviromental condition reflects where the user will need to use the app such as a basement, outside the university, etc.

---

# 4. Personas

> Use the official template format.

---

## Persona 1 – [Name]

**Type:** Prospective / Analytics  

- Age:
- Occupation:
- Background:
- Goals:
- Frustrations:
- Needs:
- Technology usage:
- Quote:

---

## Persona 2 – [Name]

...

---

## Analytics Persona

- Data characteristics:
- Behavioral patterns:
- Usage patterns:
- Insights provided:

---

# 5. Empathy Maps

> Include required number according to team size.

---

## Empathy Map – Persona 1

### Thinks
- 

### Sees
- 

### Feels
- 

### Does
- 

(Explicitly relate each section to the selected problem)

---

## Empathy Map – Persona 2

...

---

# 6. Business Questions (14 Total)

## Type 1 Questions
1.  
2.  

## Type 2 Questions
3.  
4.  
5.  
6.  

## Type 3 Questions
7.  
8.  
9.  
10.  

## Type 4 Questions
11.  
12.  

## Type 5 Questions
13.  
14.  

---

# 7. VD Map

(Insert image of VD Map)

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