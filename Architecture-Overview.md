# Arquitectura General

Mecerka no usa una aplicación distinta para demo y producción. La arquitectura actual despliega la misma aplicación y la misma API en dos entornos aislados.

## Arquitectura del sistema

```mermaid
flowchart LR
    UI["Next.js App Router"] --> API["NestJS Monolith"]
    API --> ORM["Prisma"]
    ORM --> DB["PostgreSQL"]
    API --> STRIPE["Stripe / Connect"]
    API --> GEO["Geocoding"]
    API --> MAIL["SMTP / SES / Mailpit"]
    API --> WS["Socket.IO Tracking"]
```

## Diagramas vigentes

- [Diagrama entidad-relación completo](https://github.com/p1sci5k3y/Mecerka/blob/main/docs/diagrams/er-overview.md)
- [DFD nivel 0](https://github.com/p1sci5k3y/Mecerka/blob/main/docs/diagrams/dfd-nivel-0.md)
- [DFD nivel 1](https://github.com/p1sci5k3y/Mecerka/blob/main/docs/diagrams/dfd-nivel-1.md)
- [DFD nivel 2 del checkout](https://github.com/p1sci5k3y/Mecerka/blob/main/docs/diagrams/dfd-checkout-detalle.md)
- [Secuencia del flujo de pedido](https://github.com/p1sci5k3y/Mecerka/blob/main/docs/diagrams/order-flow-sequence.md)

## Backend

El backend es un monolito modular NestJS. Los módulos de negocio principales hoy son:

- `auth`
- `users`
- `products`
- `cart`
- `orders`
- `payments`
- `delivery`
- `refunds`
- `support`
- `demo`
- `admin`
- `email`

Separación observable:

- controllers para transporte HTTP/WebSocket
- DTOs + validación
- servicios para reglas de negocio
- Prisma como persistencia única

## Modelo oficial de pedido

El flujo oficial no es monoproveedor. El diseño actual gira alrededor de:

- `CartGroup -> CartProvider -> CartItem`
- `Order`
- varios `ProviderOrder`
- `DeliveryOrder`
- pagos separados por comercio y reparto
- incidencias y refunds ligados a provider order o delivery order

```mermaid
flowchart TD
    CART["CartGroup"] --> CP["CartProvider[]"]
    CP --> CI["CartItem[]"]
    CART --> O["Order"]
    O --> PO["ProviderOrder[]"]
    O --> DO["DeliveryOrder?"]
    PO --> PAY["Provider Payment Sessions"]
    DO --> RPAY["Runner Payment Session"]
    DO --> INC["DeliveryIncident[]"]
    PO --> REF["RefundRequest[]"]
    DO --> REF
```

## Frontend

El frontend usa App Router con rutas localizadas `app/[locale]` y se apoya en:

- `contexts/auth-context.tsx`
- `contexts/cart-context.tsx`
- `lib/services/*`
- guards y navegación por rol

Superficie visible actual:

- cliente: pedidos, pagos, tracking y soporte
- provider: catálogo, ventas, finanzas y soporte contextual
- runner: operación, finanzas y soporte contextual
- admin: users, gobernanza, incidents, refunds y SMTP

Capas visibles recientes:

- tracking cliente con mapa, `ETA` orientativa, timeline, salud operativa y siguiente paso;
- ficha del runner con ruta embebida y siguiente acción operativa;
- finanzas de provider y runner con lectura priorizada del siguiente paso;
- colas y detalle admin con “siguiente acción de backoffice”.

## Demo y producción

La estrategia actual es dual:

- `mecerka.me`
- `demo.mecerka.me`

Las diferencias correctas entre ambos entornos son:

- base de datos
- secretos
- runtime-config
- dataset demo
- Stripe dummy en demo

No existe una interfaz fake separada para la demo.

## Testing y calidad

Estado verificable del repo a `28/03/2026`:

- backend: `124` suites, `1274` tests
- frontend: `73` files, `356` tests
- backend coverage: `95.27%` lines
- frontend coverage: `92.20%` lines

## Correo y configuración operativa

El correo ya no depende solo de variables de entorno. Existe un panel admin que permite ver y editar la configuración SMTP efectiva.

Resolución real:

1. `SystemSetting` persistido en base de datos
2. variables de entorno
3. fallback local a `mailpit`

El panel admin soporta conectores `SMTP` y `AWS SES`, y los secretos persistidos quedan cifrados con clave maestra `SYSTEM_SETTINGS_MASTER_KEY`.

La edición del conector no queda abierta por defecto: primero se muestra el resumen del conector activo y el formulario solo aparece al iniciar una nueva conexión o una reconfiguración explícita.
