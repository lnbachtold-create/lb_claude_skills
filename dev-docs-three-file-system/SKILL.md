---
name: dev-docs-three-file-system
description: Implement the three-file documentation system for managing large tasks with Claude. Use when working on large features, multi-session projects, when context keeps getting lost, when Claude "forgets" previous work, or when someone says "I keep having to re-explain", "Claude lost context", "how do I maintain state", or "this is a big project". Creates plan.md, context.md, and tasks.md files.
---

# Dev Docs Three-File System

A simple documentation system that defeats Claude's "extreme amnesia" on large tasks. Three files that keep Claude on rails even through context resets.

---

## Quick Start

Create three files in your project root or `.claude/` directory:

```
project/
├── .claude/
│   ├── PLAN.md      # What you're building
│   ├── CONTEXT.md   # Key decisions and relevant files
│   └── TASKS.md     # What's done, what's next
```

**The Core Insight:**
> "Claude has extreme amnesia and loses track easily. These docs keep it on rails, even through context resets."

---

## Essential Rules

1. **Create files at project start** - Not when you "need them"
2. **Update continuously** - Stale docs are worse than no docs
3. **Keep them brief** - Scannable in 30 seconds
4. **Reference in prompts** - "Check TASKS.md for current status"
5. **Version in git** - These are project artifacts

---

## The Three Files

### 1. PLAN.md - What You're Building

**Purpose:** High-level feature description that doesn't change during implementation.

**Template:**
```markdown
# Feature: [Name]

## Goal
[One paragraph describing what we're building and why]

## Scope
### In Scope
- [Feature/capability 1]
- [Feature/capability 2]

### Out of Scope
- [Explicitly excluded item 1]
- [Explicitly excluded item 2]

## Approach
[High-level technical approach - 2-3 paragraphs max]

## Success Criteria
- [ ] [Measurable criterion 1]
- [ ] [Measurable criterion 2]
- [ ] [Measurable criterion 3]

## Key Files
- `path/to/main-file.ts` - Core implementation
- `path/to/types.ts` - Type definitions
- `path/to/tests/` - Test directory
```

**Example:**
```markdown
# Feature: User Profile Settings

## Goal
Allow users to edit their profile information (name, email, avatar)
and manage notification preferences. Reduce support tickets about
profile changes.

## Scope
### In Scope
- Edit display name and email
- Upload avatar image
- Toggle email notification preferences
- Change password (with current password verification)

### Out of Scope
- Social login connections (Phase 2)
- Two-factor authentication (separate project)
- Account deletion (requires legal review)

## Approach
Extend existing UserContext with profile mutation methods.
Create new ProfileSettings page using existing form components.
Use S3 presigned URLs for avatar uploads (existing pattern from posts).

## Success Criteria
- [ ] Users can update name/email from settings page
- [ ] Avatar upload works with images under 5MB
- [ ] Password change requires current password
- [ ] Email preferences persist and are respected
- [ ] All existing auth tests still pass

## Key Files
- `src/pages/settings/profile.tsx` - Main page
- `src/contexts/UserContext.tsx` - Profile state
- `src/api/users.ts` - API endpoints
- `src/components/forms/AvatarUpload.tsx` - Upload component
```

**When to Update:** Rarely. Only if scope changes significantly.

---

### 2. CONTEXT.md - Decisions and Discoveries

**Purpose:** Running log of decisions, patterns found, and important context that Claude needs to remember.

**Template:**
```markdown
# Context Log

## Architecture Decisions

### [Date] - [Decision Title]
**Decision:** [What we decided]
**Reasoning:** [Why]
**Alternatives Considered:** [What else we thought about]

## Patterns to Follow
- [Pattern 1]: [Where to find example]
- [Pattern 2]: [Where to find example]

## Gotchas and Warnings
- [Gotcha 1]: [How to avoid]
- [Gotcha 2]: [How to avoid]

## Relevant Files Reference
| File | Purpose | Notes |
|------|---------|-------|
| path/to/file | Purpose | Any caveats |

## External Dependencies
- [Dependency]: [Version] - [Why we use it]
```

**Example:**
```markdown
# Context Log

## Architecture Decisions

### 2024-01-15 - Use React Hook Form
**Decision:** Use react-hook-form instead of Formik for profile forms
**Reasoning:** Already used in checkout flow, smaller bundle, better TS support
**Alternatives Considered:** Formik (legacy), uncontrolled forms (too complex)

### 2024-01-16 - Avatar Storage in S3
**Decision:** Store avatars in S3 with presigned URLs
**Reasoning:** Same pattern as post images, proven infrastructure
**Alternatives Considered:** Cloudinary (cost), base64 in DB (size limits)

## Patterns to Follow
- Form validation: See `src/components/forms/CheckoutForm.tsx`
- API mutations: See `src/api/posts.ts` for mutation pattern
- Image upload: See `src/utils/upload.ts` for presigned URL flow

## Gotchas and Warnings
- Email change requires re-verification (don't update immediately)
- Avatar presigned URLs expire in 15 min (generate on upload)
- UserContext refresh required after profile update

## Relevant Files Reference
| File | Purpose | Notes |
|------|---------|-------|
| src/contexts/UserContext.tsx | User state | Don't modify auth logic |
| src/api/users.ts | User API | Add new methods here |
| src/utils/upload.ts | Upload util | Reuse for avatars |

## External Dependencies
- react-hook-form: ^7.48.0 - Form management
- @aws-sdk/s3-presigned-post: ^3.0.0 - Avatar uploads
```

**When to Update:** Frequently. Every significant discovery or decision.

---

### 3. TASKS.md - Status Tracking

**Purpose:** What's done, what's in progress, what's next. The "single source of truth" for task status.

