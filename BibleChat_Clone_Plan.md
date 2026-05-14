# ✝️ SoulSeed — Faith & Daily Devotional App
### *Plant the Word. Grow Every Day.*

---

# 1. PRD — Product Requirements Document

## App Name & Tagline
**SoulSeed** — *Plant the Word. Grow Every Day.*

---

## The Problem

Millions of Christians want to build a consistent faith practice but lack a structured, personalized, and intelligent companion to guide them. Existing apps (YouVersion, Bible.com) are content-heavy but passive — they don't converse, adapt, or respond to the user's spiritual needs in real time. Hallow focuses on prayer audio; Bible Chat targets Q&A but lacks habit infrastructure.

**Who we're solving it for:** Everyday Christians aged 22–45 who want a daily spiritual routine but struggle with consistency, depth, and feeling spiritually isolated — especially outside a church community.

---

## Core Value Proposition

> SoulSeed is the only faith app that combines **AI-powered Bible dialogue**, **streaked devotional habits**, and **community prayer** in a single, beautifully designed mobile experience — turning passive Bible reading into an active, personalized conversation with scripture.

**Three differentiators:**
1. **AI that understands context** — not just keyword lookup; it reasons across scripture, denomination nuances, and personal prayer history.
2. **Streak + seed metaphor** — gamification that feels spiritually meaningful, not gamey.
3. **Community prayer wall** — anonymous, supportive, real human connection.

---

## Target User Persona

**"Faithful but Inconsistent Mia"** — 29-year-old marketing professional, raised Christian, attends church occasionally but craves a deeper daily routine. She opens YouVersion for verse-of-the-day but forgets by noon. She feels spiritually adrift between Sundays. She wants guided structure, not a Bible encyclopedia — something that meets her where she is, speaks her language, and helps her grow quietly in the margins of her busy day.

---

## Feature List

### ✅ Must Have (MVP)

| # | Feature | Description |
|---|---------|-------------|
| 1 | **Daily Devotional** | Scripture passage + reflection prompt + short commentary. New content each day. |
| 2 | **AI Bible Chat** | Gemini-powered conversational chat to ask questions about scripture, theology, prayer, and life application. Context-aware per user's reading plan. |
| 3 | **Prayer Journal** | Write personal prayers with AI-generated prompts (e.g., "What are you grateful for today?"). Saved privately. |
| 4 | **Reading Plan Progress** | Curated reading plans (e.g., "Gospel of John in 30 Days"). Visual progress tracker. |
| 5 | **Streak Tracker** | Daily check-in streak with "seed → sprout → tree" visual metaphor. Notifications for streak protection. |
| 6 | **Community Prayer Wall** | Anonymous public prayer requests. Users can tap 🙏 to "pray for this." Moderated. |
| 7 | **Bookmarks** | Save verses, devotionals, and AI chat responses. |
| 8 | **Push Notifications** | Daily devotional reminder + streak protection alerts. |
| 9 | **Onboarding Flow** | Denomination selection, reading experience level, daily commitment time (5/10/15 min), notification time preference. |
| 10 | **Auth (Email + Social)** | Sign up via email, Google, or Apple. |

### 💡 Nice to Have (Post-MVP)

| # | Feature | Description |
|---|---------|-------------|
| 11 | **Audio Devotionals** | Text-to-speech narration of daily devotional (ala Hallow). |
| 12 | **Guided Prayer Sessions** | Structured prayer flows (ACTS: Adoration, Confession, Thanksgiving, Supplication). |
| 13 | **Small Group Mode** | Share reading plans and prayer requests within a private group. |
| 14 | **Verse Art Generator** | Generate shareable verse cards with AI-chosen backgrounds. |
| 15 | **Multiple Bible Translations** | Toggle between NIV, ESV, KJV, NLT, The Message. |
| 16 | **AI Sermon Companion** | Paste a sermon topic; get related scriptures + reflection questions. |
| 17 | **Offline Mode** | Download today's devotional for offline reading. |
| 18 | **Subscription / Paywall** | Freemium: free 7-day trial → $9.99/month or $59.99/year (Hallow pricing model). |

---

## User Stories

```
As a new user, I want to select my faith background during onboarding
  so that devotionals feel relevant to my tradition.

As a daily user, I want to see today's scripture + reflection immediately on open
  so that I can start my devotional without navigating menus.

As a curious user, I want to ask the AI "What does this verse mean for my anxiety?"
  so that I get a personalized, grounded answer — not a Google result.

As a prayer journaler, I want to receive a prompted question before I write
  so that I don't stare at a blank page.

As a habit builder, I want to see my streak grow visually as a seed-to-tree
  so that consistency feels spiritually meaningful, not just gamified.

As a community member, I want to post an anonymous prayer request
  so that I feel supported without exposing my identity.

As a bookmark user, I want to save an AI chat response about a verse
  so that I can return to it during hard moments.

As a returning user who missed a day, I want a "grace day" streak protection option
  so that one miss doesn't reset weeks of progress.
```

---

## Out of Scope (v1.0)

- Live pastor/chaplain chat or human counseling referrals
- Video content or church livestreams
- Denomination-specific content libraries (Catholic rosary, Orthodox liturgy, etc.)
- Social profiles, followers, or public user accounts
- In-app Bible reader (full scripture browser)
- Third-party integrations (Spotify, Apple Health, calendar sync)
- Web app (mobile-first only in v1)
- Multi-language support (English only in v1)

---

## Success Metrics

