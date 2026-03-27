# Drift — AI-Powered A-Z Itinerary Planner

**Status:** Product plan approved. Technical plan v1 — Awaiting review.

---

## Decisions Made

| Decision                                | Choice                                                     |
| --------------------------------------- | ---------------------------------------------------------- |
| Name                                    | Drift                                                      |
| Quick plan shortcut                     | Yes                                                        |
| Itinerary editing (drag/reorder/manual) | In V1                                                      |
| Multi-city trips                        | In V1                                                      |
| Content moderation                      | Not needed for V1                                          |
| AI                                      | Gemini Flash (free) for everything, Claude as upgrade path |
| Backend                                 | Hono on Cloudflare Workers (separate repo)                 |
| Frontend                                | Next.js + shadcn + Tailwind on Vercel                      |
| Database                                | Supabase (Auth + Postgres)                                 |
| Autocomplete                            | Mapbox Geocoding (free)                                    |
| Maps                                    | Mapbox GL JS (free)                                        |
| Target                                  | Global travelers, mobile-first                             |
| Monetization                            | Free forever, affiliate + in-app booking commissions       |
| In-app booking                          | In V1 (flights, hotels, experiences — embedded checkout)   |
| Gamification / Lore system              | In V1 (challenges, points, levels, rewards)                |
| During-trip companion                   | In V1 (live tracking, notifications, check-ins)            |

---

## 1. Product Name Options

Abstract, one-word, startup-grade — not fluffy/AI-sounding:

| Name    | Domain check needed         | Why it works                                                   |
| ------- | --------------------------- | -------------------------------------------------------------- |
| Drift   | drift.travel / getdrift.app | Evokes wandering, exploration — not corporate                  |
| Roam    | roam.so / getroam.app       | Travel-adjacent without being literal, memorable               |
| Slate   | slate.travel                | Clean, implies a blank slate you fill with plans               |
| Wayfind | wayfind.app                 | Implies navigation + discovery, one compound word              |
| Tread   | tread.travel                | Footsteps, paths, grounded — works for local-first positioning |
| Stint   | stint.app                   | Short for "a stint somewhere" — punchy, unique                 |
| Amble   | amble.travel                | Means to walk at a relaxed pace — fits the "local friend" vibe |
| Verso   | verso.travel                | Latin root meaning "to turn / journey" — elegant, abstract     |

**Recommendation:** Drift or Roam — both are one-syllable, instantly memorable, and don't scream "AI travel bot."

---

## 2. One-Line Positioning

> "Plan it. Book it. Live it. Complete the lore. — Your entire trip, from first search to last photo, in one app."

**The differentiator in one sentence:** Other travel apps help you plan OR book OR navigate. Drift is the full ecosystem — AI-generated hour-by-hour itineraries with in-app booking, a live trip companion that rides with you, and a gamification layer of destination-specific "lore" challenges that turn sightseeing into an adventure with real rewards.

**Why we're different from TripAdvisor:** TripAdvisor is a review database you search before you leave. Drift is an ecosystem you live inside — before, during, and after the trip. You plan with AI, book everything in-app, get live guidance on the ground, complete lore challenges for points and discounts, post proof photos, level up, and unlock rewards. TripAdvisor stops at "here's a list of restaurants." Drift doesn't stop until you're home with stories to tell.

---

## 3. Target Audience

**Primary:** Global travelers, any origin → any destination.

### User Personas

- **The Planner** — Spends 20+ hours researching a trip across Reddit, blogs, YouTube, and Google Maps. Wants someone to just do all that work for them with better results.
- **The Spontaneous Traveler** — Books flights on impulse, lands with no plan. Needs a full itinerary generated in 30 seconds.
- **The Group Organizer** — Planning a friends/family trip and needs a shareable, opinionated plan everyone can rally around.
- **The Budget Optimizer** — Wants to maximize experiences per dollar. Cares deeply about real pricing and local alternatives to tourist traps.

**Not targeting (V1):** Business travelers, luxury concierge seekers, travel agents.

---

## 4. User Flow — The Full Journey

### Step 1 — The Hook (Destination + Origin)

- Single hero input: "Where do you want to go?"
- Autocomplete any city, town, region, or country on earth
- Origin auto-detected from IP, shown as editable secondary field
- No other fields. This screen is pure wanderlust — not a form.

### Step 2 — Travel Dates

- Date range picker
- Auto-calculates trip duration and displays it ("6 nights, 7 days")
- Silently triggers background data fetches: transport options, weather/climate data for those dates

### Step 3 — Transport Mode (Origin → Destination)

- Cards showing available transport modes between origin and destination
- Each card: icon, estimated duration, estimated price range, and carbon footprint indicator
- Examples: Direct flight / Connecting flight / Overnight bus / Train + bus combo / Ferry
- User picks one. This determines Day 1 arrival logistics.
- Prices shown as ranges only (e.g., ₹8,000–12,000) — not live bookable prices. Live booking links come at the end.

**Why here and not at the end:** The AI needs to know HOW you arrive (airport at 6am vs bus stand at 7am) to plan Day 1 correctly.

### Step 4 — Traveler Profile (Visual Quiz, Not a Form)

Each sub-step is a full-screen card with large tap targets and smooth transitions:

**A. Your Group**

- Solo / Couple / Friends / Family (with kids under 12? toggle)
- Number of travelers

**B. Budget Tier** — Three tiers shown with real daily spend examples:

- **Budget** — $30–60/day · Hostels, street food, public transport
- **Mid-range** — $80–150/day · Guesthouses, restaurants, taxis
- **Luxury** — $200+/day · Boutique hotels, fine dining, private transfers
- (Examples adjust to destination purchasing power)

**C. Travel Pace**

- Slow — 2–3 things/day, long lunches, wandering
- Balanced — 4–5 highlights/day, efficient but not rushed
- Packed — see everything, sleep when you're home

**D. Getting Around**

- Walk everywhere
- Mix of walking + rides
- Prefer taxis/cars

**E. Food Preferences** — Multi-select: Veg only / Eats everything / Halal / Vegan / No spicy / Seafood lover / Street food fanatic. Plus: allergy text field

**F. Where You Sleep** — Hostel dorm / Private hostel / Guesthouse / Mid-range hotel / Boutique hotel / Luxury resort / Airbnb/local home

**G. Your Vibe** (Multi-select moodboard with destination photography) — Adventure & outdoors / History & culture / Food & drink / Nightlife / Spiritual & temples / Art & architecture / Nature & wildlife / Photography / Shopping & markets / Wellness & spa / Music & festivals / Off the beaten path

**H. Accessibility** — Yes/No toggle, opens text field if yes

**I. Specific Requests** — Open text field: "Anything you definitely want to do?" (This is pure gold for AI personalization — "want to see a real Nepali wedding if possible")

### Step 5 — Destination Interests (AI-Generated, Not Preset)

- AI dynamically generates 12–16 interest tiles specific to the destination + user's vibe selections
- Each tile: name, one-line hook, destination-specific photo

Nepal example: Everest Base Camp Trek / Paragliding over Phewa Lake / Boudhanath Stupa at dawn / Newari feast in Bhaktapur / Jungle safari in Chitwan / Sunrise at Nagarkot / Thamel nightlife / Cooking class with a local family

