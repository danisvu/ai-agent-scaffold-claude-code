---
globs: "**/package.json, **/tsconfig.json, **/pyproject.toml, **/go.mod, **/Cargo.toml"
---

# 📂 Rule: Project Structure

> Rules for organizing directories and files in the project.

## Principles

1. **Flat > Nested** — avoid nesting deeper than 4 levels
2. **Colocation** — related files should be grouped together
3. **Predictable** — a new developer should be able to guess where a file belongs
4. **Scalable** — the structure must work as the project grows

## Structure By Tech Stack

### Next.js (App Router)
```
src/
├── app/                    # Routes (App Router)
│   ├── (auth)/             # Route group
│   │   ├── login/page.tsx
│   │   └── register/page.tsx
│   ├── dashboard/page.tsx
│   ├── layout.tsx
│   └── page.tsx
├── components/
│   ├── ui/                 # Reusable UI (Button, Input, Card)
│   └── features/           # Feature-specific components
├── lib/                    # Singletons (db, redis, logger)
├── services/               # Business logic
├── types/                  # TypeScript types
└── utils/                  # Pure utility functions
```

### Express / Node.js API
```
src/
├── controllers/            # HTTP request handlers
├── services/               # Business logic
├── repositories/           # Database queries
├── middleware/              # Auth, logging, error handler
├── routes/                 # Route definitions
├── models/                 # Data models / schemas
├── config/                 # App configuration
├── utils/                  # Helper functions
├── types/                  # TypeScript types
└── index.ts                # Entry point
```

### Python / Django
```
project/
├── apps/
│   ├── users/              # User app
│   ├── orders/             # Order app
│   └── payments/           # Payment app
├── config/                 # Settings, URLs, WSGI
├── templates/              # HTML templates
├── static/                 # Static assets
└── manage.py
```

## File Naming Rules

| Type | Convention | Example |
|---|---|---|
| Component | PascalCase | `UserProfile.tsx` |
| Utility | kebab-case | `date-utils.ts` |
| Test | *.test.* or *.spec.* | `user.service.test.ts` |
| Type/Interface | PascalCase | `User.types.ts` |
| Config | kebab-case | `database.config.ts` |
| Middleware | kebab-case | `auth.middleware.ts` |
| Migration | timestamp prefix | `20240101_create_users.sql` |

## Important Notes

- **Do not create empty directories** — create them when you have the first file
- **Index files** — use `index.ts` for barrel exports, but DO NOT overuse them
- **Separation of concerns** — keep UI / Logic / Data access distinct
- **Shared code** → `lib/` or `utils/`, DO NOT duplicate