| Metric | Target (90 days post-launch) |
|--------|------------------------------|
| DAU / MAU Ratio | ≥ 35% (strong habit signal) |
| Day-7 Retention | ≥ 40% |
| Day-30 Retention | ≥ 20% |
| Avg. Session Length | ≥ 6 minutes |
| AI Chat Messages per DAU | ≥ 2.5 |
| Streak ≥ 7 days (% of active users) | ≥ 30% |
| Prayer Wall Posts per Day | ≥ 50 |
| Free → Paid Conversion (post paywall) | ≥ 5% |
| App Store Rating | ≥ 4.6 ⭐ |
| Monthly Recurring Revenue (MRR, Month 6) | $15,000+ |

---

---

# 2. TRD — Technical Requirements Document

## Stack Overview

```
Frontend:    React Native (Expo) — iOS + Android from one codebase
Backend:     Node.js + Express (REST API)
Database:    PostgreSQL on Supabase
Auth:        Supabase Auth (email, Google OAuth, Apple Sign-In)
AI:          Google Gemini API (gemini-2.0-flash)
Hosting:     Frontend → Expo EAS Build + App Stores
             Backend API → Railway.app
             Media/Assets → Supabase Storage
Push Notif:  Expo Push Notifications + OneSignal
Bible API:   API.Bible (free tier: 1,500+ translations)
```

---

## Frontend — React Native (Expo)

**Why Expo?** Fastest path to both App Store and Play Store. Expo Go for dev, EAS Build for production. OTA updates without App Store re-submission.

**Key libraries:**
```
expo-router             — file-based navigation (like Next.js for mobile)
expo-notifications      — push notification handling
expo-secure-store       — store JWT tokens securely
@supabase/supabase-js   — Supabase client
react-native-reanimated — smooth animations (streak tree, transitions)
react-native-gesture-handler
@shopify/flash-list     — performant lists (prayer wall)
zustand                 — lightweight global state
react-query (TanStack)  — server state, caching, background refetch
react-native-mmkv       — fast local storage (bookmarks cache)
lottie-react-native     — streak animations
```

---

## Backend — Node.js + Express

**Structure:** RESTful API. Stateless. JWT-authenticated via Supabase.

**Key responsibilities:**
- Serve daily devotional content (pre-generated or fetched from CMS)
- Proxy Gemini API calls (never expose API key to client)
- Moderate community prayer wall submissions
- Handle streak logic and reading plan progress
- Send push notification triggers via OneSignal

---

## Database — PostgreSQL on Supabase

**Why Supabase?** Auth + Postgres + Storage + Row Level Security in one. Generous free tier. Real-time subscriptions for prayer wall.

*See Section 5 for full schema.*

---

## Authentication

**Provider:** Supabase Auth
- Email + password
- Google OAuth (expo-auth-session)
- Apple Sign-In (required for iOS App Store)
- JWT stored in expo-secure-store
- Auto-refresh tokens via Supabase client

---

## Hosting & Deployment

| Layer | Service | Notes |
|-------|---------|-------|
| Mobile App | Expo EAS Build | iOS + Android binaries |
| Backend API | Railway.app | Auto-deploy from GitHub, $5/month starter |
| Database | Supabase | Managed Postgres, backups included |
| File Storage | Supabase Storage | Devotional images, user avatars |
| CDN | Cloudflare (via Railway) | Static asset caching |
| Monitoring | Sentry | Error tracking for both app and API |

---

## Third-Party APIs & Services

| Service | Purpose | Cost |
|---------|---------|------|
| Google Gemini API | AI Bible chat, prayer prompts, moderation | ~$0.0015/1K tokens (Flash) |

> **Gemini integration note:** Use the `@google/generative-ai` Node.js SDK (`npm i @google/generative-ai`). The `gemini-2.0-flash` model is recommended for chat (fast, cheap, strong reasoning). Use `gemini-2.5-pro` for any deeper theological Q&A features post-MVP. Enable `systemInstruction` on the `GenerativeModel` instance for the Bible companion persona, and use `startChat({ history })` to maintain multi-turn conversation context per session.
| API.Bible | Scripture fetching by reference | Free tier |
| OneSignal | Push notifications | Free up to 10K users |
| Resend | Transactional email (welcome, streaks) | Free 3K/month |
| RevenueCat | In-app subscription management (iOS + Android) | Free up to $2.5K MRR |
| Sentry | Error monitoring | Free tier |
| Sanity.io (optional) | CMS for devotional content | Free tier |

---

## Folder Structure

```
soulseed/
├── apps/
│   └── mobile/                    # Expo React Native app
│       ├── app/                   # expo-router pages
│       │   ├── (auth)/
│       │   │   ├── login.tsx
│       │   │   ├── signup.tsx
│       │   │   └── onboarding/
│       │   ├── (tabs)/
│       │   │   ├── home.tsx       # Daily devotional
│       │   │   ├── chat.tsx       # AI Bible chat
│       │   │   ├── journal.tsx    # Prayer journal
│       │   │   ├── community.tsx  # Prayer wall
│       │   │   └── profile.tsx    # Streak, bookmarks, settings
│       │   └── _layout.tsx
│       ├── components/
│       │   ├── devotional/
│       │   ├── chat/
│       │   ├── prayer/
│       │   ├── streak/
│       │   └── ui/                # Design system primitives
│       ├── hooks/
│       ├── stores/                # Zustand stores
│       ├── services/              # API calls, Supabase client
│       └── constants/             # theme, typography, colors
│
├── apps/
│   └── api/                       # Node.js + Express backend
│       ├── src/
│       │   ├── routes/
│       │   │   ├── devotionals.ts
│       │   │   ├── chat.ts
│       │   │   ├── journal.ts
│       │   │   ├── prayers.ts
│       │   │   ├── streaks.ts
│       │   │   └── users.ts
│       │   ├── middleware/
│       │   │   ├── auth.ts        # Validate Supabase JWT
│       │   │   ├── rateLimit.ts
│       │   │   └── moderation.ts
│       │   ├── services/
│       │   │   ├── gemini.ts      # Google Gemini API wrapper
│       │   │   ├── bible.ts       # API.Bible wrapper
│       │   │   └── notifications.ts
│       │   └── db/
│       │       └── supabase.ts
│       └── package.json
│
├── packages/
│   └── shared/                    # Shared types, utils
├── .env.example
└── turbo.json                     # Turborepo monorepo config
```

