# Trainee Worksheet — Practical 3.1: Inline AI Engineering

**Trainee Name**: _____Sameer Shaswat______________________  
**Date**: _____31/08/2026______________________  
**Workspace**: `sandbox/taskpulse_engine/`

---

## Exercise 1: Ghost Text Tab Shaping Log

Navigate to `src/core/services/task.service.ts` -> `filterTasksByPriorityAndDate`.

1. **Initial Unfiltered Suggestion**: What did Cursor suggest when pressing `Tab` once without constraints? (Did it try to import `lodash` or omit null checks?)
```typescript
// Paste initial raw suggestion here:
/**
* This method does two checks:

Priority:

* if priority is supplied, keep only tasks with the same value
otherwise, accept all tasks
Date:

* if sinceDate is present and valid, compare task.created_at
if it is missing or invalid, do not apply any date filter
*/

```

2. **Accepted Refactored Implementation** (Shaped word-by-word via `Cmd+Right` / `Ctrl+Right`):
```typescript
// Paste your final accepted TypeScript code here:
public filterTasksByPriorityAndDate(
  tasks: TaskRecord[],
  priority?: TaskPriority,
  sinceDate?: string | Date
): TaskRecord[] {
  const targetTimestamp = sinceDate ? new Date(sinceDate).getTime() : 0;

  return tasks.filter((task) => {
    const matchesPriority = priority ? task.priority === priority : true;
    const createdAtTimestamp = task?.created_at
      ? new Date(task.created_at).getTime()
      : Number.NEGATIVE_INFINITY;
    const matchesDate =
      !Number.isNaN(targetTimestamp) && targetTimestamp > 0
        ? createdAtTimestamp >= targetTimestamp
        : true;

    return matchesPriority && matchesDate;
  });
}
```

---

## Exercise 2: `Cmd/Ctrl+K` Inline Prompt Formulation

Navigate to `src/api/middleware/rate-limiter.ts` -> `applyRateLimiting`.

1. **Your Exact `Cmd/Ctrl+K` Prompt**:
```text
[PASTE YOUR INLINE PROMPT HERE]
```
Implement an in-memory sliding-window rate limiter in applyRateLimiting(req, res, next) for Express. Keep the exact function signature: (req: Request, res: Response, next: NextFunction). Maintain a Map<string, number[]> keyed by client IP. On each request, prune timestamps older than 60,000 ms. If the current window has 100 or more requests, log a warning with logger.warn and return HTTP 429 using this standard JSON envelope: { success: false, data: null, error: { code: "RATE_LIMIT_EXCEEDED", message: "Too many requests" } }. Then return without calling next(). Otherwise, push the current timestamp and call next(). Do not add any external dependencies or use console.log. Ensure stale entries are cleaned up to prevent memory leaks.

### Reference Implementation in `src/api/middleware/rate-limiter.ts`:

import { Request, Response, NextFunction } from "express";
import { logger } from "../../utils/logger";

const rateLimitStore = new Map<string, number[]>();
const WINDOW_MS = 60_000;
const MAX_REQUESTS = 100;

export function applyRateLimiting(req: Request, res: Response, next: NextFunction): void {
  // 1) Identify the client IP so the rate limit is tracked per caller.
  const clientIp = req.ip || req.socket?.remoteAddress || "unknown_client";
  const now = Date.now();

  // 2) Use an in-memory Map<string, number[]> as the rate limit store.
  //    Each IP keeps a list of request timestamps for the current sliding window.
  let timestamps = rateLimitStore.get(clientIp) || [];

  // 3) Prune timestamps older than 60,000 ms to keep only the current 60-second window.
  timestamps = timestamps.filter((timestamp) => now - timestamp < WINDOW_MS);

  // 4) If the IP has reached or exceeded the max requests for this window, reject it.
  if (timestamps.length >= MAX_REQUESTS) {
    // 5) Log the violation with logger.warn before returning the HTTP 429 response.
    logger.warn(`[RateLimiter] Rate limit exceeded for IP: ${clientIp}`);
    res.status(429).json({
      success: false,
      data: null,
      error: {
        code: "RATE_LIMIT_EXCEEDED",
        message: "Too many requests",
      },
    });
    return; // 6) Stop here and do not call next().
  }

  // 7) Allowed request: add the current timestamp and store it back in the Map.
  timestamps.push(now);
  rateLimitStore.set(clientIp, timestamps);

  // 8) Memory cleanup: remove empty entries so stale IP buckets do not linger forever.
  if (timestamps.length === 0) {
    rateLimitStore.delete(clientIp);
  }

  // 9) Only pass the request through when it is within the allowed window.
  next();
}

2. **Inline Diff Checklist**:
- [ ] Preserved function signature `(req: Request, res: Response, next: NextFunction)`
- [ ] Used in-memory sliding window algorithm (timestamp array or bucket)
- [ ] Returned HTTP 429 using project standard envelope `{ success: false, data: null, error: { code: "RATE_LIMIT_EXCEEDED", message: "..." } }`
- [ ] Used `logger.warn` instead of `console.log`
- [ ] Cleaned up stale entries to prevent memory leak
**/
per-IP Map<string, number[]>
prune older than 60,000 ms
block at 100 requests
logger.warn
429 with the JSON envelope
return before next()
stale-entry cleanup
*/
---

## Exercise 3: Diff Review Audit & Rejection Analysis

During the inline edit of `src/utils/crypto.ts` (`sanitizeUserEmail`):

1. **Did Cursor attempt to rewrite surrounding unchanged helper methods?**: [ ] YES / [ ] NO
**/ YES */
2. **What line(s) in the generated diff did you manually reject or adjust?**:
```text
[EXPLAIN ANY REJECTED DIFF LINES HERE]

the cursor suggested these changes
// Remove all whitespace around and inside, and lower-case the result
// Very basic removal of dangerous characters (spaces, semicolons, CRLF, etc)
// Also remove anything after a newline and dangerous special characters
// Optionally, strict format: return empty string if not a plausible email format (rudimentary)

export function sanitizeUserEmail(rawEmail: string): string {
  if (!rawEmail || typeof rawEmail !== "string") return "";

  // Remove all whitespace around and inside, and lower-case the result
  const cleaned = rawEmail.trim().toLowerCase();

  // Very basic removal of dangerous characters (spaces, semicolons, CRLF, etc)
  // Also remove anything after a newline and dangerous special characters
  const safeEmail = cleaned.replace(/[\s;<>\(\)\{\}\[\]\r\n"'`]+/g, "");

  // Optionally, strict format: return empty string if not a plausible email format (rudimentary)
  if (!safeEmail.includes("@") || safeEmail.startsWith("@") || safeEmail.endsWith("@")) {
    return "";
  }

  return safeEmail;
}

```
