# Modelo De Seguridad

Mecerka implementa una defensa en profundidad razonable para un MVP productivo.

## Autenticación

- Argon2 para contraseñas
- JWT en cookie HttpOnly
- MFA soportada y exigible en rutas sensibles
- hidratación de sesión por `/auth/me`

## Autorización

RBAC + validaciones de propiedad:

- `CLIENT`
- `PROVIDER`
- `RUNNER`
- `ADMIN`

Guards clave:

- `JwtAuthGuard`
- `MfaCompleteGuard`
- `RolesGuard`

## Aislamiento multi-tenant y ownership

El acceso se restringe por filtros Prisma y validación de recurso, no solo por rol nominal.

## Integridad transaccional

Pedidos, asignación de roles y varios flujos críticos usan `$transaction`.

## Advertencia actual

La nueva configuración SMTP administrable mejora la operabilidad, pero la persistencia de la password SMTP sigue siendo un candidato claro a cifrado en reposo.
