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

## Deployment

- Dockerized monorepo
- Multi-stage builds
- Alpine-based images
- Non-root containers