---

## Environment Variables

```bash
# Backend API (.env)
SUPABASE_URL=https://nmsjtoxpxznzurxnyqvk.supabase.co
SUPABASE_SERVICE_ROLE_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6Im5tc2p0b3hweHpuenVyeG55cXZrIiwicm9sZSI6InNlcnZpY2Vfcm9sZSIsImlhdCI6MTc3ODY2MTMxNCwiZXhwIjoyMDk0MjM3MzE0fQ.O78daQLVHbw_MSQktoF5hadtF7dx_jerWgd2N6wCwVk
GEMINI_API_KEY=AIzaSyCKAskgCjlGMtXOXupboYdGsE-UyFJ2kD4
BIBLE_API_KEY=-D8P5Pz7pjmwcOdq_b2b8
ONESIGNAL_APP_ID=c02827eb-a786-48a9-9817-81a3344b456b
ONESIGNAL_REST_API_KEY=os_v2_app_yaucp25hqzektgaxqgrtis2fnmpfolaeos3u24nizyfqrhb2nym6tmltqqdjcbhogd3wpntslyq2znbobjme3ndqgtebrzziobtr5ha
RESEND_API_KEY=re_Qq39ag2P_3VD3nxA7AmFX2PvzuhuGVY6i
SENTRY_DSN=https://1c63e138c0b7933bff7358c9c2db7058@o4511386772307968.ingest.us.sentry.io/4511386871922688
NODE_ENV=production

# Mobile App (.env)
EXPO_PUBLIC_SUPABASE_URL=
EXPO_PUBLIC_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6Im5tc2p0b3hweHpuenVyeG55cXZrIiwicm9sZSI6ImFub24iLCJpYXQiOjE3Nzg2NjEzMTQsImV4cCI6MjA5NDIzNzMxNH0.6Dars9cIg741tgg7fKlo1ptN0bQ-8j4WureB1cSnnMM
EXPO_PUBLIC_API_BASE_URL=
EXPO_PUBLIC_SENTRY_DSN=https://o4511386772307968.ingest.us.sentry.io/api/4511386871922688/integration/otlp
EXPO_PUBLIC_REVENUECAT_IOS_KEY=test_igzqxznaNuIPqEvAVaPoBMBHOst
EXPO_PUBLIC_REVENUECAT_ANDROID_KEY=test_igzqxznaNuIPqEvAVaPoBMBHOst
```

---

## Hard Technical Constraints

1. **Gemini API must be server-side only** — never expose GEMINI_API_KEY to the client. All AI calls proxied through our backend.
2. **Rate limit AI chat** — max 20 messages/user/day on free tier; 100 on paid.
3. **Prayer wall moderation** — all posts run through a lightweight Gemini moderation check before going live (flag hate, self-harm, spam).
4. **Apple Sign-In mandatory** — required by App Store guidelines when any social auth is offered.
5. **RevenueCat for subscriptions** — never build custom IAP logic; RevenueCat normalizes iOS/Android billing.
6. **Row Level Security (RLS) enforced** — all Supabase tables use RLS policies. No table is publicly accessible without policy.

---

---

# 3. App Flow — Navigation & User Journey Map

## All Screens

| Screen | Description |
|--------|-------------|
| **Splash** | Animated logo on open, auto-routes based on auth state |
| **Onboarding (1–4)** | Denomination → Experience → Daily time → Notification setup |
| **Login** | Email/password + Google + Apple buttons |
| **Signup** | Name, email, password |
| **Home (Daily)** | Today's scripture card + reflection prompt + streak widget |
| **Verse Detail** | Full verse, commentary, bookmark, share, AI-explain |
| **AI Bible Chat** | Full-screen chat interface with message history |
| **Prayer Journal** | List of past entries + compose new prayer |
| **Journal Entry** | AI prompt → rich text prayer editor → save |
| **Reading Plans** | Browse plans, enroll, view progress |
| **Plan Reader** | Current day's reading within a plan |
| **Community Prayer Wall** | Infinite scroll feed of prayer requests + 🙏 reactions |
| **Post Prayer Request** | Anonymous text post with category tag |
| **Profile / Me** | Streak tree, bookmarks, settings, subscription |
| **Bookmarks** | Saved verses, devotionals, chat responses |
| **Settings** | Notification time, Bible translation, denomination, theme |
| **Paywall** | Subscription plans (monthly/annual), free trial CTA |

---

## Navigation Structure

```
Root Navigator
├── Auth Stack (unauthenticated)
│   ├── Splash
│   ├── Onboarding (1→2→3→4)
│   ├── Login
│   └── Signup
│
└── Main Tab Navigator (authenticated)
    ├── 🏠 Home         → Verse Detail → AI Chat (context-seeded)
    ├── 💬 Chat         → AI Bible Chat (standalone)
    ├── 📖 Journal      → Journal Entry
    ├── 🙏 Community    → Post Prayer Request
    └── 👤 Profile      → Bookmarks → Settings → Paywall
                        → Reading Plans → Plan Reader
```

---

## Entry Points

- **Cold open (first time):** Splash → Onboarding → Signup → Home
- **Cold open (returning):** Splash → Home (if session valid)
- **Cold open (expired session):** Splash → Login → Home
- **Push notification tap (daily reminder):** Deep link → Home
- **Push notification tap (streak at risk):** Deep link → Home with streak modal

---

## Auth Flow

