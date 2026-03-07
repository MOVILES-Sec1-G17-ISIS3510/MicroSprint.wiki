# MS7 – Deliverable

**Course:** ISIS-3510: Construcción de Aplicaciones Móviles
**Deadline:** March 7th – 5:00am
**Team Members:** Andrés Charry, Sebastian Rodriguez, Juan Cardenas, Manuel Prieto, Julian Gonzalez, Juan Hernandez

---

# 1. Value Proposition — Smart & CAS Features

> At this point we have one consolidated idea. This section deepens the value proposition by explaining how **smart features** and **CAS (Context-Aware System) features** generate value for our users.

## 1.1 Core Value Proposition (Recap)

Our app — **UniAndes Sports** — eliminates the coordination chaos that prevents university students from staying physically active. It centralizes the entire sports lifecycle into a single, purpose-built mobile platform: from finding a partner for a casual 45-minute class-gap match, to organizing a full-scale tournament with live brackets and split payments. The core value is **reducing friction to zero** — instead of messaging five WhatsApp groups, chasing Nequi screenshots, and hoping someone responds in time, a student opens one app and instantly finds a match, joins a community, tracks their ranking, or discovers an AI-recommended activity tailored to their available time and location.

---

## 1.2 How Smart Features Generate Value

Smart features are functionalities that analyze user data to generate meaningful insights and recommendations. These features help users improve their sports performance and make better training decisions. Our app implements three concrete smart features, one per core sport:

### 3.1 Running Performance Analysis
For runners, the app collects activity data including running time, distance, pace, and heart rate (when available via a connected device or wearable). Using this data, the system generates:
- **Personalized training recommendations** based on the user's pace history and performance trends
- **Suggested running challenges** matched to the user's current fitness level
- **Progress tracking and performance feedback** that shows improvement over time (e.g., "Your average pace improved by 8% over the last 2 weeks")

This directly addresses **PAS P10** (lack of objective feedback during independent training) and **PAS P7** (decreasing motivation due to lack of visible progress). Instead of relying on how they "feel" or watching random YouTube tutorials, runners get data-driven insights that keep them motivated and training correctly. This feature is also a core driver of the **premium subscription tier**, since advanced analytics and detailed feedback are gated behind Pro access.

### 3.2 Football Player Recommendations (NFC Interaction)
For football players, the app introduces an **NFC-based participation system**. When players arrive at a match, they tap their phones using NFC to register their attendance. The system then reads each player's stored sports profile — physical characteristics, position history, match results, and skill metrics — and generates:
- **Recommended playing positions** based on each player's strengths
- **Suggested team compositions** that balance the two sides for a fair match
- **Tactical suggestions** adapted to the group's collective profile

This generates value by addressing **PAS P8** (mismatched expectations and unbalanced teams) and **PAS P5** (exhausting match organization). The NFC tap replaces manual attendance tracking and WhatsApp coordination, and the smart team composition removes the subjective "captains picking players" dynamic that often creates unfair or frustrating matches.

### 3.3 AI Exercise Feedback for Calisthenics
For calisthenics practitioners, the app allows users to **upload photos or short videos of their exercises**. Using AI-based posture and movement analysis, the system can:
- **Detect posture mistakes** (e.g., incorrect push-up form, improper plank alignment)
- **Suggest better exercise techniques** with specific corrective cues
- **Recommend repetitions or alternative exercises** based on detected difficulty and form quality

This directly solves **PAS P10** (students practicing alone with no objective feedback) and **PAS P6** (boring and repetitive workouts). Instead of imitating others or following generic online content, students receive personalized technique corrections that reduce injury risk and accelerate improvement. This is also a **premium feature** — standard users can log their calisthenics sessions, but AI video analysis is unlocked with a Pro subscription.

---

## 1.3 How CAS (Context-Aware System) Features Generate Value

CAS features adapt the app's behavior based on the user's situational context — time, location, device state, connectivity, and academic calendar phase. They generate value by making the app feel **proactive rather than passive**:

### Time-Adaptive Quick Activity (FS-06 — CAS core feature)
The app continuously reads the user's GPS location and cross-references it with the live schedule of nearby campus facilities. When a student is near "La Caneca" with 45 free minutes, the system doesn't just suggest any activity — it suggests a **5v5 match starting in 10 minutes that needs exactly one more player**. The recommendation is only generated when the context is right: right location + right time window + matching skill level. This is pure context-awareness replacing the manual coordination frustration of **PAS P5** and **PAS P9**.

