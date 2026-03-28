---
globs: "**/controllers/**, **/routes/**, **/api/**, **/middleware/**"
---

# 🌐 Rule: API Conventions

> Rules for designing RESTful APIs.

## URL Design

```
# Format: /api/v[N]/[resource-plural]
# Use nouns, DO NOT use verbs

✅ GET  /api/v1/users
✅ POST /api/v1/users
✅ GET  /api/v1/users/123
✅ PATCH /api/v1/users/123

❌ GET  /api/v1/getUsers
❌ POST /api/v1/createUser
❌ GET  /api/v1/user/123        # must be plural
```

## HTTP Methods

| Method | Purpose | Idempotent | Body |
|---|---|---|---|
| GET | Read resource | ✅ | No |
| POST | Create resource | ❌ | Yes |
| PUT | Replace entirely | ✅ | Yes |
| PATCH | Partial update | ❌ | Yes |
| DELETE | Delete resource | ✅ | No |

## Response Envelope

```json
// Success response
{
  "success": true,
  "data": { ... },
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 150,
    "totalPages": 8
  }
}

// Error response
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid data",
    "details": [
      { "field": "email", "message": "Email is improperly formatted" }
    ]
  }
}
```

## Pagination

```
# Cursor-based (recommended for large datasets)
GET /api/v1/posts?cursor=abc123&limit=20

# Offset-based (simpler, for small datasets)
GET /api/v1/users?page=2&limit=20
```

## Filtering & Sorting

```
GET /api/v1/products?category=electronics&price_min=100&price_max=500
GET /api/v1/users?sort=-created_at,name    # - prefix = DESC
GET /api/v1/posts?search=typescript&status=published
```

## Versioning

```
# URL versioning (recommended)
/api/v1/users
/api/v2/users

# Header versioning (alternative)
Accept: application/vnd.myapp.v1+json
```

## Rate Limiting Headers

```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1640000000
Retry-After: 60
```

## Rules

1. Always return JSON, even for errors
2. Use HTTP status codes with semantic meaning
3. Pagination is required for list endpoints
4. Validate input at the API layer
5. Version your API from day one
6. Clearly configure CORS
7. Apply rate limiting to public APIs
8. Keep API documentation (OpenAPI/Swagger) up-to-date
