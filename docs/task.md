# Habit Tracker — Task Breakdown

## Phase 1: Project Setup & Infrastructure

### 1A: Initialize & Configure Next.js
- [ ] Run `create-next-app` with TypeScript, Tailwind v4, ESLint, App Router, `src/` dir
- [ ] Verify dev server runs at `localhost:3000`
- [ ] Understand the generated file structure (`app/`, `layout.tsx`, `page.tsx`, `globals.css`)

### 1B: Code Quality — ESLint + Prettier
- [ ] Install Prettier, `prettier-plugin-tailwindcss`, `eslint-config-prettier`
- [ ] Create `.prettierrc` with Tailwind plugin config
- [ ] Create `.prettierignore` (node_modules, .next, dist)
- [ ] Update `.eslintrc.json` / `eslint.config.mjs` — add Prettier compat
- [ ] Add `npm run lint` and `npm run format` scripts to `package.json`
- [ ] Run formatter on entire project to verify it works
- [ ] **Learn:** How ESLint and Prettier interact, what `eslint-config-prettier` does

### 1C: Install & Configure Shadcn UI
- [ ] Run `npx shadcn@latest init` — choose style, base color, CSS variables
- [ ] Understand `components.json` and how Shadcn generates components
- [ ] Install first component: `npx shadcn@latest add button`
- [ ] Test the Button in `page.tsx` to verify Shadcn + Tailwind works
- [ ] **Learn:** How Shadcn differs from component libraries (copy-paste, full ownership)

### 1D: Install Core Dependencies
- [ ] Install Supabase: `@supabase/supabase-js`, `@supabase/ssr`
- [ ] Install Drizzle: `drizzle-orm`, `postgres`, `drizzle-kit` (dev)
- [ ] Install ECharts: `echarts`, `echarts-for-react`
- [ ] Install utilities: `date-fns`, `next-themes`, `zod`
- [ ] Install logging: `pino`, `pino-pretty` (dev)
- [ ] Install PWA: `@serwist/next`, `serwist` (dev)

