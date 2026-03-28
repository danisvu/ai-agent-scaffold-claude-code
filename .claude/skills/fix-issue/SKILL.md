---
name: fix-issue
description: Systematic bug analysis and fix workflow — root cause analysis, regression test, documentation.
argument-hint: "[issue number or bug description]"
---

# Bug Fix Workflow

## Step 1: Gather Information

```
1. Where does the bug occur? (URL, page, component)
2. Steps to reproduce?
3. Expected vs Actual behavior?
4. Error message / stack trace?
5. Environment? (dev/staging/prod)
```

## Step 2: Root Cause Analysis (5 Whys)

```
Bug: [Description]
Why 1: [Why did it happen?]
Why 2: [Why did that happen?]
Why 3: [Continue digging deeper...]
Why 4: [...]
Why 5: [→ Root cause]
```

## Step 3: Fix

1. **Write failing test** — reproduce bug with a test
2. **Fix code** — fix the root cause, NOT just the symptom
3. **Verify test passes**
4. **Run full test suite** — check for regressions
5. **Self-review** before creating PR

## Step 4: Document

```markdown
### Bug Fix: [Short description]
**Root Cause:** [Root cause]
**Fix:** [How it was fixed]
**Tests Added:** [New test files]
**Prevention:** [How to prevent similar bugs]
```

## Severity

| Level | Description | SLA |
|---|---|---|
| P0 | System down, data loss | Fix immediately |
| P1 | Core feature broken | 4h |
| P2 | Minor feature broken, workaround exists | 1-2 days |
| P3 | UI minor, typo | When time permits |
