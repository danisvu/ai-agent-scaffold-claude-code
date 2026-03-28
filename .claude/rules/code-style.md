# 🎨 Rule: Code Style

> Unified formatting and style rules for the entire project.

## General Formatting

- **Indentation:** 2 spaces (JavaScript/TypeScript) | 4 spaces (Python)
- **Line length:** Maximum 100 chars (80 preferred)
- **Trailing commas:** Always use in multiline
- **Semicolons:** Follow project convention (be consistent)
- **Quotes:** Single quotes for JS/TS, double quotes for JSON

## Naming Conventions

| Type | Convention | Example |
|---|---|---|
| Variables | camelCase | `userName`, `orderTotal` |
| Functions | camelCase | `getUserById()`, `calculateTax()` |
| Classes | PascalCase | `UserService`, `OrderController` |
| Constants | UPPER_SNAKE_CASE | `MAX_RETRY_COUNT`, `API_BASE_URL` |
| Files (components) | PascalCase | `UserProfile.tsx`, `OrderCard.vue` |
| Files (utils) | kebab-case | `date-utils.ts`, `api-client.ts` |
| Database tables | snake_case (plural) | `users`, `order_items` |
| API endpoints | kebab-case | `/api/user-profiles`, `/api/order-items` |
| Env variables | UPPER_SNAKE_CASE | `DATABASE_URL`, `JWT_SECRET` |
| CSS classes | kebab-case / BEM | `card-header`, `btn--primary` |

## File Organization

```
// Import order
1. External libraries (node_modules)
2. Internal modules (@/...)
3. Relative imports (./...)
4. Types/interfaces
5. Styles/assets

// File content order
1. Types / Interfaces
2. Constants
3. Helper functions (private)
4. Main export (class / function / component)
```

## Formatting Tools

- **JavaScript/TypeScript:** Prettier + ESLint
- **Python:** Black + Ruff/Flake8
- **Go:** gofmt (built-in)
- **Rust:** rustfmt (built-in)

> 💡 Configure Prettier/ESLint in the project root, do not use default config.
