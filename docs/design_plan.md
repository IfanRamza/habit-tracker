# Habit Tracker — Design Plan

## 1. Overview

A full-stack habit tracking application that helps users build and maintain daily habits through streak tracking, visual heatmaps, goal setting, and social accountability. Built as a learning project to master **Next.js (App Router)**, **Supabase**, and **Drizzle ORM**.

---

## 2. Tech Stack

| Layer | Technology | Why |
|---|---|---|
| **Framework** | Next.js 15 (App Router) | Server Components, Server Actions, API Routes, Middleware |
| **Database** | Supabase PostgreSQL | Managed Postgres, Auth, Edge Functions, Realtime, Triggers |
| **ORM** | Drizzle ORM | Type-safe queries, migrations, aggregate functions |
| **Auth** | Supabase Auth | Email/password + OAuth (Google, GitHub) |
| **Styling** | Tailwind CSS v4 + Shadcn UI | Rapid UI development with accessible components |
| **Code Quality** | ESLint + Prettier + `prettier-plugin-tailwindcss` | Linting, formatting, auto-sorted Tailwind classes |
| **Charts** | Apache ECharts | Rich, interactive statistics & insights visualization |
| **Heatmap** | Custom component (SVG-based) | GitHub-style contribution calendar |
| **Logging** | Pino (server) + custom client logger | Structured JSON logging |
| **Deployment** | Dokploy (self-hosted) | Docker-based deployment on your own server |
| **PWA** | `next-pwa` / `@serwist/next` | Installable app, offline support, push notifications |

---

## 3. System Architecture

```mermaid
graph TB
    subgraph Client["Client (Browser)"]
        UI["Next.js App Router<br/>React Server Components"]
        CC["Client Components<br/>(Interactive UI)"]
    end

    subgraph Server["Next.js Server"]
        SA["Server Actions"]
        MW["Middleware<br/>(Auth Guard)"]
        API["API Routes<br/>(Webhooks, Cron)"]
        LOG["Pino Logger"]
    end

    subgraph Supabase["Supabase Platform"]
        AUTH["Supabase Auth"]
        DB["PostgreSQL"]
        RLS["Row-Level Security"]
        TRIG["Database Triggers"]
        EDGE["Edge Functions / Cron<br/>(pg_cron or app-level)"]
        RT["Realtime"]
    end

    subgraph Drizzle["Drizzle ORM Layer"]
        SCHEMA["Schema Definitions"]
        MIG["Migrations"]
        QUERY["Typed Queries"]
    end

    UI --> CC
    CC --> SA
    UI --> SA
    MW --> AUTH
    SA --> QUERY
    API --> QUERY
    QUERY --> DB
    DB --> RLS
    DB --> TRIG
    EDGE --> DB
    RT --> CC
```

### Key Architectural Decisions

1. **Server Components by default** — fetch data on the server, minimize client JS
2. **Server Actions for mutations** — form submissions and data changes via Server Actions
3. **Drizzle as the data layer** — all DB access goes through Drizzle, never raw Supabase client for data queries
4. **Supabase Auth only for authentication** — use `@supabase/ssr` for session management
5. **RLS as a safety net** — enforce row-level security at the database level in addition to application-level checks

---

## 4. Database Schema

### Entity Relationship Diagram

```mermaid
erDiagram
    users ||--o{ habits : creates
    users ||--o{ habit_logs : logs
    users ||--o{ goals : sets
    users ||--o{ friendships : has
    users ||--o{ shared_progress : shares
    habits ||--o{ habit_logs : has
    habits ||--o{ goals : has
    categories ||--o{ habits : categorizes

    users {
        uuid id PK
        text display_name
        text avatar_url
        text timezone
        timestamp created_at
        timestamp updated_at
    }

    categories {
        serial id PK
        text name
        text icon
        text color
    }

    habits {
        uuid id PK
        uuid user_id FK
        int category_id FK
        text name
        text description
        text frequency "daily | weekly | custom"
        int[] frequency_days "for weekly/custom"
        text color
        text icon
        int current_streak
        int best_streak
        date streak_start_date
        boolean is_archived
        timestamp created_at
        timestamp updated_at
    }

    habit_logs {
        uuid id PK
        uuid habit_id FK
        uuid user_id FK
        date log_date
        boolean completed
        text note
        timestamp created_at
    }

    goals {
        uuid id PK
        uuid user_id FK
        uuid habit_id FK
        text goal_type "streak | total_completions | consistency"
        int target_value
        int current_value
        date start_date
        date end_date
        boolean achieved
        timestamp created_at
    }

    friendships {
        uuid id PK
        uuid user_id FK
        uuid friend_id FK
        text status "pending | accepted | rejected"
        timestamp created_at
    }

    shared_progress {
        uuid id PK
        uuid user_id FK
        uuid habit_id FK
        boolean is_public
        text share_code
        timestamp created_at
    }
```

