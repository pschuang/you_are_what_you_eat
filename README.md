# You Are What You Eat

A mobile diet tracking app for iOS and Android. Take a photo of your food or a nutrition label — AI identifies the items and estimates calories automatically.

---

## Tech Stack

| Layer | Technology | Why |
|---|---|---|
| **Mobile** | [Expo](https://expo.dev) (React Native + TypeScript) | Single codebase for iOS & Android; instant device testing via Expo Go |
| **Navigation** | [Expo Router](https://expo.github.io/router) v6 | File-based routing (like Next.js, but for mobile) |
| **Backend** | [Supabase](https://supabase.com) | Auth + PostgreSQL + File Storage in one dashboard; no server to manage |
| **AI Vision** | [OpenAI GPT-4o Vision](https://platform.openai.com/docs/guides/vision) | One API call handles food recognition, portion estimation, and nutrition label OCR |
| **State** | [Zustand](https://github.com/pmndrs/zustand) | Minimal global state — no boilerplate |
| **HTTP Client** | Supabase Edge Functions (Deno) | Keeps the OpenAI API key server-side; never ships in the app binary |

---

## Folder Structure

```
you_are_what_you_eat/
│
├── app/                          # All screens — Expo Router maps files to routes
│   ├── _layout.tsx               # Root layout: auth gate + session provider
│   ├── +not-found.tsx            # 404 fallback
│   ├── modal.tsx                 # Generic modal route
│   │
│   ├── (auth)/                   # Unauthenticated screens (no tab bar)
│   │   ├── login.tsx             # Email/password login via Supabase Auth
│   │   └── signup.tsx            # New account creation
│   │
│   ├── (tabs)/                   # Main app — shown after login
│   │   ├── _layout.tsx           # Tab bar config (Today / Log Meal / History)
│   │   ├── index.tsx             # Today's dashboard: calorie ring + meal list
│   │   ├── camera.tsx            # Photo capture → AI analysis → meal confirmation
│   │   └── history.tsx           # Past meals by date
│   │
│   └── meal/
│       └── [id].tsx              # Meal detail: review/edit food items before saving
│
├── components/                   # Reusable UI components
│   ├── MealCard.tsx              # (TODO) Single meal summary card
│   ├── CalorieRing.tsx           # (TODO) Daily progress ring
│   ├── FoodItemRow.tsx           # (TODO) Single food item row with calorie badge
│   └── ...                       # Template helpers (useColorScheme, etc.)
│
├── lib/                          # Pure utility modules (no UI)
│   ├── supabase.ts               # Supabase client initialisation (auth + session persistence)
│   └── nutrition.ts              # Calorie aggregation helpers
│
├── store/
│   └── useMealStore.ts           # Zustand store: today's meals + pending AI analysis result
│
├── types/
│   └── meal.ts                   # TypeScript interfaces: Meal, MealItem, AnalysisResult
│
├── supabase/
│   ├── migrations/
│   │   └── 001_initial_schema.sql  # meals + meal_items tables with RLS policies
│   └── functions/
│       └── analyze-food/
│           └── index.ts           # Edge Function: receives base64 image → calls GPT-4o → returns JSON
│
├── constants/                    # Theme colours, spacing
├── assets/                       # Fonts, images
│
├── .env.example                  # Template for required environment variables
├── app.json                      # Expo project config
├── package.json
└── tsconfig.json
```

---

## Data Flow

```
User taps camera
      │
      ▼
expo-camera captures frame
      │
      ▼ base64 image
Supabase Edge Function (analyze-food)
      │
      ▼ image + prompt
OpenAI GPT-4o Vision API
      │
      ▼ JSON { food_items, total_calories, meal_type }
Meal confirmation screen  ← user can edit before saving
      │
      ▼
Supabase: INSERT into meals + meal_items
      │
      ▼
Zustand store updated → Dashboard re-renders
```

---

## Database Schema

```sql
-- One row per eating occasion
meals (id, user_id, meal_type, photo_url, total_calories, logged_at)

-- Individual food items within a meal
meal_items (id, meal_id, food_name, estimated_calories, quantity_description, source)
```

Row Level Security ensures each user can only read/write their own rows.

---

## Getting Started

### 1. Install dependencies
```bash
npm install --legacy-peer-deps
```

### 2. Set up Supabase
1. Create a project at [supabase.com](https://supabase.com)
2. Run the migration in the Supabase SQL editor:
   ```
   supabase/migrations/001_initial_schema.sql
   ```
3. Copy `.env.example` to `.env` and fill in your project URL and anon key

### 3. Deploy the Edge Function
```bash
npm install -g supabase          # install Supabase CLI
supabase login
supabase link --project-ref YOUR_PROJECT_REF
supabase secrets set OPENAI_API_KEY=sk-...
supabase functions deploy analyze-food
```

### 4. Run on your phone
```bash
npm start
```
Scan the QR code with **Expo Go** (iOS App Store / Google Play).

---

## Build Order (MVP)

- [x] Project scaffold + dependencies
- [ ] Auth screens (login / signup)
- [ ] Camera → Edge Function → GPT-4o analysis
- [ ] Meal confirmation / edit screen
- [ ] Today dashboard (calorie ring + meal list)
- [ ] History screen
