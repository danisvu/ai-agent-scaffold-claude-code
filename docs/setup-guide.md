# 🚀 Setup Guide

> Setup and running instructions for new developers.

## System Requirements

- [ ] Node.js ≥ 18 (or appropriate runtime)
- [ ] Git ≥ 2.30
- [ ] Docker & Docker Compose (optional, for local database)
- [ ] Editor: VS Code (recommended) + Extensions

### Recommended VS Code Extensions

- ESLint
- Prettier
- GitLens
- Error Lens
- Thunder Client (API testing)
- Database Client

## Step 1: Clone & Install

```bash
# Clone repo
git clone <repo-url>
cd <project-name>

# Install dependencies
npm install       # Node.js
# pip install -r requirements.txt  # Python
# go mod download                  # Go
```

## Step 2: Environment Setup

```bash
# Copy env template
cp .env.example .env

# Edit .env with local information:
# - DATABASE_URL
# - REDIS_URL
# - JWT_SECRET (generate: openssl rand -hex 32)
```

## Step 3: Database Setup

```bash
# Option A: Docker (recommended)
docker compose up -d

# Option B: Local installation
# PostgreSQL: brew install postgresql@16
# Redis: brew install redis

# Run migrations
npx prisma migrate dev    # Prisma
# python manage.py migrate  # Django
# goose up                  # Go
```

## Step 4: Run Development Server

```bash
# Start dev server
npm run dev

# Server running at:
# http://localhost:3000
```

## Step 5: Verify Setup

```bash
# Run tests
npm test

# Health check
curl http://localhost:3000/health
```

## Directory Structure

```
[Describe the specific directory structure of the project here]
```

## Common Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start development server |
| `npm test` | Run tests |
| `npm run lint` | Run linter |
| `npm run build` | Build production |
| `npm run db:migrate` | Run database migrations |
| `npm run db:seed` | Seed database |
| `npm run db:studio` | Open database GUI |

## Troubleshooting

### Port already in use
```bash
lsof -ti:3000 | xargs kill -9
```

### Database connection failed
```bash
# Check Docker containers
docker ps
docker compose logs db

# Check connection string in .env
```

### Dependency errors
```bash
rm -rf node_modules package-lock.json
npm install
```

## Related Documentation

- [Architecture](./architecture.md)
- [API Documentation](./api-spec.md)
- [Claude Code Rules](../.claude/CLAUDE.md)
