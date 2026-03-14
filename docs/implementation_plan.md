# Habit Tracker — Implementation Plan

## Overview

Build a Habit Tracker with Streaks using Next.js 15, Supabase, Drizzle ORM, Tailwind CSS v4, and Shadcn UI. Structured in 6 phases for progressive learning.

---

## Phase 1: Project Setup & Infrastructure (~Day 1-2)

### 1.1 Initialize Next.js Project

```bash
npx -y create-next-app@latest ./ --typescript --tailwind --eslint --app --src-dir --import-alias "@/*"
```

> [!NOTE]
> **Learn:** `create-next-app` scaffolds an App Router project. The `--app` flag uses the new App Router (vs Pages Router). The `--src-dir` flag places code under `src/` for cleaner separation.

### 1.2 ESLint & Prettier Setup

#### [NEW] Install dev dependencies
```bash
npm install -D prettier prettier-plugin-tailwindcss eslint-config-prettier
```

#### [NEW] `.prettierrc`
```json
{
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "all",
  "printWidth": 100,
  "plugins": ["prettier-plugin-tailwindcss"]
}
```

> [!NOTE]
> **Learn:** `prettier-plugin-tailwindcss` auto-sorts Tailwind utility classes in the recommended order (layout → spacing → typography → visuals). This keeps class lists consistent across the codebase.

#### [NEW] `.prettierignore`
```
node_modules
.next
dist
.env*
pnpm-lock.yaml
package-lock.json
```

#### [MODIFY] ESLint config
Add `"prettier"` to the `extends` array (must be last to override conflicting rules):
```json
{
  "extends": ["next/core-web-vitals", "next/typescript", "prettier"]
}
```

> [!NOTE]
> **Learn:** `eslint-config-prettier` **disables** ESLint rules that conflict with Prettier. ESLint handles code quality (unused vars, no-undef), Prettier handles formatting (semicolons, quotes, indentation). They complement each other.

#### [MODIFY] `package.json` — add scripts
```json
{
  "scripts": {
    "lint": "next lint",
    "format": "prettier --write .",
    "format:check": "prettier --check ."
  }
}
```

### 1.3 Install Dependencies

```bash
# Supabase
npm install @supabase/supabase-js @supabase/ssr

# Drizzle ORM
npm install drizzle-orm postgres
npm install -D drizzle-kit

# Shadcn UI
npx -y shadcn@latest init

# Logging
npm install pino pino-pretty

# Charts (Apache ECharts)
npm install echarts echarts-for-react

# Theme
npm install next-themes

# PWA
npm install @serwist/next
npm install -D serwist

# Validation & Date utilities
npm install zod date-fns
```

### 1.4 Project Structure

```
src/
├── app/
│   ├── (auth)/
│   │   ├── layout.tsx                 # Centered auth card layout
│   │   ├── login/page.tsx
│   │   └── signup/page.tsx
│   ├── (dashboard)/
│   │   ├── layout.tsx                 # Dashboard shell with sidebar
│   │   ├── dashboard/page.tsx         # Main overview
│   │   ├── habits/
│   │   │   ├── page.tsx               # Habits list
│   │   │   └── [id]/page.tsx          # Habit detail
│   │   ├── calendar/page.tsx          # Full heatmap
│   │   ├── stats/page.tsx             # Analytics
│   │   ├── goals/page.tsx             # Goal management
│   │   └── settings/page.tsx          # Profile & prefs
│   ├── api/
│   │   ├── auth/callback/route.ts     # OAuth callback
│   │   └── cron/check-streaks/route.ts
│   ├── sw.ts                          # Service worker (Serwist)
│   ├── manifest.ts                    # PWA Web Manifest
│   ├── layout.tsx                     # Root layout
│   └── page.tsx                       # Landing page
├── components/
│   ├── ui/                            # Shadcn components (auto-generated)
│   ├── charts/
│   │   └── echarts-wrapper.tsx        # SSR-safe ECharts wrapper
│   ├── habits/
│   │   ├── habit-card.tsx
│   │   ├── habit-form.tsx
│   │   └── habit-list.tsx
│   ├── heatmap/
│   │   └── calendar-heatmap.tsx
│   ├── stats/
│   │   ├── streak-badge.tsx
│   │   └── stats-card.tsx
│   └── layout/
│       ├── sidebar.tsx
│       ├── header.tsx
│       └── theme-toggle.tsx
├── db/
│   ├── schema/
│   │   ├── index.ts                   # Barrel export
│   │   ├── users.ts
│   │   ├── habits.ts
│   │   ├── habit-logs.ts
│   │   ├── goals.ts
│   │   ├── categories.ts
│   │   └── relations.ts
│   ├── index.ts                       # Drizzle client
│   └── migrations/                    # Generated migrations
├── lib/
│   ├── supabase/
│   │   ├── client.ts                  # Browser Supabase client
│   │   ├── server.ts                  # Server Supabase client
│   │   └── middleware.ts              # Auth middleware helper
│   ├── logger.ts                      # Pino logger
│   ├── streaks.ts                     # Streak calculation engine
│   └── utils.ts                       # cn() + general utils
├── actions/
│   ├── auth.ts                        # Auth server actions
│   ├── habits.ts                      # Habit CRUD
│   ├── habit-logs.ts                  # Log toggle
│   └── goals.ts                       # Goal CRUD
├── hooks/
│   ├── use-habits.ts
│   └── use-streaks.ts
└── types/
    └── index.ts
```

