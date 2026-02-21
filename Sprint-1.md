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
3. What is the average time between consecutive coaching sessions?

**Justification:** This question is classified as Type 2 (Direct user experience improvement) because it focuses on understanding the user's natural booking cycle to enhance engagement without being intrusive. By calculating the average time gap between sessions, the app can identify the precise moment a student is likely to need a follow-up. This insight allows the system to send personalized, timely push notifications.

> **Feedback Q3:** Good Type 2 question. The answer (a time interval) is measurable and directly translates into a user-facing action (sending a reminder notification at the right moment). The justification clearly explains how the answer improves the user experience. Well structured.

4. How many sport event recommendations are opened by the users weekly?

**Justification:** This question is classified as Type 2 (Direct user experience improvement) because it focuses on how users interact with a specific feature of the app (event recommendations) and helps evaluate its effectiveness in engaging users. By measuring how often recommendations are opened, we can see if the feature is relevant and attractive and make improvements to enhance personalization, visibility, or content quality, improving the user experience.

> **Feedback Q4:** This question could be better classified as **Type 3** (feature analysis) rather than Type 2. The justification itself says "make improvements to enhance personalization" and "see if the feature is relevant" — this is evaluating whether a feature works well, which is exactly what Type 3 is about. For Type 2, the answer should be presented **directly to the user** in the app (e.g., a recommendation). Here, the answer (a count) is used internally by the team to evaluate the recommendation engine, not shown to the user.
>
> **Suggested Q4:** For a given user near a specific campus zone, are there open sport events in the next 2 hours that match their preferred sport and skill level? If yes, then we can send a push notification recommending that event.
>
> **Justification:** This is a proper Type 2 question because the answer is presented **directly to the user** in the app as a personalized notification. The data sources are internal (user profile, event schedule, skill ranking) and contextual (location, time). The answer helps the user discover relevant nearby activities without manual searching, directly enhancing their daily experience. The yes/no format is valid here because it validates the hypothesis: "if conditions are met, send a recommendation."

5. Which factors during a football match (number of participants, duration, location, or skill level) are associated with higher post-match satisfaction ratings?

**Justification:** This question is classified as Type 2 because it focuses directly on improving the user experience rather than measuring technical performance or business growth. To answer it, the app would collect data such as match characteristics (number of participants, duration, location, skill level) and user satisfaction ratings after the match. By analyzing the relationship between these variables, the team can identify which conditions lead to better user experiences. The purpose of this question is not to create new features or predict long-term business metrics, but to refine how matches are organized and recommended in order to increase user satisfaction.

> **Feedback Q5:** Careful with the subjective attribute "higher" — you should define a scale for satisfaction (e.g., 1–5 stars) so the analytics engine can measure it. Also, this question leans more toward **Type 3** than Type 2: the justification says "refine how matches are organized and recommended," which implies changing or updating a feature (matchmaking/recommendation logic), not presenting information directly to the user. For a proper Type 2, the answer should translate into something the user sees (e.g., "Based on your preferences, we recommend matches with 10 players").
>
> **Suggested Q5:** Based on a student's free time blocks today (from their synced academic schedule), which available sport sessions can the app recommend that fit within those gaps? The recommendation is shown directly to the user on their home screen.
>
> **Justification:** This is a proper Type 2 question because the output — a list of recommended sessions — is presented directly to the user inside the app. The data sources are internal (user schedule, event calendar, location) and the answer is concrete and actionable. It improves the daily user experience by reducing decision time and increasing activity adoption, which is the core purpose of Type 2 questions.

6. How does user activity fluctuate throughout the academic semester phases?

**Justification:** This question is classified as Type 2 (Direct user experience improvement) because it focuses on optimizing the scheduling of events to match the students' real-life availability. By analyzing activity trends across different moments of the academic calendar (e.g., midterms, finals, break weeks), the Sports Center Coordinator can identify "high-stress" and "valley" periods.

