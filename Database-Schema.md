# Database Schema Overview

El modelo actual ya no es `User -> Order -> OrderItem`. El dominio gira alrededor de compra multi-proveedor, logística separada, soporte y gobierno operativo.

## Core entities

### Identity and governance

- `User`
- `RunnerProfile`
- `GovernanceAuditEntry`
- `SystemSetting`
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
- `DeliveryJob`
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
    User ||--o{ GovernanceAuditEntry : emits
    User ||--o{ SystemSetting : updates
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
    DeliveryOrder ||--o{ DeliveryIncident : records
    ProviderOrder ||--o{ RefundRequest : may_trigger
    DeliveryOrder ||--o{ RefundRequest : may_trigger
```

## Architectural implications

- el pedido oficial es un agregado raíz con subpedidos por proveedor
- la logística vive en `DeliveryOrder`, no embebida en `ProviderOrder`
- el pago del runner tiene su propia sesión
- soporte y refunds forman ya parte del modelo persistente
- la configuración SMTP administrable también forma parte del modelo vía `SystemSetting`
