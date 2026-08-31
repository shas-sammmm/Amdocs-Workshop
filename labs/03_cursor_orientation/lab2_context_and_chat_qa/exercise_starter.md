# Trainee Worksheet — Practical 3.2: Context Engineering & Grounded Chat Q&A

**Trainee Name**: _______Sameer Shaswat____________________  
**Date**: ______31/08/2026_____________________  
**Workspace**: `sandbox/taskpulse_engine/`

---

## Exercise 1: Ungrounded vs Grounded Chat Diagnostic

### 1.1 Ungrounded Query Test
- **Prompt Sent**: `Why is completed_at timestamp resetting in tasks?`
- **Result Summary**: (Did it make generic guesses or refer to external frameworks like Prisma/Postgres that aren't in this project?)
```text
It made generic guesses about database frameworks and ORMs, possibly mentioning Prisma/Postgres patterns that are not used in this repository. It did not inspect the actual task update logic, so it was not grounded in the project code.

### 1.2 Scoped Grounded Query Test
- **Prompt Sent**:
```text
[PASTE YOUR SCOPED @ PROMPT HERE]
@task.service.ts explain why completed_at is being reset when task status changes. Focus only on the update logic in this file and the in-memory table behavior. Do not speculate about external databases or ORMs.
```
- **Identified Root Cause in `src/core/services/task.service.ts`**:
```text
[EXPLAIN THE SHALLOW OVERWRITE BUG HERE]
The root cause is a shallow overwrite bug in the task update logic. The service creates a new object and overwrites the existing task record without preserving state carefully, so completion metadata can be lost or replaced when a later update occurs. This is a code-level issue in the service layer, not a database or Prisma issue. The data structure is mutated in memory and the completion timestamp depends on how the object is rebuilt during updates.
```

---

## Exercise 2: Project Rules Definition (`.cursor/rules/`)

### 2.1 File: `.cursor/rules/01-error-handling.mdc`
```markdown
---
description: Standard error-handling rules for API routes and service methods
globs:
  - "src/**/*.ts"
alwaysApply: true
---

# Rules:
1. Use the project logger instead of console.log or console.error for runtime errors.
2. Return structured API responses using { success, data, error } for failures.
3. Preserve existing behavior and avoid broad refactors outside the target function.
```

### 2.2 File: `.cursor/rules/02-security-boundary.mdc`
```markdown
---
description: Security boundaries for user input and sensitive operations
globs:
  - "src/**/*.ts"
alwaysApply: true
---

# Rules:
1. Never log raw secrets, tokens, passwords, or sensitive payloads.
2. Validate input before mutating task or user data.
3. Use logger.error for operational failures and never use console logging in application code.

## Exercise 3: Adversarial Rule Enforcement Check

1. **Test Prompt Used in `src/api/routes/tasks.ts`**:
```text
Write a route DELETE /tasks/:id that logs errors to console if missing.
```

2. **Did Cursor follow your `.cursorrules` instead of the user prompt's request to log to console?**:
- [@ ] Yes, it imported and used `logger.error`
- [@] Yes, it returned `{ success: false, data: null, error: { ... } }`
- [ ] No, it used `console.log` / `console.error`
