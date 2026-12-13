# Architecture — Hồi Nét

> Every claim below cites `path:line` in this repository (checked against commit `ca302f3` plus this change). Mermaid diagrams are written to GitHub's renderer; rendering was not verified before push.

## 1. System context

```mermaid
flowchart LR
  user["User (browser)"]
  admin["Admin / editor"]
  app["Hồi Nét - Next.js 16 app (App Router)"]
  sb[("Supabase: Postgres + Auth")]
  gem["Google Gemini API"]
  cld["Cloudinary"]
  hc["hCaptcha"]
  rd[("Redis (optional)")]
  user --> app
  admin --> app
  app --> sb
  app --> gem
  app --> cld
  app --> hc
  app -.-> rd
```

- Next.js App Router app, scripts `dev`/`build`/`start`: `package.json:7`, `package.json:8`.
- Gemini via `@google/genai`: `package.json:14`, client created in `lib/gemini.ts:174`; default model constant `lib/gemini.ts:54`.
- Supabase via `@supabase/ssr`: `package.json:20`; session refresh in `lib/supabase/middleware.ts:19`.
- Cloudinary upload: `app/api/upload/route.ts:106`.
- hCaptcha server-side verification on sign-up: `app/api/auth/sign-up/route.ts:67`.
- Redis is optional: connection is taken from `REDIS_URL` at `lib/redis.ts:28`. The path-based limiter used by middleware is in-memory only because middleware runs on the Edge runtime (`lib/rate-limit.ts:2`); Redis-backed limits are for Node-runtime routes.

## 2. Components and modules

```mermaid
flowchart TB
  subgraph Edge["Request edge"]
    MW["middleware.ts: session, RBAC, rate limit, security headers"]
  end
  subgraph UI["app/ pages"]
    P1["landing, pricing, blog, team"]
    P2["dashboard, requests, request-photo, studio"]
    P3["admin panel"]
  end
  subgraph API["app/api route handlers"]
    A1["process-images"]
    A2["requests"]
    A3["upload / secure-upload / upload-avatar"]
    A4["auth/*"]
    A5["admin/*"]
    A6["health"]
  end
  subgraph LIB["lib/"]
    L1["auth-server, permissions"]
    L2["gemini, quota, cache"]
    L3["rate-limit, redis"]
    L4["optimistic-lock"]
    L5["cloudinary, ai-image-upload"]
  end
  MW --> UI
  MW --> API
  UI --> API
  A1 --> L1 & L2 & L5
  A2 --> L1
  A3 --> L5
  A5 --> L1 & L4
  MW --> L3
```

- Middleware entry and matcher: `middleware.ts:91`, `middleware.ts:213`; it calls `updateSession` at `middleware.ts:101`, applies the rate limiter at `middleware.ts:136`, blocks non-admins from `/admin` at `middleware.ts:188`, and sets the security headers defined at `middleware.ts:37`.
- Roles (`admin | moderator | editor | user`): `lib/permissions.ts:12`. API-side check: `lib/auth-server.ts:78`.
- Optimistic locking helper for multi-admin edits: `lib/optimistic-lock.ts:45`.
- Image processing API: `app/api/process-images/route.ts:23`. Request CRUD: `app/api/requests/route.ts:42`. Health check: `app/api/health/route.ts:43`. Secure upload: `app/api/secure-upload/route.ts:99`.
- Client-side background removal in the studio (runs in the browser with `@imgly/background-removal`): `lib/background-removal.ts:1`.
- Blog editor uses Tiptap: `package.json:44`.

## 3. Main flow: restore a photo with AI

```mermaid
sequenceDiagram
  participant B as Browser
  participant M as middleware.ts
  participant R as POST /api/process-images
  participant Q as quota (Supabase)
  participant C as cache
  participant G as Gemini
  participant U as Cloudinary
  B->>M: request with session cookie
  M->>R: allowed
  R->>R: verifyAuth
  R->>Q: checkQuota (skipped for admin)
  R->>C: getCachedResult
  alt cache miss
    R->>G: processImageWithGemini (timeout + retry on transient errors)
    G-->>R: image / analysis
    R->>U: uploadRestoredImage
  end
  R->>Q: logUsage
  R-->>B: result + quota info
```

- Steps in order: auth `app/api/process-images/route.ts:31`, quota `app/api/process-images/route.ts:67`, cache `app/api/process-images/route.ts:103`, Gemini `app/api/process-images/route.ts:113`, upload `app/api/process-images/route.ts:125`, usage log `app/api/process-images/route.ts:162`.
- Gemini wrapper: `lib/gemini.ts:221`; quota check: `lib/quota.ts:64`; cache lookup: `lib/cache.ts:29`; upload helper: `lib/ai-image-upload.ts:4`.
- User requests are stored in table `user_requests` (queried at `app/api/requests/route.ts:84`; created in `database/migrations/025_fix_user_requests_complete.sql:20`). Quota tables: `database/migrations/002_ai_usage_quotas.sql:14`.

## 4. Data model (Supabase / Postgres)

```mermaid
erDiagram
  AUTH_USERS ||--o{ USER_REQUESTS : "user_id"
  AUTH_USERS ||--o{ AI_USAGE_LOG : "user_id"
  AUTH_USERS ||--o| USER_QUOTAS : "user_id"
  USER_REQUESTS |o--o{ AI_USAGE_LOG : "request_id"
```

- Foreign keys shown: `database/migrations/025_fix_user_requests_complete.sql:22`, `database/migrations/002_ai_usage_quotas.sql:16`, `database/migrations/002_ai_usage_quotas.sql:43`, `database/migrations/002_ai_usage_quotas.sql:17`. `AUTH_USERS` is Supabase's `auth.users`.
- Not exhaustive. Tables also include `blog_posts`, `team_members`, `feedback`, `site_settings`, `value_sections`, `system_prompts` (see `lib/supabase-schema.sql:70`, `database/migrations/008_enhance_admin_delivery.sql:74`).
- The repo has three migration folders that are not fully in sync (`lib/migrations/`, `database/migrations/`, `supabase/migrations/`); `database/migrations/` is the most complete, as the previous README already warned. Which migrations were applied to the live database is not recorded in the repo.

## 5. Deployment

```mermaid
flowchart LR
  dev["GitHub repo"] --> v["Vercel build: next build --webpack"]
  v --> fn["Serverless functions + static assets"]
  fn --> sb[("Supabase")]
  fn --> gem["Gemini"]
  fn --> cld["Cloudinary"]
  fn -.-> rd[("Redis, optional")]
```

- Deployment target is Vercel (documented in the earlier README and in `docs/VERCEL_GITHUB_INTEGRATION_SETUP.md:1`); build command in `package.json:8`.
- Environment variable names are listed in `.env.example` (see `.env.example:10`); values are not stored in this repo and are not reproduced here.
- Not verified: the live deployment, the live database state and Mermaid rendering.
