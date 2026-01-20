---
name: create-prd
description: Create Product Requirements Documents (PRDs) for features and products. Use when the user asks to "create a PRD", "write requirements", "document a feature", "product spec", or runs /create-prd.
---

# PRD Builder Skill

Create comprehensive Product Requirements Documents by gathering requirements and outputting structured documentation.

---

## Quick Start

**Workflow:**
1. **Gather Context** - Ask about the product/feature
2. **Understand the Problem** - Jobs to be Done, user needs
3. **Define Requirements** - Functional and non-functional
4. **Generate PRD** - Output structured document

---

## Step 1: Initial Context Gathering

Ask the user (use AskUserQuestion or conversationally):

**Required:**
- What is the product or feature name?
- Who is the target user/audience?
- What problem does this solve?
- What does success look like?

**Check for existing files:**
- `product.md`, `feature.md`, `JTBD.md` in project
- Existing PRDs to match style
- CLAUDE.md for product context

---

## Step 2: Jobs to Be Done (JTBD)

Help articulate core jobs:

```
When [situation], I want to [motivation], so I can [expected outcome].
```

**Example:**
> When I'm managing multiple client projects, I want to see all deadlines in one view, so I can prioritize my work effectively.

---

## Step 3: Requirements Definition

**Functional Requirements:**
- What must the feature DO?
- Core user actions?
- Inputs and outputs?

**Non-Functional Requirements:**
- Performance, Security, Accessibility, Platform support

**Out of Scope:**
- What are we NOT building?

---

## Step 4: Generate PRD

Use the template below. Ask user where to save:
- `docs/PRD-[feature-name].md`
- `product-development/PRD.md`
- Custom path

---

## PRD Template

```markdown
# PRD: [Feature/Product Name]

**Author:** [Name]
**Date:** [Date]
**Status:** Draft | In Review | Approved
**Version:** 1.0

---

## Executive Summary
[2-3 sentences: what we're building and why it matters]

---

## Problem Statement

### Background
[Context about current situation]

### Problem
[Clear statement of the problem]

### Impact
[What happens if we don't solve this?]

---

## Goals & Success Metrics

### Goals
1. [Primary goal]
2. [Secondary goal]

### Success Metrics
| Metric | Current | Target | How Measured |
|--------|---------|--------|--------------|
| [Metric] | [Value] | [Value] | [Method] |

### Non-Goals
- [What we're NOT trying to achieve]

---

## User Research & JTBD

### Target Users
| Persona | Description | Primary Need |
|---------|-------------|--------------|
| [Persona] | [Description] | [Need] |

### Jobs to Be Done
1. **When** [situation], **I want to** [motivation], **so I can** [outcome].

### User Stories
- As a [user], I want to [action] so that [benefit].

---

## Solution Overview

### Proposed Solution
[High-level description]

### Key Features
1. **[Feature 1]** - [Description]
2. **[Feature 2]** - [Description]

### User Flow
[Primary user journey]

---

## Functional Requirements

### Must Have (P0)
| ID | Requirement | Acceptance Criteria |
|----|-------------|---------------------|
| FR-001 | [Requirement] | [Criteria] |

### Should Have (P1)
| ID | Requirement | Acceptance Criteria |
|----|-------------|---------------------|
| FR-002 | [Requirement] | [Criteria] |

### Nice to Have (P2)
| ID | Requirement | Acceptance Criteria |
|----|-------------|---------------------|
| FR-003 | [Requirement] | [Criteria] |

---

## Non-Functional Requirements

### Performance
- [Requirement]

### Security
- [Requirement]

### Accessibility
- [Requirement]

---

## Technical Considerations

### Dependencies
- [Dependency]

### Constraints
- [Constraint]

### Risks & Mitigations
| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| [Risk] | High/Med/Low | High/Med/Low | [Strategy] |

---

## Out of Scope
- [Item] - [Why]

---

## Open Questions
- [ ] [Question]

---

## Revision History
| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | [Date] | [Author] | Initial draft |
```

---

## Adaptation Guidelines

| Scope | Adjustments |
|-------|-------------|
| **Small Features** | Simplify to: Problem, Solution, Requirements, Success Metrics |
| **Large Products** | Add: Competitive analysis, market research, technical architecture |
| **Internal Tools** | Focus on: Workflow impact, training needs, migration plan |

---

## Best Practices

1. **Be specific** - Vague requirements = vague implementations
2. **Prioritize ruthlessly** - Everything can't be P0
3. **Define "done"** - Clear acceptance criteria
4. **Include constraints** - Technical, time, resource limitations
5. **Capture unknowns** - Open questions > assumptions
6. **No time estimates** - Focus on WHAT, not HOW LONG

---

## Example Prompts

- "Create a PRD for a user dashboard feature"
- "/create-prd for our new onboarding flow"
- "I need a product spec for the reporting module"
- "Help me document requirements for the API integration"

---

## Related Skills

- **project-planning-methodology** - Implementation planning after PRD
- **dev-docs-three-file-system** - Ongoing development tracking
