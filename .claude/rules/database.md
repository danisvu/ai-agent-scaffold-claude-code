---
globs: "**/models/**, **/migrations/**, **/repositories/**, **/prisma/**, **/schema/**, **/*.sql"
---

# 🗄️ Rule: Database

> Rules for database design, queries, and migrations.

## Schema Design

### Mandatory for all tables

```sql
-- All tables must have:
id          UUID PRIMARY KEY DEFAULT gen_random_uuid()
created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()

-- Soft delete (recommended):
deleted_at  TIMESTAMPTZ NULL
```

### Naming
- Tables: `snake_case`, **plural** — `users`, `order_items`
- Columns: `snake_case` — `first_name`, `is_active`
- Foreign keys: `[singular_table]_id` — `user_id`, `order_id`
- Indexes: `idx_[table]_[columns]` — `idx_users_email`
- Unique: `uniq_[table]_[columns]` — `uniq_users_email`

## Query Optimization

### N+1 Problem
```
❌ BAD: Query users, then loop query orders for each user
   SELECT * FROM users;
   SELECT * FROM orders WHERE user_id = 1;  -- x N times

✅ GOOD: Eager loading / JOIN
   SELECT u.*, o.* FROM users u
   LEFT JOIN orders o ON o.user_id = u.id;
   
   // ORM: include, eager_load, prefetch_related
   prisma.user.findMany({ include: { orders: true } })
```

### Index Strategy
```
-- Auto indexes: Primary key, Unique constraints
-- Manual indexes:
1. Foreign keys (always index them)
2. Columns frequently used in WHERE clauses
3. Columns used in ORDER BY
4. Composite indexes for multi-column queries

-- Order in composite index matters:
CREATE INDEX idx_orders_status_date ON orders(status, created_at);
-- Query WHERE status = X AND created_at > Y → ✅ uses index
-- Query WHERE created_at > Y → ❌ doesn't use index (wrong order)
```

## Migrations

```
Rules:
1. One migration does ONE thing — do not bundle multiple changes
2. Migration must be reversible (have a rollback plan)
3. DO NOT modify an executed migration in production
4. Test migrations in staging before production
5. Backup database BEFORE running migrations in production
6. Migration names should be descriptive: 20240101_add_role_column_to_users
```

## Transaction Rules

```
1. Use transactions for operations requiring atomicity
2. Keep transactions as short as possible
3. Do not call external APIs within a transaction
4. Handle deadlocks: retry with exponential backoff
5. Set transaction timeouts
```

## Pagination

```
-- Offset (simple, acceptable for < 100k records)
SELECT * FROM users ORDER BY id LIMIT 20 OFFSET 40;

-- Cursor-based (recommended for large datasets)
SELECT * FROM users WHERE id > $cursor ORDER BY id LIMIT 20;
```
