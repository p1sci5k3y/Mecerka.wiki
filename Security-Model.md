# Security Model

Mecerka implements a defense-in-depth approach.

## Authentication

- Argon2 password hashing
- JWT (stored in memory only)
- TOTP-based MFA (RFC 6238)

## Authorization

Role-Based Access Control:

- CLIENT
- PROVIDER
- ADMIN

Guards:
- JwtAuthGuard
- RolesGuard

## Multi-Tenant Isolation

Database-level filtering using Prisma `where` conditions.
No post-processing filtering in memory.

## Transactional Integrity

Orders use Prisma `$transaction` ensuring ACID guarantees.
