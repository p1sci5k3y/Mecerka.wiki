# Mecerka Wiki

Mecerka es una plataforma de comercio local por ciudad con flujo multi-proveedor, reparto separado y despliegue dual `prod + demo` desde la misma aplicación.

## Enlaces actuales

- Repositorio: https://github.com/p1sci5k3y/Mecerka
- Producción: https://mecerka.me
- Demo pública: https://demo.mecerka.me
- Runtime config demo: https://demo.mecerka.me/runtime-config

## Credenciales demo verificables

- `admin.demo@local.test / DemoPass123!`
- `provider.demo@local.test / DemoPass123!`
- `provider2.demo@local.test / DemoPass123!`
- `runner.demo@local.test / DemoPass123!`
- `runner2.demo@local.test / DemoPass123!`
- `user.demo@local.test / DemoPass123!`
- `user2.demo@local.test / DemoPass123!`

## Estado verificable a 27 de marzo de 2026

| Área | Estado |
| --- | --- |
| Backend | `112` suites, `1208` tests, OK |
| Backend coverage | `76.38%` lines, `76.00%` statements, `70.54%` branches, `74.97%` functions |
| Frontend | `59` files, `228` tests, OK |
| Frontend coverage | `92.17%` lines, `90.66%` statements, `81.85%` branches, `91.94%` functions |
| Demo | login operativo, `runtime-config` sirviendo `"/api"`, Stripe dummy activo |

## Qué está ya cerrado en producto

- checkout multi-proveedor en una única ciudad
- pedido raíz con `ProviderOrder[]`
- coste y pago del runner separados
- seguimiento del pedido
- dashboard y rutas protegidas por rol
- centro de pedidos de cliente
- centro de pagos del perfil de cliente
- centros de finanzas para `PROVIDER` y `RUNNER`
- modo demo de pago fake cuando el entorno publica Stripe dummy

## Qué sigue siendo parcial

- wallet persistente de tarjetas del cliente
- refunds visibles y gestionables de extremo a extremo en frontend
- hotspots de frontend aún abiertos en `navbar`, `provider/finance`, `runner/page` y parte de `admin/*`
- endurecimiento e2e browser sobre la demo pública

## Topología actual

```mermaid
flowchart LR
    C["Client"] --> F["Next.js Frontend"]
    P["Provider"] --> F
    R["Runner"] --> F
    A["Admin"] --> F
    F --> API["NestJS API"]
    API --> DB["PostgreSQL + Prisma"]
    API --> STRIPE["Stripe / Stripe Connect"]
    API --> GEO["Geocoding"]
    API --> MAIL["Mail / Mailpit"]
```

## Índice de la wiki

- Architecture Overview
- Frontend Architecture
- Authentication Flow
- Database Schema
- Docker Deployment
- Security Model
- Admin Governance
- Development Guidelines
