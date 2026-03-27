# Architecture Overview

Mecerka no es una maqueta separada para demo y prod. La arquitectura actual usa la misma app y la misma API para ambos entornos, diferenciando solo configuración, datos y secretos.

## Shape of the system

```mermaid
flowchart LR
    UI["Next.js App Router"] --> API["NestJS Monolith"]
    API --> ORM["Prisma"]
    ORM --> DB["PostgreSQL"]
    API --> STRIPE["Stripe / Connect"]
    API --> GEO["Geocoding"]
    API --> MAIL["SMTP / Mailpit"]
    API --> WS["Socket.IO Tracking"]
```

## Backend

El backend es un monolito modular NestJS. Los módulos de negocio más importantes hoy son:

- `auth`
- `users`
- `products`
- `cart`
- `orders`
- `payments`
- `delivery`
- `refunds`
- `demo`
- `admin`

La separación observable en código es:

- controllers para transporte HTTP/WebSocket
- DTOs y validación fuerte
- servicios de aplicación para reglas de negocio
- Prisma como persistencia única

## Pedido oficial

El flujo oficial no es monoproveedor. El diseño actual gira alrededor de:

- `CartGroup -> CartProvider -> CartItem`
- `Order` raíz
- varios `ProviderOrder`
- `DeliveryOrder` separado
- pagos separados por comercio y reparto

```mermaid
flowchart TD
    CART["CartGroup"] --> CP["CartProvider[]"]
    CP --> CI["CartItem[]"]
    CART --> O["Order"]
    O --> PO["ProviderOrder[]"]
    O --> DO["DeliveryOrder?"]
    PO --> PAY["Provider Payment Sessions"]
    DO --> RPAY["Runner Payment Session"]
```

## Frontend

El frontend usa App Router con rutas localizadas `app/[locale]` y se apoya en:

- `contexts/auth-context.tsx`
- `contexts/cart-context.tsx`
- `lib/services/*`
- `next-intl`
- guards y navegación por rol

Puntos ya visibles en la UI actual:

- centro de pedidos del cliente
- centro de pagos del perfil del cliente
- finanzas para provider
- finanzas para runner
- tracking del pedido con UUID real
- modo demo de pago cuando Stripe está en dummy

## Demo y producción

La estrategia actual es dual:

- `mecerka.me`
- `demo.mecerka.me`

Ambos entornos se despliegan desde la misma imagen y el mismo código. La diferencia correcta entre ambos es:

- base de datos
- secretos
- `runtime-config`
- modo demo y dataset demo

No debe existir una UI “fake” separada para demo.

## Testing y calidad

Estado actual verificable del repositorio:

- backend: `122` suites, `1221` tests
- frontend: `59` files, `228` tests
- backend coverage: `95.84%` lines
- frontend coverage: `92.17%` lines

La conclusión práctica es clara:

- el backend sigue concentrando la complejidad de negocio y las suites más pesadas, pero ahora también vuelve a liderar en cobertura global
- el frontend ya cubre de forma amplia los flujos reales del circuito
- la deuda principal ya no es de cobertura general, sino de continuidad funcional visible, refunds/backoffice y más e2e de demo multi-rol