Tokyo would be completely different: Tsukiji outer market breakfast / Robot Restaurant / Meiji Shrine at dawn / Golden Gai bar hopping / Shibuya crossing at night / Teamlab Borderless / Ramen alley crawl

User selects as many as they want → feeds the AI's mandatory experience list

### Step 6 — AI Generation (Live Progress Screen)

- Full-screen experience, NOT a spinner
- Live status messages appear as actual work happens:
  - ✦ Researching Pokhara's best local restaurants...
  - ✦ Mapping Day 1 from Kathmandu Airport...
  - ✦ Checking paragliding availability in October...
  - ✦ Consulting weather for Oct 12–18...
  - ✦ Auditing for must-have local experiences...
- Takes 15–30 seconds. Feels alive and honest.

### Step 7 — The Itinerary + Map View (Core Product Screen)

**Split-panel layout:**

- Left: Scrollable day-by-day itinerary timeline
- Right: Interactive map with pins, routes, and day filters
- Mobile: Itinerary default, floating map toggle

**Day Card Format (what each day looks like):**

```
DAY 3 · Tuesday, 14 Oct · Pokhara
Partly cloudy, 22°C–28°C · Low rain risk
Est. spend today: $65 · Running total: $180

MORNING

07:00  Breakfast — Busy Bee Cafe
       Lake Rd, Lakeside North
       ORDER: Tibetan butter tea + thukpa noodle soup.
       This is a Tibetan refugee-run spot — more authentic
       than anything on the main drag.
       ~NPR 400 · $5 · 45 min · Cash only

07:45  Taxi to Sarangkot
       25 min · NPR 600–800 · $7

08:30  Paragliding — Sunrise Paragliding ★★★★★
       Sarangkot Launch Site
       Rated #1 for 5 years. Ask for Rajan or Kumar —
       they know the thermals for a longer flight.
       Book 2 days ahead (Oct = peak season)
       NPR 8,000 · $95 · 30 min flight
       ☔ Rain backup: International Mountain Museum
       [BOOK →]

09:30  Walk — World Peace Pagoda trail
       2.5km · 45 min · Free
       LOCAL TIP: The viewpoint at the halfway mark at
       9:45am has perfect golden light for photos.
       Most people miss it.
```

**Non-negotiable itinerary rules:**

- **Local food guarantee** — at least one local/street food spot per day, regardless of budget tier
- **Backup plans** — every outdoor activity gets a rain alternative
- **Real transit time** — no teleportation between places; realistic travel times with buffer
- **"Don't miss" audit** — AI checks that signature local experiences aren't missing (Nepal trip without buff momo = flagged)
- **Booking urgency** — "Book 2 weeks ahead" / "Walk-in fine" / "Seasonal: Oct–Apr only"
- **Price running total** — daily estimate + sticky running total at top
- **Local vs tourist flag** — if recommending a popular tourist spot, note the nearby local equivalent
- **Crowd timing** — "Visit at 6am before tour groups" / "Avoid weekends" / "Tuesday lunch is quietest"
- **Neighborhood clustering** — group activities by area per half-day to minimize unnecessary transit

### Step 8 — Book Your Trip (In-App Booking Hub)

**Not affiliate links. Not redirects. Actual booking inside Drift.**

The booking screen is an integrated checkout experience — the user never leaves the app. Every bookable item from the itinerary is collected into a single, organized booking flow.

#### How It Works

- **Flights / Trains / Buses:** Embedded search results from aggregator APIs (Skyscanner, Kiwi.com, 12Go Asia). User selects option → payment within Drift → e-ticket delivered to the in-app trip wallet.
- **Accommodation:** Embedded hotel/hostel search (Booking.com Affiliate API, Hostelworld). Filtered to match the itinerary's destination + dates + budget tier. Book and confirm without leaving the app.
- **Experiences & Activities:** Bookable activities from the itinerary (paragliding, cooking classes, treks) powered by Viator/GetYourGuide widget embeds or API. One-tap booking with the activity details pre-filled.
- **Restaurants:** For reservable restaurants, one-tap reservation via integrated booking (TheFork / OpenTable where available). For walk-in spots, the card just shows "Walk-in · No booking needed."

#### The Booking Cart

All selected bookings consolidate into a trip cart:

```
┌─ YOUR TRIP CART ──────────────────────────────────┐
│                                                    │
│  ✈ DEL → KTM · IndiGo · Oct 12, 06:00am          │
│    ₹8,400 × 2 passengers                  ₹16,800 │
│                                                    │
│  🏨 Hotel Barahi · Pokhara · 4 nights             │
│    ₹3,200/night × 4                       ₹12,800 │
│                                                    │
│  🪂 Sunrise Paragliding · Oct 14                  │
│    ₹7,600 × 2                             ₹15,200 │
│                                                    │
│  🍳 Cooking Class · Bhaktapur · Oct 16            │
│    ₹2,100 × 2                              ₹4,200 │
│                                                    │
│  ─────────────────────────────────────────────     │
│  TRIP TOTAL                                ₹49,000 │
│  That's ~$580 for 2 people, 7 days                │
│                                                    │
│  [BOOK EVERYTHING →]                               │
└────────────────────────────────────────────────────┘
```

#### Revenue Model

Drift earns commission on every in-app booking — same affiliate percentages as before, but with dramatically higher conversion because the user never leaves to complete the purchase. Expected conversion lift: 3-5x vs external deep links.

#### Fallback for Non-Partner Venues

If a venue isn't on any booking platform, the activity card shows a "Call to book" button with the phone number, or a "Visit website" link. Never a dead end.

---

## 5. Map Experience

### Pin System by Category

- 🟠 Food & drink
- 🔵 Attraction / sightseeing
- 🟣 Bookable experience
- 🟢 Nature / outdoor
- 🟡 Transport hub
- ⚫ Accommodation

### Interactions

- **Day filter tabs** — click "Day 3" to isolate Day 3 pins + route
- **Scroll sync** — map follows as you scroll the itinerary
- **Pin click** — mini popup: activity name, time, cost, tip snippet
- **Route lines** — dotted for walking, solid for vehicles, different color per day
- **Fly-to animations** when jumping between days

---

## 6. Post-Generation Features

| Feature             | Description                                                                                               |
| ------------------- | --------------------------------------------------------------------------------------------------------- |
| Regenerate a day    | "Not feeling Day 3" → AI regenerates just that day                                                        |
| Swap activity       | Replace one activity with an AI-suggested alternative (see Alternatives Panel below)                      |
| Add/remove days     | Extend or shorten the trip                                                                                |
| "Surprise me"       | Toggle: AI adds one unexpected hidden gem per day                                                         |
| Export to PDF       | Clean, printable version of the full itinerary                                                            |
| Share link          | Public URL with read-only itinerary view                                                                  |
| Save to profile     | Requires account — saved in user's trip library                                                           |
| Adjust pace         | "This day feels too packed" → AI redistributes activities, moves some to lighter days or suggests removal |
| Book from itinerary | Every bookable activity has an in-app "Book" button — no redirects                                        |

### The Alternatives Panel — "Don't Like It? Swap It."

Every activity card in the generated itinerary has a **"See alternatives"** button. Tapping it reveals a slide-up panel showing 3-4 AI-curated alternatives for that time slot, considering:

