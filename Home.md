# Wiki De Mecerka

Mecerka es una plataforma de comercio local por circuitos urbanos con flujo multi-proveedor, reparto separado y despliegue dual `prod + demo` desde la misma aplicación.

## Enlaces actuales

- Repositorio: https://github.com/p1sci5k3y/Mecerka
- Producción: https://mecerka.me
- Demo pública: https://demo.mecerka.me
- Runtime config demo: https://demo.mecerka.me/runtime-config

## Credenciales demo verificables

- `admin.demo@local.test / DemoPass123!`
- `user.demo@local.test / DemoPass123!`
- `user2.demo@local.test / DemoPass123!`
- `provider.demo@local.test / DemoPass123!`
- `provider2.demo@local.test / DemoPass123!`
- `madrid.provider.demo@local.test / DemoPass123!`
- `madrid.crafts.demo@local.test / DemoPass123!`
- `valencia.provider.demo@local.test / DemoPass123!`
- `valencia.crafts.demo@local.test / DemoPass123!`
- `sevilla.provider.demo@local.test / DemoPass123!`
- `sevilla.crafts.demo@local.test / DemoPass123!`
- `bilbao.provider.demo@local.test / DemoPass123!`
- `bilbao.crafts.demo@local.test / DemoPass123!`
- `runner.demo@local.test / DemoPass123!`
- `runner2.demo@local.test / DemoPass123!`
- `madrid.runner.demo@local.test / DemoPass123!`
- `valencia.runner.demo@local.test / DemoPass123!`
- `sevilla.runner.demo@local.test / DemoPass123!`
- `bilbao.runner.demo@local.test / DemoPass123!`

## Estado verificable a 28 de marzo de 2026

| Área | Estado |
| --- | --- |
| Backend | `124` suites, `1274` tests, OK |
| Backend coverage | `95.27%` lines, `95.41%` statements, `82.40%` branches, `92.88%` functions |
| Frontend | `73` files, `356` tests, OK |
| Frontend coverage | `92.20%` lines, `91.13%` statements, `84.41%` branches, `93.27%` functions |
| Demo | login multirol operativo, runtime-config correcto, Stripe dummy activo, conectores de correo admin visibles y dataset multi-ciudad |

## Qué está ya cerrado en producto

- checkout multi-proveedor dentro de una ciudad y demo reproducible en varias ciudades
- pedido raíz con `ProviderOrder[]`
- coste y pago del runner separados
- seguimiento del pedido
- centro de pedidos del cliente
- centro de pagos del cliente
- centro de soporte del cliente
- finanzas de `PROVIDER` y `RUNNER`
- hubs de soporte contextuales para `PROVIDER` y `RUNNER`
- backoffice admin de incidencias, refunds, gobernanza y SMTP

## Qué sigue siendo parcial

- wallet persistente de tarjetas del cliente
- inbox global de soporte para `PROVIDER` y `RUNNER`
- actualización continua de métricas y docs tras bloques fuertes

## Diagramas de referencia

- [Contexto del sistema](Architecture-Overview.md)
- [Entidad-relación completa](https://github.com/p1sci5k3y/Mecerka/blob/main/docs/diagrams/er-overview.md)
- [DFD nivel 0](https://github.com/p1sci5k3y/Mecerka/blob/main/docs/diagrams/dfd-nivel-0.md)
- [DFD nivel 1](https://github.com/p1sci5k3y/Mecerka/blob/main/docs/diagrams/dfd-nivel-1.md)
- [DFD checkout detallado](https://github.com/p1sci5k3y/Mecerka/blob/main/docs/diagrams/dfd-checkout-detalle.md)

## Topología actual

```mermaid
flowchart LR
    C["Cliente"] --> F["Next.js Frontend"]
    P["Provider"] --> F
    R["Runner"] --> F
    A["Administrador"] --> F
    F --> API["NestJS API"]
    API --> DB["PostgreSQL + Prisma"]
    API --> STRIPE["Stripe / Stripe Connect"]
    API --> GEO["Geocoding"]
    API --> MAIL["SMTP / SES / Mailpit"]
```

## Índice de la wiki

- Architecture Overview
- Frontend Architecture
- Authentication Flow
- Database Schema
- Docker Deployment
- Security Model
- Admin Governance
- Email System
- Development Guidelines