### Semester Phase Engagement Adaptation (BQ Type 5)
The notification engine adjusts its behavior based on the **academic calendar phase**. During exam periods, it promotes shorter stress-relief activities (e.g., a 20-minute calisthenics session) rather than multi-hour tournament registrations. During the first weeks of semester, it promotes community discovery and onboarding challenges. The system reads the institutional context to align its content strategy with what students actually need at each academic moment.

### Low-Battery & Offline-Aware Workout Tracking (QS-04, QS-07)
When the app detects low battery or loss of connectivity during an active workout session, it automatically adjusts its data collection behavior — reducing GPS polling frequency, caching performance data locally, and deferring uploads. The user doesn't lose their session data. The app is **aware of the device's physical context** and degrades gracefully rather than failing — critical for the outdoor training use case.

### Data-Saver Mode on Cellular Network (QS-11)
When the app detects the user is on mobile data rather than Wi-Fi, it automatically switches to a bandwidth-efficient mode: lower-resolution images, no auto-play video, and deferred background syncs. This context-aware behavior ensures the app remains usable and respectful of students' limited data plans during commutes or off-campus activity.

### Waitlist Activation on Cancellation (FS-12)
When a participant cancels within a certain time window before a match, the system detects that the event's viability is at risk and immediately triggers the **waitlist flow** — contacting the next person in queue with a 30-minute acceptance window — without any manual intervention from the organizer. The app reacts to a change in event context (roster dropping below required count) proactively.

---

# 2. Native Prototype — Implemented Views

This is the base for our future native prototype: https://deportesuniversidadapp.vercel.app/ 


> **Team size:** 6 members → **Required views: 2 × 6 = 12 implemented native screenshots**
>
> The 6 core screens are: **Home**, **Retos (Challenges)**, **Play**, **Social**, **Profes (Coaches)**, and **User Profile**. Each screen is shown across 2 scrolled screenshots to cover its full content, totaling 12 view presentations.
>
> The prototype is deployed natively on **two platforms in parallel**:
> - **Flutter** — handled by Julian Gonzalez, Sebastian Rodriguez and Manuel Prieto
> - **Kotlin (Android)** — handled by Andrés Charry, Sebastian Rodriguez and Juan Cardenas
>
> Both implementations follow the same design system defined below.

---

## 2.1 Colour Palette and Rationale

| Color | Hex Code | Role |
|---|---|---|
| Primary – Navy Blue | `#012567` | Brand authority, headers, nav active state, profile card background |
| Secondary – Mint Green | `#D9F0EE` | Card backgrounds, sport icon containers, tags, avatar backgrounds |
| Tertiary – Teal | `#2F8C89` | CTAs, FAB button, progress bars, active nav tab highlight, badges |
| Background | `#FFFFFF` | Screen backgrounds |
| Foreground | `#0F172A` | Primary text |
| Muted | `#F1F5F9` | Inactive tabs, dividers, skeleton loaders |
| Muted Foreground | `#64748B` | Secondary text, metadata, placeholders, subtitles |

**Rationale:** The palette is anchored to **Universidad de los Andes' institutional identity**. Navy blue (`#012567`) signals trust and institutional authority — visible in the profile card header and community feature cards. Mint green (`#D9F0EE`) provides a fresh, health-oriented contrast suitable for a sports app, used as the avatar and sport icon background throughout all screens. Teal (`#2F8C89`) serves as the primary action color — it achieves WCAG AA contrast against both light and dark backgrounds, ensuring accessibility compliance (QS-08). The neutral gray range ensures readability without competing with brand colors.

---

## 2.2 Typography

| Role | Font | Usage |
|---|---|---|
| Display / Headings | **Archivo** | Screen titles (`Home`, `Retos`, `Play`, `Social`, `Profesores`), section headers (`QUICK ACTIVITY`, `OPEN MATCHES`, `TRENDING NOW`), card titles |
| Body / UI | **Inter** | Descriptions, subtitles, form labels, metadata, coach specialties, community descriptions |
| Data / Numbers | **Bebas Neue** | Rankings (`#12`, `#5`), stats (`68%`, `5:23 MIN/KM`), challenge percentages (`35%`, `60%`), streak counters (`7 DAYS`, `3 ACTS`) |