### 1.5 Drizzle Configuration

#### [NEW] `drizzle.config.ts`
```typescript
import { defineConfig } from 'drizzle-kit';

export default defineConfig({
  schema: './src/db/schema/*',
  out: './src/db/migrations',
  dialect: 'postgresql',
  dbCredentials: {
    url: process.env.DATABASE_URL!,
  },
});
```

> [!NOTE]
> **Learn:** `drizzle-kit` has two workflows: `push` (directly apply schema to DB — good for dev), and `generate` + `migrate` (create SQL migration files — good for production). We'll use `push` during development.

#### [NEW] `src/db/index.ts`
```typescript
import { drizzle } from 'drizzle-orm/postgres-js';
import postgres from 'postgres';
import * as schema from './schema';

const client = postgres(process.env.DATABASE_URL!);
export const db = drizzle(client, { schema });
```

### 1.6 Logging Setup

#### [NEW] `src/lib/logger.ts`
```typescript
import pino from 'pino';

export const logger = pino({
  level: process.env.LOG_LEVEL || 'info',
  transport: process.env.NODE_ENV === 'development'
    ? { target: 'pino-pretty', options: { colorize: true } }
    : undefined,
});

// Usage: const authLogger = logger.child({ module: 'auth' });
```

> [!NOTE]
> **Learn:** Pino outputs structured JSON logs — ideal for production log aggregators. `child()` creates a logger with extra context fields automatically attached to every log. Never use `console.log` in production code.

### 1.7 Environment Variables

#### [NEW] `.env.local`
```
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
DATABASE_URL=
CRON_SECRET=
NEXT_PUBLIC_APP_URL=http://localhost:3000
LOG_LEVEL=debug
```

> [!IMPORTANT]
> `NEXT_PUBLIC_*` variables are **exposed to the browser**. Never put secrets in `NEXT_PUBLIC_*` vars. The `SUPABASE_SERVICE_ROLE_KEY` bypasses RLS — use only in server-side code.

---

## Phase 2: Authentication & Authorization (~Day 3-4)

### 2.1 Supabase Auth Clients

#### [NEW] `src/lib/supabase/client.ts`
Browser-side client using `createBrowserClient()` from `@supabase/ssr`.

> [!NOTE]
> **Learn:** Browser client reads/writes cookies browser-side. It's used in Client Components (`"use client"`). Never import the server client in browser code.

#### [NEW] `src/lib/supabase/server.ts`
Server-side client using `createServerClient()` with cookie handling via `next/headers`.

> [!NOTE]
> **Learn:** Server client uses `cookies()` from `next/headers` to read/write auth cookies. This works in Server Components, Server Actions, and Route Handlers — but `cookies()` is only available in request context.

### 2.2 Middleware

#### [NEW] `src/middleware.ts`

```typescript
import { type NextRequest, NextResponse } from 'next/server';
import { createServerClient } from '@supabase/ssr';

export async function middleware(request: NextRequest) {
  // 1. Create Supabase client that reads/writes cookies on the response
  // 2. Refresh the session (updates expired tokens)
  // 3. Check if user is authenticated
  // 4. Redirect logic based on auth state and requested path
}

export const config = {
  matcher: ['/dashboard/:path*', '/login', '/signup'],
};
```

