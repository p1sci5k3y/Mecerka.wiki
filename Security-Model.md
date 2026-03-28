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

## Configuración segura de correo

El subsistema de correo ya no depende solo de variables de entorno. El panel admin soporta conectores `SMTP` y `AWS SES`.

La configuración persistida del conector activo se protege así:

- secretos cifrados en base de datos con `AES-256-GCM`
- fingerprint adicional con `scrypt + salt`
- clave maestra `SYSTEM_SETTINGS_MASTER_KEY` obligatoria en `production`
- no reexposición de secretos al frontend una vez guardados

El panel solo muestra el resumen operativo del conector:

- tipo de conector
- origen (`database`, `environment`, `default`)
- canal de transporte
- si hay credenciales, secreto y remitente configurados

Nunca devuelve el secreto persistido al navegador.

## Transporte y endurecimiento

- `SMTP` usa TLS verificado salvo el relay local de desarrollo
- `AWS SES` usa el SDK oficial sobre HTTPS
- las rutas admin de configuración de correo exigen HTTPS real en `production`

## Nota operativa actual

La UX del panel de correo sigue en evolución: el formulario de `SMTP` o `AWS SES` solo debe abrirse cuando el operador inicia explícitamente una nueva conexión o una reconfiguración. El estado persistido ya se conserva cifrado y no debe mostrarse como formulario editable por defecto.