Archivo's condensed bold weight communicates athletic energy — visible in every screen title. Inter's legibility at small sizes makes it ideal for the information-dense cards in Retos, Play, and Profes. Bebas Neue allows large numerical data to be displayed prominently without consuming horizontal space, as seen in the Profile stats bar and challenge progress percentages.

---

## 2.3 Icons

The prototype uses the **Phosphor Icons** library. Icons applied across the implemented views:

| Icon | Screen | Usage |
|---|---|---|
| `House` (filled) | All screens | Home tab — active state |
| `Trophy` (filled) | All screens | Retos tab — active state |
| `SoccerBall`, `TennisBall`, `Basketball` | Play, Home | Sport identifiers on match cards and filter chips |
| `PersonSimpleRun` | Home, Retos | Running activity and challenge cards |
| `Barbell` | Home, Retos | Calisthenics activity cards |
| `UsersThree` (filled) | All screens | Social tab — active state; member count labels |
| `Student` (filled) | All screens | Profes tab — active state |
| `UserCircle` | Home, Profile | Top App Bar profile access |
| `Bell` | Home, Social | Notification badge (red count overlay) |
| `MagnifyingGlass` | Retos, Play, Profes, Social | Search action in Top App Bar |
| `Sliders` | Play, Profes | Filter action in Top App Bar |
| `CalendarBlank` | Home, Retos | Event date indicator on recommendation cards |
| `Clock` | Home, Retos, Play | Duration indicators on activity and challenge cards |
| `MapPin` | Home | Location on Quick Activity cards |
| `Fire` | Social | "Trending Now" section header |
| `SealCheck` | Profes | Verified Athlete badge on coach cards |
| `Plus` | All screens | Floating Action Button |
| `CaretRight` | Home, Play | Navigation arrow on match and upcoming event cards |
| `Moon` | Profile | Dark mode toggle |

---

## 2.4 Images and Illustrations

All avatar components use an **initials-based system** (e.g., "JM" for Julián Martínez, "CM" for Carlos Mendez) rendered with the mint green background (`#D9F0EE`) and navy text (`#012567`). This approach ensures:
- Consistent visual identity without external image dependencies
- Fast load performance on campus Wi-Fi and mobile data (relevant to QS-09, QS-11)
- Fallback safety in case a user hasn't uploaded a photo

Sport category cards use **solid teal gradient blocks** with the corresponding Phosphor sport icon centered and color-coded sport containers (green for soccer, orange for basketball, yellow for tennis) providing instant visual differentiation across the Play and Home screens.

---

## 2.5 Navigational Patterns

### Bottom Navigation Bar (5 tabs)
Persistent across all primary screens. Active tab shows a filled icon + teal label. The **Play tab** uses an elevated circular teal button as the center anchor, with a dynamically rotating sport icon (soccer ball, basketball, tennis ball, barbell) to emphasize activity discovery.

| Tab | Icon | Screen |
|---|---|---|
| Home | House | Dashboard with AI recommendations and upcoming matches |
| Retos | Trophy | Challenges feed with leaderboard and difficulty filters |
| Play | Dynamic sport icon (elevated) | Match finder and open match list |
| Social | UsersThree | Communities and Clans discovery |
| Profes | Student | Training statistics |

### Top App Bar
Dynamic header adapting to each screen context:
- **Home:** Shows `UNIANDES SPORTS` brand label + `UserCircle` (profile) + `Bell` (notifications with red badge)
- **Retos / Play / Social / Profes:** Shows screen title + contextual actions (`MagnifyingGlass`, `Sliders`, `CalendarBlank`)
- **Profile:** Shows `← Back` arrow + dark mode toggle (`Moon` icon)

### Stack / Modal Navigation
Detail screens — coach profile, community detail, challenge detail, match detail, profile — are pushed as full-screen views from within any tab. The Profile view uses a full-bleed **navy header** with stats bar before transitioning to the white tabbed content area (Rankings / History / Badges).

### Floating Action Button (FAB)
Persistent teal `+` button, bottom-right position. Context-sensitive behavior per active tab:
- **Home:** Expands into a Speed Dial with *Sorpréndeme*, *Conectar Dispositivos*, *Agendar Partido*
- **Retos:** Opens "New Challenge" creation form
- **Social:** Opens "New Community / Clan" creation form
- **Profes:** Opens "Offer Coaching" or "Request Coach" form