> [!NOTE]
> **Learn:** Middleware runs on the **Edge runtime** before every matched request. The `matcher` pattern limits which routes trigger it. Session refresh here prevents expired tokens on first page load.

### 2.3 Auth Pages

#### [NEW] `src/app/(auth)/layout.tsx`
Centered card layout — wraps login and signup in a visually consistent shell.

> [!NOTE]
> **Learn:** Route groups `(auth)` create shared layouts without adding URL segments. The URL is `/login`, not `/(auth)/login`.

#### [NEW] `src/app/(auth)/login/page.tsx`
Shadcn components: `Card`, `CardHeader`, `CardContent`, `Input`, `Button`, `Label`, `Separator` (between email and OAuth).

#### [NEW] `src/app/(auth)/signup/page.tsx`
Similar to login with additional display name field and Zod validation.

### 2.4 Auth Server Actions

#### [NEW] `src/actions/auth.ts`

| Function | What it does | Key concept |
|---|---|---|
| `signIn(formData)` | `supabase.auth.signInWithPassword()` | Server Action + `redirect()` |
| `signUp(formData)` | `supabase.auth.signUp()` | Zod validation on server |
| `signOut()` | `supabase.auth.signOut()` | Cookie clearing + redirect |
| `signInWithOAuth(provider)` | Generate OAuth URL | `redirectTo` callback config |

> [!NOTE]
> **Learn:** Server Actions use the `"use server"` directive. They receive `FormData`, run on the server, and can `redirect()`. Unlike API Routes, they're RPC-style calls — no manual fetch needed.

### 2.5 OAuth Callback

#### [NEW] `src/app/api/auth/callback/route.ts`
Exchange the OAuth authorization code for a session. This is the redirect target after Google/GitHub auth.

> [!NOTE]
> **Learn:** OAuth2 flow: User → Provider → Redirect back with `code` → Exchange code for tokens → Set session cookie. This route handles the "exchange" step.

### 2.6 User Profile Trigger

SQL to run in Supabase SQL Editor:
```sql
CREATE OR REPLACE FUNCTION public.handle_new_user()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO public.users (id, display_name, avatar_url)
  VALUES (
    NEW.id,
    COALESCE(NEW.raw_user_meta_data->>'full_name', NEW.email),
    NEW.raw_user_meta_data->>'avatar_url'
  );
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

CREATE TRIGGER on_auth_user_created
  AFTER INSERT ON auth.users
  FOR EACH ROW EXECUTE FUNCTION public.handle_new_user();
```

> [!NOTE]
> **Learn:** `SECURITY DEFINER` runs the function as the creator (superuser), bypassing RLS. `NEW` is the just-inserted row. `raw_user_meta_data` contains OAuth profile data.

### 2.7 RLS Policies

Enable RLS and add policies for every table. Example pattern:
```sql
ALTER TABLE habits ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users manage own habits"
  ON habits FOR ALL
  USING (user_id = auth.uid())
  WITH CHECK (user_id = auth.uid());
```

> [!NOTE]
> **Learn:** `USING` filters reads (SELECT/DELETE), `WITH CHECK` validates writes (INSERT/UPDATE). `auth.uid()` returns the current user from the JWT. RLS is a **database-level** security layer — even if your app code has a bug, the DB blocks unauthorized access.

---

## Phase 3: Core Habit Tracking (~Day 5-8)

### 3.1 Database Schemas (Drizzle)

#### [NEW] `src/db/schema/categories.ts`
```typescript
import { pgTable, serial, text } from 'drizzle-orm/pg-core';

export const categories = pgTable('categories', {
  id: serial('id').primaryKey(),
  name: text('name').notNull(),
  icon: text('icon').notNull(),    // emoji or icon name
  color: text('color').notNull(),  // hex or tailwind color
});
```

#### [NEW] `src/db/schema/habits.ts`
Key columns: `uuid` id, foreign keys to users and categories, streak tracking fields (`current_streak`, `best_streak`, `streak_start_date`), `is_archived` for soft delete, timestamps.

