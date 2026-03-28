# Esquema General De Base De Datos

El modelo actual ya no es `User -> Order -> OrderItem`. El dominio gira alrededor de compra multi-proveedor, logística separada, soporte y gobierno operativo.

## Entidades principales

### Identidad y gobernanza

- `User`
- `RunnerProfile`
- `GovernanceAuditEntry`
- `SystemSetting`
- tablas de riesgo y auditoría

### Catálogo

- `City`
- `Category`
- `Product`
- `ProviderClientProductDiscount`

### Carrito

- `CartGroup`
- `CartProvider`
- `CartItem`

### Pedidos

- `Order`
- `ProviderOrder`
- `OrderItem`
- `StockReservation`

### Pagos

- `ProviderPaymentSession`
- `RunnerPaymentSession`
- `PaymentWebhookEvent`
- `PaymentAccount`

### Reparto

- `DeliveryOrder`
- `DeliveryJob`
- `RunnerLocation`
- `DeliveryIncident`

### Refunds y support

- `RefundRequest`
- entidades de donations/support

## Forma de las relaciones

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

## Implicaciones arquitectónicas

- el pedido oficial es un agregado raíz con subpedidos por proveedor
- la logística vive en `DeliveryOrder`, no embebida en `ProviderOrder`
- el pago del runner tiene su propia sesión
- soporte y refunds forman ya parte del modelo persistente
- la configuración SMTP administrable también forma parte del modelo vía `SystemSetting`
