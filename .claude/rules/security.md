# 🔒 Rule: Security

> ⚠️ CRITICAL — Mandatory security rules.

## Authentication

```
1. Passwords MUST be hashed using bcrypt (cost ≥ 12) or Argon2
2. JWT tokens:
   - Access token: short-lived (15 min)
   - Refresh token: long-lived (7 days), stored httpOnly cookie
   - Rotate refresh token upon each use
3. Session:
   - Secure, HttpOnly, SameSite=Strict cookies
   - Regenerate session ID after login
4. MFA is recommended for admin accounts
```

## Input Validation

```
1. VALIDATE ALL INPUT from the client — TRUST NOTHING
2. Whitelist approach: only accept known-good input
3. Validate type, length, range, format
4. Sanitize HTML input (DOMPurify / bleach)
5. Parameterized queries — NEVER use string concatenation for SQL
```

## Common Vulnerabilities

### SQL Injection
```
❌ `SELECT * FROM users WHERE id = '${userId}'`
✅ `SELECT * FROM users WHERE id = $1` + [userId]
✅ ORM queries (Prisma, SQLAlchemy)
```

### XSS (Cross-Site Scripting)
```
❌ innerHTML = userInput
✅ textContent = userInput
✅ Framework auto-escaping (React JSX, Vue templates)
✅ Content-Security-Policy header
```

### CSRF
```
✅ SameSite=Strict cookies
✅ CSRF tokens for forms
✅ Verify Origin/Referer headers
```

## Security Headers

```
Content-Security-Policy: default-src 'self'
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-XSS-Protection: 0
Strict-Transport-Security: max-age=31536000; includeSubDomains
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=()
```

## Secrets Management

```
1. NEVER commit secrets to git
2. Use .env files (gitignored) for local development
3. Use platform secrets (Vercel, Railway) for production
4. Rotate secrets periodically (90 days)
5. Separate secrets by environment (dev/staging/prod)
```

## Data Protection

```
1. Encrypt sensitive data at rest (AES-256)
2. HTTPS everywhere (TLS 1.2+)
3. PII: minimize collection, encrypt storage
4. Logs: DO NOT log passwords, tokens, credit cards
5. GDPR/Data privacy: right to deletion
```

## Rate Limiting

```
- Public APIs: 100 req/min per IP
- Auth endpoints: 5 req/min per IP (brute-force prevention)
- Authenticated APIs: 1000 req/min per user
- File upload: 10 req/min per user
```
