# MS6 Optional Deliverable

**Course:** ISIS-3510: Construcción de Aplicaciones Móviles
**Deadline:** February 28th - 5:00am

---

## 1. Value Proposition
> **Note:** This section focuses on going deeper into your single idea to truly understand the value proposition.

### Core Value
Our app eliminates the coordination chaos that prevents university students from staying physically active. It centralizes the entire sports lifecycle — from finding a partner for a casual match during a 45-minute class gap, to organizing a full-scale tournament with live brackets and split payments — into a single, purpose-built mobile platform. The core value lies in **reducing friction to zero**: instead of messaging five WhatsApp groups, chasing Nequi screenshots, and hoping someone responds in time, a student can open one app and instantly find a match, join a community, track their ranking, or discover an AI-recommended activity tailored to their available time and location.

### Competitive Differentiation
Unlike existing alternatives (WhatsApp groups, Instagram DMs, Excel spreadsheets for tournament management), our solution is differentiated by:

1. **Skill-Based Matchmaking & Rankings:** An objective, data-driven ranking system replaces subjective self-descriptions ("I'm intermediate"). Performance data from matches and challenges build a student's profile, enabling matchmaking with peers of similar skill levels — reducing frustration and increasing game quality.

2. **Integrated Tournament Management:** Real-time digital brackets that update instantly, automated notifications for upcoming matches, and a split-payment system where a team registration is only confirmed once every member has paid their individual share. This removes the "captain's financial risk" entirely.

3. **AI-Powered Activity Recommendations:** Context-aware suggestions based on available time gaps, GPS location, sport preferences, and performance history. No other campus tool offers this level of personalization for spontaneous physical activity.

4. **Verified Coaching Marketplace:** An algorithmic credibility system that converts raw performance data (win/loss ratios, tournament rankings, sessions delivered) into transparent quality signals. This eliminates the "instructor lottery" problem where students rely on luck or word-of-mouth to find qualified coaches.

5. **Community-Driven Ecosystem (Clans):** Dedicated communication feeds for sport communities with pinned announcements, event publishing, and leaderboards — replacing the chaos of group chats where messages get lost.

---

## 2. UI/UX Design
> **Note:** This section defines the crucial visual and functional aspects of the app's interface to gather feedback for MS7 and the overall GUI.

### 2.1 Colour Palette and Rationale

* **Palette:**

