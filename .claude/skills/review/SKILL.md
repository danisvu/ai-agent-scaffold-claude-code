---
name: review
description: Comprehensive code review checklist — architecture, code quality, security, performance, testing.
argument-hint: "[file path or PR number]"
---

# Code Review Checklist

## 1. 🏗️ Architecture & Design

- [ ] Correct layer (controller/service/repository)?
- [ ] Single Responsibility — each function/class does one thing?
- [ ] No duplicate code (DRY)?
- [ ] Any over-engineering?

## 2. 📝 Code Quality

- [ ] Variable/function names descriptive and following conventions?
- [ ] Functions short (< 30 lines)?
- [ ] Nesting depth ≤ 3?
- [ ] Comments explain WHY, not WHAT?
- [ ] No magic numbers — uses constants?
- [ ] No leftover console.log / debug code?

## 3. 🔒 Security

- [ ] Input validation for user input?
- [ ] SQL injection protection?
- [ ] XSS protection?
- [ ] Auth/authz checks in place?
- [ ] Sensitive data not logged?

## 4. ⚡ Performance

- [ ] Database queries optimized (no N+1)?
- [ ] Memoization/caching where needed?
- [ ] No memory leaks?
- [ ] Pagination for list queries?

## 5. 🧪 Testing

- [ ] Unit tests for new business logic?
- [ ] Edge cases tested?
- [ ] Test coverage not decreased?

## 6. 📚 Documentation

- [ ] README/API docs updated?
- [ ] JSDoc for public functions?

## Review Response Format

```markdown
## Code Review: [File/PR]
### ✅ Approved | ❌ Changes Requested

### Findings
1. 🔴 [Critical] — [File:Line] — [Issue]
2. 🟡 [Suggestion] — [File:Line] — [Recommendation]
3. 🟢 [Nitpick] — [File:Line] — [Minor]
```