### Drizzle Schema Highlights

Key patterns you'll learn:

- **Aggregate queries**: `current_streak`, `best_streak` computed via Drizzle's `sql` template
- **Date series generation**: PostgreSQL `generate_series()` for heatmap gap-filling
- **Streak calculation**: Window functions and recursive CTEs via Drizzle
- **Composite unique constraints**: `(habit_id, log_date)` ensures one log per habit per day

### Database Triggers (Supabase)

| Trigger | When | Purpose |
|---|---|---|
| `on_habit_log_insert` | After INSERT on `habit_logs` | Recalculate `current_streak` and `best_streak` on the habit |
| `on_habit_log_delete` | After DELETE on `habit_logs` | Recalculate streaks when a log is removed |
| `on_auth_user_created` | After INSERT on `auth.users` | Create a corresponding row in `public.users` |

### Supabase Cron Jobs (Edge Functions)

| Job | Schedule | Purpose |
|---|---|---|
| `reset-daily-streaks` | `0 0 * * *` (midnight UTC) | Check for broken streaks and reset `current_streak` to 0 |
| `send-reminders` | `0 8 * * *` | Send push/email reminders for unlogged habits |
| `update-goal-progress` | `0 1 * * *` | Recalculate goal `current_value` |

---

## 5. Authentication & Authorization

### Auth Flow

```mermaid
sequenceDiagram
    participant U as User
    participant MW as Middleware
    participant SA as Supabase Auth
    participant APP as App

    U->>MW: Request page
    MW->>SA: Validate session cookie
    alt Valid session
        SA-->>MW: User data
        MW->>APP: Forward with user context
    else Invalid/expired
        SA-->>MW: No session
        MW->>U: Redirect to /login
    end
```

### Key Components

- **`@supabase/ssr`** — Cookie-based session management for SSR compatibility
- **Middleware** (`middleware.ts`) — Protects all `/dashboard/*` routes
- **RLS Policies** — Every table has policies ensuring `user_id = auth.uid()`
- **OAuth Providers** — Google and GitHub via Supabase dashboard configuration

---

## 6. Logging Strategy

| Context | Tool | Format | Details |
|---|---|---|---|
| Server (Server Actions, API Routes) | **Pino** | Structured JSON | Request ID, user ID, action, duration |
| Client (Browser) | Custom logger wrapper | Console + optional remote | Errors, user interactions |
| Database | Supabase Dashboard | Built-in | Query performance, trigger execution |

### Log Levels
- `error` — Unrecoverable failures
- `warn` — Recoverable issues, degraded UX
- `info` — Business events (habit logged, streak achieved)
- `debug` — Development details (query timing, auth flow)

---

## 7. UI/UX Design

### Page Structure

```
/                       → Landing page (marketing)
/login                  → Sign in / Sign up
/dashboard              → Main dashboard (today's habits + stats)
/dashboard/habits       → All habits list + CRUD
/dashboard/habits/[id]  → Single habit detail + history
/dashboard/calendar     → Full heatmap calendar view
/dashboard/stats        → Analytics & insights
/dashboard/goals        → Goal management
/dashboard/social       → Friends & shared progress
/dashboard/settings     → Profile & preferences
```

### Dashboard Layout

