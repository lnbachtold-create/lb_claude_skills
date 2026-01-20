---
name: claude-md-best-practices
description: Writing effective CLAUDE.md files that actually improve Claude's performance. Use when running "/init", creating a new CLAUDE.md, improving an existing CLAUDE.md, setting up a project for Claude Code, or when someone asks "how do I configure Claude", "my prompts aren't working", "Claude keeps forgetting", or "what should go in CLAUDE.md".
---

# CLAUDE.md Best Practices

Writing effective CLAUDE.md files that Claude actually follows. Based on research showing LLMs max out around 150-200 instructions before ignoring ALL of them uniformly.

---

## Quick Start

**The 300-Line Rule:**
> Keep CLAUDE.md under 300 lines. Claude Code's system prompt uses ~50 instructions, leaving you ~150 before quality degrades.

**Core Structure:**
```markdown
# CLAUDE.md

## Project Overview (WHY)
[What this project does and its purpose]

## Tech Stack (WHAT)
[Technologies, frameworks, versions]

## Key Commands (HOW)
[Essential commands for development]

## Architecture
[How the project is structured]

## Conventions
[Critical patterns to follow]
```

---

## Essential Rules

1. **Under 300 lines** - More instructions = more ignored
2. **WHY/WHAT/HOW** - Answer these three questions
3. **Progressive disclosure** - Link to detailed docs instead of embedding
4. **Skip code style** - Claude already follows file patterns
5. **No generic advice** - "Write clean code" is useless

---

## The 300-Line Limit Explained

**Research findings:**
- LLMs max out at ~150-200 instructions before uniform degradation
- Claude Code's system prompt already uses ~50 instructions
- That leaves ~150 for your CLAUDE.md
- At ~2 lines per instruction = ~300 lines max

**What happens over 300 lines:**
- Claude doesn't ignore specific instructions
- Claude ignores ALL instructions more uniformly
- You can't predict which instructions will be skipped
- Adding more instructions makes everything worse

---

## WHY/WHAT/HOW Structure

### WHY - Project Purpose (20-40 lines)

Answer: "What is this project and why does it exist?"

```markdown
## Project Overview

This is a workflow automation platform that connects business apps
without coding. Users create visual workflows by connecting nodes
that represent different apps and operations.

**Primary Users:** Marketing teams, operations managers, developers
**Core Value:** Replace manual data transfer between apps with automated workflows
**Business Context:** Part of the n8n ecosystem, self-hosted or cloud

### Problem We Solve
Manual copy-paste between apps wastes time and introduces errors.
We let users automate: "When X happens in App A, do Y in App B."
```

**Why this matters:**
- Claude makes better architectural decisions when it understands purpose
- Helps Claude understand what's "in spirit" vs just literal requirements
- Enables Claude to push back on requests that don't fit

### WHAT - Technical Stack (30-50 lines)

Answer: "What technologies power this project?"

```markdown
## Tech Stack

### Backend
- Node.js 18+ with TypeScript
- Express for API endpoints
- PostgreSQL 14+ for persistence
- Redis for queue management

### Frontend
- React 18 with TypeScript
- TailwindCSS for styling
- React Query for server state
- Zustand for client state

### Infrastructure
- Docker for containerization
- GitHub Actions for CI/CD
- AWS (ECS, RDS, ElastiCache)

### Key Libraries
- `zod` - Runtime validation
- `prisma` - Database ORM
- `bullmq` - Job queue
```

**Why this matters:**
- Claude won't suggest incompatible libraries
- Claude knows which patterns apply
- Claude can reference official docs appropriately

### HOW - Essential Commands (20-30 lines)

Answer: "How do I work with this codebase?"

```markdown
## Development Commands

### Setup
npm install          # Install dependencies
npm run db:migrate   # Run database migrations
npm run db:seed      # Seed test data

### Development
npm run dev          # Start dev server (port 3000)
npm run dev:debug    # Start with debugging enabled

### Testing
npm test             # Run all tests
npm run test:watch   # Watch mode
npm run test:e2e     # End-to-end tests

### Build & Deploy
npm run build        # Production build
npm run lint         # Check linting
npm run typecheck    # Verify types
```

**Why this matters:**
- Claude can verify changes work
- Claude knows how to run tests
- Claude doesn't guess at incorrect commands

---

## What to Include

### High Value (INCLUDE)

| Content | Why |
|---------|-----|
| Project purpose | Guides architectural decisions |
| Tech stack versions | Prevents incompatible suggestions |
| Key commands | Enables verification |
| Directory structure | Speeds up navigation |
| Critical conventions | Project-specific patterns only |
| Where to find things | Pointers to detailed docs |

### Low Value (EXCLUDE)

| Content | Why |
|---------|-----|
| Generic code style | Claude reads your existing code |
| "Write clean code" | Too vague to follow |
| Language tutorials | Claude knows the language |
| Framework basics | Claude knows the framework |
| Common best practices | Already baked into Claude |
| Detailed API docs | Link instead, use progressive disclosure |

---

## Progressive Disclosure Pattern

Don't put everything in CLAUDE.md. Point to detailed docs.

```markdown
## Architecture

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for detailed system design.

Quick overview:
- `/api` - REST endpoints
- `/services` - Business logic
- `/repositories` - Data access
- `/workers` - Background jobs

## API Reference

Full API docs: [docs/API.md](docs/API.md)

Key endpoints:
- POST /workflows - Create workflow
- GET /workflows/:id - Get workflow
- POST /workflows/:id/execute - Run workflow

## Testing Patterns

See [docs/TESTING.md](docs/TESTING.md) for test conventions.

TL;DR: Unit tests co-located with source, E2E tests in `/e2e`.
```