> [!NOTE]
> **Learn:** Drizzle uses builder functions like `pgTable()`, `uuid()`, `text()`, `integer()`. Chain `.notNull()`, `.default()`, `.references()` for constraints. The schema IS your type system — Drizzle infers TypeScript types from it.

#### [NEW] `src/db/schema/habit-logs.ts`
Key constraint: `uniqueIndex` on `(habit_id, log_date)` — prevents logging the same habit twice on the same day.
```typescript
export const habitLogsHabitDateIdx = uniqueIndex('habit_logs_habit_date_idx')
  .on(habitLogs.habitId, habitLogs.logDate);
```

#### [NEW] `src/db/schema/relations.ts`
```typescript
import { relations } from 'drizzle-orm';

export const habitsRelations = relations(habits, ({ one, many }) => ({
  user: one(users, { fields: [habits.userId], references: [users.id] }),
  category: one(categories, { fields: [habits.categoryId], references: [categories.id] }),
  logs: many(habitLogs),
}));
```

> [!NOTE]
> **Learn:** Drizzle `relations()` don't create DB constraints — they enable the `.query` relational API. Think of them as "query hints" that tell Drizzle how to join tables when you use `db.query.habits.findMany({ with: { category: true } })`.

### 3.2 Server Actions — Habit CRUD

#### [NEW] `src/actions/habits.ts`

```typescript
'use server';

export async function createHabit(data: NewHabit) {
  const [habit] = await db.insert(habits).values(data).returning();
  // Learn: .returning() gives you the inserted row back — like RETURNING * in SQL
  revalidatePath('/dashboard');
  return habit;
}

export async function getHabits(userId: string) {
  return db.query.habits.findMany({
    where: eq(habits.userId, userId),
    with: { category: true },
    orderBy: [desc(habits.createdAt)],
  });
  // Learn: Relational query with `with` — Drizzle auto-generates the JOIN
}
```

### 3.3 Server Actions — Habit Logs

#### [NEW] `src/actions/habit-logs.ts`

Toggle pattern (insert if missing, delete if exists):
```typescript
export async function toggleHabitLog(habitId: string, date: string) {
  const existing = await db.query.habitLogs.findFirst({
    where: and(eq(habitLogs.habitId, habitId), eq(habitLogs.logDate, date)),
  });

  if (existing) {
    await db.delete(habitLogs).where(eq(habitLogs.id, existing.id));
  } else {
    await db.insert(habitLogs).values({ habitId, userId, logDate: date, completed: true });
  }
  revalidatePath('/dashboard');
}
```

### 3.4 Streak Calculation

#### [NEW] `src/lib/streaks.ts`

**Approach A — Application-level:**
```typescript
export function calculateCurrentStreak(logs: { logDate: string }[]): number {
  // Sort by date descending, iterate, count consecutive days from today
}
```

**Approach B — SQL window function via Drizzle:**
```typescript
const result = await db.execute(sql`
  WITH consecutive AS (
    SELECT log_date,
      log_date - (ROW_NUMBER() OVER (ORDER BY log_date))::int AS grp
    FROM habit_logs
    WHERE habit_id = ${habitId} AND completed = true
  )
  SELECT COUNT(*) as streak FROM consecutive
  WHERE grp = (SELECT grp FROM consecutive ORDER BY log_date DESC LIMIT 1)
`);
```

> [!NOTE]
> **Learn:** The window function trick: consecutive dates minus their row number gives the same "group" value. Non-consecutive dates produce different groups. This is a classic SQL pattern for gap-and-island problems.

### 3.5 UI Components

#### [NEW] `src/components/habits/habit-card.tsx` — `"use client"`
- Shadcn `Card` + `Checkbox` + `Badge` + `DropdownMenu`
- Calls `toggleHabitLog()` Server Action on checkbox change
- Shows streak with 🔥 emoji

#### [NEW] `src/components/habits/habit-form.tsx` — `"use client"`
- Shadcn `Dialog` + `Form` (React Hook Form + Zod)
- Fields: name, description, category (Select), frequency (RadioGroup), color, icon

> [!NOTE]
> **Learn:** Shadcn Form wraps React Hook Form. Schema validation happens both client-side (instant feedback) and server-side (in the Server Action via Zod). Always validate on the server — never trust the client.

#### [NEW] `src/components/habits/habit-list.tsx`
Grid of `HabitCard` components with filter by category and search by name.

