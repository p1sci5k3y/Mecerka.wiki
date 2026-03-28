# Gobernanza Administrativa

El rol `ADMIN` ya no es solo un panel mínimo de métricas. Ahora actúa como backoffice operativo.

## Capacidades

- gestionar usuarios
- conceder y revocar roles
- activar y bloquear cuentas
- consultar historial de gobernanza por usuario
- gestionar ciudades y categorías
- revisar incidencias
- revisar refunds
- navegar del caso al pedido o entrega afectados
- editar configuración SMTP efectiva
- consultar métricas del sistema

## Modelo de protección

Todas las rutas admin siguen protegidas por:

```ts
@UseGuards(JwtAuthGuard, MfaCompleteGuard, RolesGuard)
@Roles(Role.ADMIN)
```

## Limitación actual

El backoffice admin ya es útil, pero todavía puede crecer en auditoría operativa más amplia y en timeline de acciones fuera del dominio puro de roles.