```
Splash (500ms)
  └── Check Supabase session
      ├── Valid → Home tab
      ├── No session, onboarding complete → Login
      └── No session, first time → Onboarding Step 1
              ↓
          Step 1: Denomination (Baptist, Catholic, Non-denom, etc.)
          Step 2: Experience (New believer / Growing / Mature)
          Step 3: Daily time goal (5 / 10 / 15 min)
          Step 4: Notification time picker + Enable/Skip
              ↓
          Signup (name, email, password)
              ↓
          Email verification (optional, non-blocking)
              ↓
          Home ✅
```

---

## Key User Journeys

### Journey 1: Morning Devotional (Primary loop)
```
Open App
  → Home screen loads today's devotional card (scripture + verse)
  → User reads verse → taps "Reflect" → reads reflection prompt
  → Taps "Go Deeper" → AI Chat opens, pre-seeded with today's verse
  → Asks 1–2 questions → reads responses
  → Taps bookmark icon on a response
  → Returns to Home → taps "Complete Today" → streak increments
  → Seed animation plays (+1 day)
  Total time: ~6–10 minutes
```

### Journey 2: Prayer Journal Entry
```
Tap Journal tab
  → See past entries list
  → Tap "+" (new entry)
  → AI generates 1 of 3 rotating prompts ("What burden are you carrying today?")
  → User types prayer
  → Optionally tap "Pray with AI" → AI responds with a short prayer
  → Tap "Save" → entry saved privately
  → Optional: tap "Share anonymously to Prayer Wall" → moderates + posts
```

### Journey 3: Community Prayer Wall
```
Tap Community tab
  → Infinite scroll of anonymous prayer requests
  → Tap 🙏 on a card → reaction increments, haptic feedback
  → Tap "Pray for this" → AI offers a short intercessory prayer text
  → Tap "Post a Request" → text field + category tag (Health/Family/Work/etc.)
  → Posts after moderation check (< 3 seconds)
```

---

## Edge Cases & States

| State | Handling |
|-------|---------|
| No internet | Cached today's devotional shown; AI chat shows "offline" banner |
| Empty prayer journal | Illustrated empty state: "Your first prayer starts here" + prompt button |
| Empty prayer wall | "Be the first to post a prayer today" CTA |
| AI response error | "Something went wrong — try again" with retry button; no raw error exposed |
| Streak broken | "Grace day" modal: "Life happens. Use a Grace Day to protect your streak?" (1 per 30 days) |
| First-time AI chat | Welcome message from "SoulSeed Guide" explaining what to ask |
| Content loading | Skeleton loaders for devotional card and prayer wall feed |
| Prayer wall moderation reject | Silent failure for user; post simply doesn't appear; flagged for admin review |
| Free tier AI limit reached | Soft paywall: "You've reached today's chat limit — upgrade for unlimited" |

---

---

# 4. UI/UX Design Brief — Visual & Interaction Design Guide

## Aesthetic Direction

**"Sacred Warmth"** — The visual language of an illuminated manuscript meets modern editorial calm. Think aged parchment warmth + generous white space + deliberate serif typography. Not sterile like a health app. Not gaudy like a megachurch website. Quietly reverent. The kind of app that feels like sitting in morning light with a cup of tea.

**Mood:** Warm, grounded, intimate, focused. Like a beautifully printed journal.

---

## Color Palette

```
Primary (Warm Gold):     #C9963A  — CTAs, accents, streak highlights
Secondary (Deep Ink):    #2C2416  — headings, body text on light
Background (Parchment):  #FAF6EF  — main background
Surface (Cream):         #F2EBD9  — cards, input fields
Accent (Sage Green):     #7A9E7E  — progress bars, "completed" states
Muted Text:              #8C7B6B  — secondary text, timestamps
Border:                  #E2D8C8  — card borders, dividers
Error:                   #C0392B
White:                   #FFFDF8

Dark Mode overrides:
  Background:            #1A1510
  Surface:               #241E16
  Body text:             #EDE0C8
  Muted:                 #7A6D5E
```

---

## Typography

```
Display / Headings:   "Playfair Display" (Google Fonts) — serif, editorial gravitas
                      H1: 32px / bold
                      H2: 24px / semibold
                      H3: 20px / medium

Body / UI:            "Lora" (Google Fonts) — humanist serif, warm and readable
                      Body: 16px / regular, line-height 1.65
                      Small: 13px / regular

Verse Text:           "Playfair Display" italic — scripture always in italic serif
                      Size: 18px, line-height 1.8, slightly tinted (#5A4A38)

Monospace (Chat):     "DM Mono" — AI chat responses in subtle monospace feel
```

---

## Component Style

- **Corner radius:** Generous — 16px on cards, 24px on modals, 999px on pills/badges
- **Shadows:** Soft, warm (box-shadow with amber tint, 0px 4px 20px rgba(150,100,30,0.08))
- **Cards:** Slight parchment texture (CSS noise overlay at 3% opacity), thin warm border
- **Buttons:**
  - Primary: Warm gold fill, deep ink text, 52px height, full-width on mobile
  - Secondary: Transparent with gold border
  - Ghost: No border, muted text
- **Inputs:** Underline style (no full border box) — feels more journal-like
- **Icons:** Phosphor Icons (outline weight) — elegant, not chunky

---

## Dark Mode

Enabled via system preference. Background shifts to deep walnut tones (not black). Gold accent remains. Parchment texture on cards shifts to a subtle linen dark texture. All colors tested for WCAG AA contrast.

---

## Inspiration References

- **Hallow app** — devotional card hierarchy, daily completion feel
- **Bear app** — typography focus, journal warmth
- **Readwise Reader** — content density done right with serif type
- **Notion Calendar** — clean data, no noise
- **Kinfolk Magazine** — editorial warmth, photography + white space

