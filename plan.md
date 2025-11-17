---
description: Create detailed implementation plan from spec
argument-hint: [spec-file]
---

The spec is in the file called: $ARGUMENTS

Read the spec and draft a detailed, step-by-step blueprint for building this project. Break it down into small, iterative chunks that build on each other. Review and iterate until the steps are properly sized - small enough to be implemented safely, but big enough to move the project forward.

Provide a series of prompts for a code-generation LLM that will implement each step. Prioritize best practices and incremental progress, ensuring no big jumps in complexity. Each prompt should build on previous prompts and integrate code properly - no hanging or orphaned code.

## Output Structure

Store the plan in `plan.md` with the following structure:

### Project Overview

[2-3 sentence summary from the spec]

### Architecture Overview

- **Frontend:** [Framework/tech stack]
- **Backend:** [Framework/tech stack if applicable]
- **Database:** [Database choice if applicable]
- **Key Libraries:** [Important dependencies]

### Codebase Analysis

[Identify existing code patterns, conventions, and files that will be relevant to this implementation]

### Implementation Phases

#### Phase 1: Foundation

**Goal:** [What this phase achieves]

**Tasks:**

1. [Specific task]

   - Files to create/modify: `path/to/file.ts`
   - Key changes: [Description]

2. [Next task]
   - Files to create/modify: `path/to/file.ts`
   - Key changes: [Description]

**Testing:**

- [What to test]

**Prompt for LLM:**

```
[Detailed prompt with context and specific requirements]
```

#### Phase 2: [Next Phase Name]

[Continue same structure]

### Integration Points

- [How phases connect together]
- [Dependencies between features]

### Testing Strategy

- **Unit Tests:** [Coverage approach]
- **Integration Tests:** [What to test]
- **E2E Tests:** [Critical user flows]

### Rollout Plan

1. [Step 1]
2. [Step 2]
3. [Step 3]

### Risk Mitigation

- **Risk:** [Potential issue]
  - **Mitigation:** [How to address it]

### TODO Tracking

Also create `todo.md` to track implementation state with this format:

```markdown
# Implementation TODO

## Phase 1: Foundation

- [ ] Task 1
- [ ] Task 2

## Phase 2: [Phase Name]

- [ ] Task 1
- [ ] Task 2
```
