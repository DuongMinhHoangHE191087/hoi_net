<p align="center"><img src="docs/assets/icon.svg" alt="Hoi Net" width="96" height="96"></p>

# Hoi Net - AI photo restoration

**English** | [Tiếng Việt](README.vi.md) | [Architecture](docs/ARCHITECTURE.md)

A web app that restores old photos and composes family photos with Google Gemini, built on the Next.js App Router with Supabase for auth and data, and Cloudinary for image storage. The UI copy is Vietnamese.

## Features

- Restore, upscale and colorize black-and-white photos with Google Gemini (`app/api/process-images/route.ts`).
- Image upload to Cloudinary (`app/api/upload`, `app/api/secure-upload`, `app/api/upload-avatar`).
- Sign-up and sign-in through Supabase Auth (email and Google OAuth), with hCaptcha against spam.
- Photo-request management: create a request, track its status, send feedback and a rating.
- Per-user monthly AI quota and a usage log (`lib/quota.ts`, `database/migrations/002_ai_usage_quotas.sql`).
- Admin panel for users, requests, blog, about page, team, feedback and site settings; roles `admin`, `moderator`, `editor`, `user` (`lib/permissions.ts`).
- Blog with a Tiptap rich-text editor.
- Browser-side background removal in the studio (`@imgly/background-removal`).
- Rate limiting and optimistic locking so two admins cannot overwrite each other.
- Responsive, single light theme (no dark mode, on purpose).

## Tech stack

Next.js 16 (App Router), React 18, Tailwind CSS, Framer Motion, React Hook Form with Zod, TanStack React Query, Supabase (PostgreSQL and Auth), Cloudinary, Google Gemini (`@google/genai`), optional Redis, Tiptap. Versions are in `package.json`.

## Architecture summary

`middleware.ts` refreshes the Supabase session, enforces role-based access to `/admin`, applies a path-based rate limit and sets security headers. Route handlers in `app/api/` talk to Supabase, Gemini and Cloudinary through modules in `lib/`. The AI route checks auth, then quota, then a result cache, then calls Gemini and uploads the output to Cloudinary. See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for diagrams, data flow and deployment.

## Run locally

Requirements: Node.js 18+, npm, a Supabase project, a Cloudinary account and a Google Gemini API key. Redis is optional (the app falls back to per-instance limits).

```bash
git clone https://github.com/DuongMinhHoangHE191087/hoi_net.git
cd hoi_net
npm install
cp .env.example .env.local   # fill in the variables, see below
npm run dev                  # http://localhost:3000
```

Minimum environment variable names (see `.env.example` for the full list; never commit values): `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, `NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`, `GEMINI_API_KEY`, optional `REDIS_URL`.

Database: run the SQL files in `database/migrations/` in numeric order in the Supabase SQL editor. The repo also has `lib/migrations/` and `supabase/migrations/`, which are not fully in sync; check which tables already exist before running anything. Other scripts: `npm run build`, `npm run start`, `npm run lint`.

## Project structure

```
hoi_net/
  app/            pages and API route handlers (api/process-images, requests, admin, auth, upload*, health)
  components/     ui, layout, sections, admin, editor, studio, auth, blog
  lib/            auth-server, gemini, quota, cache, rate-limit, redis, supabase, optimistic-lock, cloudinary
  database/       migrations (most complete set) and helper SQL
  docs/           ARCHITECTURE.md and historical notes (docs/archive)
  middleware.ts   session, RBAC, rate limit, security headers
```

## Deployment

Vercel: push to GitHub, import the project, set the environment variables, deploy. Details in `docs/VERCEL_GITHUB_INTEGRATION_SETUP.md`.

## Contributors (from git history)

54 commits: 40 from a teammate's account (Nguyen Thi Thuy Linh), 6 from the repo owner's accounts, 8 authored under the name Claude. Counts come from `git log` and do not measure effort.

## License

MIT