---

## Key UI Patterns

| Pattern | Usage |
|---------|-------|
| **Full-bleed Scripture Card** | Today's verse on Home — large Playfair italic, warm gradient bg |
| **Bottom Sheet / Drawer** | Verse detail, "Go Deeper" AI chat entry |
| **Floating Compose Button** | Journal tab, Community tab (+ button, gold) |
| **Streak Tree Widget** | Home top-right: small illustrated seed/sprout/tree based on streak |
| **Chat Bubbles** | User: right-aligned, gold tint. AI: left-aligned, cream card |
| **Prayer Wall Cards** | Anonymous avatar (initials), prayer text, category pill, 🙏 count |
| **Progress Arc** | Reading plan completion shown as arc/ring (not bar) |
| **Skeleton Loaders** | All list/card components animate parchment shimmer while loading |

---

## Mobile Responsiveness

- Designed for 390px width (iPhone 14 Pro baseline)
- Safe area insets respected (notch + home indicator)
- Minimum touch target: 44x44px (Apple HIG)
- Bottom tab bar adapts to notch-free Android devices
- Text scales with system font size (Dynamic Type support)

---

## Accessibility

- All text meets WCAG AA contrast (4.5:1 minimum)
- All interactive elements have accessible labels (accessibilityLabel)
- VoiceOver/TalkBack compatible navigation
- Reduce Motion respected (Reanimated checks)
- Minimum body font 16px (no 11-12px helper text)
- Color never used as the *only* differentiator (always + icon or label)

---

---

# 5. Backend Schema — Data Model & Auth Architecture

## Tables

### `users`
```sql
id              UUID PRIMARY KEY DEFAULT gen_random_uuid()
email           TEXT UNIQUE NOT NULL
full_name       TEXT
avatar_url      TEXT
denomination    TEXT                        -- 'baptist', 'catholic', 'nondenominational', etc.
experience_level TEXT                       -- 'new', 'growing', 'mature'
daily_goal_minutes INT DEFAULT 10
notification_time  TIME                    -- e.g. '07:00:00'
bible_translation   TEXT DEFAULT 'NIV'
theme            TEXT DEFAULT 'light'
is_premium       BOOLEAN DEFAULT FALSE
premium_expires_at TIMESTAMPTZ
created_at      TIMESTAMPTZ DEFAULT now()
updated_at      TIMESTAMPTZ DEFAULT now()
```

### `streaks`
```sql
id              UUID PRIMARY KEY DEFAULT gen_random_uuid()
user_id         UUID REFERENCES users(id) ON DELETE CASCADE
current_streak  INT DEFAULT 0
longest_streak  INT DEFAULT 0
last_completed_date DATE
grace_days_used INT DEFAULT 0
grace_days_reset_at DATE
total_days_completed INT DEFAULT 0
created_at      TIMESTAMPTZ DEFAULT now()
updated_at      TIMESTAMPTZ DEFAULT now()
```

### `daily_devotionals`
```sql
id              UUID PRIMARY KEY DEFAULT gen_random_uuid()
publish_date    DATE UNIQUE NOT NULL
scripture_ref   TEXT NOT NULL               -- e.g. 'John 3:16'
scripture_text  TEXT NOT NULL
scripture_version TEXT DEFAULT 'NIV'
title           TEXT NOT NULL
reflection_text TEXT NOT NULL
author          TEXT
image_url       TEXT
theme_tag       TEXT                        -- 'hope', 'forgiveness', 'courage', etc.
created_at      TIMESTAMPTZ DEFAULT now()
```

### `daily_completions`
```sql
id              UUID PRIMARY KEY DEFAULT gen_random_uuid()
user_id         UUID REFERENCES users(id) ON DELETE CASCADE
devotional_id   UUID REFERENCES daily_devotionals(id)
completed_at    TIMESTAMPTZ DEFAULT now()
minutes_spent   INT
UNIQUE(user_id, devotional_id)
```

### `reading_plans`
```sql
id              UUID PRIMARY KEY DEFAULT gen_random_uuid()
title           TEXT NOT NULL
description     TEXT
duration_days   INT NOT NULL
difficulty      TEXT                        -- 'beginner', 'intermediate', 'deep-dive'
theme           TEXT
cover_image_url TEXT
is_active       BOOLEAN DEFAULT TRUE
created_at      TIMESTAMPTZ DEFAULT now()
```

### `reading_plan_days`
```sql
id              UUID PRIMARY KEY DEFAULT gen_random_uuid()
plan_id         UUID REFERENCES reading_plans(id) ON DELETE CASCADE
day_number      INT NOT NULL
scripture_ref   TEXT NOT NULL
scripture_text  TEXT NOT NULL
reflection_prompt TEXT
UNIQUE(plan_id, day_number)
```

### `user_reading_plans`
```sql
id              UUID PRIMARY KEY DEFAULT gen_random_uuid()
user_id         UUID REFERENCES users(id) ON DELETE CASCADE
plan_id         UUID REFERENCES reading_plans(id)
started_at      TIMESTAMPTZ DEFAULT now()
current_day     INT DEFAULT 1
completed_at    TIMESTAMPTZ
is_active       BOOLEAN DEFAULT TRUE
UNIQUE(user_id, plan_id)
```

### `plan_day_completions`
```sql
id              UUID PRIMARY KEY DEFAULT gen_random_uuid()
user_id         UUID REFERENCES users(id) ON DELETE CASCADE
plan_id         UUID REFERENCES reading_plans(id)
day_number      INT NOT NULL
completed_at    TIMESTAMPTZ DEFAULT now()
UNIQUE(user_id, plan_id, day_number)
```

