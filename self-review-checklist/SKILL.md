---
name: self-review-checklist
description: Systematic self-review process before considering work complete. Use after completing code changes, before committing, when asked "review this", "did I miss anything", "check my work", "is this ready", or "what did I forget". Catches errors, missing implementations, inconsistencies, and security flaws before they become problems.
---

# Self-Review Checklist

Systematic self-review before considering work complete. Based on the principle: "Have Claude review what it just created. This saved me a lot of headaches catching critical errors, missing implementations, inconsistent code, and security flaws."

---

## Quick Start

After completing any significant code change:

```
Review my changes:
1. Re-read all modified files
2. Check against original requirements
3. Look for missing pieces
4. Verify no security issues
5. Confirm tests/verification exist
```

---

## Essential Rules

1. **Always re-read** - Never assume code is correct without re-reading it
2. **Check requirements** - Compare implementation against original request
3. **Look for gaps** - Find what's missing, not just what's wrong
4. **Security mindset** - Check for OWASP top 10 issues
5. **Verify, don't assume** - Run tests, check outputs

---

## The Self-Review Process

### Step 1: Re-Read All Changes

Don't just skim. Read every modified file completely.

**Questions to answer:**
- Does each file do what I intended?
- Is the code I wrote actually correct?
- Did I leave any TODOs or placeholder code?
- Are there any obvious bugs?