### 1E: Create Supabase Project
- [ ] Create project on [supabase.com](https://supabase.com)
- [ ] Note the project URL, anon key, service role key, and database URL
- [ ] Create `.env.local` with all environment variables
- [ ] Add `.env.local` to `.gitignore` (should be there by default)
- [ ] **Learn:** What each Supabase key is for (anon = public, service_role = privileged)

### 1F: Configure Drizzle ORM
- [ ] Create `drizzle.config.ts` — point to `DATABASE_URL`, set schema glob, migration dir
- [ ] Create `src/db/index.ts` — initialize Drizzle client with `postgres` driver
- [ ] Create first schema file `src/db/schema/users.ts` — users table
- [ ] Run `npx drizzle-kit push` to verify connection to Supabase
- [ ] **Learn:** Drizzle config file structure, push vs generate+migrate workflow

### 1G: Logging Setup
- [ ] Create `src/lib/logger.ts` — Pino logger with pretty-print (dev) / JSON (prod)
- [ ] Create a child logger example: `logger.child({ module: 'auth' })`
- [ ] Add a test log in `layout.tsx` server component to verify
- [ ] **Learn:** Structured logging vs `console.log`, why Pino, log levels

### 1H: Project Structure Scaffold
- [ ] Create all directories: `src/actions/`, `src/hooks/`, `src/types/`, `src/db/schema/`
- [ ] Create `src/components/layout/sidebar.tsx` (empty placeholder)
- [ ] Create `src/components/layout/header.tsx` (empty placeholder)
- [ ] Create `src/lib/utils.ts` (Shadcn `cn()` utility should already exist)
- [ ] Verify project compiles with `npm run build`

### ✅ Phase 1 Checkpoint
- [ ] `npm run dev` serves a styled page
- [ ] `npm run lint` passes with no errors
- [ ] `npm run format` auto-sorts Tailwind classes
- [ ] Drizzle connects to Supabase (push succeeds)
- [ ] Pino logs appear in terminal

---

## Phase 2: Authentication & Authorization

### 2A: Supabase Auth Client Setup
- [ ] Create `src/lib/supabase/client.ts` — browser-side client using `createBrowserClient()`
- [ ] Create `src/lib/supabase/server.ts` — server-side client using `createServerClient()` with cookies
- [ ] **Learn:** Why Supabase needs separate clients for browser vs server (cookie handling)
- [ ] **Learn:** How `@supabase/ssr` differs from the plain `@supabase/supabase-js`

### 2B: Auth Middleware
- [ ] Create `src/middleware.ts` — refresh session on every request
- [ ] Add route protection: redirect unauthenticated users from `/dashboard/*` to `/login`
- [ ] Add reverse protection: redirect authenticated users from `/login` to `/dashboard`
- [ ] Configure `matcher` in middleware config to target correct routes
- [ ] **Learn:** Next.js middleware execution model, when it runs, what it can access

### 2C: Auth UI — Login Page
- [ ] Create `src/app/(auth)/layout.tsx` — centered card layout for auth pages
- [ ] Create `src/app/(auth)/login/page.tsx` — email/password form
- [ ] Add Shadcn components: `Card`, `Input`, `Button`, `Label`, `Separator`
- [ ] Add OAuth buttons (Google, GitHub) with provider icons
- [ ] Style with Tailwind — dark-themed, centered, responsive
- [ ] **Learn:** Route groups `(auth)` — how parentheses create layout boundaries without URL segments

### 2D: Auth UI — Signup Page
- [ ] Create `src/app/(auth)/signup/page.tsx` — registration form (email, password, display name)
- [ ] Add form validation with `zod` schema
- [ ] Link between login ↔ signup pages

### 2E: Auth Server Actions
- [ ] Create `src/actions/auth.ts` — `signIn(formData)` using `supabase.auth.signInWithPassword()`
- [ ] Add `signUp(formData)` — `supabase.auth.signUp()` + redirect
- [ ] Add `signOut()` — `supabase.auth.signOut()` + redirect to `/login`
- [ ] Add `signInWithOAuth(provider)` — generate OAuth URL + redirect
- [ ] Add error handling with user-friendly messages
- [ ] **Learn:** Server Actions — `"use server"` directive, how form data flows, `redirect()` vs `revalidatePath()`

### 2F: OAuth Callback
- [ ] Create `src/app/api/auth/callback/route.ts` — exchange OAuth code for session
- [ ] Configure Google & GitHub OAuth in Supabase dashboard
- [ ] Set redirect URL in each provider's developer console
- [ ] Test full OAuth flow end-to-end
- [ ] **Learn:** OAuth2 authorization code flow, why the callback route is needed

### 2G: User Profile Table & Trigger
- [ ] Create `src/db/schema/users.ts` — `users` table (id linked to `auth.users`, display_name, avatar_url, timezone)
- [ ] Write SQL trigger in Supabase SQL Editor: auto-insert into `public.users` on `auth.users` INSERT
- [ ] Push schema with `npx drizzle-kit push`
- [ ] Test: sign up a user → verify row appears in both `auth.users` and `public.users`
- [ ] **Learn:** PostgreSQL triggers, PL/pgSQL function syntax, `NEW` record reference

### 2H: Row-Level Security (RLS)
- [ ] Enable RLS on `users` table
- [ ] Create policy: users can only read/update their own profile
- [ ] Test: try to query another user's data → should return empty
- [ ] **Learn:** What RLS is, `auth.uid()` function, policy types (SELECT, INSERT, UPDATE, DELETE, ALL)

### ✅ Phase 2 Checkpoint
- [ ] Can sign up with email/password
- [ ] Can sign in with Google and GitHub
- [ ] Protected routes redirect to login when unauthenticated
- [ ] Authenticated users redirected away from login page
- [ ] User profile auto-created via trigger
- [ ] RLS prevents cross-user data access

---

## Phase 3: Core Habit Tracking

### 3A: Database Schema — Categories
- [ ] Create `src/db/schema/categories.ts` — `categories` table (id, name, icon, color)
- [ ] Seed predefined categories: Health, Productivity, Mindfulness, Education, Fitness, Social, Creative
- [ ] Push schema and verify in Supabase Table Editor
- [ ] **Learn:** Drizzle `pgTable()`, column types (`serial`, `text`, `varchar`)

### 3B: Database Schema — Habits
- [ ] Create `src/db/schema/habits.ts` — full habits table
- [ ] Columns: id (uuid), user_id (FK), category_id (FK), name, description, frequency, frequency_days, color, icon, current_streak, best_streak, streak_start_date, is_archived, created_at, updated_at
- [ ] Add foreign key references to `users` and `categories`
- [ ] Push and verify
- [ ] **Learn:** Drizzle column types (`uuid`, `integer`, `boolean`, `date`, `timestamp`), default values, foreign keys

### 3C: Database Schema — Habit Logs
- [ ] Create `src/db/schema/habit-logs.ts` — `habit_logs` table
- [ ] Columns: id (uuid), habit_id (FK), user_id (FK), log_date (date), completed (boolean), note (text), created_at
- [ ] Add unique constraint on `(habit_id, log_date)` — one log per habit per day
- [ ] Push and verify
- [ ] **Learn:** Composite unique constraints in Drizzle, `uniqueIndex()`

### 3D: Drizzle Relations
- [ ] Create `src/db/schema/relations.ts` — define `relations()` for users ↔ habits ↔ logs ↔ categories
- [ ] Export all schemas from `src/db/schema/index.ts` barrel file
- [ ] **Learn:** Drizzle relational query API, `one()` vs `many()`, how relations map to SQL joins

### 3E: RLS for New Tables
- [ ] Enable RLS on `habits` and `habit_logs`
- [ ] Add policies: users can CRUD their own data only
- [ ] Add policy: categories readable by all (public data)
- [ ] Test RLS with Supabase SQL Editor

### 3F: Habit CRUD — Server Actions
- [ ] Create `src/actions/habits.ts` with `"use server"`
- [ ] `createHabit(data)` — `db.insert()` with `.returning()`
- [ ] `updateHabit(id, data)` — `db.update().set().where()`
- [ ] `archiveHabit(id)` — soft delete by setting `is_archived = true`
- [ ] `getHabits(userId)` — relational query with `.with({ category: true })`
- [ ] `getHabitById(id)` — single habit with category and recent logs
- [ ] Add `revalidatePath()` after mutations
- [ ] Add Pino logging for each action
- [ ] **Learn:** Drizzle insert/update/delete, `.returning()`, relational queries with `with`, `revalidatePath`

### 3G: Habit Log — Server Actions
- [ ] Create `src/actions/habit-logs.ts`
- [ ] `toggleHabitLog(habitId, date)` — insert if not exists, delete if exists (toggle pattern)
- [ ] `getLogsForDate(userId, date)` — all habits + whether logged today (LEFT JOIN)
- [ ] `getLogsForRange(userId, habitId, startDate, endDate)` — for heatmap data
- [ ] **Learn:** Upsert pattern with Drizzle, `onConflictDoNothing()`, date filtering with `between()`

### 3H: Streak Calculation Engine
- [ ] Create `src/lib/streaks.ts`
- [ ] **Approach A (app-level):** `calculateStreak(logs)` — iterate sorted logs, count consecutive dates
- [ ] **Approach B (SQL):** Streak via SQL window function + Drizzle `sql` template tag
- [ ] `calculateBestStreak(logs)` — find max consecutive sequence
- [ ] Write edge case handling: gaps, future dates, timezone boundaries
- [ ] **Learn:** Window functions (`ROW_NUMBER`), CTEs, date arithmetic in PostgreSQL, Drizzle `sql` tag

### 3I: Habit Card Component
- [ ] Create `src/components/habits/habit-card.tsx` — client component
- [ ] Shadcn `Card` with: habit name, category badge, streak fire emoji + count
- [ ] `Checkbox` for toggling today's completion (calls `toggleHabitLog` Server Action)
- [ ] Color indicator from habit's color setting
- [ ] Quick action menu (edit, archive) using Shadcn `DropdownMenu`
- [ ] **Learn:** Client vs Server Components, calling Server Actions from client, optimistic updates

### 3J: Habit Form Component
- [ ] Create `src/components/habits/habit-form.tsx` — Shadcn `Dialog` + `Form`
- [ ] Zod validation schema for habit creation
- [ ] Fields: name, description, category (Select), frequency (RadioGroup), color (custom picker), icon
- [ ] Handle both create and edit modes
- [ ] **Learn:** Shadcn Form + React Hook Form + Zod integration, controlled vs uncontrolled forms

### 3K: Habit List & Dashboard Page
- [ ] Create `src/components/habits/habit-list.tsx` — grid of habit cards with filter/search
- [ ] Create `src/app/(dashboard)/layout.tsx` — sidebar + main content layout
- [ ] Create `src/app/(dashboard)/dashboard/page.tsx` — today's habits, progress bar, quick stats
- [ ] Implement empty state when no habits exist
- [ ] **Learn:** Server Component data fetching, passing data to Client Components, layout patterns

### ✅ Phase 3 Checkpoint
- [ ] Can create, edit, archive habits
- [ ] Can toggle daily habit completion
- [ ] Streaks calculate correctly (current + best)
- [ ] Dashboard shows today's habits with progress
- [ ] Form validation works with error messages

---

## Phase 4: Visualization & Analytics

### 4A: GitHub-Style Calendar Heatmap
- [ ] Create `src/components/heatmap/calendar-heatmap.tsx` — custom SVG component
- [ ] Render 52-week grid with day cells (7 rows × 52 columns)
- [ ] Color intensity based on completion count per day (5-level scale)
- [ ] Add month labels at top, day-of-week labels on left
- [ ] Add tooltip on hover showing date and count
- [ ] Write the Drizzle query: `generate_series()` LEFT JOIN with `habit_logs` for gap-filling
- [ ] **Learn:** SVG rendering in React, `generate_series()`, gap-filling queries, color interpolation

### 4B: ECharts Setup & Trend Chart
- [ ] Create `src/components/charts/echarts-wrapper.tsx` — lazy-loaded ECharts wrapper
- [ ] Handle SSR: dynamically import ECharts (client-only with `"use client"` + `dynamic()`)
- [ ] Build trend chart: completions per day over last 30/90 days (area chart)
- [ ] Support dark/light theme via ECharts theme config
- [ ] **Learn:** Apache ECharts options API, dynamic imports, SSR-safe client components

### 4C: Statistics Dashboard
- [ ] Create `src/app/(dashboard)/stats/page.tsx`
- [ ] Write Drizzle aggregate queries: total habits, total completions, avg completion rate
- [ ] Stats cards row: overall numbers with trend indicators
- [ ] Category breakdown: ECharts donut chart
- [ ] Day-of-week analysis: ECharts bar chart
- [ ] Streak leaderboard: ranked list of habits by current streak
- [ ] **Learn:** Drizzle `count()`, `avg()`, `max()`, `sql` template for custom aggregates, `GROUP BY`

### 4D: Habit Detail Page
- [ ] Create `src/app/(dashboard)/habits/[id]/page.tsx`
- [ ] Full-width heatmap for single habit (reuse heatmap component)
- [ ] Completion rate over time (ECharts line chart)
- [ ] Streak history: best streaks timeline
- [ ] Log history: Shadcn `DataTable` with date, status, notes, pagination
- [ ] **Learn:** Dynamic routes `[id]`, `params` in App Router, single-habit data fetching

### 4E: Calendar Page
- [ ] Create `src/app/(dashboard)/calendar/page.tsx`
- [ ] Full-year heatmap view with year navigation
- [ ] Click on a day → show modal with habits and toggle ability
- [ ] Filter by habit or view all combined
- [ ] **Learn:** Interactive SVG events, modal patterns, multi-habit aggregate queries

### ✅ Phase 4 Checkpoint
- [ ] Heatmap renders with correct colors and data
- [ ] ECharts renders without SSR errors
- [ ] Stats page shows accurate aggregates
- [ ] Habit detail page shows full history
- [ ] Calendar click interaction works

---

## Phase 5: Advanced Features

### 5A: Goals Schema & CRUD
- [ ] Create `src/db/schema/goals.ts` — goals table (streak target, total completions, consistency %)
- [ ] Push schema, enable RLS
- [ ] Create `src/actions/goals.ts` — CRUD + progress calculation with aggregate queries
- [ ] Create `src/app/(dashboard)/goals/page.tsx` — active goals, creation form, completed archive
- [ ] **Learn:** Multi-table Drizzle queries, percentage calculations, goal tracking patterns

### 5B: Database Triggers — Automatic Streak Updates
- [ ] Write PL/pgSQL function `update_habit_streak()` in Supabase SQL Editor
- [ ] Create trigger: `AFTER INSERT OR DELETE ON habit_logs` → recalculate streaks
- [ ] Test: insert a log → verify `current_streak` and `best_streak` update automatically
- [ ] Test: delete a log → verify streak recalculates
- [ ] **Learn:** PL/pgSQL syntax, trigger types (BEFORE/AFTER, ROW/STATEMENT), `NEW`/`OLD` records

### 5C: Cron Job — Streak Reset
- [ ] Create `src/app/api/cron/check-streaks/route.ts`
- [ ] Query habits where last log date was before yesterday
- [ ] Reset `current_streak = 0` for broken streaks
- [ ] Protect with `CRON_SECRET` header validation
- [ ] Set up Dokploy cron OR Supabase `pg_cron`
- [ ] **Learn:** API Routes in App Router, cron scheduling, `pg_cron` extension, idempotent operations

### 5D: Reminders (Email Notifications)
- [ ] Create user settings: reminder_enabled, reminder_time
- [ ] Create `src/app/(dashboard)/settings/page.tsx` — profile + notification prefs
- [ ] Set up email sending (Resend or Supabase Edge Function)
- [ ] **Learn:** Edge Functions, email integration, user preferences storage

### 5E: Social Accountability *(Deferred — Post-Core)*
- [ ] Design `social.ts` schema (friendships, shared_progress)
- [ ] *Implementation deferred to Phase 7+*

### ✅ Phase 5 Checkpoint
- [ ] Goals track progress automatically
- [ ] Triggers update streaks on log insert/delete
- [ ] Cron job resets broken streaks daily
- [ ] Settings page saves user preferences

---

## Phase 6: Polish & Deployment

### 6A: Landing Page
- [ ] Create marketing landing page at `/`
- [ ] Hero section with app preview screenshot
- [ ] Feature highlights grid
- [ ] CTA to sign up
- [ ] **Learn:** Static vs dynamic pages, metadata API for SEO

### 6B: Dark/Light Theme
- [ ] Install and configure `next-themes` ThemeProvider
- [ ] Create theme toggle component (Shadcn `DropdownMenu` with sun/moon icons)
- [ ] Verify all pages respect theme (especially ECharts)
- [ ] Default to dark mode
- [ ] **Learn:** CSS variables for theming, `next-themes` + Shadcn integration

### 6C: Responsive Design
- [ ] Implement mobile sidebar using Shadcn `Sheet`
- [ ] Make habit cards responsive (grid → stack on mobile)
- [ ] Responsive charts (resize on viewport change)
- [ ] Touch-friendly habit toggles

### 6D: PWA Setup
- [ ] Create `src/app/manifest.ts` — web manifest via metadata API
- [ ] Create `src/app/sw.ts` — Serwist service worker with caching strategies
- [ ] Update `next.config.ts` with `withSerwist()` wrapper
- [ ] Generate PWA icons (192×192, 512×512) in `public/icons/`
- [ ] Test install prompt on mobile and desktop
- [ ] **Learn:** Service workers, caching strategies, web manifest, installable web apps

### 6E: Error Handling & UX Polish
- [ ] Add `error.tsx` boundaries per route segment
- [ ] Add `loading.tsx` with skeleton loaders (Shadcn `Skeleton`)
- [ ] Toast notifications for action results (Shadcn `Sonner`)
- [ ] Optimistic UI for habit toggles
- [ ] **Learn:** Error boundaries, Suspense, streaming, optimistic updates

### 6F: Deploy to Dokploy
- [ ] Create `Dockerfile` (multi-stage build, standalone output)
- [ ] Set `output: 'standalone'` in `next.config.ts`
- [ ] Create `.dockerignore` (node_modules, .next, .env.local)
- [ ] Push to Git → connect in Dokploy dashboard
- [ ] Configure env variables and domain in Dokploy
- [ ] Run production migration: `npx drizzle-kit push`
- [ ] Set up cron job in Dokploy for streak reset
- [ ] Verify production build + PWA install
- [ ] **Learn:** Docker multi-stage builds, Next.js standalone output, self-hosted deployment

### ✅ Phase 6 Checkpoint
- [ ] Landing page looks polished
- [ ] Dark/light theme works everywhere
- [ ] PWA install works on mobile
- [ ] Error/loading states work correctly
- [ ] Production deployment accessible via domain