### `prayer_journal_entries`
```sql
id              UUID PRIMARY KEY DEFAULT gen_random_uuid()
user_id         UUID REFERENCES users(id) ON DELETE CASCADE
content         TEXT NOT NULL
ai_prompt_used  TEXT
ai_prayer_response TEXT                    -- optional AI-generated prayer
mood_tag        TEXT                       -- 'grateful', 'struggling', 'peaceful', etc.
scripture_ref   TEXT                       -- optionally linked verse
is_shared_to_wall BOOLEAN DEFAULT FALSE
shared_prayer_id UUID                      -- FK to community_prayers if shared
created_at      TIMESTAMPTZ DEFAULT now()
updated_at      TIMESTAMPTZ DEFAULT now()
```

### `community_prayers`
```sql
id              UUID PRIMARY KEY DEFAULT gen_random_uuid()
user_id         UUID REFERENCES users(id) ON DELETE CASCADE
content         TEXT NOT NULL
category        TEXT                       -- 'health', 'family', 'work', 'grief', 'praise', 'other'
is_anonymous    BOOLEAN DEFAULT TRUE
pray_count      INT DEFAULT 0
is_approved     BOOLEAN DEFAULT FALSE       -- moderation gate
moderation_score FLOAT                     -- Gemini moderation confidence
is_flagged      BOOLEAN DEFAULT FALSE
created_at      TIMESTAMPTZ DEFAULT now()
expires_at      TIMESTAMPTZ                -- auto-expire after 30 days
```

### `prayer_reactions`
```sql
id              UUID PRIMARY KEY DEFAULT gen_random_uuid()
user_id         UUID REFERENCES users(id) ON DELETE CASCADE
prayer_id       UUID REFERENCES community_prayers(id) ON DELETE CASCADE
reacted_at      TIMESTAMPTZ DEFAULT now()
UNIQUE(user_id, prayer_id)
```

### `ai_chat_sessions`
```sql
id              UUID PRIMARY KEY DEFAULT gen_random_uuid()
user_id         UUID REFERENCES users(id) ON DELETE CASCADE
context_type    TEXT                       -- 'devotional', 'verse', 'freeform'
context_ref     TEXT                       -- scripture ref or devotional_id
created_at      TIMESTAMPTZ DEFAULT now()
last_message_at TIMESTAMPTZ
message_count   INT DEFAULT 0
```

### `ai_chat_messages`
```sql
id              UUID PRIMARY KEY DEFAULT gen_random_uuid()
session_id      UUID REFERENCES ai_chat_sessions(id) ON DELETE CASCADE
role            TEXT NOT NULL              -- 'user' | 'assistant'
content         TEXT NOT NULL
is_bookmarked   BOOLEAN DEFAULT FALSE
tokens_used     INT
created_at      TIMESTAMPTZ DEFAULT now()
```

### `bookmarks`
```sql
id              UUID PRIMARY KEY DEFAULT gen_random_uuid()
user_id         UUID REFERENCES users(id) ON DELETE CASCADE
type            TEXT NOT NULL              -- 'verse', 'devotional', 'chat_message'
reference_id    UUID                       -- polymorphic: devotional_id or chat_message_id
scripture_ref   TEXT
note            TEXT
created_at      TIMESTAMPTZ DEFAULT now()
```

### `ai_usage_tracking`
```sql
id              UUID PRIMARY KEY DEFAULT gen_random_uuid()
user_id         UUID REFERENCES users(id) ON DELETE CASCADE
date            DATE NOT NULL
messages_sent   INT DEFAULT 0
tokens_used     INT DEFAULT 0
UNIQUE(user_id, date)
```

---

## Indexes

```sql
CREATE INDEX idx_streaks_user_id ON streaks(user_id);
CREATE INDEX idx_daily_completions_user_date ON daily_completions(user_id, completed_at);
CREATE INDEX idx_community_prayers_approved ON community_prayers(is_approved, created_at DESC);
CREATE INDEX idx_prayer_reactions_prayer ON prayer_reactions(prayer_id);
CREATE INDEX idx_ai_chat_messages_session ON ai_chat_messages(session_id, created_at);
CREATE INDEX idx_bookmarks_user ON bookmarks(user_id, created_at DESC);
CREATE INDEX idx_ai_usage_user_date ON ai_usage_tracking(user_id, date);
CREATE INDEX idx_devotionals_publish_date ON daily_devotionals(publish_date DESC);
```

---

## Row Level Security (RLS) Policies

```sql
-- Users can only read/update their own profile
ALTER TABLE users ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Users own their data" ON users
  USING (auth.uid() = id);

-- Streaks: own data only
CREATE POLICY "Streaks are private" ON streaks
  USING (auth.uid() = user_id);

-- Journal: strictly private
CREATE POLICY "Journal is private" ON prayer_journal_entries
  USING (auth.uid() = user_id);

-- Community prayers: read approved only; write own only
CREATE POLICY "Read approved prayers" ON community_prayers
  FOR SELECT USING (is_approved = true);
CREATE POLICY "Post own prayers" ON community_prayers
  FOR INSERT WITH CHECK (auth.uid() = user_id);

-- Chat messages: own sessions only
CREATE POLICY "Own chat sessions" ON ai_chat_messages
  USING (
    session_id IN (
      SELECT id FROM ai_chat_sessions WHERE user_id = auth.uid()
    )
  );

-- Devotionals: public read
CREATE POLICY "Public devotionals" ON daily_devotionals
  FOR SELECT USING (true);
```

---

## User Roles & Permissions

| Role | Access |
|------|--------|
| **guest** (unauthenticated) | Read today's devotional only (no AI, no journal) |
| **free_user** | All features with AI rate limit (20 msg/day) |
| **premium_user** | All features, unlimited AI, future premium content |
| **admin** | Supabase dashboard + moderation queue access |

---

## Sensitive Fields

