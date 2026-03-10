# Architecture Overview

Mecerka follows a layered architecture:

Frontend → API Layer → Service Layer → Prisma ORM → PostgreSQL

## Backend

- Framework: NestJS
- ORM: Prisma
- DB: PostgreSQL
- Auth: JWT + MFA (TOTP)
- RBAC: Role Guards
- Multi-Tenant Filtering at DB level

## Frontend

- Next.js App Router
- Adapter pattern for DTO transformation
- In-memory JWT storage
- Context-based state management

## Payments (Stripe Architecture)

- **Tripartite Model:** Stripe Connect with OAuth Onboarding
- **Zero-Liability:** Direct Charges isolated per Vendor
- **Frictionless Logistics:** `application_fee_amount` dedicated to Runner delivery cost
- **Idempotency:** Webhook event locks to ensure atomic stock deductions

## Deployment & Infrastructure

- **Infrastructure as Code:** Terraform targeting AWS EC2
- **Bootstrap:** User data hook installing Docker, Swapfile, and base OS deps
- **Orchestration:** Docker Compose (Frontend, Backend, PostgreSQL Volume)
- **Web Server:** Nginx Reverse Proxy with Let's Encrypt SSL (Certbot)
