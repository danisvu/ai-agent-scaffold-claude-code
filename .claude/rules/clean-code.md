# 🧹 Rule: Clean Code

> Rules for writing clean, readable, and maintainable code.

## SOLID Principles

### S — Single Responsibility
- Each function does **one thing only**
- Each class/module has **one reason to change**
- If you need "and" to describe a function → split it

### O — Open/Closed
- Open for extension, Closed for modification
- Use interfaces, abstract classes, strategy pattern

### L — Liskov Substitution
- Subclass must substitute parent class without breaking

### I — Interface Segregation
- Many small interfaces are better than one large interface
- Clients should not be forced to implement unused methods

### D — Dependency Inversion
- Depend on abstractions, not concretions
- Inject dependencies through constructor

## Function Rules

```
✅ DO:
- Function name = verb + noun: getUserById(), calculateTotal()
- Maximum 3 parameters — use object if more
- One function ≤ 30 lines (preferably ≤ 15)
- Return early — avoid deep nesting
- Pure functions when possible

❌ DON'T:
- Function exceeds 50 lines
- Boolean flag parameters: process(data, true) → split into 2 functions
- Hidden side effects — function name doesn't hint at side effect
- Nesting > 3 levels
```

## Variable Rules

```
✅ DO:
- Variable name = noun: userCount, orderTotal, isActive
- Use const by default, let when reassignment needed
- Destructuring when accessing object properties
- Meaningful names: remainingAttempts instead of ra

❌ DON'T:
- Single-letter variables (except loop index i, j)
- Unclear abbreviations: usrCnt, ordTtl
- var (use const/let)
- Magic numbers: if (status === 3) → if (status === STATUS.ACTIVE)
```

## Comment Rules

```
✅ DO:
- Comment WHY, not WHAT
- JSDoc/docstring for public APIs
- TODO format: // TODO(author): description — YYYY-MM-DD

❌ DON'T:
- // increment i by 1  (obvious comment)
- Commented-out code — delete it, git already saved it
- Journal comments — use git log
```