**Template:**
```markdown
# Tasks

## Current Sprint/Feature: [Name]

## Completed
- [x] [Task] - [Date completed]
- [x] [Task] - [Date completed]

## In Progress
- [ ] [Task] - [Current status/blocker]

## Next Up
- [ ] [Task]
- [ ] [Task]

## Blocked
- [ ] [Task] - **Blocked by:** [Reason]

## Discovered During Implementation
- [ ] [New task found while working]
```

**Example:**
```markdown
# Tasks

## Current Sprint: User Profile Settings

## Completed
- [x] Create ProfileSettings page shell - 2024-01-15
- [x] Add profile update API endpoint - 2024-01-15
- [x] Wire up name/email form fields - 2024-01-16
- [x] Add form validation with react-hook-form - 2024-01-16

## In Progress
- [ ] Avatar upload component - Image preview working, testing S3 upload

## Next Up
- [ ] Password change form
- [ ] Email notification toggles
- [ ] Integration tests
- [ ] Update API documentation

## Blocked
- [ ] Email verification flow - **Blocked by:** Waiting on email template from design

## Discovered During Implementation
- [ ] Need to add loading states to forms (noticed existing forms have this)
- [ ] Should add optimistic updates to UserContext
```

**When to Update:** Constantly. Before starting work, after completing work.

---

## Usage Patterns

### Starting a New Session

When you start working with Claude:
```
"Read PLAN.md, CONTEXT.md, and TASKS.md to get up to speed on
where we are with this feature."
```

### After Making Progress

Tell Claude to update:
```
"Update TASKS.md - mark [task] as complete, add [new discovery]
to the discovered section."
```

### When Making a Decision

```
"We decided to use X instead of Y. Add this to CONTEXT.md
architecture decisions."
```

### When Context Gets Lost

If Claude seems confused:
```
"You seem to have lost context. Read CONTEXT.md for the patterns
we agreed to follow and TASKS.md for current status."
```

---

## Directory Placement

### Option 1: Project Root (Public)
```
project/
├── PLAN.md
├── CONTEXT.md
├── TASKS.md
└── src/
```
**Best for:** Solo projects, open source, team visibility

### Option 2: .claude Directory (Hidden)
```
project/
├── .claude/
│   ├── PLAN.md
│   ├── CONTEXT.md
│   └── TASKS.md
└── src/
```
**Best for:** Projects with existing docs, keeping Claude files separate

### Option 3: Feature Branch Directory
```
project/
├── docs/
│   └── features/
│       └── user-profile/
│           ├── PLAN.md
│           ├── CONTEXT.md
│           └── TASKS.md
└── src/
```
**Best for:** Large teams, multiple parallel features

---

## File Size Guidelines

Keep files scannable:

| File | Target Length | Max Length |
|------|---------------|------------|
| PLAN.md | 30-50 lines | 100 lines |
| CONTEXT.md | 50-100 lines | 200 lines |
| TASKS.md | 30-50 lines | 100 lines |

**If files get too long:**
- Archive old decisions to `CONTEXT_ARCHIVE.md`
- Move completed tasks to `TASKS_COMPLETED.md`
- Split into phase-specific files

---

## Common Mistakes

### Mistake 1: Creating Files but Never Updating

```
# Wrong
Create files at start, never touch again.
Claude references stale information.

# Right
Update TASKS.md every time you complete something.
Update CONTEXT.md when you learn something important.
```

### Mistake 2: Too Much Detail

```
# Wrong
CONTEXT.md: 500 lines of every discussion ever had

# Right
CONTEXT.md: Key decisions, patterns, gotchas only
Archive old content when file grows past 200 lines
```

### Mistake 3: Duplicating Information

```
# Wrong
Same task list in PLAN.md and TASKS.md
Same file list in CONTEXT.md and PLAN.md

# Right
PLAN.md: Key files only (what you'll touch)
CONTEXT.md: File reference with notes (what you discovered)
TASKS.md: Only current task status (no file lists)
```

### Mistake 4: Not Using Files in Prompts

```
# Wrong
Files exist but Claude never reads them

# Right
"Check TASKS.md - what's next?"
"Add this decision to CONTEXT.md"
"Reference PLAN.md scope - is this in scope?"
```

---

## Automation Ideas

### Git Hook to Remind Updates
```bash
#!/bin/bash
# .git/hooks/pre-commit
if [ -f ".claude/TASKS.md" ]; then
  if ! git diff --cached --name-only | grep -q "TASKS.md"; then
    echo "Reminder: Did you update TASKS.md?"
  fi
fi
```

### Template Script
```bash
#!/bin/bash
# create-feature-docs.sh
FEATURE=$1
mkdir -p .claude/features/$FEATURE
cp .claude/templates/PLAN.md .claude/features/$FEATURE/
cp .claude/templates/CONTEXT.md .claude/features/$FEATURE/
cp .claude/templates/TASKS.md .claude/features/$FEATURE/
echo "Created docs for feature: $FEATURE"
```

---

## Best Practices Checklist

When starting a feature:
- [ ] Created PLAN.md with goal and scope
- [ ] Created empty CONTEXT.md with sections
- [ ] Created TASKS.md with initial tasks
- [ ] Files are in git

When working:
- [ ] Started session by reading all three files
- [ ] Updated TASKS.md when starting/finishing tasks
- [ ] Added discoveries to CONTEXT.md
- [ ] Referenced files in prompts to Claude

When completing:
- [ ] All tasks marked complete in TASKS.md
- [ ] Key learnings documented in CONTEXT.md
- [ ] Files either archived or ready for next phase

---

## Integration with Other Skills

- **project-planning-methodology** - PLAN.md IS your feature plan
- **self-review-checklist** - Review against PLAN.md scope before completing
- **claude-md-best-practices** - Project-level CLAUDE.md complements these feature-level docs