- `prayer_journal_entries.content` — personal; never returned in community queries
- `users.email` — RLS protected; not exposed in prayer wall (is_anonymous default)
- `ai_chat_messages.content` — session-scoped; never accessible by other users

---

## Webhooks / Triggers

```sql
-- Auto-update updated_at on users table
CREATE TRIGGER update_users_updated_at
  BEFORE UPDATE ON users
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

-- Auto-increment pray_count when reaction inserted
CREATE FUNCTION increment_pray_count() RETURNS TRIGGER AS $$
BEGIN
  UPDATE community_prayers SET pray_count = pray_count + 1
  WHERE id = NEW.prayer_id;
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER on_prayer_reaction
  AFTER INSERT ON prayer_reactions
  FOR EACH ROW EXECUTE FUNCTION increment_pray_count();
```

---

## API Endpoint Summary

```
Auth (handled by Supabase)
  POST /auth/signup
  POST /auth/login
  POST /auth/logout
  POST /auth/refresh

Devotionals
  GET  /api/devotionals/today
  GET  /api/devotionals/:id
  POST /api/devotionals/:id/complete

Reading Plans
  GET  /api/plans
  GET  /api/plans/:id
  POST /api/plans/:id/enroll
  GET  /api/plans/:id/day/:day
  POST /api/plans/:id/day/:day/complete

AI Chat
  POST /api/chat/message           { session_id?, message, context? }
  GET  /api/chat/sessions
  GET  /api/chat/sessions/:id/messages

Prayer Journal
  GET  /api/journal
  POST /api/journal
  PUT  /api/journal/:id
  DELETE /api/journal/:id
  GET  /api/journal/prompt         (AI-generated prompt)

Community Prayer Wall
  GET  /api/community/prayers      (paginated)
  POST /api/community/prayers
  POST /api/community/prayers/:id/react

Streaks
  GET  /api/streak
  POST /api/streak/grace-day

Bookmarks
  GET  /api/bookmarks
  POST /api/bookmarks
  DELETE /api/bookmarks/:id

User
  GET  /api/user/profile
  PUT  /api/user/profile
  GET  /api/user/usage             (AI usage for rate limiting)
```

---

---

# 6. Implementation Plan — Step-by-Step Build Sequence

## Phase 0 — Pre-Build Setup *(Day 1)*
**Goal:** Everything needed to write first line of code exists.

- [ ] Create GitHub repo (monorepo with Turborepo)
- [ ] Initialize Expo project with `expo-router`
- [ ] Initialize Node.js/Express API project
- [ ] Create Supabase project; copy credentials to `.env`
- [ ] Set up `.env.example` with all variable names (no values)
- [ ] Configure ESLint + Prettier + TypeScript across both apps
- [ ] Set up Sentry projects (mobile + API)
- [ ] Create Railway project; connect GitHub for auto-deploy
- [ ] Create Google AI Studio account; obtain Gemini API key

**Done criteria:** `npm run dev` starts both apps. API returns 200 on `/health`. Expo app shows default screen on simulator.

---

## Phase 1 — Database Schema & Migrations *(Days 2–3)*
**Goal:** All tables exist. Seeded with test data.

- [ ] Write all `CREATE TABLE` migrations (10 tables)
- [ ] Apply RLS policies for all tables
- [ ] Create DB triggers (updated_at, pray_count)
- [ ] Write seed script: 7 days of devotionals, 2 reading plans, 10 community prayers
- [ ] Create indexes
- [ ] Test queries manually in Supabase SQL editor

**Done criteria:** All tables exist. Seed script runs without errors. RLS policies block cross-user reads in test.

---

## Phase 2 — Authentication Flow *(Days 4–5)*
**Goal:** Users can sign up, log in, and onboarding preferences are saved.

- [ ] Implement Supabase Auth client in mobile app
- [ ] Build Login screen (email + Google + Apple)
- [ ] Build Signup screen
- [ ] Build Onboarding screens (4 steps; save to `users` table)
- [ ] Implement JWT storage in `expo-secure-store`
- [ ] Implement auto-refresh token logic
- [ ] Add auth middleware to Express API (validate Supabase JWT)
- [ ] Test: signup → onboarding → home redirect

**Done criteria:** Full signup → onboarding → login → session persistence flow works on iOS simulator and Android emulator.

---

## Phase 3 — Core Data Layer & API Routes *(Days 6–8)*
**Goal:** All backend routes respond correctly. Mobile API client configured.

- [ ] Implement all REST routes (devotionals, streaks, journal, community, bookmarks, user)
- [ ] Add rate limiting middleware (`express-rate-limit`)
- [ ] Implement `TanStack Query` in mobile app with Supabase/API client
- [ ] Create Zustand stores (auth, streak, settings)
- [ ] Wire Today's Devotional: `GET /api/devotionals/today` → Home screen
- [ ] Wire Streak: `GET /api/streak` → profile store

**Done criteria:** Postman collection covers all endpoints. Mobile app loads today's devotional from real database.

---

## Phase 4 — Feature Implementation *(Days 9–18)*
**Goal:** All Must-Have features functional end-to-end.

### 4a — Daily Devotional + Streak (Days 9–10)
- [ ] Home screen: devotional card, reflection expand, "Complete Today" CTA
- [ ] Complete action updates `daily_completions` + streak logic
- [ ] Streak widget with Lottie animation on increment
- [ ] Grace day modal when streak at risk

### 4b — AI Bible Chat (Days 11–12)
- [ ] Express route: `POST /api/chat/message` calls Gemini API (gemini-2.0-flash)
- [ ] System prompt: "You are a knowledgeable, warm Bible companion. Today's context: {scripture}. User denomination: {denomination}."
- [ ] Chat screen: bubbles, typing indicator, scroll-to-bottom
- [ ] Pre-seed chat from devotional "Go Deeper" button
- [ ] Daily usage tracking (free: 20 msg limit enforcement)
- [ ] Bookmark a message