> **Feedback Q6:** This question is **misclassified as Type 2**. The justification says the answer is used by a "Sports Center Coordinator" to plan events — this means the output is not presented directly to the user in the app. This is closer to **Type 4** (benefits from data), where internal stakeholders use aggregated data for strategic decisions. For it to be Type 2, the answer would need to be shown to the user (e.g., "Activity is low this week — here are events designed for exam season"). Also, define what "activity" means concretely (sessions joined, app opens, matches played).
>
> **Suggested Q6:** How many days have passed since a user last joined a sport session? If more than 5 days, then the app sends a personalized re-engagement notification with suggested upcoming events matching their sport preferences.
>
> **Justification:** This is a proper Type 2 question because the answer triggers a direct user-facing action — a push notification with curated content. The data source is internal (session logs, user profile). The threshold (5 days) eliminates subjectivity, and the yes/no format is valid because it validates the hypothesis: "If inactive for more than 5 days, send a re-engagement notification." This directly improves the user's daily experience by helping them stay active.

## Type 3 Questions (4 Questions)
7. Which top missing functionalities or sports are users searching for the most?

**Justification:** This question is classified as Type 3 (New or updated features) because it uses behavioral data to drive the product roadmap. Instead of guessing what to build next, the team analyzes the "search friction" — specifically terms that return zero results. This provides direct evidence of market demand within the student population.

> **Feedback Q7:** The question has a logical issue: a user cannot search for a "missing functionality" — they search for a sport or feature they expect to exist. Rephrase to something like: *"Which search terms entered by users return zero results most frequently?"* This makes it measurable and avoids the subjective notion of "missing." The Type 3 classification is correct — zero-result searches inform which features or sports to add.
>
> **Suggested Q7:** Which search terms entered by users return zero results most frequently? The top 10 zero-result terms per month inform the product roadmap for adding new sports or features.
>
> **Justification:** This is a well-structured Type 3 question because the answer (a ranked list of search terms) is measurable, objective, and directly informs the decision to add new features or sports to the app. The data source is internal (search logs). The output is not shown to the user but is used by the product team to prioritize development, which is exactly the purpose of Type 3.

8. Do users who receive performance-based recommendations (lineup suggestions, running pair suggestions, calisthenics feedback) participate in more sport activities than those who do not?

**Justification:** This question is classified as Type 3 (New or updated features) because it evaluates the impact of a specific feature (performance-based recommendations). It helps determine whether this functionality increases participation in sports activities, providing evidence to decide whether the feature should be maintained, improved, scaled, or potentially redesigned based on its measurable effect on engagement.

> **Feedback Q8:** Careful — this is a **yes/no question** and, per the guidelines, yes/no questions are only valid if they validate a hypothesis with context. You should either (a) provide the hypothesis context (e.g., "If yes, then we scale the recommendation engine to all sports"), or (b) rephrase it to avoid yes/no: *"How much does participation increase for users who receive performance-based recommendations compared to those who do not?"* This yields a measurable percentage/ratio instead of a binary answer. Also, "more" is a subjective attribute — define a threshold or metric.
>
> **Suggested Q8:** What is the percentage difference in weekly sport session participation between users who receive performance-based recommendations and users who do not? If the difference exceeds 15%, then the recommendation engine should be expanded to all sports.
>
> **Justification:** This is a proper Type 3 question because the answer (a percentage difference) is measurable and objective, and the hypothesis context is explicit: expand the feature if impact exceeds 15%. This eliminates the yes/no and subjectivity issues. The data source is internal (recommendation logs, participation records). The output informs whether to scale, maintain, or redesign the recommendation feature.

9. Do users that can propose or participate in sport events and challenges of sports different from those included in the app (i.e., football, running, calisthenics) tend to use those features more?

**Justification:** This question is classified as Type 3 because it evaluates the impact of a specific functionality (the ability to create or join events and challenges for non-core sports). It analyzes whether access to this feature influences engagement levels, helping determine if the feature adds value, should be expanded, refined, or deprioritized based on its measurable effect on usage.

> **Feedback Q9:** Same issue as Q8 — this is essentially a **yes/no question** with the subjective attribute "more." Rephrase to make it measurable: *"What is the weekly event/challenge participation rate for non-core sports compared to core sports (football, running, calisthenics)?"* This gives a concrete ratio the analytics engine can compute, and directly informs whether to expand the non-core sport offering. The Type 3 classification is correct.
>
> **Suggested Q9:** What is the weekly event creation and participation rate for non-core sports (e.g., table tennis, volleyball, swimming) compared to core sports (football, running, calisthenics)? If non-core sports reach at least 20% of core sport engagement, then the team should invest in dedicated UI sections for those sports.
>
> **Justification:** This is a proper Type 3 question because the answer (a ratio/percentage) is concrete and measurable, and the hypothesis context defines a clear action threshold (20%). The data source is internal (event logs, participation records). The output directly informs whether to expand the app's sport offering and allocate design resources to non-core sports.

