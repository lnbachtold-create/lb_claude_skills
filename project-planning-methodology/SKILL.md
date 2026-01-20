---
name: project-planning-methodology
description: Master the "plan everything first" approach for Claude Code projects. Use when starting new features, complex tasks, multi-file changes, unclear requirements, or when someone asks "how should I approach this", "let's think through", "plan this for me", "I need to build", or mentions needing a strategy before coding. Teaches Boris Cherny's plan mode methodology and when to plan vs. just build.
---

# Project Planning Methodology

Disciplined planning before implementation. Based on Boris Cherny's (Claude Code creator) approach: "Start in Plan mode. Go back and forth until the plan is solid, then switch to auto-accept edits. Claude usually 1-shots it from there."

---

## Quick Start

**The Core Principle:**
> Stop asking Claude to "just build it" without a plan. Use planning mode for EVERY non-trivial feature.

**Minimum Viable Planning:**
```
1. Enter plan mode
2. Explore the codebase
3. Create a clear plan with steps
4. Get user approval
5. Execute (Claude typically 1-shots from here)
```

---

## Essential Rules

1. **Plan before code** - Never start implementing without understanding scope
2. **Use plan mode** - Claude Code's plan mode prevents premature coding
3. **Iterate on the plan** - Go back and forth until it's solid
4. **One plan, one purpose** - Each plan solves one clearly defined problem
5. **Plans enable 1-shots** - A good plan lets Claude execute without steering

---

## When to Plan vs. Just Build

### ALWAYS Plan (Non-Negotiable)

| Scenario | Why |
|----------|-----|
| New feature implementation | Multiple files, unknown scope |
| Multi-file changes | Need to understand dependencies |
| Unclear requirements | Need to clarify before coding |
| Multiple valid approaches | Need to pick one and document why |
| Architectural decisions | Affects future development |
| Changes to existing behavior | Could break things |

**Examples requiring planning:**
- "Add user authentication"
- "Implement dark mode"
- "Refactor the payment flow"
- "Add form validation"
- "Integrate with third-party API"

### Skip Planning (Just Build)

| Scenario | Why |
|----------|-----|
| Single-line fixes | Obvious, no decisions needed |
| Typo corrections | Trivial change |
| Adding a console.log | Debugging, temporary |
| Renaming a variable | Scoped, mechanical |
| User gave exact instructions | No ambiguity |

**Examples NOT requiring planning:**
- "Fix the typo in the README"
- "Change the button color to blue"
- "Add a comment explaining this function"

### Decision Framework

```
Is this task:
  [ ] Touching 3+ files?          → PLAN
  [ ] Affecting existing behavior? → PLAN
  [ ] Involving user-facing UI?    → PLAN
  [ ] Requiring architectural choice? → PLAN
  [ ] Taking >10 minutes?          → PLAN

All boxes unchecked? → Just build.
Any box checked?     → PLAN FIRST.
```

---

## The Plan Mode Workflow

### Step 1: Enter Plan Mode

In Claude Code, start by explicitly entering plan mode:
- Use "plan mode" or the planning command
- This prevents Claude from making edits while you explore

### Step 2: Explore and Understand

Before writing the plan:
```
1. Read relevant existing code
2. Understand current patterns
3. Identify files that will change
4. Note dependencies and constraints
5. Find similar implementations to follow
```

### Step 3: Create the Plan

A good plan includes:

```markdown
## Goal
[One sentence: what are we building?]

## Approach
[Brief description of the strategy]

## Files to Modify
- path/to/file1.ts - [what changes]
- path/to/file2.ts - [what changes]

## Implementation Steps
1. [Specific step]
2. [Specific step]
3. [Specific step]

## Verification
- [ ] Tests pass
- [ ] Feature works as expected
- [ ] No regressions
```

### Step 4: Iterate Until Solid

**Signs your plan is NOT ready:**
- Steps are vague ("implement the feature")
- Missing file paths
- No verification criteria
- Unclear about which approach to take

**Signs your plan IS ready:**
- Each step is specific and actionable
- You know exactly which files to touch
- Clear success criteria defined
- Could hand this to another developer

### Step 5: Execute

Once the plan is approved:
- Exit plan mode
- Claude executes the plan
- With a good plan, Claude typically "1-shots it"

---

## Plan Quality Patterns

### Good Plan Structure