| Color                  | Hex Code  | Tailwind Token     | Swatch                                                |
| ---------------------- | --------- | ------------------ | ----------------------------------------------------- |
| Primary (Navy Blue)    | `#012567` | `primary`          | 🟦                                                     |
| Secondary (Mint Green) | `#D9F0EE` | `secondary`        | 🟩                                                     |
| Tertiary (Teal)        | `#2F8C89` | `tertiary`         | ![teal](https://via.placeholder.com/20/2F8C89/2F8C89) |
| Background             | `#FFFFFF` | `background`       | ⬜                                                     |
| Foreground (Text)      | `#0F172A` | `foreground`       | ⬛                                                     |
| Muted                  | `#F1F5F9` | `muted`            | 🔲                                                     |
| Muted Foreground       | `#64748B` | `muted-foreground` | 🔳                                                     |

* **Rationale:** The palette draws from Universidad de los Andes' institutional identity. The deep **navy blue (`#012567`)** establishes authority and trust — essential for a university-branded platform. The **mint green (`#D9F0EE`)** provides a fresh, energetic contrast that evokes health and vitality, suitable for a sports-oriented app. The **teal (`#2F8C89`)** acts as the primary action color (CTAs, FAB button, progress bars, highlights), offering enough contrast against both light and dark backgrounds for accessibility compliance. The neutral grays ensure readability and visual hierarchy without competing with the brand colors.

### 2.2 Typography

* **Primary Font:** **Archivo** (via Google Fonts) — Used for all headings (`h1`–`h6`), section titles, navigation labels, and card titles. Archivo's condensed, bold weight and uppercase styling create a strong, athletic visual identity that communicates energy and competition.

* **Secondary Font:** **Inter** (via Google Fonts) — Used for all body text, descriptions, labels, metadata, and form inputs. Inter's exceptional on-screen legibility at small sizes (11px–14px) makes it ideal for the information-dense mobile interface.

* **Data Font:** **Bebas Neue** (via Google Fonts) — Used exclusively for numerical data displays: percentages, rankings, scores, and statistics. Its tall, narrow letterforms allow large numbers to be displayed prominently without consuming excessive horizontal space (e.g., progress percentages, leaderboard positions).

### 2.3 Icons and Images

* **Icons:** The app uses the **Phosphor Icons** library (v2.1.10), a flexible icon family with 6 weight variants. The prototype primarily uses:
  - `duotone` weight for informational/decorative icons (map pins, clocks, targets)
  - `fill` weight for active navigation states and emphasis
  - `bold` weight for interactive elements (carets, close buttons)
  - `regular` weight for inactive states

  **Key icons used throughout the prototype:**

  | Icon                                                                   | Usage                                                                               |
  | ---------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
  | `House`                                                                | Home navigation tab                                                                 |
  | `Trophy`                                                               | Challenges tab, tournaments, leaderboards                                           |
  | `GameController`                                                       | Play tab (highlighted center button, dynamically alternates with other sport icons) |
  | `UsersThree`                                                           | Social/Communities tab, member counts                                               |
  | `Student`                                                              | Coaches tab                                                                         |
  | `SoccerBall`, `Basketball`, `TennisBall`, `PersonSimpleRun`, `Barbell` | Sport identifiers on cards and filters                                              |
  | `UserCircle`                                                           | User profile access in the Top App Bar                                              |
  | `Bell`, `MagnifyingGlass`, `Sliders`                                   | Secondary actions (notifications, search, filters) in the Top App Bar               |
  | `SealCheck`                                                            | Verified Athlete badge on coaches                                                   |
  | `Fire`                                                                 | Activity streaks, leaderboard headers                                               |
  | `Lightning`                                                            | Quick actions, live match indicators                                                |
  | `PushPin`                                                              | Pinned announcements in Clan Feeds                                                  |
  | `Crown`                                                                | Top athletes, admin roles                                                           |
  | `Plus`                                                                 | Floating Action Button (FAB)                                                        |

* **Images:** The current prototype uses abstract color-coded avatars (initials-based, e.g., "JM" for Julián Martínez) rendered with the `secondary` background and `primary` text colors. This approach ensures consistent visual identity without external image dependencies while maintaining fast load times — critical for the performance quality scenarios (QS-06, QS-09).

### 2.4 UI Prototype

> **Requirement:** The UI must be already proposed. Ensure all images uploaded are clear and readable, not pixelated.

The functional prototype is built as a Vite + React + TypeScript web application styled with TailwindCSS, simulating a mobile-first experience within a `max-w-md` (448px) container. It can be run locally:

```bash
npx vite
# Opens at http://localhost:3000/
```

Or with the Vercel deployment:
[AndesSports](https://deportesuniversidadapp.vercel.app/)

**Prototype Screens:**

| Screen          | Component               | Key Features                                                                                                                                                                                           |
| --------------- | ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Home**        | `Home.tsx`              | Hero banner with stats, Quick Activity AI recommendations (FS-06), Recommended for You events, active challenges, upcoming matches                                                                     |
| **Challenges**  | `RetosComunidad.tsx`    | Type filters (Individual/Team), sport filters with icons, difficulty badges (Beginner/Intermediate/Advanced), progress bars, leaderboard with user highlight (FS-04)                                   |
| **Play**        | `Play.tsx`              | Sport selection grid, modality picker (Casual/Tournament/Training), match search with progress animation and results list, integrated match creation wizard pre-filled with the selected sport (FS-01) |
| **Social**      | `Comunidades.tsx`       | Community/Clan cards with member counts, tabbed detail (Feed/Channels/Members), Clan Feed with pinned posts, roles, and Top Athletes (FS-09)                                                           |
| **Coaches**     | `Profesores.tsx`        | Coach cards with Verified Athlete badge (FS-11), sport filter, reviews, performance metrics (sessions/wins/rank), WhatsApp contact, booking flow (FS-02)                                               |
| **Profile**     | `PerfilUsuario.tsx`     | Community rankings with progress bars, match history with result badges, earned badges grid (FS-10), dark mode toggle                                                                                  |
| **Tournaments** | `Torneos.tsx`           | Tournament list with capacity bars, live bracket visualization, team registration with split-payment progress (FS-05, FS-07)                                                                           |
| **Weather**     | `Clima.tsx`             | Weather conditions and forecast relevant for outdoor activities                                                                                                                                        |
| **Strava**      | `ConexionStrava.tsx`    | Integration with Strava for syncing running/cycling data                                                                                                                                               |
| **History**     | `HistorialPartidos.tsx` | Full match history log                                                                                                                                                                                 |

### 2.5 Navigational Patterns

The app follows a **Dynamic Top App Bar + Bottom Navigation Bar + Swipe Navigation** pattern, providing an intuitive, gesture-friendly mobile experience:

**Dynamic Top App Bar:**
A persistent header that adapts to the current screen context, providing a title, subtitle, and contextual action buttons (e.g., Search, Filters, Notifications). On the Home screen, the Top App Bar includes the `UserCircle` icon representing the user profile access.

**Bottom Navigation Bar (5 tabs):**
1. **Home** (`House` icon) — Landing screen with dashboard-style overview
2. **Retos** (`Trophy` icon) — Challenges and community competitions
3. **Play** (Dynamic Sports icon) — **Highlighted center tab** with elevated teal button, dynamically rotating through sport icons to emphasize activity discovery.
4. **Social** (`UsersThree` icon) — Communities and Clans
5. **Profes** (`Student` icon) — Coaching marketplace

**Swipe Navigation & Gestures:**
- Users can navigate between the main bottom tabs by swiping horizontally left or right across the screen, mimicking native OS gesture flows.
- Tab transitions use slide-in/slide-out animations (`animate-slide-in-left`, `animate-slide-in-right`) to visually reinforce the horizontal spatial relationship of the tabs.

**Stack Navigation (secondary screens accessed from within tabs):**
- **Profile**, **Torneos**, **Weather**, **Strava**, **History** → accessed via quick access chips or Top App Bar actions leading to dedicated views without the Top App Bar to maximize focus.

**Floating Action Button (FAB):**
A persistent teal `+` button positioned at `bottom-24 right-6` serves as a contextual creation trigger. It intelligently hides on downward scroll to maximize screen real estate, and reappears on upward scroll. Depending on the active tab:
- On **Home** → Expands into a **Speed Dial** offering contextual actions: "Sorpréndeme" (🎲 for random AI activity recommendations), "Conectar Dispositivos" (🔗 for Strava sync), and "Agendar Partido" (📅 for the match creation wizard).
- On **Challenges** → opens "New Challenge" creation form
- On **Social** → opens "New Community" creation form
- On **Coaches** → opens "Request Coach" form

**Modal Navigation:**
Detail views (community detail, challenge detail, coach profile, tournament bracket, team registration) use **full-screen modals** with backdrop blur (`bg-black/40 backdrop-blur-sm`), a close button (`X` icon, top-right), and smooth transitions. This pattern avoids deep navigation stacks and keeps the user anchored to their current tab context.

**Transitions and Micro-Animations:**
- Tab content uses slide animations and `animate-fadeIn` (0.3s ease-out) for smooth entry
- Cards use `active:scale-[0.98]` for tactile press feedback
- Progress bars animate with `transition-all duration-1000` for smooth value changes
- FAB uses `active:scale-95` for responsive touch feedback, fading out seamlessly when scrolling