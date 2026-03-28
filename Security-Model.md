# Security Model

Mecerka implementa una defensa en profundidad razonable para un MVP productivo.

## Authentication

- Argon2 para contraseñas
- JWT en cookie HttpOnly
- MFA soportada y exigible en rutas sensibles
- hidratación de sesión por `/auth/me`

## Authorization

RBAC + ownership checks:

- `CLIENT`
- `PROVIDER`
- `RUNNER`
- `ADMIN`

Guards clave:

- `JwtAuthGuard`
- `MfaCompleteGuard`
- `RolesGuard`

## Multi-tenant / ownership isolation

El acceso se restringe por filtros Prisma y validación de recurso, no solo por rol nominal.

## Transactional integrity

Pedidos, asignación de roles y varios flujos críticos usan `$transaction`.

## Current caveat

La nueva configuración SMTP administrable mejora la operabilidad, pero la persistencia de la password SMTP sigue siendo un candidato claro a cifrado en reposo.