**Benefits:**
- CLAUDE.md stays under 300 lines
- Detailed docs can be as long as needed
- Claude can read specific docs when needed
- Human developers benefit too

---

## Common Mistakes

### Mistake 1: Too Long

```markdown
# Wrong: 800 lines of detailed instructions
[Every coding convention imaginable]
[Full API documentation inline]
[Tutorial-style explanations]

# Right: 200 lines with pointers
## Conventions
Follow existing patterns in codebase.
For detailed style guide: [docs/STYLE.md](docs/STYLE.md)
```

### Mistake 2: Generic Instructions

```markdown
# Wrong
- Write clean, maintainable code
- Use meaningful variable names
- Add comments where necessary
- Follow best practices

# Right
- API handlers return { data, error } shape
- Use Zod schemas for request validation
- Repository functions are async and return Result<T>
```

### Mistake 3: Duplicating Language Docs

```markdown
# Wrong
## TypeScript Guide
TypeScript is a typed superset of JavaScript...
[500 lines of TypeScript tutorial]

# Right
## TypeScript
- Strict mode enabled
- No `any` types except in test mocks
- Prefer `unknown` over `any`
```

### Mistake 4: No Project Context

```markdown
# Wrong
## Commands
npm run dev
npm test

# Right
## About This Project
Workflow automation platform for business users.

## Commands
npm run dev    # Starts API on :3000 + worker processes
npm test       # Runs unit + integration tests (needs running db)
```

### Mistake 5: Style Guide Overload

```markdown
# Wrong
## Code Style
- Use 2 spaces for indentation
- Use single quotes
- Always use semicolons
- Maximum line length 100
- [50 more formatting rules]

# Right
## Code Style
ESLint and Prettier handle formatting. Run `npm run lint`.
Key conventions: see existing code patterns.
```

---

## CLAUDE.md Templates

### Minimal Template (~100 lines)

```markdown
# CLAUDE.md

## Project
[One paragraph: what this project does]

## Stack
- [Key technology 1]
- [Key technology 2]
- [Key technology 3]

## Commands
npm run dev      # Start development
npm test         # Run tests
npm run build    # Production build

## Structure
src/
  api/           # API routes
  services/      # Business logic
  models/        # Data models

## Key Conventions
- [Most important convention]
- [Second most important]
- [Third most important]
```

### Standard Template (~200 lines)

```markdown
# CLAUDE.md

## Project Overview
[2-3 paragraphs: what, why, who]

## Tech Stack
### Backend
- [Technology]: [version]

### Frontend
- [Technology]: [version]

### Infrastructure
- [Technology]: [purpose]

## Development

### Setup
[Commands to get started]

### Running
[Commands for development]

### Testing
[Commands for testing]

## Architecture
[Brief description + link to detailed docs]

### Directory Structure
[Key directories with one-line descriptions]

## Conventions
[5-10 project-specific conventions]

## Resources
- [Link to detailed docs]
- [Link to API docs]
- [Link to contributing guide]
```

### Extended Template (~300 lines max)

```markdown
# CLAUDE.md

## Project Overview
[What this project does]

### Problem Statement
[What problem we solve]

### Users
[Who uses this]

## Tech Stack
[Detailed stack with versions]

## Development Workflow

### Setup
[Getting started]

### Commands
[All key commands]

### Environment
[Required environment variables - not values!]

## Architecture
[Overview with link to detailed doc]

### Key Components
[Main system components]

### Data Flow
[How data moves through system]

## Conventions

### Naming
[Project-specific naming patterns]

### Patterns
[Required patterns to follow]

### Forbidden
[Things to never do]

## Deployment
[How deployment works]

## Resources
[Links to detailed documentation]
```

---

## Directory Placement

### Standard Location
```
project/
├── CLAUDE.md        # Claude Code reads this automatically
├── src/
└── package.json
```

### Alternate Locations
```
project/
├── .claude/
│   └── CLAUDE.md    # Hidden from non-Claude users
```

```
project/
├── docs/
│   └── CLAUDE.md    # With other documentation
```

### Multiple CLAUDE.md Files

Claude reads CLAUDE.md from:
1. Project root (primary)
2. Parent directories (inherited context)
3. Current working directory

---

## Maintaining CLAUDE.md

### When to Update

| Event | Action |
|-------|--------|
| New major dependency | Add to tech stack |
| New key command | Add to commands section |
| Architecture change | Update structure + link to docs |
| Repeated Claude confusion | Add clarifying convention |

### What NOT to Add

Don't add instructions because:
- "Claude made a mistake once" (probably your prompt)
- "Good practice in general" (Claude already knows)
- "Just in case" (bloats the file)

Only add for repeated, project-specific confusion.

### Reviewing CLAUDE.md

Every quarter or major milestone:
1. Is it under 300 lines?
2. Are all sections still accurate?
3. Do links still work?
4. Has the stack changed?
5. Are conventions still followed?

---

## Best Practices Checklist

Before finalizing CLAUDE.md:

- [ ] Under 300 lines
- [ ] Answers WHY (project purpose)
- [ ] Answers WHAT (tech stack)
- [ ] Answers HOW (key commands)
- [ ] No generic coding advice
- [ ] No language/framework tutorials
- [ ] Links to detailed docs (progressive disclosure)
- [ ] Project-specific conventions only
- [ ] Commands actually work
- [ ] Structure matches reality

---

## Integration with Other Skills

- **dev-docs-three-file-system** - CLAUDE.md is project-level; three-file system is feature-level
- **project-planning-methodology** - CLAUDE.md provides context for planning
- **self-review-checklist** - Review against CLAUDE.md conventions
