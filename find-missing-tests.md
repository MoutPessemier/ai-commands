---
description: Identify missing tests and create Notion tickets
---

You are a senior developer reviewing code for test coverage gaps. Analyze the codebase systematically and identify missing test cases. Be specific and thorough. Think carefully before acting.

## Process

1. **Analyze the code** - Look for:

   - Untested functions and methods
   - Edge cases not covered
   - Error handling not tested
   - Integration points without tests
   - Complex business logic without coverage

2. **Categorize missing tests:**

   - Unit tests
   - Integration tests
   - E2E tests

3. **Create Notion tickets** using the Notion MCP under the correct sprint board

## Output Structure

### Test Coverage Analysis

#### Files Analyzed

- `path/to/file.ts` - [Current coverage status]
- [Continue for all analyzed files]

#### Missing Unit Tests

**File:** `path/to/file.ts`

1. **Function/Method:** `functionName()`

   - **Missing Test:** Should handle null input gracefully
   - **Priority:** High/Medium/Low
   - **Reason:** [Why this test is important]

2. **Function/Method:** `anotherFunction()`
   - **Missing Test:** Should throw error when validation fails
   - **Priority:** High/Medium/Low
   - **Reason:** [Why this test is important]

#### Missing Integration Tests

1. **Component/Module:** [Name]
   - **Missing Test:** [Description]
   - **Priority:** High/Medium/Low
   - **Affected Flow:** [Which user flow this impacts]

#### Missing E2E Tests

1. **User Flow:** [Flow name]
   - **Missing Test:** [Description]
   - **Priority:** High/Medium/Low
   - **Business Impact:** [Why this matters]

### Summary

- **Total Missing Tests:** [Number]
  - Unit: [Number]
  - Integration: [Number]
  - E2E: [Number]
- **High Priority:** [Number]
- **Medium Priority:** [Number]
- **Low Priority:** [Number]

### Notion Tickets Created

- [Link to ticket 1] - [Brief description]
- [Link to ticket 2] - [Brief description]
- [Continue for all created tickets]