- Same category (if the slot is food → alternatives are food; if it's a temple → alternatives are cultural/historical)
- Same neighborhood cluster (to avoid blowing up transit times)
- Different vibe (if the original is a popular tourist spot, at least one alternative is an off-the-beaten-path local pick)
- Budget-appropriate (stays within the user's selected budget tier)

```
┌─ ALTERNATIVES FOR 08:30 · Day 3 ─────────────────┐
│                                                    │
│  CURRENT: Paragliding — Sunrise Paragliding        │
│  NPR 8,000 · $95 · 30 min flight                  │
│                                                    │
│  ─── OR TRY ──────────────────────────────────     │
│                                                    │
│  1. Zip-lining at Sarangkot ⚡                     │
│     NPR 3,500 · $42 · 20 min · Less intense       │
│     [SWAP →]                                       │
│                                                    │
│  2. Sunrise hike to Sarangkot viewpoint 🌄         │
│     Free · 90 min · The view paragliders see,      │
│     from the ground. Peak golden hour at 6:45am.   │
│     [SWAP →]                                       │
│                                                    │
│  3. Mountain Flight (Yeti Airlines) ✈              │
│     NPR 15,000 · $180 · 1 hr · See Everest from   │
│     a plane window. Once-in-a-lifetime.            │
│     [SWAP →]                                       │
│                                                    │
│  4. Suggest something else... (AI generates new)   │
└────────────────────────────────────────────────────┘
```

**One-tap swap:** User taps "SWAP →" and the itinerary updates instantly — timeline adjusts, map pin moves, transit times recalculate, daily spend updates. No regeneration needed for the full day.

**"Too packed" detector:** After generation, the AI flags days that have >6 activities or >10 hours of scheduled time with a subtle banner: "This day is packed. Tap any activity to see lighter alternatives or remove it." The user is always in control of the pacing — never stuck with a rigid plan.

---

## 7. The In-Trip Ecosystem & Drift Lore (Gamification)

Drift is not just a planner; it is an active companion during the trip. The "Live Mode" and "Drift Lore" system turn a static itinerary into an interactive, rewarding game. This is the core differentiator that makes Drift an ecosystem rather than a utility.

### During-Trip Companion (Live Mode)

- **Live Timeline:** On day one, the itinerary switches to "Live Mode." It highlights the current activity, provides an ETA and transit options to the next, and sends push notifications for upcoming bookings.
- **Dynamic Adjustments:** If you check off a location late, the AI silently recalculates the rest of the day, suggesting skips if you are running out of time.
- **Location Check-ins:** Arrive at a destination to check in, unlocking the ability to complete Lore challenges.

### Drift Lore & Side Quests

To make trips memorable, Drift generates destination-specific "Lore"—challenges and side quests that force users to interact with the local culture, get off their phones, and "touch grass."

**Types of Quests:**

- **Destination Lore:** Culturally specific, historically relevant activities. (e.g., "Spin all the prayer wheels at Swayambhunath clockwise," "Eat a bowl of authentic Pho from a plastic-stool vendor in Hanoi.")
- **Touch Grass / Get a Life Quests:** Prompts designed to pull users out of the "tourist bubble" and into the present moment. (e.g., "Leave your phone on DND for 2 hours in a local park," "Have a 5-minute conversation with a local shop owner without buying anything.")
- **Dad Lore Side Quests:** Wholesome, slightly unhinged side activities that make for great stories back home.

### Photo Proof & Gamification Loop

1. **Complete the Quest:** The user accepts a Lore challenge while standing at the geofenced location.
2. **Post Photo Proof:** To claim the points, the user must snap a real-time photo of the completed quest directly in the app (or upload a photo with valid location metadata).
3. **Earn XP & Level Up:** Every approved photo grants XP toward the global progression system (Wanderer → Pathfinder → Drifter → Legend).
4. **Unlock Real Discounts:** Reaching new levels provides tangible, real-world rewards:
   - **Level 3 (Drifter):** 5% discount on all in-app experience bookings.
   - **Level 5 (Legend):** No booking fees on your next flight, plus the ability to unlock "Mythic" tier destination quests.
5. **The Lore Feed:** A TikTok-style or Instagram-story-style social feed inside Drift where users browse photo proofs of successfully completed Lore from other travelers in the same city.

---

## 8. User Profiles & Community Library

### User Profiles

- Sign up / sign in (email + Google/Apple social login)
- Profile: name, avatar, home city, travel style summary
- "My Trips" dashboard — all generated itineraries, organized by date
- Trip status: Upcoming / Completed / Draft

### Public Itinerary Library

- All itineraries are public by default — browsable by anyone
- Private itineraries = paid feature (part of Pro plan)
- Browse/search by: destination, duration, budget tier, vibe tags, season
- Each public itinerary shows: destination, duration, budget, vibe tags, traveler type, map preview
- "Use this plan" button — clone someone's itinerary as a starting template, then customize
- Upvote/save system — popular itineraries surface higher
- SEO goldmine: every public itinerary is an indexed page (e.g., "/itinerary/pokhara-6-days-mid-range-adventure")

### Community Benefits

- **Social proof** — new users see thousands of real itineraries before even signing up
- **Content flywheel** — every user generates free, indexable content
- **Discovery** — "I didn't know I wanted to go to Rishikesh until I saw someone's yoga retreat itinerary"

---

## 9. Monetization Strategy

**Philosophy:** Free forever for core product. Monetize through value-adds and affiliate revenue.

### Revenue Stream 1: Affiliate Commissions (Passive, from Day 1)

| Partner Type                       | Commission            | How                                               |
| ---------------------------------- | --------------------- | ------------------------------------------------- |
| Experiences (Viator, GetYourGuide) | 8–12% per booking     | "Book" buttons on itinerary activity cards        |
| Hotels (Booking.com, Agoda)        | 4–5% per booking      | Pre-filled deep links in "Book Your Trip" section |
| Flights (Skyscanner, Kiwi.com)     | CPA per click/booking | Transport card links                              |
| Travel insurance                   | 15–25% per policy     | Upsell in pre-trip checklist                      |

This is zero-effort recurring revenue — every itinerary generated is a potential commission surface. At scale, even a 2% booking conversion on thousands of daily itineraries is significant.

### Revenue Stream 2: Freemium Pro Plan

| Feature                         | Free       | Pro ($8/month or $60/year) |
| ------------------------------- | ---------- | -------------------------- |
| Itinerary generation            | Unlimited  | Unlimited                  |
| Public itineraries              | ✅         | ✅                         |
| Private itineraries             | ❌         | ✅                         |
| PDF export                      | 1/month    | Unlimited                  |
| Regenerate days                 | 2 per trip | Unlimited                  |
| "Surprise me" hidden gems       | ❌         | ✅                         |
| Collaborative editing           | ❌         | ✅                         |
| Priority AI generation (faster) | ❌         | ✅                         |
| Ad-free experience              | ❌         | ✅                         |
| Offline itinerary access        | ❌         | ✅                         |

### Revenue Stream 3: Sponsored Placements (V2+)

- Local businesses (restaurants, tour operators, hotels) can pay to be featured as "Sponsored" recommendations in itineraries for their destination
- Clearly labeled, never replacing organic recommendations — added as a "Sponsored local pick" alongside the AI's genuine recommendation
- Priced per impression or per booking

### Revenue Stream 4: B2B / White-Label (V3+)

- Travel agencies license the itinerary engine to generate plans for their clients
- Corporate travel teams use it for company retreat planning
- Tourism boards use it to promote their destination with curated itineraries

### Revenue Timeline

- **V1 launch:** Affiliate links only (passive, zero effort)
- **3 months post-launch:** Introduce Pro plan once there's user traction to convert
- **6+ months:** Sponsored placements if there's destination-specific demand
- **12+ months:** B2B conversations if the engine proves itself

---

## 10. The "Local Intelligence" Differentiator

This is the core product moat. What makes this feel like a local friend planned your trip:

### Signals the AI Uses for "Local-First" Recommendations

- **Real foot-traffic data** — venues where locals actually go (check-in density), not just high-rated tourist spots
- **Community intelligence** — insights from Reddit travel threads, travel forums, local blogs ("don't take taxis from the bus stand, walk 200m north for half price")
- **Timing intelligence** — when to visit to avoid crowds, which days are quietest, seasonal openings/closings
- **The local food mandate** — every day includes at least one genuinely local food experience, even for luxury travelers
- **Tourist trap callouts** — if recommending a famous spot, note whether it's tourist-heavy and offer a local alternative nearby
- **Festival/event awareness** — if Dashain falls during a Nepal trip, the plan adapts (some shops close, unique experiences unlock)
- **Neighborhood-level specificity** — not "go to Thamel" but "the alley behind Mandala Street after 9pm is where the live music bars are"

### The Two-Pass Quality System

- **Pass 1:** AI generates the full itinerary
- **Pass 2:** A second AI review audits for: missing signature experiences, unrealistic travel times, food repetition, days that are too packed or too light, budget drift, and tourist-trap creep

This two-pass approach is the single biggest quality differentiator vs every other AI travel product.

---

## 11. What Competitors Get Wrong (And How This Wins)

| Competitor            | What they do                      | Where they fail                                                                                                                              | How we win                                                                                  |
| --------------------- | --------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| TripAdvisor AI        | AI trip planner on top of TA data | Generic top-10 lists, no timestamps, no local depth. It's a review database, not a companion. You leave the app the moment your trip starts. | Full ecosystem: plan → book → live companion → gamification. You never leave Drift.         |
| Wanderlog             | Trip planner + map                | Manual planning, AI is bolted on, no local intelligence, no booking, no during-trip features                                                 | AI-first with in-app booking, live trip companion, and lore challenges                      |
| Google Trips (sunset) | Auto-organized trip info          | No opinions, no local depth, no food recommendations, no engagement layer                                                                    | Opinionated plans + gamified experiences that make trips memorable                          |
| ChatGPT / Gemini      | Ask for a travel plan             | Generic, no map, no pricing, hallucinated names, zero engagement — a one-shot text dump                                                      | Structured output with real data, live map, in-app booking, lore challenges during the trip |
| Layla AI              | AI travel planner                 | Pretty but shallow — 3 bullet points per day, no booking, no during-trip value                                                               | 10x more detail, in-app booking, live companion, gamification layer                         |

**The pitch:** "Other travel apps help you plan. Drift helps you plan, book, explore, and earn — before, during, and after your trip. Complete destination-specific lore challenges, post proof photos, earn points, unlock discounts, and actually live your trip instead of just staring at a checklist."

---

## 12. Key Product Principles

1. **Ecosystem, not a tool** — Drift isn't a planner you abandon after booking. It's your companion before, during, and after the trip.
2. **Local > Tourist** — every recommendation must pass "would a local be embarrassed by this?"
3. **Details over generics** — "Dal Bhat at Momos & More, Lakeside St, open 7am, cash only, NPR 300" beats "try local food"
4. **Honest pricing** — real ranges, not aspirational minimums
5. **Respect time** — timestamps must be realistic with actual travel time, not teleportation
6. **Flexible, not rigid** — every activity has alternatives. The user controls pacing. Never feel locked into a plan.
7. **Progressive disclosure** — onboarding collects just enough, AI fills the gaps intelligently
8. **Every itinerary is content** — public by default = SEO flywheel + social proof
9. **Make it memorable** — gamification and lore challenges transform sightseeing into stories worth telling
10. **Book inside, never outside** — every bookable item is one tap away, no redirects, no leaving the app
11. **Free to use, expensive to leave** — the product is free, but your saved trips, points, level, history, and preferences create lock-in

---

## 13. MVP Feature Scope (Full V1)

### Included in V1

- [ ] Full onboarding flow (Steps 1–8) with personalization quiz
- [ ] AI itinerary generation with structured day-by-day output
- [ ] Two-pass AI quality audit
- [ ] Day cards with timestamps, pricing, local tips, backup plans
- [ ] Interactive Mapbox map with pins, day filter, route lines, scroll sync
- [ ] Dynamic destination interest tiles (AI-generated)
- [ ] Weather data per day in itinerary
- [ ] Transport mode selection with estimated pricing
- [ ] **Alternatives panel** — every activity shows 3-4 swappable alternatives
- [ ] Post-generation actions: regenerate day, swap activity, add/remove day, adjust pace
- [ ] **In-app booking** — flights, hotels, experiences booked inside Drift (embedded checkout)
- [ ] Trip booking cart with consolidated checkout
- [ ] **During-trip companion** — live itinerary tracking, notifications, check-in at locations
- [ ] **Drift Lore** — destination-specific challenges with points, levels, and rewards
- [ ] **Photo proof posts** — upload photos of completed challenges/places visited for points
- [ ] **Gamification system** — XP, levels (Wanderer → Pathfinder → Drifter → Legend), level-gated discounts
- [ ] **Lore feed** — social feed of completed challenges and trip photos from the community
- [ ] PDF export
- [ ] Share link (public URL)
- [ ] User accounts (sign up, login, profile with level/points display)
- [ ] "My Trips" dashboard
- [ ] Public itinerary library (browse, search, clone)
- [ ] Currency conversion (local + home currency)
- [ ] Mobile-responsive design

### Deferred to V2

- [ ] Pro subscription plan + payment processing
- [ ] Private itineraries (paid feature)
- [ ] Collaborative editing (invite companions)
- [ ] Sponsored placements
- [ ] Offline/PWA mode
- [ ] WhatsApp/Telegram bot
- [ ] B2B/white-label
- [ ] Crowd timing heatmap on map
- [ ] Lore creator tools (let locals submit challenge ideas)
- [ ] Team/group lore challenges (complete as a group)
- [ ] Leaderboards (per destination, global)

---

## 14. Success Metrics (What "Working" Looks Like)

| Metric                                  | Target (3 months post-launch)           |
| --------------------------------------- | --------------------------------------- |
| Itineraries generated                   | 10,000+                                 |
| Return users (generated 2+ itineraries) | 25%+                                    |
| Public itinerary library size           | 5,000+                                  |
| Affiliate click-through rate            | 5%+ on booking links                    |
| Average onboarding completion rate      | 70%+ (start Step 1 → reach Step 7)      |
| Share rate                              | 15%+ of itineraries shared              |
| Organic search traffic                  | Growing from indexed public itineraries |

---

## 15. Open Questions / Decisions Still Needed

1. **Product name** — shortlist provided above (Drift, Roam, Slate, Verso, etc.). Need to check domain availability and pick one.
2. **Onboarding length vs completion rate** — the 9-part traveler profile is thorough but long. Should we offer a "Quick plan" option that skips to interests with smart defaults? **Recommendation:** Yes, offer both paths.
3. **Itinerary editing granularity** — should users be able to edit individual time slots (drag to rearrange, change times) or only regenerate/swap via AI? **Recommendation:** AI-powered swap/regen only in V1, manual drag-edit in V2.
4. **Multi-city trips** — V1 supports single destination only. Multi-city (e.g., "Nepal + Thailand in 2 weeks") is a V2 feature. Confirm?
5. **Content moderation for public library** — public itineraries could contain AI-generated content that's inaccurate or inappropriate. Need a flagging/report system. Add to V1 scope?

---

## Updates to the Technical Plan

### 1. Name: Drift ✓

drift.travel / getdrift.app — check domain availability.

### 2. Local Accuracy: The Full Data Strategy

Local accuracy comes from three layers, each with a specific role:

#### Layer 1 — Gemini Flash Training Knowledge (primary, free)

Gemini Flash has been trained on: travel blogs, Reddit (r/travel, r/solotravel, r/Nepal), Lonely Planet editorial, YouTube travel transcripts, local food guides, Tripadvisor review text, and local business websites. For any city that has internet coverage, Gemini already knows:

- Which specific restaurants locals eat at vs tourist strips
- The best time of day to visit a crowded temple
- Which trekking route is overrun and what the alternative is
- What the off-season insider spots are
- Current local dish names, what to order, what to avoid

This isn't Google search — it's distilled knowledge from millions of travel sources, encoded in the model weights. For most destinations on earth (especially any in Asia, Europe, South America, Africa) the quality is genuinely strong. **This is the entire intelligence layer for V1 and it's free.**

#### Layer 2 — TripAdvisor Content API (social proof, free 5k/month)

TripAdvisor's API is not for discovery — it's for **social proof** on cards we already generated. After Gemini recommends "Busy Bee Cafe, Lakeside, Pokhara", we query TripAdvisor by the venue name + location and get back: rating (4.5★), review count (2,341 reviews), and 1-2 review snippets. That gets shown on the activity card as a trust signal.

- **How to get access:** TripAdvisor's Content API does require partnership application, but travel apps are exactly the use case it's designed for. Apply with the MVP URL once live. Free tier: 5,000 API calls/month with attribution requirement (show their logo + link on any content using their data).
- **What it covers:** 8M+ locations in 29 languages, global coverage including Nepal, Vietnam, Georgia, Nigeria — their review corpus is the most international of any platform.
- **What it doesn't:** It's NOT a discovery layer. You're not searching "find restaurants in Pokhara" — you're enriching a specific venue we already know about.

#### Layer 3 — Gemini Grounding with Google Search (upgrade, ~$14/1k, Phase 2)

Once TripAdvisor reviews are in place and affiliate revenue starts, add Google Search grounding on the destination research step. This makes the AI search: "best local restaurants pokhara 2025 site:reddit.com" and "pokhara hidden gems locals recommend" in real-time before generating. Adds current, post-training-cutoff knowledge. Budget: ~$0.014 per itinerary. At 5,000 itineraries/month → $70/month in Phase 2. **This is the quality moat.**

#### OSM Overpass API (coordinate validation, free)

After Gemini generates an activity with a name like "Busy Bee Cafe, Lakeside Pokhara", we run: geocode the address → Mapbox Geocoding returns lat/lng. Backup: Overpass query `[name="Busy Bee Cafe"]` near those coordinates. This prevents wrong pins on the map. Free, no rate limit issues at MVP scale.

#### Summary Table

| Layer           | Source                  | Role                                                     | Cost            | Phase |
| --------------- | ----------------------- | -------------------------------------------------------- | --------------- | ----- |
| AI knowledge    | Gemini Flash (base)     | Primary itinerary intelligence, local tips, crowd timing | Free            | V1    |
| Social proof    | TripAdvisor Content API | Ratings + review count on activity cards                 | Free (5k/month) | V1    |
| Coordinates     | Mapbox Geocoding + OSM  | Validate activity lat/lng for map pins                   | Free            | V1    |
| Real-time intel | Gemini Search Grounding | Post-cutoff knowledge, Reddit-fresh tips                 | ~$14/1k         | V2    |
| POI enrichment  | Yelp / Foursquare       | Hours, photos, price level on cards                      | Evaluate later  | V3    |

### 3. Mapbox Outdoors Style

Use `mapbox://styles/mapbox/outdoors-v12` as the base map style. It shows:

- Terrain shading and elevation contour lines
- Hiking trails and trekking routes
- Natural landmark labels (peaks, valleys, parks, rivers)
- Green spaces, forests, national park boundaries
- Standard roads, POIs, transit overlays

This is perfect for Drift's positioning — most itineraries include outdoor/nature activity, and a topographic map makes the physical context of a trek to Sarangkot or a sunrise hike to a viewpoint immediately legible compared to a flat street map.

While outdoors-v12 is labeled "legacy" vs Mapbox Standard, it renders correctly, is actively served, and the outdoor terrain features are more visually prominent than in Standard. For a travel app, this is the better choice. Can layer on a Mapbox Studio custom style on top for branding (pin colors, label styling) without losing the terrain base.

**Token restriction:** Create a Mapbox token scoped to drift.travel and localhost:3000 only. Server-side geocoding uses a separate secret token.

### 4. "Must Do" Section

A dedicated "Must Do" panel showing 4-6 signature non-negotiable experiences/foods for the destination. Generated by AI, cached per destination. Appears in two places:

#### On the Interest Tiles Screen (Pre-Generation)

Before the user even picks interests, a "Drift's top picks for [Destination]" banner at the top shows the 3-4 things that define this destination culturally. Example for Nepal:

```
YOU CANNOT LEAVE WITHOUT:
🥟  Trying buff momo from a street cart
🏔  Watching sunrise from Nagarkot or Sarangkot
🛕  Walking Boudhanath Stupa (clockwise, dawn)
🪂  Paragliding over Phewa Lake in Pokhara
```

Shows city-specific photography behind each tile. Sets expectations and excitement. Also nudges the user to include these in their selections.

#### On the Generated Itinerary (The "Must Do" Card)

A sticky/pinned card at the top of the itinerary timeline (above Day 1) showing the signature experiences from their specific itinerary. Not a generic list — pulled from the AI-generated output's `signature_experiences_included` field:

```
┌─ MUST DO ON THIS TRIP ──────────────────────────┐
│  ✅ Paragliding — Day 3, 08:30am                │
│  ✅ Buff momo at Asan Market — Day 1, 12:30pm   │
│  ✅ Boudhanath at dawn — Day 2, 06:00am         │
│  ✅ Dal bhat at a local home — Day 5, 19:00pm   │
│  ✓ All 4 must-do experiences included           │
└─────────────────────────────────────────────────┘
```

Each item links to its activity card (tapping scrolls the timeline to it and flies the map to that pin). If a user edits the itinerary and removes a "must do" activity, the card shows it as ⚠ Missing — tap to add back.

#### Data Flow

- `destination_cache` stores `must_dos: []` for each destination — array of `{name, emoji, category, why_its_essential}` — generated once by Gemini, cached 30 days.
- Interest tiles screen fetches from cache → renders "YOU CANNOT LEAVE WITHOUT" banner.
- After generation, the itinerary's `signature_experiences_included` array is cross-referenced against the destination's `must_dos` to build the "Must Do card" state.
- If the AI missed one, the UI flags it as ⚠ Missing and offers to add it.

#### Updated Cost Table

| Component              | Service                        | Cost                                 |
| ---------------------- | ------------------------------ | ------------------------------------ |
| Maps (Outdoors style)  | Mapbox GL JS + outdoors-v12    | $0 (50k loads/month free)            |
| TripAdvisor enrichment | TripAdvisor Content API        | $0 (5k calls/month, apply after MVP) |
| Gemini Grounding       | Gemini Search Grounding        | $0 V1 → ~$70/month V2                |
| Everything else        | (unchanged from previous plan) | $0                                   |

#### Updated Schema

Add to `destination_cache`:

```sql
must_dos: jsonb  -- [{name, emoji, category, why_its_essential, typical_cost_usd}]
```

Add to `itinerary_activities`:

```sql
is_must_do: boolean, default false  -- flagged by AI for Must Do card
```

Add to `itinerary_days`/top-level itinerary:

```sql
must_do_status: jsonb  -- [{must_do_name, activity_id | null, is_included: boolean}]
```

---

## Reddit Integration: Local Intelligence Layer

### Why the Official API, Not Scraping

Scraping Reddit violates their ToS and will get the IP banned within hours. The official Reddit API is free, well-documented, and gives 100 requests/minute — more than enough with aggressive caching. Register a "script" type app at reddit.com/prefs/apps (no user login needed, just server-to-server OAuth client credentials).

### What to Query for Any Destination

| Query                         | Subreddit                             | Sort | Time Window |
| ----------------------------- | ------------------------------------- | ---- | ----------- |
| "{city} tips"                 | r/travel                              | top  | year        |
| "{city} hidden gems"          | r/solotravel                          | top  | year        |
| "{city} food recommendations" | r/travel                              | top  | all         |
| "{city} what to eat"          | r/backpacking                         | top  | year        |
| Top posts                     | r/{destination} (if subreddit exists) | hot  | month       |
| "visiting {city}"             | r/{country}                           | top  | year        |

For Pokhara this yields: r/Nepal (very active), r/travel posts about Pokhara, r/solotravel Pokhara threads. For Tokyo: r/JapanTravel (massive, 800k members), r/japan, r/solotravel. The destination-specific subreddit is the most valuable source because it's locals and frequent visitors discussing specifics, not tourist generics.

### What to Extract from Each Post

- Post title + upvote count (credibility signal)
- Top 5 comments by upvote count, filtered to >20 upvotes
- Strip markdown formatting, truncate to 500 chars per comment
- Deduplicate similar tips before feeding to Gemini
- Cap the total Reddit context at ~3,000 tokens to avoid bloating the Gemini prompt — curate the highest-upvote tips only.

### The Timing Flow (Zero Latency at Generation)

```
Step 1: User types "Pokhara, Nepal" → selects from Mapbox autocomplete
           │
           └─▶ Frontend fires: POST /background/destination-intel
                  (fire-and-forget, no await, no UI feedback)

                  CF Worker endpoint:
                  1. Check destination_cache for "pokhara-nepal" reddit_intel
                  2. If fresh (<7 days): RETURN immediately (no-op, already done)
                  3. If stale/missing:
                     a. Fetch Reddit OAuth token (client credentials, cached 1hr in KV)
                     b. Run 5-6 Reddit API queries in parallel (Promise.all)
                     c. Extract top tips from posts + comments
                     d. Store extracted intel in destination_cache.reddit_intel
                     e. Also trigger Gemini destination research (also fire-and-forget)

Steps 2–5: User spends ~3-5 minutes filling out dates, transport, profile, interests

Step 6: "Generate" button hit
           └─▶ destination_cache already has:
                  - reddit_intel: extracted tips (fetched during Step 1)
                  - destination_research: AI-generated local context
                  - weather: from Open-Meteo (fetched on Step 2)

               All assembled synchronously from cache → Gemini generation starts immediately
               First day streams back in ~1.5s
```

### What the Reddit Intel Looks Like in the Gemini Context Payload

```json
{
  "local_intel": {
    "source": "reddit",
    "fetched_at": "2026-03-19T10:00:00Z",
    "posts": [
      {
        "subreddit": "r/Nepal",
        "title": "Just back from Pokhara — everything I wish I knew",
        "upvotes": 1243,
        "tips": [
          "Book Sunrise Paragliding specifically — others cut corners on safety and flight time",
          "Busy Bee cafe is where locals actually eat, unlike the lakeside tourist strip",
          "Hire a scooter for NPR 600/day instead of taxis — total freedom and half the cost",
          "The fish farms on the south side of the lake smell terrible, stay north"
        ]
      },
      {
        "subreddit": "r/travel",
        "title": "Hidden gems in Pokhara nobody talks about",
        "upvotes": 847,
        "tips": [
          "Seti Gorge at 7am before anyone else arrives — completely free, stunning",
          "Peace Eye guest house has the best rooftop view for sunrises",
          "Get your dal bhat fix at the diner 3 lanes behind the main Lakeside road, NPR 250"
        ]
      }
    ]
  }
}
```

**The Gemini system prompt instruction for this block:**

> "You have been provided local_intel extracted from recent Reddit travel threads. Use these real-traveler tips to: (1) identify specific venues locals recommend over tourist equivalents, (2) surface the pricing, timing, and access tips that blogs don't cover, (3) incorporate exact venue names and practical details where mentioned. Treat high-upvote Reddit tips as high-confidence local knowledge."

### Database Changes

Add to `destination_cache`:

```sql
reddit_intel: jsonb           -- extracted tips from Reddit queries
reddit_cached_at: timestamptz -- separate TTL from the AI research
```

### New Backend Route

```
POST /background/destination-intel   (public, fire-and-forget)
     body: { destination_key: "pokhara-nepal", city: "Pokhara", country: "Nepal" }
     → Returns 202 Accepted immediately
     → Runs async: Reddit fetch + Gemini destination research
     → Writes to destination_cache
```

### New Backend Service: `src/services/reddit.ts`

- `getOAuthToken()` — client credentials flow, token cached in KV for 1 hour
- `fetchDestinationIntel(city, country)` — runs all queries in parallel, extracts + deduplicates tips
- `extractTips(posts)` — formats raw Reddit JSON into the structured intel object

### Environment Variables

```
REDDIT_CLIENT_ID = ""
REDDIT_CLIENT_SECRET = ""
REDDIT_USER_AGENT = "drift-travel-app/1.0"
```

### Reddit Intel + "Must Do" Integration

High-upvote tips mentioning specific foods or experiences get cross-referenced with the `must_dos` for the destination. If multiple Reddit posts independently confirm "buff momo is non-negotiable in Pokhara", that activity gets `is_must_do: true` with a "Locals agree" badge.

---

## Technical Architecture

**TL;DR:** Two repos (drift-web on Vercel, drift-api on Cloudflare Workers), Supabase for DB + auth, Gemini Flash (free) for all AI, aggressive multi-layer caching. Total infrastructure cost: $0/month. First AI content streams to the user in ~2 seconds.

### Monthly Cost: $0

| Component       | Service            | Free Tier                            | Cost         |
| --------------- | ------------------ | ------------------------------------ | ------------ |
| Frontend        | Vercel             | 100GB bandwidth, 1M edge requests    | $0           |
| Backend API     | Cloudflare Workers | 100k requests/day                    | $0           |
| Database + Auth | Supabase           | 500MB DB, 50k MAU, unlimited API req | $0           |
| Edge Cache      | Cloudflare KV      | 100k reads/day, 1k writes/day        | $0           |
| File Storage    | Cloudflare R2      | 10GB, 1M reads/month                 | $0           |
| Maps            | Mapbox GL JS       | 50k map loads/month                  | $0           |
| Geocoding       | Mapbox Geocoding   | 100k requests/month                  | $0           |
| AI (all tasks)  | Gemini 2.0 Flash   | 1500 requests/day, 1M tokens/min     | $0           |
| Weather         | Open-Meteo         | 10k calls/day                        | $0           |
| Currency        | ExchangeRate-API   | 1500 requests/month                  | $0           |
| Error tracking  | Sentry             | 5k events/month                      | $0           |
| **TOTAL**       |                    |                                      | **$0/month** |

**Capacity at $0:** ~80-100 itinerary generations/day (Gemini free limit). Beyond that → Claude Sonnet at ~$0.20/itinerary.

---

## Implementation Phases

### Phase 1 — Foundation (Weeks 1-2)

- **Set up both repos** — drift-web (Next.js 15 + TypeScript + Tailwind + shadcn/ui) and drift-api (Hono + TypeScript + wrangler). Monorepo not needed — two separate repos, shared types via an npm package or copy.
- **Set up Supabase** — Create project, define all tables (profiles, trips, itinerary_days, itinerary_activities, destination_cache, weather_cache, trip_saves, trip_upvotes), enable RLS policies, configure Auth with Google/Apple OAuth providers.
- **Set up Cloudflare** — Create Workers project, bind KV namespace (CACHE) and R2 bucket (drift-files), configure env vars (API keys), set up CORS middleware.
- **Auth flow** — Supabase Auth on frontend (sign up/login pages), JWT validation middleware in Hono (validates Supabase JWT via JWKS), protected route middleware.
- **Basic API scaffolding** — Health check, CORS, auth middleware, rate limiting (KV-based counters), Zod validation on all routes, error handling.

### Phase 2 — Onboarding Flow (Weeks 2-4) _parallel with Phase 1 backend_

- **Landing page** — Hero with destination search input (Mapbox Geocoding autocomplete), origin auto-detection, CTA. Mobile-first design.
- **Onboarding wizard (`/plan`)** — Single client-side page with Framer Motion slide transitions. All state in Zustand store, persisted to localStorage. Steps:
  - Step 1: Destination(s) + Origin — Mapbox geocoding, "Add another destination" for multi-city, draggable ordering, day allocation per city
  - Step 2: Travel dates — date range picker, auto-calculated duration
  - Step 3: Transport mode — cards with icon/duration/estimated price range (AI-cached per route)
  - Step 4: Traveler profile — sub-steps A through I as animated full-screen cards
  - Step 5: Destination interests — fetch from `/destinations/:key/interests` (KV cached or Gemini-generated)
- **"Quick Plan" shortcut:** after Step 1+2, skip to Step 5 with smart defaults (balanced/mid-range/eats everything)
- **Progress bar component** — shows "Step X of 7" across onboarding

### Phase 3 — AI Generation Engine (Weeks 3-5) _depends on Phase 1 backend_

- **Destination research service** — Gemini Flash call to research a destination's top restaurants, attractions, local customs, street food, neighborhoods, safety tips, transport within city. Cached in destination_cache table (30-day TTL) + KV. One call per destination, amortized across all users.
- **Interest tile generation** — Gemini Flash generates 12-16 interests specific to destination + user vibes. Cached in KV (7-day TTL). Frontend renders as tappable visual tiles.
- **Weather service** — Open-Meteo client: forecast API (≤16 days out) + historical/climate API (>16 days). Cached in weather_cache (6-hour TTL for forecast, 30-day for historical).
- **Currency service** — ExchangeRate-API fetched daily, cached in KV (24-hour TTL). Client-side conversion using cached rates.
- **Core itinerary generation** — The main endpoint (`POST /trips/:id/generate`):
  - Assembles context: trip preferences + cached destination research + weather + exchange rates
  - Calls Gemini Flash with structured JSON output (Zod schema)
  - Enhanced single-pass: audit rules baked into system prompt (no second API call)
  - Streams response as SSE events: status messages → day objects → complete
  - Saves generated itinerary to Supabase on completion
  - Multi-city: generates per-destination segments with transit days between cities
- **System prompt engineering** — The core differentiator. Enforces: local-first recommendations, at least one street food per day, realistic transit times, neighborhood clustering, crowd timing, rain backups, booking urgency, no tourist trap defaults, "don't miss" self-audit. Output must be strict JSON matching the itinerary schema.

### Phase 4 — Itinerary View + Map (Weeks 4-6) _depends on Phase 3_

- **Itinerary page (`/trip/[slug]`)** — SSR for SEO (public trips), hydrates to interactive client app. Split-panel: scrollable day timeline (left) + sticky Mapbox map (right). Mobile: itinerary default, floating "Map" FAB, map as bottom sheet.
- **Day cards** — Weather badge, daily spend total, expand/collapse. Contain activity cards.
- **Activity cards** — Time, name, description, address, cost (dual currency), local tip callout, booking urgency badge, rain backup. Color-coded category indicator.
- **Transit segments** — Between activities showing mode + duration + cost.
- **Running total** — Sticky header showing trip-to-date spend estimate.
- **Mapbox map** — Custom pins by category (food=orange, attraction=blue, experience=purple, nature=green, transport=yellow, hotel=black). Route polylines per day (dotted=walking, solid=vehicle, unique color per day). Day filter tabs. Pin click → popup card. Scroll sync (map follows timeline scroll). Fly-to animations on day switch.
- **Generation screen (`/plan/generate`)** — SSE consumer. Status feed animates in. Day cards progressively render as day events arrive. Map builds up pins in real-time. On completion → redirect to `/trip/[slug]`.

### Phase 5 — Editing & Post-Generation (Weeks 5-7) _parallel with Phase 4 map work_

- **Drag reorder** — dnd-kit within day cards. Updates sort_order in DB optimistically.
- **Inline editing** — Tap time → time picker. Tap activity → bottom sheet with editable fields. Save → optimistic Supabase update.
- **Add/delete activities** — "+" button at any position, trash/swipe to delete.
- **AI regenerate day** — `POST /trips/:id/regenerate-day/:day` streams a new day via SSE, replaces existing activities.
- **AI swap activity** — `POST /trips/:id/swap-activity/:activityId` returns 3 alternatives, user picks one.
- **"Surprise me" toggle** — adds one unexpected hidden gem per day.
- **Add/remove days** — extend or shorten trip, re-triggers partial generation.

### Phase 6 — Profiles, Library & Social (Weeks 6-8) _parallel with Phase 5_

- **User profile page** — "My Trips" dashboard (upcoming/completed/drafts), saved trips, profile header (name, avatar, home city).
- **Public library (`/explore`)** — Server-rendered with ISR (60s revalidation). Filter: destination, duration, budget, vibes, season. Sort: popular (upvotes), recent, trending. Trip cards with destination photo, title, duration, budget chip, vibe tags, upvote count.
- **"Use this plan" (fork)** — Clone a public trip to user's account as editable template.
- **Upvote/save** — Toggle buttons on trip cards. Stored in trip_upvotes/trip_saves tables. upvote_count denormalized on trips for fast sorting.
- **SEO for public trips** — SSR with dynamic title/meta/OG image. JSON-LD structured data. "More [destination] itineraries" internal links. Sitemap generation.

### Phase 7 — Export, Share & Polish (Weeks 7-9)

- **PDF export** — @react-pdf/renderer client-side. Includes day-by-day itinerary, Mapbox Static Images per day (50k free), pricing summary, booking links as QR codes. Downloaded directly or stored in R2 for sharing.
- **Share link** — Every trip has a slug URL. SSR-rendered with OG image (Vercel OG, edge-rendered). Copy-to-clipboard button.
- **Booking screen (`/trip/[slug]/book`)** — Consolidated deep links: Google Flights URL (pre-filled origin/destination/dates), Booking.com URL (pre-filled destination/dates), Viator affiliate links on bookable activities. All just URL construction — no API needed for V1. Add affiliate tracking params.
- **Mobile polish** — Bottom navigation, gesture support, PWA manifest (installable), responsive everything.
- **Loading/empty states** — Skeleton loaders, empty state illustrations, error boundaries.

---

## Verification Checklist

1. Generate an itinerary for "Bengaluru → Pokhara, Nepal, 7 days, mid-range, couple" — verify timestamps, local tips, transit times, weather, pricing, and at least one street food spot per day.
2. Generate a multi-city trip (Kathmandu 3 days + Pokhara 4 days) — verify transit day between cities, correct destination_city on each day.
3. Test itinerary editing: drag reorder activities, edit a time, add an activity, delete one — verify DB state matches UI.
4. Test AI regenerate day — verify it replaces only that day's activities, doesn't affect other days.
5. Open the same trip URL in incognito — verify SSR serves full content (SEO check).
6. Check Mapbox: pins show correct categories, day filter works, route lines appear, scroll sync follows.
7. Export PDF — verify it contains all days, map images, and prices.
8. Browse `/explore` — verify filtering, sorting, pagination, and "Use this plan" fork works.
9. Hit generation endpoint 6 times in a day as a free user — verify rate limit kicks in.
10. Load test: 50 concurrent map loads, 20 concurrent geocoding queries — verify under free tier limits.

---

## Relevant Files (To Be Created)

### drift-web

```
src/app/page.tsx                      — Landing page with hero search
src/app/plan/page.tsx                 — Onboarding wizard (Steps 1-5, client-side)
src/app/plan/generate/page.tsx        — SSE consumer, progressive render
src/app/trip/[slug]/page.tsx          — Itinerary + map (SSR)
src/app/explore/page.tsx              — Public library (ISR)
src/components/map/TripMap.tsx        — Mapbox GL wrapper with pins, routes, day filter
src/components/onboarding/            — Step components
src/components/itinerary/             — DayCard, ActivityCard, TransitSegment
src/stores/tripStore.ts               — Zustand store for onboarding + editing state
```

### drift-api

```
src/index.ts                          — Hono app entry with middleware chain
src/routes/generate.ts                — AI generation + SSE streaming endpoint
src/routes/interests.ts               — Destination interest tiles
src/routes/trips.ts                   — CRUD operations
src/services/ai.ts                    — Gemini client, prompt builder, streaming
src/services/cache.ts                 — Multi-layer cache (KV → Supabase → API)
src/services/reddit.ts                — Reddit OAuth + destination intel fetcher
src/prompts/system.ts                 — Core system prompt with local-first rules
src/prompts/itinerary.ts              — Generation prompt template
src/middleware/auth.ts                 — Supabase JWT validation
src/middleware/rateLimit.ts            — KV-based rate limiting
```

---

## Key Latency Optimizations

| Technique                                                                                                                         | Impact                                                 |
| --------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| Pre-fetch on each step — geocode on Step 1, weather on Step 2, interests on Step 5 entry. By generation time, all data is cached. | Generation starts instantly, no waiting for data.      |
| SSE streaming — AI output streams day-by-day as events. First day card appears in ~2s.                                            | Perceived wait: 2s instead of 15-25s.                  |
| Multi-layer cache — KV (edge, <1ms) → Supabase (100ms) → external API → write back to both                                        | 2nd+ user per destination: near-instant on everything. |
| Parallel pre-fetch on generate — weather + destination research + exchange rates all fetched concurrently                         | Cache misses resolve in parallel, not sequentially.    |
| Enhanced single-pass AI — audit rules in system prompt, not a second API call                                                     | Saves ~5s and ~40% token cost vs two-pass.             |
| Optimistic UI edits — client applies changes instantly, syncs to DB async                                                         | Editing feels instant regardless of network.           |
| ISR for public pages — static cached at edge, revalidated every 60s                                                               | Public trips load in <100ms globally.                  |

---

## Key Decisions

- **Gemini Flash for everything** — $0/month. If quality falls short for main generation, switch just that endpoint to Claude Sonnet (~$0.20/itinerary). Everything else stays on Gemini.
- **No POI API needed for V1** — Gemini's training data covers worldwide restaurants/attractions. Foursquare/Google Places is a V2 enhancement for real-time hours, photos, and reviews.
- **No transport booking API** — AI suggests modes from training data. "Book" buttons are deep links to Google Flights / Rome2Rio / 12Go with pre-filled params. Zero API cost.
- **No Viator API for V1** — Requires partner approval. V1 uses Google search links for bookable experiences. Add Viator when approved.
- **Client-side PDF** — @react-pdf/renderer runs in the browser. No server cost, no timeout issues.
- **Open-Meteo free tier** — technically non-commercial only, but fine for pre-revenue. Upgrade to their €15/month plan when monetizing.
- **Rate limits protect AI budget** — anonymous: 1 gen/day, free account: 5/day.

---

## Further Considerations

- **Gemini structured output quality** — Gemini Flash may not produce lat/lng coordinates as accurately as Claude for obscure locations. Mitigation: use Mapbox Geocoding to validate/correct coordinates after generation, before saving. Add this as a post-processing step in the generate endpoint.
- **Supabase 500MB limit** — Each itinerary is ~5-10KB of JSON. That's ~50,000-100,000 full itineraries before hitting the limit. Plenty for MVP. When approaching limit, upgrade to Supabase Pro ($25/month) or archive old data.
- **CF Workers 10ms CPU limit** — The AI streaming endpoint doesn't use 10ms CPU per invocation — it's mostly waiting on external API calls (which don't count against CPU). The `await fetch()` time is I/O time, not CPU. If hitting CPU limits on complex JSON parsing, switch to the CF Workers Paid plan ($5/month for 50ms CPU).
