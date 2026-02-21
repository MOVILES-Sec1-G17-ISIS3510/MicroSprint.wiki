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
  - *Premium tier (subscription):* Advanced analytics and performance insights (AI-based technique analysis, personalized training feedback) on the app's main sports (i.e running, calisthenics and soccer), priority matchmaking, unlimited challenge creation, and enhanced profile visibility.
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
|**P11: Difficulties in Professional Coaching Search** --Students seeking profesional and high-level instruction often depend in luck. Finding a coach who matches a specific skill level, budget, and schedule is an inefficient and luck based process that makes harder the student's improvement.|**A11:Instructor Lottery** --Currently, students rely on fragmented WhatsApp groups, physical bulletin boards, or random recommendations. This luck-based system leads to irregular service quality, inconsistent pricing, and a lack of accountability, where a student might spend money on an instructor who doesn't actually meet their technical needs.|**S11: Affiliated Coaching Marketplace** --The app centralizes all professional and semi-professional coaching offerings into a transparent, searchable marketplace. By integrating verified credentials, standardized booking, and performance-based matching, the platform eliminates the search cost for the student.|
|**P12: Trust Deficit for Student-Experts** --High-performing student athletes lack a formal mechanism to monetize their expertise. Without a third-party seal of approval, potential clients (other students) are hesitant to pay for coaching, and the experts struggle to overcome the anonymity of a large campus.|**A12: Marketing Burnout** --Currently, student coaches rely on fragile word-of-mouth or manual social media promotion. This manual brand building creates a high opportunity cost, forcing athletes to choose between marketing their services, maintaining their GPAs, or actually training.|**S12:Algorithmic Credibility** --The app bridges the trust gap by converting raw performance data—win/loss ratios, tournament rankings, and skill metrics into information that allows high-performing athletes proposing their coaching services within the app. By automating the verification process, the platform provides an instant "Guarantee of Quality," allowing skilled students to launch a coaching side-hustle with zero manual marketing effort.|

# 3. Context Canvas

<p align="center">
  <img width="919" alt="Context Canvas" src="https://raw.githubusercontent.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/main/images/ContextCanvas.png" />
</p>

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

### 1. Daily Active Users (DAU) by Sport  
**Question:** What is the daily count of unique users interacting with each specific sport category (Soccer, Running, etc.)?

**Justification:**

This question provides fundamental telemetry to monitor the health and reach of the platform across different disciplines. By identifying the volume of unique users per sport, the team can detect low-traffic categories that may require UI/UX adjustments or marketing boosts. 

In this context, *"interacting"* is defined as any telemetry event where a user:
- Views a sport-specific landing page  
- Opens event details  
- Initiates a search filter for that specific category  

This data ensures that server resources are allocated efficiently to the most demanded sports modules.

---

### 2. Daily Event Registration Volume  
**Question:** What is the daily count of successful event registrations across all sport categories?

**Justification:**

This is a core Type 1 telemetry question focused on system throughput and feature adoption. It monitors the total *"success"* signals from the enrollment microservice. 

A *"registration"* is defined as the successful completion of an enrollment flow for a tournament or challenge, resulting in a new record in the database.

Tracking this daily allows the development team to ensure the registration API is functioning correctly. A sudden drop in these counts would serve as an immediate alert of potential backend failures or friction in the enrollment process.

## Type 2 Questions (4 Questions)

### 1. Core Sport Preference Identification  
**Question:** What is the most frequently scheduled sport by the user in their training and coaching history?

**Justification:**

This question identifies the primary discipline of each student by analyzing historical activity logs. By understanding which sport dominates their schedule, the system can prioritize content related to that discipline in the primary feed.

This enhances the user experience by reducing visual noise and presenting opportunities that have a higher probability of conversion based on the user's established habits.

---

### 2. Notification Conversion Efficiency  
**Question:** What is the conversion percentage of automated notifications into effective tournament registrations?

**Justification:**

This question measures the success rate of the recommendation engine by identifying the proportion of sent alerts that successfully resulted in a user registering for a tournament.