---

## 2.6 Implemented Native Views

> All screenshots below are captured from the native app running on device/simulator. Images are organized by screen, with 2 scroll sections per screen (= 12 total view presentations for a team of 6).

---

### View 1 — Home Screen (Scroll Section 1 of 2)

**Functional Scenarios covered:** FS-06 (Quick Activity AI Recommendation)
**CAS/Smart features visible:** Time-adaptive activity recommendations based on location + profile; live participant count on match cards; streak tracking

**Description:** The top of the Home screen opens with the `UNIANDES SPORTS` brand label and a personalized greeting. Two stat cards display the user's **activity streak (7 DAYS)** and **weekly activity count (3 ACTS)** in Bebas Neue. A horizontal chip row provides quick access to Weather, Strava, Match History, and Tournaments. The **QUICK ACTIVITY** section follows — the CAS core feature — presenting three ranked AI-generated suggestions based on the user's profile and current schedule: a *30-min Interval Run* (matches running goal), a *Calisthenics Challenge* (trending in community), and a *5v5 Soccer* match with 1 spot left.

Flutter Screen:

![Home Screen — Top / Quick Activity](screenshot_home_1.png)

Kodlin Screen:

![Home Screen — Top / Quick Activity](screenshot_home_1.png)

---

### View 2 — Home Screen (Scroll Section 2 of 2)

**Functional Scenarios covered:** FS-04 (Active Challenges), FS-01 (Join open match), FS-03 (Recommended events)
**CAS/Smart features visible:** Urgency indicator on last soccer spot; challenge progress bars; "Recommended For You" personalized event cards; "Upcoming Matches" contextual schedule

**Description:** Scrolling down reveals the **5v5 Soccer – 1 spot left!** urgent join card (La Caneca, starts in 10 min). Below it, **ACTIVE CHALLENGES** shows the user's enrolled challenges with teal progress bars and Bebas Neue percentages (35% on 100K Running Challenge, 42% on 30-Day Push-ups). The **RECOMMENDED FOR YOU** section presents event cards with sport tag chips, community name, date, and available spots in teal. The **UPCOMING MATCHES** section closes the screen with a chronological list of the user's confirmed matches.

Flutter Screen:

![Home Screen — Challenges / Recommended / Upcoming](screenshot_home_2.png)

Kodlin Screen:

![Home Screen — Challenges / Recommended / Upcoming](screenshot_home_2.png)

---

### View 3 — Retos / Challenges (Scroll Section 1 of 2)

**Functional Scenarios covered:** FS-04 (Challenge feed with difficulty filtering)
**CAS/Smart features visible:** Difficulty badges (Beginner/Intermediate/Advanced) tied to user's skill profile; community-driven leaderboard

**Description:** The Retos screen opens with the sub-brand label "COMPETE Y MEJORA" and a Top App Bar with search and calendar filter actions. Challenge cards display: sport icon (color-coded container), challenge name, type badge (Individual/Team), difficulty badge (green = Beginner, orange = Intermediate, red = Advanced), objective (e.g., "20 sets", "Under 25 min"), time remaining, participant count, and a teal progress bar with Bebas Neue percentage. The teal FAB `+` triggers new challenge creation.

Flutter Screen:

![Retos Screen — Challenge Cards with Difficulty Badges](screenshot_retos_1.png)

Kodlin Screen:

![Retos Screen — Challenge Cards with Difficulty Badges](screenshot_retos_1.png)

---

### View 4 — Play / Match Finder (Scroll Section 1 of 2)

**Functional Scenarios covered:** FS-01 (Find and join open matches)
**CAS/Smart features visible:** Real-time player slot counts (7/10, 4/6, 3/4) reflecting live availability

**Description:** The Play screen uses sub-brand label "ENCUENTRA PARTIDO" and the same Top App Bar with search and filter actions. A sport filter chip row (scrollable) allows filtering by Calistenia, Running, and other sports. The **OPEN MATCHES** section lists all currently available matches with color-coded sport icons, match format, time, location, and a live player count badge (e.g., `7/10`). Each card has a `CaretRight` arrow to access match detail and join. The center Play tab icon dynamically rotates through sport icons — in this view showing a tennis ball, reflecting the visible Tennis Doubles card.

