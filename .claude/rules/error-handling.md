# 🚨 Rule: Error Handling

> Unified error handling rules across the entire project.

## Core Principles

1. **Never swallow errors** — catch must handle or re-throw
2. **Fail fast** — validate input as early as possible
3. **User-facing errors** must be clear and actionable
4. **Dev-facing errors** must have sufficient context for debugging

## Custom Error Class

```typescript
// Example with TypeScript/JavaScript
class AppError extends Error {
  constructor(
    public statusCode: number,
    public code: string,
    message: string,
    public isOperational: boolean = true
  ) {
    super(message);
    this.name = 'AppError';
  }
}

// Usage
throw new AppError(404, 'USER_NOT_FOUND', 'User does not exist');
throw new AppError(400, 'VALIDATION_ERROR', 'Invalid email address');
throw new AppError(403, 'FORBIDDEN', 'You do not have permission to access this resource');
```

## Error Response Format

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid email address",
    "details": [
      { "field": "email", "message": "Must be a valid email" }
    ]
  }
}
```

## Error Handling by Layer

```
Controller:  Catch errors → format response → send to client
Service:     Throw AppError with business context
Repository:  Throw AppError when database fails
Middleware:   Global error handler → log + format + respond
```

## Rules

```
✅ DO:
- Use custom AppError class
- Log errors completely (message, stack, context)
- Distinguish Operational vs Programming errors
- Return human-readable error messages to client
- Validate input at boundary (controller/API layer)

❌ DON'T:
- catch (err) {} — empty catch
- throw new Error('error') — no error code
- Log sensitive data (passwords, tokens) in errors
- Expose stack trace to production clients
- Use try/catch for flow control
```

## HTTP Status Codes

| Code | When to Use |
|---|---|
| 400 | Bad Request — input validation failed |
| 401 | Unauthorized — not authenticated |
| 403 | Forbidden — insufficient permissions |
| 404 | Not Found — resource does not exist |
| 409 | Conflict — duplicate, race condition |
| 422 | Unprocessable — logic validation failed |
| 429 | Too Many Requests — rate limited |
| 500 | Internal Server Error — unexpected error |
