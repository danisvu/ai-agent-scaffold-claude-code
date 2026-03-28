# 🤖 AI-Agent Scaffold for Claude Code

> Universal project scaffold optimized for Claude Code.
> Clone → Configure → Code. Works with **any** tech stack.

## 📋 Quick Start

```bash
# 1. Clone scaffold
git clone <repo-url> my-project && cd my-project

# 2. Reset git
rm -rf .git && git init

# 3. Configure CLAUDE.md (REQUIRED)
# Edit .claude/CLAUDE.md — fill in name, stack, conventions

# 4. Start coding with Claude Code!
```

## 🏗️ Structure

```
.claude/                          # 🧠 AI Agent Configuration
├── CLAUDE.md                     # Master AI Instructions (EDIT FIRST)
├── CLAUDE.local.md               # Local overrides (gitignored)
├── settings.json                 # Permissions + Hooks
├── settings.local.json           # Local settings (gitignored)
│
├── agents/                       # 🎭 AI Subagents (5 agents)
│   ├── frontend.md               # UI/UX implementation, components
│   ├── backend.md                # API, database, auth, caching
│   ├── qa.md                     # Testing, coverage, bug reproduction
│   ├── planner.md                # Architecture + Project management
│   └── designer.md               # UI design + SEO + Microcopy
│
├── skills/                       # 🛠 Slash commands (/skill-name)
│   ├── deploy/SKILL.md           # /deploy — deploy application
│   ├── fix-issue/SKILL.md        # /fix-issue — analyze & fix bugs
│   ├── review/SKILL.md           # /review — code review checklist
│   └── security-review/SKILL.md  # /security-review — security audit
│
└── rules/                        # 📏 Auto-loaded rules
    ├── clean-code.md              # SOLID, functions, variables
    ├── code-style.md              # Formatting, naming conventions
    ├── error-handling.md          # AppError, response format
    ├── naming-conventions.md      # Env, DB, cache, queue, API, git
    ├── tech-stack.md              # Approved technologies
    ├── system-design.md           # Architecture, caching, scaling
    ├── project-structure.md       # Folder layout by framework
    ├── api-conventions.md         # REST, pagination, versioning
    ├── database.md                # Schema, queries, migrations
    ├── security.md                # Auth, validation, headers
    ├── monitoring.md              # Logging, metrics, alerting
    ├── testing.md                 # Pyramid, coverage, patterns
    └── git-workflow.md            # Branching, conventional commits

docs/                             # 📖 Project Documentation
├── architecture.md
├── api-spec.md
└── setup-guide.md

.env.example                      # 🔐 Environment variables template
.gitignore                        # Git ignore rules
```

## 🎯 Usage

### Agents — Call AI Experts
Claude automatically selects the appropriate agent, or you can call one directly:
```
Use the frontend agent to create a UserProfile component
Use the planner agent to design the architecture for the payment module
```

### Skills — Slash Commands
```
/deploy staging          # Deploy to staging
/fix-issue PM-123        # Analyze and fix bug
/review src/services/    # Code review
/security-review full    # Security audit
```

### Rules — Automatically Applied
Files in `rules/` are auto-loaded by Claude every session.
No need to call them — they are always active.

## 🔄 Customization for New Projects

| File | Action |
|---|---|
| `.claude/CLAUDE.md` | **Must edit** — name, stack, conventions |
| `.claude/rules/tech-stack.md` | Check specific stack checkboxes |
| `.env.example` | Add project-specific variables |
| `docs/architecture.md` | Describe system architecture |

## 📜 License

MIT — Free to use, modify, and distribute.