### 3.6 Dashboard

#### [NEW] `src/app/(dashboard)/layout.tsx`
Sidebar (`Sidebar` component) + main content area. Sidebar is a `Sheet` on mobile, fixed on desktop.

#### [NEW] `src/app/(dashboard)/dashboard/page.tsx` — Server Component
- Fetch today's habits + logs in the Server Component
- Render progress bar, habit cards grid, quick stats
- Pass data to Client Components as props

> [!NOTE]
> **Learn:** Server Components can `await` data directly — no `useEffect` or loading state needed. Pass the fetched data as props to interactive Client Components.

---

## Phase 4: Visualization & Analytics (~Day 9-12)

### 4.1 GitHub-Style Calendar Heatmap

#### [NEW] `src/components/heatmap/calendar-heatmap.tsx` — `"use client"`

Custom SVG: 52 columns (weeks) × 7 rows (days), colored by activity intensity.

**Data query — gap-filled date series:**
```typescript
const data = await db.execute(sql`
  SELECT d::date as date, COALESCE(COUNT(hl.id), 0) as count
  FROM generate_series(${start}::date, ${end}::date, '1 day') d
  LEFT JOIN habit_logs hl ON hl.log_date = d::date
    AND hl.user_id = ${userId} AND hl.completed = true
  GROUP BY d::date ORDER BY d::date
`);
```

> [!NOTE]
> **Learn:** `generate_series()` creates a row per date in the range. LEFT JOIN ensures days with zero activity still appear. Without gap-filling, the heatmap would have holes.

### 4.2 ECharts Integration

#### [NEW] `src/components/charts/echarts-wrapper.tsx`
```typescript
'use client';
import dynamic from 'next/dynamic';

const ReactEChartsCore = dynamic(
  () => import('echarts-for-react'),
  { ssr: false }
);
```

> [!NOTE]
> **Learn:** ECharts uses browser APIs (Canvas/SVG). `dynamic(() => import(...), { ssr: false })` prevents it from running on the server, avoiding hydration errors.

Build chart components: trend line, category donut, day-of-week bar.

### 4.3 Statistics Dashboard

#### [NEW] `src/app/(dashboard)/stats/page.tsx`

Drizzle aggregate queries:
```typescript
const stats = await db
  .select({
    totalCompletions: count(habitLogs.id),
    avgPerDay: sql<number>`COUNT(*)::float / NULLIF(COUNT(DISTINCT ${habitLogs.logDate}), 0)`,
    bestStreak: max(habits.bestStreak),
  })
  .from(habitLogs)
  .innerJoin(habits, eq(habitLogs.habitId, habits.id))
  .where(eq(habitLogs.userId, userId));
```

> [!NOTE]
> **Learn:** Drizzle's `count()`, `max()`, `avg()` map to SQL aggregates. For custom aggregates, use the `sql<ReturnType>` template tag. `NULLIF` prevents division by zero.

### 4.4 Habit Detail & Calendar Pages

#### [NEW] `src/app/(dashboard)/habits/[id]/page.tsx`
Full heatmap for one habit, completion rate chart, log history DataTable.

#### [NEW] `src/app/(dashboard)/calendar/page.tsx`
Full-year view with navigation. Click a day → modal to view/toggle habits.

---

## Phase 5: Advanced Features (~Day 13-18)

### 5.1 Goal Setting
- Schema: `goals` table (type: streak/total/consistency, target, progress, dates)
- Server Actions: CRUD + aggregate progress queries
- UI: Goals page with progress cards using Shadcn `Progress`

### 5.2 Database Triggers

```sql
CREATE OR REPLACE FUNCTION update_habit_streak()
RETURNS TRIGGER AS $$
DECLARE
  v_streak INTEGER;
  v_best INTEGER;
BEGIN
  -- Calculate current streak using window function
  -- Update habits SET current_streak, best_streak
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER habit_log_streak_trigger
  AFTER INSERT OR DELETE ON habit_logs
  FOR EACH ROW EXECUTE FUNCTION update_habit_streak();
```

> [!NOTE]
> **Learn:** Triggers run automatically on INSERT/DELETE — no app code needed. The streak is always in sync because the database enforces it. This is a key Supabase pattern for derived data.

### 5.3 Cron Job — Streak Reset

