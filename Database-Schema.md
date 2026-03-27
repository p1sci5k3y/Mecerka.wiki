# Database Schema Overview

El modelo ya no es el de un marketplace simple `User -> Order -> OrderItem`. El dominio actual gira alrededor de compra multi-proveedor, logística y pagos separados.

## Core entities

### Identity and governance

- `User`
- `RunnerProfile`
- `UserRoleRequest`
- tablas de riesgo y auditoría

### Catalog

- `City`
- `Category`
- `Product`
- `ProviderClientProductDiscount`

### Cart

- `CartGroup`
- `CartProvider`
- `CartItem`

### Orders

- `Order`
- `ProviderOrder`
- `OrderItem`
- `StockReservation`

### Payments

- `ProviderPaymentSession`
- `RunnerPaymentSession`
- `PaymentWebhookEvent`
- `PaymentAccount`

### Delivery

- `DeliveryOrder`
- `DeliveryDispatchJob`
- `RunnerLocation`
- `DeliveryIncident`

### Refunds and support

- `RefundRequest`
- entidades de donations/support

## Relationship shape

```mermaid
erDiagram
    User ||--o{ Order : places
    User ||--o{ Product : owns
    User ||--o{ UserRoleRequest : requests
    City ||--o{ Product : scopes
    Category ||--o{ Product : classifies
    CartGroup ||--o{ CartProvider : contains
    CartProvider ||--o{ CartItem : contains
    Order ||--o{ ProviderOrder : aggregates
    ProviderOrder ||--o{ OrderItem : contains
    Order ||--o| DeliveryOrder : coordinates
    ProviderOrder ||--o{ ProviderPaymentSession : bills
    DeliveryOrder ||--o{ RunnerPaymentSession : bills
    ProviderOrder ||--o{ StockReservation : reserves
    ProviderOrder ||--o{ RefundRequest : may_trigger
```
```

## Architectural implications

- el pedido oficial es un agregado raíz con subpedidos por proveedor
- la logística no está embebida dentro de `ProviderOrder`; vive en `DeliveryOrder`
- el pago del runner no es un campo suelto del pedido; tiene su propia sesión
- los descuentos proveedor->cliente ya forman parte del modelo persistente
- refunds y riesgos ya tienen soporte de backend, aunque la superficie visible en frontend sigue siendo parcial

## Estado funcional apoyado por el modelo

El esquema ya sostiene de forma visible en la app:

- carrito agrupado por proveedor
- pedido raíz con subpedidos por comercio
- reparto separado con `DeliveryOrder`
- pago separado por provider y por runner
- tracking geolocalizado del pedido
- modo demo con dataset reseteable y credenciales fijas
