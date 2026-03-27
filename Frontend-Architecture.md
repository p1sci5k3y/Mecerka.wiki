# Frontend Architecture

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

## Main structure

La app está organizada alrededor de `frontend/app/[locale]` y varias capas auxiliares:

- `app/[locale]`: páginas y routing
- `components`: UI reusable y vistas operativas
- `contexts`: auth y cart
- `lib/services`: adaptadores HTTP al backend
- `messages`: traducciones
- `__tests__`: tests unitarios y de experiencia
- `e2e`: browser automation

## Session and cart model

El frontend actual no trabaja con un “JWT en memoria” como arquitectura principal. Lo observable hoy es:

- login contra backend
- hidratación de sesión por `/auth/me`
- contexto de auth para render y navegación
- guest cart temporal
- sincronización al carrito backend al autenticarse

## Role-aware surfaces

### Client

- catálogo y detalle
- carrito backend
- checkout
- `orders/page.tsx` como centro de pedidos
- `orders/[id]/payments/page.tsx`
- `orders/[id]/track/page.tsx`
- `profile/payments/page.tsx`

### Provider

- inventario y alta/edición de productos
- `provider/sales/page.tsx`
- `provider/finance/page.tsx`

### Runner

- `runner/page.tsx` para operación diaria
- `runner/finance/page.tsx`
- tracking y actualización de estado

### Admin

- dashboard
- gestión de usuarios
- maestras y gobierno

## Payment UX

La UX de pagos actual debe leerse así:

- no existe todavía wallet persistente de tarjetas del cliente
- el método de pago se resuelve por pedido
- si `runtime-config` publica Stripe dummy, la pantalla de pagos activa el flujo demo
- ese flujo demo confirma pagos de `ProviderOrder` y reparto sin inventar estados locales, reutilizando el circuito backend

## Current coverage snapshot

Datos actuales del repo:

- frontend tests: `59 files`, `228 tests`
- coverage: `92.17%` lines, `90.66%` statements, `81.85%` branches, `91.94%` functions

Hotspots ya bien cubiertos:

- `orders/[id]/payments/page.tsx`
- `client-dashboard.tsx`
- `profile/payments/page.tsx`
- `provider/finance/page.tsx`
- `runner/page.tsx`
- `products/page.tsx`
- `login/page.tsx`
- `cart/page.tsx`

Huecos todavía visibles:

- `navbar.tsx`
- `provider/finance/page.tsx`
- `runner/page.tsx`
- `register/page.tsx`
- `runtime-config.ts`
