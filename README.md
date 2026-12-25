<h1 align="center">🏛️ Sarkarikhoj Backend</h1>

<p align="center">
  <strong>Next.js App Router API</strong> for government scheme discovery, eligibility checks (strict and scored modes), trending, analytics and admin tooling, backed by MySQL via Prisma.
</p>

<p align="center">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-15-000000?logo=nextdotjs&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white">
  <img alt="Prisma" src="https://img.shields.io/badge/Prisma-6-2D3748?logo=prisma&logoColor=white">
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-database-4479A1?logo=mysql&logoColor=white">
  <img alt="Node" src="https://img.shields.io/badge/Node-20%2B-5FA04E?logo=nodedotjs&logoColor=white">
  <img alt="Zod" src="https://img.shields.io/badge/validation-Zod-3E67B1">
  <img alt="Vitest" src="https://img.shields.io/badge/tests-Vitest-6E9F18?logo=vitest&logoColor=white">
</p>

## Features

- Scheme listing, filtering, search and trending endpoints
- Eligibility checking in strict and scored modes
- Programmatic SEO surfaces (category, location, income)
- User registration, notifications and recommendations
- Admin APIs (schemes, blogs, users, settings, collections, audit logs, CSV import) gated by `ADMIN_SECRET`
- First-party analytics events and dashboard
- Optional LLM content generation (Groq or OpenAI) and optional Upstash Redis rate limiting and caching

## Tech Stack

| Area | Choice |
| --- | --- |
| Runtime | Node.js 20+ |
| Framework | Next.js 15 (App Router) |
| ORM / Database | Prisma 6 + MySQL |
| Validation | Zod |
| Optional | Upstash Redis (rate limits, short-lived caches) |
| Testing | Vitest |

## Getting Started

1. Install and configure:

   ```bash
   npm install
   cp .env.example .env
   # Set DATABASE_URL (see .env.example comments)
   ```

2. Migrate, seed and run:

   ```bash
   npm run db:migrate:dev
   npm run db:seed
   npm run dev
   ```

   If you already have `schemes` but seed fails with "table does not exist" (e.g. `tags`), apply pending migrations, then seed:

   ```bash
   npm run db:migrate
   npm run db:seed
   ```

   Or in one command: `npm run db:setup` (`migrate deploy` + `db seed`).

3. Open the app at [http://localhost:3000](http://localhost:3000). Health: `GET /api/health` returns `{ ok, db, legal }` (all public JSON includes a `legal` disclosure block).

4. Optionally check database connectivity:

   ```bash
   npm run db:ping
   ```

## Environment variables

Copy `.env.example` and fill in values. Commonly used:

| Variable | Purpose |
|----------|---------|
| `DATABASE_URL` | MySQL URL for Prisma (required) |
| `CORS_ORIGIN` | Comma-separated allowed browser origins (optional) |
| `UPSTASH_REDIS_REST_URL` / `UPSTASH_REDIS_REST_TOKEN` | Distributed rate limit + API cache (optional) |
| `ADMIN_SECRET` | Protects admin and analytics dashboard routes (header `X-Admin-Secret`) |
| `GROQ_API_KEY` / `OPENAI_API_KEY` | Optional LLM for `POST /api/admin/ai-content` |

Full tables and production notes: **[DEPLOYMENT.md](./DEPLOYMENT.md)**.

## NPM Scripts

| Script | Description |
|--------|-------------|
| `npm run dev` | Next.js dev server |
| `npm run build` | `prisma generate` + production build |
| `npm run start` | Start production server |
| `npm run lint` | ESLint |
| `npm run db:generate` | Regenerate Prisma Client |
| `npm run db:migrate` | `prisma migrate deploy` (production) |
| `npm run db:migrate:dev` | Create/apply migrations locally |
| `npm run db:seed` | Run `prisma/seed.ts` |
| `npm run db:setup` | `migrate deploy` then `db seed` |
| `npm run db:ping` | Run `SELECT 1` against `DATABASE_URL` |
| `npm run db:studio` | Prisma Studio |

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/health` | Liveness + DB `SELECT 1` |
| `POST` | `/api/check-eligibility` | Eligibility check (body: age, gender, state, income, occupation, category; optional `mode`, `limit`, `userId`, `tags`) |
| `GET` | `/api/schemes` | List/filter schemes (`state`, `district`, `category`, `sort=trending`, `q` / `search`) |
| `GET` | `/api/schemes/trending` | Trending schemes (views/clicks/shares) |
| `GET` | `/api/scheme/[slug]` | Single scheme (public SEO shape + `official_url`) |
| `GET` | `/api/seo/surfaces` | Programmatic SEO: `?type=category&slug=` \| `?type=location&state=&district=` \| `?type=income&max_income=` |
| `POST` | `/api/analytics/event` | Client conversion/search tracking (`eventType`, optional `meta`) |
| `POST` | `/api/engagements` | Engagement events |
| `POST` | `/api/user/register` | User registration |
| `GET` | `/api/user/notifications` | Notifications |
| `GET` | `/api/user/recommendations` | Recommendations |
| `GET` | `/api/analytics/dashboard` | Admin analytics (requires `ADMIN_SECRET`) |
| `POST` | `/api/admin/import` | CSV import |
| `POST` | `/api/admin/scrape` | Scrape probe |
| `POST` | `/api/admin/ai-content` | AI: `{ "target":"scheme","slug" }` (default) or `{ "target":"blog","topic","blogSlug?","focusKeyword?" }` |

CORS for browser calls is configured in `utils/cors.ts` and `middleware.ts` (including `OPTIONS` preflight).

**Legal:** Every response includes `legal.disclaimer` and stresses verification on **`official_url`**. Validation errors include a `fields` array: `{ field, error }`.

See **[ARCHITECTURE.md](./ARCHITECTURE.md)** for layers, caching, and data flow.

## Prisma

- Schema: `prisma/schema.prisma`
- Migrations: `prisma/migrations/`
- Seed: `prisma/seed.ts`
- CLI config: `prisma.config.ts` (seed command + datasource for Prisma CLI)

Production:

```bash
npx prisma migrate deploy
```

## Project Structure

```
app/api/       Next.js route handlers (public, user, admin, analytics)
controllers/   request handling for list and admin endpoints
services/      business logic (eligibility, SEO, analytics, ingestion, ...)
utils/         validation, CORS, caching, rate limiting, errors
prisma/        schema, migrations, seed
tests/         Vitest tests (npm test)
```

## Documentation

- **[DEPLOYMENT.md](./DEPLOYMENT.md)** — Vercel, Hostinger/MySQL, `DATABASE_URL`, CORS, Upstash

## Status

Private project (`"private": true` in `package.json`).

---

Built by **[Salil Samdarshy](https://github.com/salil1993)**