10. _(pending)_

> **Suggested Q10:** Which of the current core functionalities (Clan feed, matchmaking, event creation, coaching marketplace, challenges) has the lowest average weekly usage per active user? If any functionality falls below 1 interaction per week per user, the team should consider redesigning or removing it.
>
> **Justification:** This is a proper Type 3 question because it evaluates the adoption of existing features to decide whether to update, redesign, or remove them. The answer is a ranked list of features by average weekly usage — fully measurable and objective. The data source is internal (feature interaction logs). The explicit threshold (1 interaction/week/user) avoids subjectivity and provides a clear decision criterion.

## Type 4 Questions (2 Questions)
11. How does app usage vary across the university faculties?

**Justification:** This question can be classified as Type 4 (Benefits from data) because it goes beyond simply measuring usage and enables strategic decision making based on behavioral patterns across faculties. By analyzing how app usage varies, the university can identify participation gaps, detect inequities in engagement and uncover opportunities for targeted interventions, ensuring that sports initiatives are aligned with actual demand and institutional goals such as equity and student well-being.

> **Feedback Q11:** Good Type 4 classification — the data benefits an external stakeholder (the university) for strategic decisions, not the end user directly. However, be more specific about what "usage" means (DAU, sessions joined, events created) so the analytics engine can measure it. Also, consider the **privacy implications** mentioned in the guidelines: segmenting usage by faculty could expose personal data about students' academic programs. Make sure this is covered in terms & conditions.

12. _(pending)_

> **Suggested Q12:** What are the most common sport activity patterns (sport type, time of day, group size) per faculty? This aggregated data can be shared with the university's wellness department to design targeted programs, or with sports equipment brands to offer faculty-specific promotions.
>
> **Justification:** This is a proper Type 4 question because the main beneficiary is not the end user but a third party — the university wellness department or commercial partners. The data source is internal (user activity logs, faculty metadata). The answer provides strategic insight for external stakeholders, and the team must ensure this is disclosed in the app's terms and conditions to comply with privacy guidelines.

## Type 5 Questions (2 Questions)
13. How often do users who join a running session participate again within the same week?

**Justification:** This question is classified as Type 5 because it combines multiple analytical dimensions. First, it requires telemetry data (Type 1), such as user IDs, timestamps of participation, and session records, in order to measure frequency and recurrence. Second, it relates to direct user experience improvement (Type 2), since recurring participation indicates that users found value and satisfaction in the running session. Finally, it provides strategic business insight (Type 4), as repeated participation is directly linked to user retention and long-term engagement, which are essential for the sustainability of the app.

> **Feedback Q13:** Good Type 5 question — the justification correctly explains how it combines Type 1 (telemetry), Type 2 (UX improvement), and Type 4 (retention insight). The question is measurable (frequency count within a time window). However, the Type 2 component is weak: how exactly would the answer be presented **to the user** in the app? You should clarify this — e.g., "If a user hasn't returned within 3 days, send a reminder with suggested sessions." Without that, it's more Type 1 + Type 4 than a true Type 5.

14. _(pending)_

> **Suggested Q14:** For users who participate in coaching sessions, what is the average performance improvement (measured as rank change) after 4 sessions, and does this improvement correlate with higher retention (continued app usage 30 days later)?
>
> **Justification:** This is a proper Type 5 question because it spans multiple types: Type 1 (telemetry — tracking rank changes and session counts), Type 2 (user experience — if coaching improves performance, the app can show users a "progress report" after every 4 sessions), Type 3 (feature evaluation — the answer informs whether coaching is effective enough to maintain or expand), and Type 4 (business insight — retention data can be shared with coaching partners to demonstrate value). The data sources are internal (coaching logs, rank history, retention metrics). The answer is fully measurable (rank delta, retention percentage) with no subjective attributes.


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