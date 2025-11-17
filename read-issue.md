---
description: Analyze Notion ticket and create implementation plan
argument-hint: [notion-url]
---

You will analyze a Notion ticket and provide a comprehensive implementation plan.

**Notion ticket URL:** $ARGUMENTS

## Steps

1. **Fetch the ticket details** from Notion using the Notion MCP
2. **Extract key information:**

   - Title and description
   - Acceptance criteria
   - Any technical requirements or constraints
   - Related tickets or dependencies

3. **Analyze the codebase** to understand:

   - Relevant files and components that need modification
   - Existing patterns and conventions to follow
   - Potential impact areas
   - Related functionality that might be affected

4. **Provide structured output:**

### Summary

[Brief 2-3 sentence summary of what needs to be done]

### Requirements

- [List of specific requirements from the ticket]

### Relevant Code Locations

- `file/path.ts:line` - Description of relevance
- [Continue for all relevant files]

### Plan of Attack

1. [Step-by-step implementation plan]
2. [Each step should be specific and actionable]
3. [Include testing approach]

### Potential Gotchas

- [Any edge cases or concerns]
- [Dependencies or breaking changes]
- [Areas requiring extra attention]

### Questions/Clarifications Needed

- [Any ambiguities that need clarification from Mout]