**Common discoveries:**
- Incomplete implementations (started something, didn't finish)
- Copy-paste errors (duplicated code with wrong values)
- Typos in variable names or strings
- Missing imports or exports

### Step 2: Compare Against Requirements

Pull up the original request/plan. Check each requirement.

**Checklist:**
```markdown
Original Requirements:
- [ ] [Requirement 1] - Implemented? Where?
- [ ] [Requirement 2] - Implemented? Where?
- [ ] [Requirement 3] - Implemented? Where?

Edge Cases Mentioned:
- [ ] [Edge case 1] - Handled? How?
- [ ] [Edge case 2] - Handled? How?
```

**Red flags:**
- "I'll handle that later" (never happens)
- "That's probably not needed" (often is)
- "The user didn't mention that" (implicit requirements)

### Step 3: Look for Missing Pieces

**Category checklist:**

| Category | Check For |
|----------|-----------|
| **Error handling** | What happens when things fail? |
| **Edge cases** | Empty arrays, null values, boundary conditions |
| **Loading states** | UI feedback during async operations |
| **Validation** | User input validated? API input validated? |
| **Cleanup** | Event listeners removed? Subscriptions unsubscribed? |
| **Types** | All types defined? Any `any` types hiding issues? |

**Questions to ask:**
- What if the API call fails?
- What if the user submits empty data?
- What if the array is empty?
- What if this runs twice?
- What if the user navigates away mid-operation?

### Step 4: Security Review

**OWASP-inspired checklist:**

| Issue | What to Check |
|-------|---------------|
| **Injection** | User input in SQL/commands escaped? |
| **XSS** | User content rendered safely? |
| **Auth bypass** | Protected routes actually protected? |
| **Sensitive data** | Secrets in code? Logged sensitive info? |
| **CSRF** | State-changing operations protected? |
| **Insecure config** | Debug modes disabled? Proper CORS? |

**Red flags to find:**
```javascript
// BAD: SQL injection
query(`SELECT * FROM users WHERE id = ${userId}`)

// BAD: XSS
dangerouslySetInnerHTML={{ __html: userInput }}

// BAD: Secrets in code
const API_KEY = "sk-1234567890"

// BAD: Sensitive data in logs
console.log("User password:", password)
```

### Step 5: Verify and Test

**Verification methods:**

| Method | When to Use |
|--------|-------------|
| Run tests | Always, if tests exist |
| Manual test | For UI changes, new features |
| Type check | Always for TypeScript |
| Lint | Always |
| Build | Before committing |

**Minimum verification:**
```bash
# Run these before considering done:
npm run typecheck   # or tsc --noEmit
npm run lint
npm run test
npm run build      # if applicable
```

---

## Review Checklists by Change Type

### New Feature Checklist

```markdown
## Feature Review: [Name]

### Completeness
- [ ] All requirements from plan implemented
- [ ] Happy path works end-to-end
- [ ] Error states handled
- [ ] Loading states implemented
- [ ] Empty states handled

### Code Quality
- [ ] Follows existing patterns in codebase
- [ ] No duplicate code that should be extracted
- [ ] Types are specific (not `any`)
- [ ] No commented-out code
- [ ] No TODOs left behind

### Edge Cases
- [ ] Works with empty data
- [ ] Works with maximum data
- [ ] Works offline / with slow network
- [ ] Works on mobile / different screen sizes
- [ ] Handles rapid user actions (double-click, etc.)

### Security
- [ ] User input validated
- [ ] API endpoints authenticated
- [ ] No sensitive data exposed
- [ ] XSS/injection vectors checked

### Testing
- [ ] Unit tests for new functions
- [ ] Integration test for feature
- [ ] Manual testing completed
```

### Bug Fix Checklist

```markdown
## Bug Fix Review

### Fix Verification
- [ ] Bug no longer reproduces
- [ ] Root cause addressed (not just symptoms)
- [ ] Fix doesn't break existing functionality
- [ ] Fix handles all variations of the bug

### Regression Prevention
- [ ] Test added that would catch this bug
- [ ] Related edge cases checked
- [ ] Similar code elsewhere reviewed for same issue

### Side Effects
- [ ] Existing tests still pass
- [ ] No new warnings introduced
- [ ] Performance not degraded
```

### Refactoring Checklist

```markdown
## Refactor Review

### Behavior Preservation
- [ ] All tests pass without modification
- [ ] External API unchanged (or intentionally changed)
- [ ] No functionality removed accidentally

### Code Improvement
- [ ] Code is actually cleaner/simpler
- [ ] No unnecessary abstraction added
- [ ] Naming is clearer than before

### Dependencies
- [ ] Imports updated across all files
- [ ] Exports still available where needed
- [ ] TypeScript types updated
```

### API Change Checklist

```markdown
## API Change Review

### Contract
- [ ] Request/response types defined
- [ ] Error responses documented
- [ ] Breaking changes identified

### Validation
- [ ] All input validated
- [ ] Appropriate error codes returned
- [ ] Error messages helpful (not leaking internals)

### Security
- [ ] Authentication required where needed
- [ ] Authorization checked (user can access resource?)
- [ ] Rate limiting considered
- [ ] Input sanitized

### Integration
- [ ] Frontend updated for new contract
- [ ] Documentation updated
- [ ] Migration plan for breaking changes
```

---

## Common Issues Found in Review

### Issue 1: Incomplete Error Handling

```javascript
// Found in review: No error handling
const data = await fetchUser(id);
return data;

// Should be:
try {
  const data = await fetchUser(id);
  return data;
} catch (error) {
  if (error.status === 404) {
    throw new NotFoundError('User not found');
  }
  throw new ServerError('Failed to fetch user');
}
```

### Issue 2: Missing Loading States

```jsx
// Found in review: No loading state
function UserProfile({ userId }) {
  const { data } = useQuery(['user', userId], fetchUser);
  return <div>{data.name}</div>; // Crashes when loading!
}

// Should be:
function UserProfile({ userId }) {
  const { data, isLoading, error } = useQuery(['user', userId], fetchUser);
  if (isLoading) return <Spinner />;
  if (error) return <Error message={error.message} />;
  return <div>{data.name}</div>;
}
```

### Issue 3: Unvalidated Input

```javascript
// Found in review: No validation
function createUser(name, email) {
  return db.users.create({ name, email });
}

// Should be:
function createUser(name, email) {
  if (!name || name.length < 2) {
    throw new ValidationError('Name must be at least 2 characters');
  }
  if (!email || !email.includes('@')) {
    throw new ValidationError('Valid email required');
  }
  return db.users.create({ name, email });
}
```

### Issue 4: Memory Leaks

```jsx
// Found in review: No cleanup
useEffect(() => {
  const interval = setInterval(fetchData, 5000);
}, []); // Interval never cleared!

// Should be:
useEffect(() => {
  const interval = setInterval(fetchData, 5000);
  return () => clearInterval(interval);
}, []);
```

### Issue 5: Security Vulnerabilities

```javascript
// Found in review: XSS vulnerability
<div innerHTML={userBio} />

// Should be:
<div>{sanitize(userBio)}</div>
// Or use safe rendering with proper escaping
```

---

## Review Triggers

### Always Review After:
- Implementing a new feature
- Fixing a bug
- Refactoring existing code
- Making changes to authentication/authorization
- Handling user input
- Working with sensitive data

### Quick Review for:
- Simple styling changes
- Documentation updates
- Config file changes
- Dependency updates (but check changelog!)

---

## Output Format

When performing a self-review, structure the output:

```markdown
## Self-Review Results

### Changes Reviewed
- [file1.ts] - [what changed]
- [file2.ts] - [what changed]

### Issues Found
1. **[Critical/Medium/Low]**: [Description]
   - File: [path]
   - Fix: [what to do]

2. **[Critical/Medium/Low]**: [Description]
   - File: [path]
   - Fix: [what to do]

### Verification Status
- [ ] Tests pass
- [ ] Type check passes
- [ ] Lint passes
- [ ] Manual verification done

### Ready for Commit?
[Yes/No - with reasoning]
```

---

## Best Practices

- [ ] **Review immediately** - Don't wait; context is fresh
- [ ] **Read code aloud** - Catches awkward logic
- [ ] **Check the diff** - `git diff` shows exactly what changed
- [ ] **Run it** - Don't just read; execute the code
- [ ] **Sleep on big changes** - Fresh eyes catch more issues

---

## Integration with Other Skills

- **project-planning-methodology** - Review against the plan
- **dev-docs-three-file-system** - Update TASKS.md after review
- **claude-md-best-practices** - Follow project review conventions
