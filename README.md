# agent-skill-fastapi-hardening

[![Agent Skill](https://img.shields.io/badge/Agent%20Skill-SKILL.md-purple.svg)](SKILL.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A production-focused **AI Agent Skill (`SKILL.md`)** for security-hardening **FastAPI** microservices—covering rate limiting, strict CORS, JWT validation, security headers, and structured audit logging.

## ✨ What This Skill Enforces
- **Zero-Trust Auth:** Short-lived JWTs, explicit algorithm allowlists (`RS256`/`HS256`), and dependency-injected RBAC guards.
- **Abuse Protection:** Per-IP / per-user rate limiting and request body size caps.
- **Security Headers:** `X-Content-Type-Options`, `Strict-Transport-Security`, `X-Frame-Options`, and `Cache-Control: no-store` on auth routes.
- **Observability:** Correlation IDs (`X-Request-ID`) and PII-safe structured JSON logging.

## 🚀 Usage
Drop `SKILL.md` into your agent's skills directory (e.g., `.gemini/skills/fastapi-hardening/SKILL.md`).

## 📄 License
MIT © [Biswajit Kundu](https://biswajitkundu.com)
