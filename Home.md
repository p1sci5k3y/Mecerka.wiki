Welcome to the Mecerka wiki!

# Mecerka – Technical Documentation

Mecerka is a full-stack multi-tenant marketplace built using:

- NestJS (Backend API)
- Prisma ORM
- PostgreSQL
- Next.js App Router
- Docker (Podman compatible)
- JWT + MFA (TOTP)
- RBAC Authorization
- ACID transactional order system
- Stripe Connect Multi-Vendor Payments
- Terraform (IaC) AWS EC2 Orchestration

This wiki describes the internal architecture, security model, governance structure, and deployment strategy.

The production deployment path is currently based on GitHub Actions, SSH, Docker Compose, and Nginx, with environment variables validated before each deploy and secrets kept externalized.

---

## Documentation Index

- Architecture Overview
- Security Model
- Authentication Flow
- Multi-Tenancy Isolation
- Admin Governance
- Email & Communication
- Docker Deployment
- Database Schema
- Frontend Architecture
- MFA Implementation
- Development Guidelines