This data helps the development team determine the overall impact of automated nudges on user commitment and allows for the optimization of notification triggers to improve platform engagement.

---

### 3. Coaching Recency and Tournament Readiness  
**Question:** How much time has elapsed since the last coaching or tutoring session for users with an upcoming tournament or challenge?

**Justification:**

This question assesses a user's technical preparation levels before an active competition. If the system detects a significant time gap between the user's last training session and an upcoming high-stakes event, it identifies a *"readiness gap."*

This allows the platform to proactively suggest coaching services, improving the student's competitive performance while increasing the utilization of the university's coaching resources.

---

### 4. Tournament Capacity and Interaction Alignment  
**Question:** What is the available capacity of upcoming tournaments within the sports categories with which the user has the highest interaction frequency?

**Justification:**

This question cross-references user interest with real-time event availability to prevent exclusion due to full occupancy. By monitoring the categories the user visits most frequently, the system checks the registration limits of related upcoming events.

This data is used to trigger urgency-based notifications only for users who have shown genuine intent, optimizing registration rates without overwhelming the entire user base with irrelevant alerts.

## Type 3 Questions (4 Questions)

### 1. Search Demand Identification  
**Question:** Which sports are users searching for the most within the application?

**Justification:**

This question is essential for content management and feature expansion. By identifying high-volume search terms that do not currently have a corresponding event or category, the team can decide to add new sports features.

Conversely, if certain sports have zero search volume, it provides a data-driven justification to delete those categories to simplify the interface and reduce clutter.

---

### 2. Notification Feature Effectiveness  
**Question:** What is the conversion percentage of automated notifications into effective tournament registrations?

**Justification:**

This question evaluates the performance of the automated notification feature. A low conversion rate indicates that the feature might be intrusive or irrelevant, suggesting it should be edited (refined logic) or removed to avoid user churn.

A high rate justifies adding more complexity to the recommendation engine to further boost participation.

---

### 3. Low-Engagement Category Audit  
**Question:** Which non-core sports categories show the lowest frequency of user participation and event creation?

**Justification:**

This question identifies underperforming features or "dead weight" within the app's offerings. By pinpointing categories with minimal user-generated content and participation, the administration can decide to add or remove dedicated features to a certain sport category.

---

### 4. User-Created Event Viability  
**Question:** What percentage of user-created challenges fail to reach the minimum number of participants required to start?

**Justification:**

This question evaluates the quality and viability of user-generated content. A high failure rate indicates that the "free creation" feature is generating "junk" data that clutters the catalog with empty events.

This data is used to decide whether to add restrictions—such as requiring a minimum user rank to create events—or edit the feature by providing templates to ensure higher event attractiveness and success.
## Type 4 Questions (Benefits from Data)

### 1. Tournament Enrollment Penetration Rate  
**Question:**  
What percentage of the total students required to successfully run a university-organized tournament register through our app?

**Justification:**  

This question is classified as Type 4 because it measures the strategic impact of the app on institutional sports operations. Rather than only tracking raw registrations, it evaluates how much the platform contributes to meeting the minimum participation threshold required for tournament viability.

By analyzing this percentage, the university can assess the app’s effectiveness as a primary enrollment channel, identify adoption gaps, and make informed decisions regarding promotion strategies, UX improvements, or resource allocation. This metric directly connects product performance with institutional outcomes.

---

### 2. Faculty-Level Usage Distribution  
**Question:**  
How does app usage vary across the university faculties?

**Justification:**  

This question is classified as Type 4 because it enables strategic decision-making based on behavioral distribution patterns across faculties. Instead of simply measuring total usage, it uncovers participation disparities and engagement trends between academic units.

By analyzing these differences, the university can detect underrepresented faculties, design targeted engagement initiatives, promote equity in sports participation, and align institutional wellness strategies with actual student behavior.

## Type 5 Questions (Context-Aware Strategic Insights)

### 1. Notification Effectiveness by Semester Phase  
**Question:**  
How does the effectiveness of engagement notifications vary across different phases of the academic semester?