```markdown
## Goal
Add a logout button to the navigation that clears the session and redirects to login.

## Approach
Use the existing auth context pattern. Add logout function to AuthProvider,
button component to NavBar, and handle redirect in the logout callback.

## Files to Modify
- src/contexts/AuthContext.tsx - Add logout function to context
- src/components/NavBar.tsx - Add LogoutButton component
- src/hooks/useAuth.ts - Export logout function

## Implementation Steps
1. Add `logout()` function to AuthContext that:
   - Clears localStorage token
   - Resets user state to null
   - Calls auth.signOut() on the provider

2. Create LogoutButton in NavBar:
   - Use existing Button component style
   - Call logout() from useAuth hook
   - Show only when user is authenticated

3. Add redirect logic:
   - After logout, redirect to /login
   - Use existing router.push pattern

## Verification
- [ ] Clicking logout clears session storage
- [ ] User is redirected to /login
- [ ] NavBar shows login button when logged out
- [ ] Existing auth flows still work
```

### Bad Plan Structure

```markdown
## Plan
Add logout functionality.

## Steps
1. Add logout button
2. Make it work
3. Test it
```

**Why this fails:**
- No specific files listed
- Steps are vague
- No verification criteria
- Claude will need to ask many questions

---

## Planning for Different Task Types

### New Feature

```markdown
## Goal
[Feature description]

## User Story
As a [user], I want to [action] so that [benefit].

## Acceptance Criteria
- [ ] [Criterion 1]
- [ ] [Criterion 2]

## Technical Approach
[Architecture decisions]

## Files
[List with descriptions]

## Steps
[Implementation order]

## Edge Cases
- [Edge case 1]: [How to handle]
- [Edge case 2]: [How to handle]
```

### Bug Fix

```markdown
## Bug
[Description of the issue]

## Root Cause
[What's causing it - from investigation]

## Fix
[How we'll fix it]

## Files
[Files to change]

## Verification
- [ ] Bug no longer reproduces
- [ ] Existing tests pass
- [ ] New test covers this case
```

### Refactoring

```markdown
## Current State
[What exists now]

## Target State
[What we want]

## Motivation
[Why refactor - not "it's messy"]

## Approach
[Step-by-step transformation]

## Risk Mitigation
- [Risk 1]: [Mitigation]
- [Risk 2]: [Mitigation]

## Verification
- [ ] All tests pass
- [ ] Behavior unchanged
- [ ] Performance not degraded
```

---

## Common Planning Mistakes

### Mistake 1: Skipping Exploration

```
# Wrong
User: "Add caching"
Claude: *immediately starts planning without reading code*

# Right
User: "Add caching"
Claude: *reads existing code patterns, finds cache utilities, understands data flow*
Claude: "I see you have a cache utility in src/utils/cache.ts. I'll use that pattern..."
```

### Mistake 2: Vague Steps

```
# Wrong
1. Implement the feature
2. Add tests
3. Update docs

# Right
1. Create UserProfile component in src/components/UserProfile.tsx
2. Add getUserProfile query to src/api/users.ts
3. Connect component to query in src/pages/profile.tsx
4. Add test file src/components/__tests__/UserProfile.test.tsx
```

### Mistake 3: No Exit Criteria

```
# Wrong
## Verification
- Works correctly

# Right
## Verification
- [ ] User can upload image < 5MB
- [ ] Error shown for images > 5MB
- [ ] Progress bar displays during upload
- [ ] Image appears in gallery after upload
- [ ] Existing image tests pass
```

### Mistake 4: Planning in Your Head

```
# Wrong
"I'll just remember my approach as I code"

# Right
*Writes plan to file*
*References plan while implementing*
*Checks off steps as completed*
```

---

## The "1-Shot" Phenomenon

**Why good plans enable 1-shots:**

1. **Reduced ambiguity** - Claude doesn't need to guess intent
2. **Clear boundaries** - Claude knows exactly what to change
3. **Explicit patterns** - Claude follows existing code style
4. **Verification built-in** - Claude knows when it's done

**Boris Cherny's insight:**
> "Claude usually 1-shots it from there [after a solid plan]. The extra planning time is recovered because I spend less time steering."

---

## Integration with Dev Docs System

Planning works best with the three-file documentation system:

| File | Purpose | Updated |
|------|---------|---------|
| `PLAN.md` | Current feature plan | At start of feature |
| `CONTEXT.md` | Key decisions, relevant files | As you discover things |
| `TASKS.md` | Done/in-progress/next | Continuously |

The plan file IS your PLAN.md for that feature.

---

## Best Practices Checklist

Before starting implementation, verify:

- [ ] **Explored codebase** - Read relevant existing code
- [ ] **Identified patterns** - Know what style to follow
- [ ] **Listed all files** - Specific paths, not "some components"
- [ ] **Ordered steps** - Dependencies respected
- [ ] **Defined verification** - Know how to confirm success
- [ ] **Plan is approved** - User has signed off
- [ ] **Plan is written** - Not just in your head

---

## Related Skills

- **dev-docs-three-file-system** - The plan/context/tasks documentation pattern
- **self-review-checklist** - Review work before considering it done
- **claude-md-best-practices** - Project-level context for better plans
