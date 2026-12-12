---
name: fastapi-hardening
description: Security-harden FastAPI applications with strict CORS, JWT verification, rate limiting, security headers, and structured audit logging.
---

# FastAPI Production Hardening Skill

Apply these controls when building or reviewing FastAPI services for production.

## Security Checklist

1. **CORS & Trusted Hosts**
   - Never use `allow_origins=["*"]` with `allow_credentials=True`.
   - Explicitly list allowed origins from environment configuration and enable `TrustedHostMiddleware`.
2. **Authentication & Authorization**
   - Verify JWTs with explicit `algorithms=[...]` and enforce `exp`, `iat`, and `aud` claims.
   - Use FastAPI `Depends()` for role/permission checks on every protected route.
3. **Input & Abuse Controls**
   - Enforce Pydantic `Field(max_length=...)` on all string inputs.
   - Apply rate limiting (`slowapi` or Redis token bucket) on `/auth/*` and public endpoints.
4. **Structured Audit Logging**
   - Attach a unique `request_id` to every request context and never log raw `Authorization` headers, passwords, or tokens.
