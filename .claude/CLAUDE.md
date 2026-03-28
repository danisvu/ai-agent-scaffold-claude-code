# Project

- **Name**: ai-agent-scaffold-claude-code
- **Description**: Universal project scaffold optimized for Claude Code
- **Stack**: <!-- ⚠️ REPLACE: Fill in your specific tech stack, e.g.: Next.js 15, TypeScript, Prisma, PostgreSQL, Redis -->

## Codebase Map

```
<!-- ⚠️ REPLACE: Update with your specific directory structure when initializing a project -->
```

## Coding Conventions

- TypeScript strict mode, no `any`
- Functional components, no class components
- camelCase for variables/functions, PascalCase for classes/components
- Error handling with custom AppError class
- Structured logging (JSON format)

## Essential Commands

```bash
npm run dev       # Start dev server
npm test          # Run tests  
npm run lint      # Lint check
npm run build     # Build production
```

## Constraints & Pitfalls

- DO NOT commit secrets to git — use .env (gitignored)
- DO NOT push directly to `main` — always create a branch
- DO NOT swallow errors — catch must handle or re-throw
- DO NOT use `console.log` — use logger
- DO NOT create new migrations that modify already-executed migrations

## Documentation

- Architecture: `docs/architecture.md`
- API Spec: `docs/api-spec.md`
- Setup: `docs/setup-guide.md`