### 4c — Prayer Journal (Days 13–14)
- [ ] Journal list screen + entry screen
- [ ] AI prompt generation (`GET /api/journal/prompt`)
- [ ] Rich text input (expo-rich-text or simple multiline TextInput)
- [ ] Save, edit, delete entries
- [ ] "Share to prayer wall" flow

### 4d — Community Prayer Wall (Days 15–16)
- [ ] Feed with FlashList (paginated, 20/page)
- [ ] 🙏 reaction (optimistic update + server sync)
- [ ] Post prayer request form + moderation call
- [ ] Gemini moderation: POST content → Gemini scores toxicity → auto-approve if safe
- [ ] Category filter pills (All / Health / Family / Work / etc.)

### 4e — Reading Plans + Bookmarks (Days 17–18)
- [ ] Plans browse + enroll + daily reader
- [ ] Progress arc widget on profile
- [ ] Bookmark any verse/devotional/chat message
- [ ] Bookmarks screen with type filters

**Done criteria:** All 10 Must-Have features work on device. All empty states handled. Loading states shown.

---

## Phase 5 — Push Notifications *(Days 19–20)*
**Goal:** Daily reminders and streak protection alerts delivered reliably.

- [ ] Integrate OneSignal SDK in Expo
- [ ] Request notification permission in onboarding
- [ ] Save notification time preference
- [ ] Set up Railway cron job: 5 AM UTC → trigger notifications for each user's local time
- [ ] Streak protection: if user hasn't opened by 9 PM local time, send alert
- [ ] Deep link notification taps to correct screen

**Done criteria:** Test device receives daily notification at correct time. Streak alert fires when streak is at risk.

---

## Phase 6 — UI Polish & Design System *(Days 21–24)*
**Goal:** App looks like the design brief. Consistent, warm, premium.

- [ ] Apply full color palette + dark mode via React Native's `useColorScheme`
- [ ] Import Playfair Display + Lora fonts via `expo-font`
- [ ] Build design system: `<Card>`, `<Button>`, `<ScriptureText>`, `<StreakTree>`, `<PrayerCard>` components
- [ ] Add skeleton loaders to all list/card views
- [ ] Add Lottie animations: streak milestone, prayer reaction
- [ ] Ensure all screens respect safe area insets
- [ ] Accessibility audit: labels, contrast, min touch targets
- [ ] Test on iPhone SE (small) and Pixel 7a (Android)

**Done criteria:** Design review pass. No placeholder UI elements. Dark mode works correctly on all screens.

---

## Phase 7 — Testing & Error Handling *(Days 25–27)*
**Goal:** App handles failures gracefully. No silent errors.

- [ ] Add try/catch to all API calls; display user-facing error messages
- [ ] Handle network offline state (NetInfo) — show cached devotional
- [ ] Test edge cases: broken streak, AI API timeout, empty prayer wall
- [ ] Implement Sentry error reporting (mobile + API)
- [ ] Write integration tests for: auth flow, streak logic, AI rate limiting
- [ ] Moderation test: submit flagged content → verify it doesn't appear
- [ ] Load test: prayer wall with 500 records

**Done criteria:** App does not crash on network failure. All error states have UI feedback. Sentry captures real errors in staging.

---

## Phase 8 — Monetization Setup *(Days 28–29)*
**Goal:** Subscription paywall functional on iOS and Android.

- [ ] Integrate RevenueCat SDK
- [ ] Configure products in App Store Connect + Google Play Console
- [ ] Build Paywall screen (monthly $9.99 / annual $59.99 / 7-day free trial)
- [ ] Enforce AI chat rate limit for free users
- [ ] Show soft paywall when limit hit
- [ ] Handle subscription restoration (RevenueCat `restorePurchases`)
- [ ] Test sandbox purchases on both platforms

**Done criteria:** Sandbox subscription flow completes successfully. Premium flag updates in database. Rate limit enforced correctly for free vs. paid.

---

## Phase 9 — Deployment & App Store Submission *(Days 30–33)*
**Goal:** App live in both stores.

- [ ] Configure EAS Build for production (iOS + Android)
- [ ] Set all production env vars in Railway + EAS
- [ ] Configure Railway production environment with proper resources
- [ ] Enable Supabase point-in-time backups
- [ ] Submit to App Store (screenshots, description, age rating, privacy policy URL)
- [ ] Submit to Google Play (internal test → closed → open → production)
- [ ] Set up custom domain for API (`api.soulseed.app`)
- [ ] Configure Cloudflare for CDN + DDoS protection

**Done criteria:** App is LIVE in both App Store and Google Play. Backend API healthy on Railway. No critical Sentry errors in first 24h.

---

## Build Timeline Summary

| Phase | Days | Goal |
|-------|------|------|
| 0 — Setup | 1 | Repo + env + tools |
| 1 — Schema | 2–3 | DB tables, seed data, RLS |
| 2 — Auth | 4–5 | Signup, login, onboarding |
| 3 — API Layer | 6–8 | All routes + mobile client |
| 4 — Features | 9–18 | All 10 MVP features |
| 5 — Push Notif | 19–20 | Notifications + deep links |
| 6 — UI Polish | 21–24 | Design system + animations |
| 7 — Testing | 25–27 | Error handling + edge cases |
| 8 — Monetization | 28–29 | RevenueCat paywall |
| 9 — Deployment | 30–33 | App Store live |

**Total: ~33 working days (6–7 weeks solo, 3–4 weeks with 2 engineers)**

---

*SoulSeed — Plant the Word. Grow Every Day.*
*Document version 1.0 — Ready for engineering kickoff.*