```
┌─────────────────────────────────────────────────────┐
│  Sidebar (collapsible)  │         Main Content       │
│                         │                            │
│  🏠 Dashboard           │  ┌──────────────────────┐  │
│  ✅ Habits              │  │  Today's Progress    │  │
│  📅 Calendar            │  │  ██████░░░░ 6/10     │  │
│  📊 Stats               │  └──────────────────────┘  │
│  🎯 Goals               │                            │
│  👥 Social              │  ┌──────────────────────┐  │
│  ⚙️ Settings            │  │  Habit Cards Grid    │  │
│                         │  │  ☐ Exercise  🔥 12   │  │
│  ──────────────         │  │  ☑ Read       🔥 30   │  │
│  Current Streaks        │  │  ☐ Meditate  🔥 5    │  │
│  🔥 30 Reading          │  └──────────────────────┘  │
│  🔥 12 Exercise         │                            │
│                         │  ┌──────────────────────┐  │
│                         │  │  Heatmap (last 12w)  │  │
│                         │  │  ░▒▓█▒░▓█░▒▓▒█░▒▓   │  │
│                         │  └──────────────────────┘  │
└─────────────────────────────────────────────────────┘
```

### Component Architecture (Shadcn UI)

| Component | Shadcn Base | Custom Behavior |
|---|---|---|
| Habit Card | `Card` + `Checkbox` | Toggle completion, streak badge, category color |
| Habit Form | `Dialog` + `Form` + `Input` + `Select` | Create/edit habit with category and frequency |
| Heatmap | Custom SVG | GitHub-style contribution graph |
| Streak Badge | `Badge` | Fire emoji + count, animation on milestone |
| Stats Card | `Card` | Animated counters, trend indicators |
| Calendar View | Custom grid | Year/month navigation, intensity colors |
| Goal Progress | `Progress` + `Card` | Circular or linear progress with targets |
| Nav Sidebar | `Sheet` (mobile) + fixed sidebar | Collapsible, active route highlighting |
| Data Tables | `Table` + `DataTable` | Sortable habit history with pagination |

### Theme Mode

Use **Shadcn's built-in dark/light mode** via `next-themes`. Default to **dark mode**, with a toggle in the header/settings.

### Design Tokens

```
Primary:      hsl(262, 83%, 58%)  — Purple (brand)
Secondary:    hsl(220, 70%, 50%)  — Blue (accents)
Success:      hsl(142, 76%, 36%)  — Green (completed)
Warning:      hsl(38, 92%, 50%)   — Amber (at risk)
Destructive:  hsl(0, 84%, 60%)    — Red (broken streak)
Background:   hsl(222, 47%, 11%)  — Dark mode default
```

### Heatmap Color Scale (GitHub-style)

```
No activity:  hsl(222, 30%, 18%)  — Very dark
Low:          hsl(142, 40%, 25%)  — Dark green
Medium:       hsl(142, 50%, 35%)  — Medium green
High:         hsl(142, 60%, 45%)  — Bright green
Max:          hsl(142, 76%, 55%)  — Vivid green
```

---

## 8. PWA Strategy

### Capabilities
- **Installable**: Add to home screen on mobile and desktop
- **Offline-ready**: Cache static assets and previously loaded data via service worker
- **App-like**: Standalone display mode, custom splash screen, theme color
- **Push notifications**: Reminder notifications for unlogged habits (future enhancement)

### Manifest Configuration
```json
{
  "name": "Habit Tracker",
  "short_name": "Habits",
  "display": "standalone",
  "start_url": "/dashboard",
  "theme_color": "#7c3aed",
  "background_color": "#0f172a",
  "icons": ["192x192", "512x512"]
}
```

### Caching Strategy
| Resource | Strategy | Reason |
|---|---|---|
| Static assets (JS/CSS/fonts) | Cache-first | Rarely change |
| API responses | Network-first | Need fresh data, fallback to cached |
| Images/icons | Cache-first | Immutable |
| HTML pages | Network-first | Always try fresh |

---

## 9. Key Learning Objectives

### Next.js Concepts
- App Router (layouts, loading, error boundaries)
- Server Components vs Client Components
- Server Actions for data mutations
- Middleware for auth guards
- Dynamic and parallel routes
- Data fetching patterns (streaming, suspense)

### Supabase Concepts
- Auth with `@supabase/ssr`
- Row-Level Security policies
- Database triggers (PL/pgSQL functions)
- Edge Functions for cron jobs
- Realtime subscriptions (for social features)

### Drizzle ORM Concepts
- Schema definition with TypeScript
- Push/migration workflows
- Relational queries with `relations()`
- Aggregate queries (`count`, `sum`, `avg`)
- Complex queries using `sql` template tag
- Date range queries and series generation
- Window functions for streak calculations
