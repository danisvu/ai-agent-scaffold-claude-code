---
name: security-review
description: Comprehensive security audit — authentication, input validation, secrets, dependencies.
argument-hint: "[full|quick]"
disable-model-invocation: true
---

# Security Audit Checklist

## 1. 🔐 Authentication & Authorization

- [ ] Passwords hashed with bcrypt (cost ≥ 12) or Argon2
- [ ] JWT: access token 15m, refresh token 7d, rotation
- [ ] Cookies: Secure, HttpOnly, SameSite=Strict
- [ ] Session regenerated after login
- [ ] Authorization checks on every endpoint
- [ ] Account lockout after N failed login attempts

## 2. 🛡️ Input Validation

- [ ] All user input validated server-side
- [ ] SQL injection protection (parameterized queries)
- [ ] XSS prevention (output encoding, CSP header)
- [ ] CSRF protection (SameSite cookies / tokens)
- [ ] File upload validation (type, size, content)
- [ ] Rate limiting on auth endpoints

## 3. 🔑 Secrets & Configuration

- [ ] No secrets in source code
- [ ] .env files in .gitignore
- [ ] API keys rotated periodically (90 days)
- [ ] Debug mode OFF in production
- [ ] Error messages do not leak internal info

## 4. 📡 Security Headers

- [ ] Content-Security-Policy
- [ ] X-Content-Type-Options: nosniff
- [ ] X-Frame-Options: DENY
- [ ] Strict-Transport-Security
- [ ] Referrer-Policy: strict-origin-when-cross-origin

## 5. 📦 Dependencies

- [ ] `npm audit` — no critical vulnerabilities
- [ ] Dependencies up-to-date (security patches)
- [ ] Lock file committed

## 6. 🗄️ Data Protection

- [ ] Sensitive data encrypted at rest
- [ ] HTTPS everywhere (TLS 1.2+)
- [ ] Logs do not contain passwords, tokens, credit cards
- [ ] PII minimized

## Report Template

```markdown
## Security Audit — [Date]
### Summary: Critical: X | High: X | Medium: X | Low: X
### Findings
#### [FINDING-001] [Severity]
**Issue:** [Description]
**Impact:** [Impact]
**Fix:** [Remediation]
**Status:** Open | Fixed
```