**Justification:**  

This question is classified as Type 5 because it evaluates how communication strategies perform under different academic contexts. Instead of measuring overall conversion rates, it analyzes how notification impact changes depending on the institutional calendar (beginning of semester, midterms, finals, closing weeks).

By understanding these variations, the university can adapt its engagement strategy to academic workload conditions — for example, promoting stress-relief activities during exam periods or competitive tournaments during lower academic pressure weeks. This enables context-aware decision-making that improves both student well-being and platform effectiveness.

---

### 2. Semester Phase Engagement Dynamics  
**Question:**  
How do user participation and app engagement levels fluctuate across the different phases of the academic semester?

**Justification:**  
This question is classified as Type 5 because it connects behavioral trends with the institutional timeline. Rather than simply tracking activity levels, it reveals how academic pressure and semester structure influence sports participation patterns.
By identifying peaks and drops in engagement, the university can strategically adjust event scheduling, promotional campaigns, and resource allocation. This ensures that sports initiatives remain aligned with students’ real availability and stress cycles, strengthening institutional planning and student wellness outcomes.

---

# 7. VD Map


<p align="center">
  <img src="https://github.com/user-attachments/assets/4c27c6b7-b6cc-4b22-bccf-6c12559569f0" width="100%">
</p>

[View full resolution image](https://github.com/MOVILES-Sec1-G17-ISIS3510/MicroSprint/blob/main/images/vdmapfinal.jpg)

## 7.1 Data Sources


### 1. Which Data Comes from the App

The following data is generated directly from user interaction within the application:

- **Users DB**
  - User profiles (faculty, program, semester, role)
  - Account creation date
  - Authentication and activity status

- **Interaction / Logs DB**
  - Page views (sport categories, event details)
  - Search queries
  - Clicks on notifications
  - Feature usage events
  - Session timestamps

- **Activity / Events DB**
  - Event registrations
  - Training bookings
  - Challenge creation
  - Participation history

- **Feedback / Ratings DB**
  - Event ratings
  - Coaching feedback
  - User-generated reviews

- **Tournaments DB**
  - Tournament registrations via the app
  - Participant counts
  - Event status updates

This data directly supports telemetry questions (Type 1–3) and contextual/strategic questions (Type 4–5).

---

### 2. Which Data Is Public

Public or institutionally available data includes:

- Academic calendar (start of semester, midterms, finals, breaks)
- Official university tournament schedules
- Faculty structure and enrollment numbers
- Minimum participant requirements per tournament
- Facility availability schedules

This data is used to contextualize engagement patterns and answer Type 5 questions related to semester phases and institutional planning.

---

### 3. How Data Is Collected

Data is collected through the following mechanisms:

- **Event-driven telemetry logging**  
  Every relevant user interaction (click, search, registration, notification open) generates a structured log entry stored in the Interaction/Logs DB.

- **Transactional records**  
  When a user completes a registration or booking, a persistent record is created in the corresponding database (Activity/Events or Tournaments DB).

- **User input forms**  
  Ratings, feedback, and event creation data are collected via structured forms inside the app.

- **System integrations**  
  Academic calendar and institutional data are imported from official university sources to align behavioral data with semester phases.

All data collection follows a structured event schema to ensure consistency, traceability, and support for analytics and decision-making.

## 7.2 Justification of Questions

We explain this point in each bussines question, section 6

---

# 8. Functional Scenarios (FS)

> Use book framework: User Action – System Response – Execution Context  
> Include required number according to team size.

---

## FS-01: Open football invitation

- User Action: the user opens the app and selects the option “Find Match”, selects an availability (for example today 4pm–5pm), selects a location (for example “La Caneca”), chooses the sport (Football), selects the number of players needed and completes and sends the invitation.

- System Response: the app creates a public match invitation, notifies students who follow football activities, displays the number of players who have joined and the remaining spots, allows students to join (if there are spots left). Once the required number of players is reached, the app confirms the match and locks additional registrations. Finally, sends confirmation and reminder notifications to all participants.

- Execution Context: the user is on campus and wants to quickly gather people to play football without manually coordinating through messaging apps, the user has internet access and access to campus facilities. The goal is to efficiently organize a casual match with other interested students.

---

## FS-02: Booking a Coaching Service


- User Action: the user opens the app and navigates to the Coaching Marketplace section, filters coaches by sport (for example calisthenics) and rating,
selects a coach’s profile to view experience, prices and availability, chooses an available time slot (for example friday 5pm–6pm) and confirms the booking request.


- System Response: The app displays a list of available coaches based on the selected filters, shows detailed coach profile information (reviews, availability, prices, practice location and rating), reserves the selected time slot (after the user confirms the booking request), sends a booking confirmation to both (student and coach) and sends a reminder notification before the session.

- Execution Context: the user wants to improve his performance and he doesn`t knows how. He is using a smartphone from home or from the university with stable internet access. 

---

## FS-03: Joining a community

- User Action: The user searches for a community using keywords of their interest. They see a filtered selection of communities and view the details of each one before joining. After joining the community, the user can scroll through all the announcements, active tournaments, and shared challenges within that community.

- System Response: The system filters the search results in the communities section using the keywords typed by the user. Each community detail includes a description, the number of active members, the number of tournaments or events, and a ranking of the top athletes enrolled in that community. Once the user joins, the system registers them as a new member and assigns an initial role that defines their permissions and available actions.

- Execution Context: The user wants to find a group of people who share a passion for a specific sport within the university. The goal is to connect with peers and facilitate enrollment in more sport events and social athletic circles.

---

## FS-04: Creating a challenge

- User Action: The user enters the challenges section and starts creating a new challenge. First, the user chooses the sport related to the challenge and its difficulty level. Then, they create a detailed routine or description, which may include a video. Finally, the challenge is published and can be shared through a specific community.

- System Response: The system displays a list of available sports for challenges and provides a creation interface to add information via text, images, or video. Upon publication, the system sends a notification to users with matching interests. If shared through a community, a notification is also sent to its members. As soon as the challenge is published, the app initializes the ranking and leaderboard for that specific challenge.

- Execution Context: The user wants to share a workout or exercise routine they consider challenging and interesting. The objective is to encourage other students to compete and improve their results through a data-backed ranking system.

---

## FS-05: Registering a Team for a Tournament with Split Payment

- User Action: Sofia (the tournament organizer persona) has published a soccer tournament. Julian opens the app, navigates to the Tournaments section, selects the tournament, and taps "Register Team". He adds four teammates by searching their usernames, reviews the per-person fee displayed by the app, and confirms the registration request.

- System Response: The app creates a pending team registration and sends a payment request notification to each teammate. Each member receives a link to pay their individual share directly through the integrated payment flow (Nequi / DaviPlata). The system tracks each payment in real time and displays a progress bar on the team's registration card (e.g., "3/5 paid"). Once every member has completed their payment, the registration status changes to "Confirmed", the team appears on the official bracket, and all members receive a confirmation notification with the tournament schedule.

- Execution Context: Julian is at home on a weekday evening, using his smartphone with stable Wi-Fi. He wants to register his team but does not want to front the full fee himself—a recurring frustration identified in PAS P4. The split-payment feature removes the captain's financial risk and automates the collection process that was previously done manually via Nequi screenshots.

---

## FS-06: Receiving a Time-Adaptive Activity Recommendation

- User Action: Julian has a 45-minute gap between classes. He opens the app and taps the "Quick Activity" button on the home screen. The app already knows his location (on campus near the sports center) and his profile preferences (soccer, running, calisthenics).

- System Response: The app's recommendation engine analyzes Julian's available time, current GPS location, the schedule of nearby facilities, and his recent activity history. It presents three ranked suggestions: (1) a 30-minute interval running session on the campus track, (2) a quick calisthenics challenge currently trending in his community, and (3) a casual 5v5 soccer match that needs one more player and starts in 10 minutes at "La Caneca". Each option shows estimated duration, distance to the venue, and current participant count. Julian selects the soccer match and is instantly added to the roster; all other participants receive an updated notification.

- Execution Context: Julian is standing on campus between classes, scrolling on his phone. He wants to exercise but doesn't know what to do, which reflects the indecision problem described in PAS P9. The AI recommendation removes decision fatigue by offering immediately actionable options tailored to his exact context.

---

## FS-07: Tracking a Live Tournament Bracket

- User Action: Sofia has organized a table-tennis tournament with 16 teams. During the event, after each match concludes she opens the app's Tournament Manager, selects the match from the current round, and inputs the final score. Meanwhile, Daniel (a participant waiting for his next match) opens the Tournaments section and taps on the live bracket to check his upcoming opponent and scheduled time.

- System Response: When Sofia submits a score, the system instantly updates the bracket, advances the winning team to the next round, and sends automated push notifications to both teams scheduled in the following match with the field number, opponent name, and estimated start time. The live bracket view refreshes in real time for all spectators and participants, showing completed results highlighted in green and upcoming matches with countdown timers. If a team does not check in within 10 minutes of their notification, the app flags the match and alerts the organizer.

- Execution Context: The tournament is happening on campus on a Saturday. Sofia is managing the event from her iPhone while walking between courts. Daniel is sitting nearby, relying entirely on the app instead of asking the organizer when he plays next. This scenario directly addresses the bracket chaos described in PAS P3 where teams previously missed matches because bracket updates arrived as blurry whiteboard photos on WhatsApp.

---

## FS-08: Receiving AI-Based Performance Feedback After a Run

- User Action: Julian finishes a 5 km running session tracked by the app. Once the run is complete, he taps "View Summary" to access his performance report. He scrolls through the data and opens the AI feedback section to read personalized training recommendations.

- System Response: The app displays a detailed summary including distance, average pace, elevation, heart rate zones, and splits per kilometer. The AI engine compares the current session against Julian's historical data and generates feedback such as "Your pace dropped 15% in the last kilometer — consider interval training to improve endurance." It also suggests a recommended next session (e.g., a recovery run or a tempo workout) and updates Julian's progress chart on his profile.

- Execution Context: Julian has just finished running on the campus track and is cooling down while checking his phone. He wants objective feedback on whether he is improving, which addresses the lack of personalized training analysis described in PAS P10. The AI feedback replaces the guesswork of self-perceived performance with data-driven insights.

---

## FS-09: Publishing an Announcement in a Clan Feed

- User Action: Daniel (the student instructor persona) opens the running community (Clan) he manages within the app. He navigates to the Clan feed and taps "New Announcement". He writes a message about a schedule change for the weekly training session, attaches the updated time and location, marks the post as "pinned", and publishes it.

- System Response: The app posts the announcement at the top of the Clan feed with a pinned badge so it remains visible above regular posts. All members of the Clan receive a push notification with a preview of the announcement. The app also logs the announcement in the Clan's history section so that new members or students who missed the notification can find it later. Members can react or ask questions directly on the post thread.

- Execution Context: Daniel is at home on a weekday night preparing for the next day's session. He needs to inform 25 members about a last-minute venue change without sending individual WhatsApp messages. This scenario addresses PAS P1 where important class information gets lost in chaotic chat groups.

---

## FS-10: Viewing Personal Profile and Ranking

- User Action: Julian opens his profile page within the app. He scrolls through his sports statistics, checks his ranking position in the running and soccer communities, and taps on his match history to review past results. He also views the badges he has earned from completed challenges.

- System Response: The app displays Julian's profile card with his photo, university, joined communities, and sport preferences. Below the card, the system shows sport-specific statistics: total matches played, win rate, average pace (for running), and challenges completed. Each community the user belongs to shows their current ranking position (e.g., "#12 in Running Clan — Top 20%"). The match history is presented as a chronological list with scores, opponents, and dates. Earned badges from challenges are displayed in a visual grid.

- Execution Context: Julian is curious about how he compares to other students in his communities. He wants to see objective data rather than relying on subjective self-assessment, which is the core problem described in PAS P8. The profile provides fact-based sport insights that replace informal reputation.

---

## FS-11: Browsing and Verifying a Coach's Credibility

- User Action: Julian is looking for a calisthenics coach but is unsure whom to trust. He opens the Coaching Marketplace, browses available coaches, and selects one whose description catches his attention. On the coach's profile, he reviews the performance metrics, verified credentials, student reviews, session count, and the coach's own ranking in the calisthenics community.

- System Response: The app displays the coach's profile with algorithmically generated credibility indicators: win/loss ratios from tournaments, community ranking, total sessions delivered, and an average rating from past students. A "Verified Athlete" badge is shown if the coach's performance data meets the platform's threshold. Julian can read individual student reviews sorted by recency or rating. He can also see a comparison widget showing how this coach ranks relative to other coaches in the same sport and price range.

- Execution Context: Julian does not want to waste money on an instructor who might not match his technical needs — a frustration he has experienced before as described in PAS P11 and P12. The algorithmic credibility system removes the guesswork from coaching selection by converting raw performance data into transparent quality signals.

---

## FS-12: Handling a Match Cancellation with Waitlist

- User Action: Julian has organized a 5v5 soccer match for Saturday afternoon through the app, and all 10 spots are filled. On Friday evening, two players cancel their participation through the app by tapping "Leave Match" on the event card.

- System Response: The system immediately opens the two vacated spots and notifies the students on the event's waitlist in order of sign-up. Each waitlisted student receives a push notification with a 30-minute window to accept the spot. If a waitlisted student accepts, they are automatically added to the roster and receive the match details (time, location, team assignment). If the acceptance window expires without a response, the next person on the waitlist is notified. Julian (the organizer) receives real-time updates showing who dropped out and who replaced them, so he always knows the final roster without manually chasing substitutes.

- Execution Context: Julian is at home when he receives the cancellation notifications. In the past, last-minute cancellations meant scrambling through WhatsApp groups to find replacements — one of his main frustrations described in persona profile and PAS P5. The automated waitlist system handles the replacement process without any manual intervention from the organizer.

# 9. Quality Scenarios (QS)

> Use book framework:

> - Scenario Name: 
> - Quality Attribute: 
> - App Status & Context: 
> - Change in Context: 
> - System Reaction: 


---

## QS-01: Mass registration for tournament

- Quality Attribute: scalability
- App Status & Context: a tournament registration is open, and the app is operating normally for multiple people.
- Change in Context: 30 users attempt to register teams for the same tournament, almost in row and the tournument has 15 spots.
- System Reaction: the system automatically handles the traffic spike by using a load balancer to distribute incoming requests across multiple application server instances.

---

## QS-02: network instability on campus wifi

- Quality Attribute: availability
- App Status & Context: a user is on campus with intermittent connectivity while joining a match invitation.
- Change in Context: the network drops during the join/confirmation step.
- System Reaction: the app temporarily saves the action instead of losing it. Once the connection is restored, the app automatically completes the request and updates the match status.

---

## QS-03: Multilingual Support
- Quality Attribute: Internationalization.
- App Status & Context: The app is showing it's content in spanish and is being used by an exchange student at the university.
- Change in Context: The user changes the prefered language from spanish to english in settings.
- System reaction: The app's content is displayed in english and the content posted by users is translated to english aswell. 

---

## QS-04: Resilience during Offline Workouts
- Quality Attribute: Eventual connectivity, resilience.
- App Status & Context: The user is performing a challenge or routine that requires real-time instructions and the sending of performance data.
- Change in Context: The system stops having internet connection because the user is realizing his workout in a Wi-Fi dead zone.
- System reaction: The system has downloaded the information of the rutine so the routine can continue uninterrupted. Also, the telemetric and performance data is being stored in a local database for being pushed to the server once internet connection is restored. 

---

## QS-05: Protection Against Manipulation of Ranking Data
- Quality Attribute: Security 
- App Status & Context: A match between two teams has ended, and the final results data is being transmitted from the mobile client to the database to update the participants rankings.
- Change in Context: A malicious user attempts to intercept and modify the data packet in transit to inflate their score, aiming to improve their ranking and fraudulently obtain coaching benefits
- System Reaction: The application verifies the integrity of the data packet using a digital signature generated on the device. If the backend detects an inconsistency or invalid signature, the transaction is rejected, the tampered data is discarded, and the system prompts the client to re-authenticate and resend the authentic data.

---

## QS-06: Fluid Navigation Between App Sections
- Quality Attribute: GUI Responsiveness
- App Status & Context: The user is navigating between the main sections of the app (e.g., Feed, Challenges, Communities) using horizontal swipe gestures.
- Change in Context: The application must rapidly recognize the user's horizontal touch inputs and instantly render the corresponding UI components for the new section.
- System Reaction: The system maintains a consistent 60 FPS refresh rate during the transition. To prevent visual stuttering, the app utilizes lazy loading for heavy assets (like community images or challenge videos) and displays shimmer effects as placeholders, ensuring the navigation feels smooth and uninterrupted even before all data is fully fetched.

---

## QS-07: Low Battery During Workout Tracking

- Quality Attribute: Performance, battery consumption.
- App Status & Context: Julian is in the middle of a 5 km running session tracked by the app. The phone's battery level has dropped to 10% and the OS has activated its low-power mode, which throttles CPU frequency and restricts background processes.
- Change in Context: The app's GPS polling and real-time pace calculations are now competing for limited CPU cycles. The operating system may kill background services to conserve energy, which could interrupt data collection mid-run.
- System Reaction: The app detects the low-power state and automatically switches to its energy-saving tracking mode: it reduces GPS sampling frequency from every second to every five seconds, pauses non-essential UI animations, and batches telemetry uploads instead of streaming them. A subtle banner notifies the user that tracking accuracy is slightly reduced. All accumulated performance data is preserved in local storage so that nothing is lost even if the app is terminated by the OS.

---

## QS-08: Accessibility for Visually Impaired Users

- Quality Attribute: Accessibility.
- App Status & Context: A visually impaired student has enabled the phone's screen reader (TalkBack on Android / VoiceOver on iOS) and is using the app to browse communities and join a soccer match invitation.
- Change in Context: The user navigates through the community feed using swipe gestures interpreted by the screen reader and attempts to tap the "Join Match" button on an event card.
- System Reaction: Every interactive element (buttons, cards, icons) exposes meaningful accessibility labels (e.g., "Join soccer match at La Caneca, today at 4 PM, 3 spots remaining") instead of generic labels like "Button". The focus order follows a logical top-to-bottom reading sequence. Upon successful join, the app provides an audible confirmation through the screen reader and a haptic vibration pattern, ensuring the user receives clear, non-visual feedback that the action was completed.

---

## QS-09: High Latency on Coaching Marketplace Search

- Quality Attribute: Performance, usability.
- App Status & Context: Daniel is browsing the Coaching Marketplace from campus using the university's Wi-Fi network. The marketplace contains over 50 registered coaches across multiple sports. The database query joins coach profiles, ratings, availability slots, and sport categories.
- Change in Context: Daniel applies three simultaneous filters (sport: calisthenics, rating ≥ 4.0, available this week) and the backend must execute a complex filtered query against the full coach dataset while the campus network introduces 200 ms of additional round-trip latency.
- System Reaction: The app displays a shimmer skeleton of coach cards within 300 ms of the filter action so the interface never appears frozen. The backend resolves the filtered query using indexed fields and returns a paginated first batch (10 results) within 1 second. As Daniel scrolls, additional pages are fetched lazily in the background. If the response exceeds 3 seconds due to network degradation, the app shows a cached version of the last successful results with a discrete "Results may be outdated" badge and retries the query silently.

---

## QS-10: Concurrent Split-Payment Race Condition

- Quality Attribute: Resilience, data consistency.
- App Status & Context: A team of five players is registering for a tournament using the split-payment feature. Four members have already completed their individual payments, and the fifth payment is being processed.
- Change in Context: The fifth player's payment confirmation and a simultaneous tournament-capacity update arrive at the backend at the same time. The tournament has exactly one spot left, and another team's final payment is also completing concurrently.
- System Reaction: The backend uses a transactional lock on the tournament's remaining capacity before confirming any team registration. The first team whose final payment clears the lock gets the spot and receives a confirmation. The second team's transaction is gracefully rolled back: all five members receive a refund notification, and the team is placed on the tournament waitlist with priority. No money is lost and no double-booking occurs.

---

## QS-11: Data Usage Optimization on Mobile Network

- Quality Attribute: Performance, usability.
- App Status & Context: A student is browsing community feeds and challenge videos while commuting on the bus using a limited mobile data plan (no Wi-Fi). The feed contains a mix of text posts, images, and embedded workout videos.
- Change in Context: The app detects that the device is connected to a cellular network instead of Wi-Fi, and the user's data consumption is increasing as they scroll through media-heavy content.
- System Reaction: The app automatically activates its data-saver mode: images are loaded at reduced resolution with a "Tap to load full quality" option, videos display a thumbnail with a play button instead of auto-playing, and background sync tasks (such as telemetry uploads and cache pre-fetching) are deferred until the device reconnects to Wi-Fi. A small indicator in the status bar shows "Data Saver ON". The user can override this behavior in settings if they prefer full-quality loading.

---

## QS-12: Real-Time Notification Delivery Under High Event Load

- Quality Attribute: Availability, scalability.
- App Status & Context: It is the first day of a major university sports week. Sofia has published eight tournaments simultaneously, and Daniel has announced three coaching sessions. Over 200 students are active on the app within a 30-minute window.
- Change in Context: The system must deliver push notifications for tournament openings, match reminders, coaching confirmations, and community announcements to hundreds of devices simultaneously, creating a burst of outbound notification traffic that exceeds typical daily volume by 10x.
- System Reaction: The notification service uses a message queue to buffer outbound notifications and processes them in prioritized batches: time-sensitive alerts (match starting in 10 minutes, payment confirmations) are dispatched first, while informational notifications (new community post, challenge trending) are delivered in a secondary wave. All notifications are delivered within 30 seconds of their trigger event. If the push notification provider reports delivery failures for specific devices, the system falls back to in-app notification badges so no user misses critical updates.

---

# 10. Team Member Contributions

> Each team member reports their individual contributions to this sprint. This information is used alongside repository activity (milestones, issues, pull requests, commits) to compute the team multiplier.

---

## Member 1 – Andrés Charry 

- Created Value-Data (VD) Map (shared with Sebastian Rodriguez)
- Defined and classified Business Questions Type 1–5
- Documented Repository Management and Kanban Usage

---

## Member 2 – Sebastian Rodriguez

- Created Value-Data (VD) Map (shared with Andrés Charry)
- Developed PAS Matrix — Problems, Alternatives, Solutions
- Designed and uploaded Context Canvas Diagram 

---

## Member 3 – Juan Cardenas

- Documented Design Decisions Justification
- Defined Core User Personas
- Sprint Retrospective (shared with Santiago Prieto)

---

## Member 4 – Santiago Prieto

- Documented Data Sources and Data Collection Strategy
- Defined Quality Scenarios QS-01 to QS-06
- Sprint Retrospective (shared with Juan Cardenas)

---

## Member 5 – Julian Gonzalez

- Created Empathy Maps for Key Users
- Defined Problem Statement and Proposed Mobile Solution

---

## Member 6 – Juan Hernandez

- Defined Analytics Persona
- Defined Functional Scenarios FS-01 to FS-04
- Included Ethical Analysis Section

---

# 11. Ethics Video


**Video link:** [Sprint 1 Ethics Reflection – YouTube / OneDrive / Google Drive](PASTE_LINK_HERE)


---