Flutter Scrren:

![Play Screen — Open Matches List](screenshot_play_1.png)

Kodlin Scrren:

![Play Screen — Open Matches List](screenshot_play_1.png)

---

### View 5 — Social / Communities (Scroll Section 1 of 2)

**Functional Scenarios covered:** FS-03 (Discover and join communities), FS-09 (Community feed)
**CAS/Smart features visible:** "Trending Now" section surfacing communities with high recent activity; member counts and active chat counts

**Description:** The Social screen uses sub-brand label "TU RED DEPORTIVA." Three filter chips (All / Communities / Clans) appear at the top. The **TRENDING NOW** section features horizontally scrollable navy feature cards showing the community type badge (CLAN / COMMUNITY), name, sport, member count, and active chat count. Below, **DISCOVER MORE** shows a vertical list of community cards with initials-based avatars, description, sport tag, member count, and type badge. The teal FAB `+` triggers community creation.

Flutter Screen:

![Social Screen — Trending Now and Discover More](screenshot_social_1.png)

Kodlin Screen:

![Social Screen — Trending Now and Discover More](screenshot_social_1.png)

---

### View 6 — Social / Communities (Scroll Section 2 of 2)

**Functional Scenarios covered:** FS-03 (Community discovery continued)
**CAS/Smart features visible:** Community type differentiation (Clan vs. Community) for targeted joining

**Description:** Scrolling down on the Social screen reveals additional community cards in the Discover More section. The **Running UniAndes** community card shows 67 members, the COMMUNITY badge, and a brief description ("Runners group for all levels."). The distinction between CLAN (competitive, sport-specific) and COMMUNITY (open, participation-focused) is visually reinforced through the badge label and card layout.

Flutter Screen:

![Social Screen — Additional Community Cards](screenshot_social_2.png)

Kodlin Screen:

![Social Screen — Additional Community Cards](screenshot_social_2.png)

---

### View 7 — Profes / Coaches (Scroll Section 1 of 2)

**Functional Scenarios covered:** FS-02 (Book coaching), FS-11 (Verify coach credibility)
**Smart features visible:** Algorithmic credibility indicators — tournament ranking (`#1 in Soccer`), star rating (4.8), years experience (8), verified badge

**Description:** The Profes screen uses sub-brand label "APRENDE CON EXPERTOS." A sport filter chip row (All Coaches / Soccer / Tennis / Basketball) appears at the top with the active selection in navy. Coach cards display: initials-based avatar with `SealCheck` verified badge, name, sport, hourly rate (in teal), star rating, review count, experience years, tournament ranking position, specialty, and two CTAs — **View Profile** (navy full-width button) and a WhatsApp green phone button. The verified badge signals algorithmically confirmed credibility (addresses PAS P11/P12).

Flutter Screen:

![Profes Screen — Coach Cards with Credibility Indicators](screenshot_profes_1.png)

Kodlin Screen:

![Profes Screen — Coach Cards with Credibility Indicators](screenshot_profes_1.png)

---

### View 8 — Profes / Coaches (Scroll Section 2 of 2)

**Functional Scenarios covered:** FS-02 (Second coach card — Ana Rodriguez)
**Smart features visible:** Second coach profile card showing sport-based credibility differentiation (Tennis vs. Soccer)

**Description:** Scrolling down reveals the second coach card for **Ana Rodriguez** (Tennis, $35/hour), maintaining the same card layout and design system as the first coach. This demonstrates the **scalable card component** that supports the full Coaching Marketplace across multiple sports without visual inconsistency.

Flutter Screen:

![Profes Screen — Second Coach Card](screenshot_profes_2.png)

Kodlin Screen:

![Profes Screen — Second Coach Card](screenshot_profes_2.png)
---

### View 9 — User Profile (Scroll Section 1 of 2)

**Functional Scenarios covered:** FS-10 (View personal profile and rankings)
**Smart features visible:** Objective, data-driven community rankings (replaces subjective self-assessment); stat bar with matches, win rate, avg pace, streak in Bebas Neue