#### [NEW] `src/app/api/cron/check-streaks/route.ts`
```typescript
export async function GET(request: Request) {
  // Validate CRON_SECRET header
  // Query habits with broken streaks
  // Reset current_streak = 0
  // Log results
}
```

**Cron setup:** Dokploy dashboard → Add cron job → `curl -H "Authorization: Bearer $CRON_SECRET" https://your-domain/api/cron/check-streaks` → schedule `0 0 * * *`

### 5.4 Settings Page
- Profile editing (display name, avatar, timezone)
- Notification preferences (reminder time, enabled/disabled)

### 5.5 Social Accountability *(Deferred — Post-Core)*

> [!NOTE]
> Schema designed upfront but implementation deferred to Phase 7+ after core product is stable.

---

## Phase 6: Polish & Deployment (~Day 19-21)

### 6.1 Landing Page
Marketing page with hero, features grid, CTA. Metadata API for SEO.

### 6.2 Dark/Light Theme
- `next-themes` ThemeProvider in root layout
- Shadcn dark mode via CSS variables
- Create `src/components/layout/theme-toggle.tsx` — sun/moon dropdown
- Default: dark mode

### 6.3 Responsive Design
Mobile sidebar via Shadcn `Sheet`. Responsive grids. Touch-friendly toggles.

### 6.4 PWA Setup

#### [NEW] `src/app/manifest.ts`
```typescript
import type { MetadataRoute } from 'next';
export default function manifest(): MetadataRoute.Manifest {
  return {
    name: 'Habit Tracker',
    short_name: 'Habits',
    display: 'standalone',
    start_url: '/dashboard',
    theme_color: '#7c3aed',
    background_color: '#0f172a',
    icons: [
      { src: '/icons/icon-192.png', sizes: '192x192', type: 'image/png' },
      { src: '/icons/icon-512.png', sizes: '512x512', type: 'image/png' },
    ],
  };
}
```

#### [NEW] `src/app/sw.ts` — Serwist service worker
#### [MODIFY] `next.config.ts` — wrap with `withSerwist()`
#### [NEW] `public/icons/` — PWA icons

### 6.5 Error Handling & UX
- `error.tsx` per route segment
- `loading.tsx` with Shadcn `Skeleton`
- Toast notifications via `Sonner`
- Optimistic UI for habit toggles

### 6.6 Deploy to Dokploy

#### [NEW] `Dockerfile`
```dockerfile
FROM node:20-alpine AS base

FROM base AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci

FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

FROM base AS runner
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public
EXPOSE 3000
CMD ["node", "server.js"]
```

#### [MODIFY] `next.config.ts` — add `output: 'standalone'`
#### [NEW] `.dockerignore` — node_modules, .next, .env.local, .git

**Deployment steps:**
1. Push to Git
2. Dokploy → New app → connect repo → Dockerfile build
3. Set environment variables
4. Map domain
5. Run `npx drizzle-kit push` for production migration
6. Configure Dokploy cron for `/api/cron/check-streaks`

---

## Verification Plan

| Phase | What to Test | How |
|---|---|---|
| 1 | Project boots, lint/format passes | `npm run dev`, `npm run lint`, `npm run format` |
| 2 | Auth flow end-to-end | Sign up → login → protected page → logout → redirect |
| 3 | CRUD + streaks | Create habit → toggle → verify streak |
| 4 | Visualizations render | Heatmap colors, ECharts without SSR errors |
| 5 | Triggers + cron | Insert log → check streak auto-update, call cron endpoint |
| 6 | PWA + deploy | Mobile install prompt, dark/light toggle, Dokploy URL |

---

## Learning Summary

| Phase | Next.js | Supabase | Drizzle ORM |
|---|---|---|---|
| 1 | App Router, project setup, ESLint/Prettier | Project config, env vars | Config, schema basics |
| 2 | Middleware, Server Actions, route groups | Auth SSR, RLS, triggers | User schema, relations |
| 3 | Server/Client Components, revalidation | RLS enforcement | CRUD, aggregates, window functions |
| 4 | Dynamic imports, Suspense | — | Date series, `generate_series()` |
| 5 | API Routes, cron | Triggers, Edge Functions | Multi-table joins, upserts |
| 6 | Error boundaries, PWA, Docker | Production config (Dokploy) | Production migrations |
