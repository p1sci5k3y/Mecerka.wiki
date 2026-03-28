# Arquitectura Frontend

## Stack

- Next.js App Router
- React 19
- TypeScript
- `next-intl`
- React Hook Form + Zod
- Stripe Elements
- Leaflet
- Vitest + Testing Library
- Playwright

## Estructura principal

La app se organiza alrededor de `frontend/app/[locale]` y varias capas auxiliares:

- `app/[locale]`: páginas y routing
- `components`: UI reusable y vistas operativas
- `contexts`: auth y cart
- `lib/services`: adaptadores HTTP al backend
- `messages`: traducciones
- `__tests__`: tests unitarios y de experiencia
- `e2e`: browser automation

## Modelo de sesión y cart

Lo observable hoy es:

- login contra backend
- hidratación de sesión por `/auth/me`
- cookie HttpOnly, no token persistido en localStorage
- guest cart temporal
- sincronización al carrito backend al autenticarse

## Superficies por rol

### Cliente

- catálogo y detalle
- carrito backend
- checkout
- `orders/page.tsx`
- `orders/[id]/page.tsx`
- `orders/[id]/payments/page.tsx`
- `orders/[id]/track/page.tsx`
- `profile/payments/page.tsx`
- `profile/support/page.tsx`

### Provider

- inventario y alta/edición de productos
- `provider/sales/page.tsx`
- `provider/sales/[providerOrderId]/page.tsx`
- `provider/finance/page.tsx`
- `provider/support/page.tsx`

### Runner

- `runner/page.tsx`
- `runner/orders/[id]/page.tsx`
- `runner/finance/page.tsx`
- `runner/support/page.tsx`
- tracking y actualización de estado

### Admin

- dashboard
- users
- role requests
- masters
- incidents
- refunds
- email settings

## UX de pagos

La UX de pagos actual debe leerse así:

- no existe todavía wallet persistente de tarjetas del cliente
- el método de pago se resuelve por pedido
- si `runtime-config` publica Stripe dummy, la pantalla activa el flujo demo
- ese flujo demo reutiliza backend, no inventa estados locales

## Snapshot actual de coverage

Datos actuales del repo:

- frontend tests: `73 files`, `274 tests`
- coverage: `86.28%` lines, `85.27%` statements, `74.50%` branches, `89.36%` functions

## Huecos visibles que siguen abiertos

- inbox global de soporte para `PROVIDER` y `RUNNER`
- wallet persistente de tarjetas del cliente
- algunos hubs de detalle recientes siguen por debajo del nivel alto histórico de cobertura
