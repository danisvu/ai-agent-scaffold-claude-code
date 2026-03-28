# 🛠️ Rule: Tech Stack

> Declare and manage the approved tech stack for the project.

## ⚠️ IMPORTANT

> Modify this file to fit the specific project.
> This is a template — select the appropriate stack and remove unused parts.

## Approved Stack

### Core Runtime
- [ ] Node.js (LTS) — JavaScript/TypeScript
- [ ] Python 3.11+ — Django/FastAPI/Flask
- [ ] Go 1.21+ — net/http, Gin, Fiber
- [ ] Rust — Actix-web, Axum

### Frontend Framework
- [ ] Next.js 14+ (React, App Router)
- [ ] Nuxt 3 (Vue 3)
- [ ] SvelteKit
- [ ] Astro (static/hybrid)

### Backend Framework
- [ ] Express.js / Fastify
- [ ] NestJS (enterprise Node.js)
- [ ] Django / Django REST Framework
- [ ] FastAPI (Python async)

### Database
- [ ] PostgreSQL (primary relational)
- [ ] MySQL / MariaDB
- [ ] MongoDB (document store)
- [ ] SQLite (dev/embedded)

### ORM / Query Builder
- [ ] Prisma (Node.js)
- [ ] Drizzle ORM (Node.js)
- [ ] SQLAlchemy (Python)
- [ ] GORM (Go)

### Caching
- [ ] Redis (cache + session + pub/sub)
- [ ] Memcached

### Queue / Background Jobs
- [ ] BullMQ (Node.js + Redis)
- [ ] Celery (Python + Redis/RabbitMQ)
- [ ] RabbitMQ

### Authentication
- [ ] NextAuth.js / Auth.js
- [ ] Passport.js
- [ ] JWT (custom implementation)
- [ ] OAuth 2.0 providers

### Testing
- [ ] Vitest / Jest (unit + integration)
- [ ] Playwright / Cypress (E2E)
- [ ] pytest (Python)

### Deployment
- [ ] Vercel
- [ ] Railway / Render
- [ ] Docker + Docker Compose
- [ ] AWS (ECS/Lambda/S3)

## Rules

1. **Do not add new dependencies** without approval
2. **Prefer built-in** before adding a library
3. **Check bundle size** before adding frontend dependencies
4. **Security audit** — `npm audit` / `pip audit` periodically
5. **Lock file** must be committed (package-lock.json / yarn.lock / pnpm-lock.yaml)
6. **Version pinning** — use exact versions in production