**Description:** The Profile view uses a **full-bleed navy header** as the profile card background. The initials avatar (JM) appears on the mint green background, with the user's full name in Archivo bold, university, semester, and program in Inter. A stats bar below shows MATCHES (34), WIN RATE (68%), AVG PACE (5:23 MIN/KM), and STREAK (7D) — all in Bebas Neue on the navy background. Below the header, a segmented tab control offers Rankings / History / Badges. The Rankings tab is active, showing **COMMUNITY RANKINGS** with a card per community: sport icon, community name, sport tag, ranking position in teal Bebas Neue (`#12 of 67`), and a teal progress bar labeled "Top 18%".

Flutter Screen:

![Profile Screen — Header, Stats Bar, and Community Rankings](screenshot_profile_1.png)

Kodlin Screen:

![Profile Screen — Header, Stats Bar, and Community Rankings](screenshot_profile_1.png)

---

### View 10 — User Profile (Scroll Section 2 of 2)

**Functional Scenarios covered:** FS-10 (Profile rankings continued — second community)
**Smart features visible:** Second community ranking card (UniAndes Football Club, #5) demonstrating multi-sport objective ranking

**Description:** Scrolling down on the Rankings tab reveals the second community card for **UniAndes Football Club**, showing ranking position `#5` in Bebas Neue teal. This demonstrates the user's multi-sport presence tracked by the platform, with each ranking independently calculated from match performance data. The profile header remains sticky, keeping the nav context visible as the user scrolls through their rankings.

Flutter Screen:

![Profile Screen — Second Community Ranking Card](screenshot_profile_2.png)

Kodlin Screen:

![Profile Screen — Second Community Ranking Card](screenshot_profile_2.png)

---

## 2.7 Design System Summary

| Aspect | Decision | Applied In |
|---|---|---|
| Primary Color | Navy `#012567` | Profile header, community feature cards, active filter chip, View Profile button |
| Action Color | Teal `#2F8C89` | FAB, progress bars, active nav tab, ranking numbers, Join/CTA buttons, streaks |
| Background Accent | Mint `#D9F0EE` | Avatar backgrounds, sport icon containers, card backgrounds |
| Heading Font | Archivo (bold) | All screen titles and section headers |
| Body Font | Inter (regular/medium) | Card descriptions, metadata, coach details, community descriptions |
| Data Font | Bebas Neue | Stats (68%, #12, 7 DAYS, 5:23 MIN/KM), challenge percentages, rankings |
| Icons | Phosphor Icons v2.1.10 | All UI icons — duotone decorative, fill active state, bold interactive |
| Avatars | Initials + mint bg + navy text | All user and community avatar components |
| Navigation | Bottom nav (5 tabs) + dynamic Top App Bar + FAB Speed Dial | All primary screens |
| Transitions | Slide-in/out between tabs; slide-up for modals; fadeIn (0.3s) for cards | All screen transitions |
| Native Platforms | Flutter (iOS/Android) + Kotlin (Android) | Parallel deployments, same design system |

---

## 2.8 Native Deployment

The prototype is implemented and deployed natively on two platforms:

**Flutter (Cross-Platform)**
- Deployed on: Android Emulator
- Members responsible: Julian Gonzalez, Sebastian Rodriguez and Manuel Prieto

**Kotlin (Android Native)**
- Deployed on: Android Emulator / physical device
- Members responsible: Andrés Charry, Sebastian Rodriguez and Juan Cardenas

Both implementations share the same design tokens (colors, typography, spacing) and follow the navigational patterns defined in Section 2.5. Screenshots in Section 2.6 were captured from the running native builds.

---

# 3. Team Member Contributions

| Member | Contributions to MS7 |
|---|---|
| Andrés Charry | Value Proposition — Smart Features section; Kodlin deployment of Home screen, Login and User (Views 1–2-9-10) |
| Sebastian Rodriguez | Value Proposition — CAS Features section; Flutter deployment of Retos screen and Social screen (Views 3-5-6) |
| Juan Cardenas | Design System documentation (Sections 2.1–2.5); Kotlin deployment of Retos screen and Social screen (Views 3-5-6) |  
| Manuel Prieto | Navigational Patterns documentation; Flutter deployment of Home screen, Login and User (Views 1–2-9-10) |
| Julian Gonzalez | Profes screen implementation and play screen of Flutter (Views 4-7-8); Wiki formatting |
| Juan Hernandez | Profes screen implementation and play screen of Kodlin (Views 4-7-8); Design System Summary table |