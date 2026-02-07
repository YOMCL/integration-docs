# Endpoints a disponibilizar

Para una integración completa, se deben disponibilizar *endpoints* para las siguientes **entidades**:

<div class="grid cards" markdown>

-   **[:material-store: Comercio](../api/comercios.md)**

    Proporciona información detallada sobre los comercios asociados.

-   **[:material-package-variant: Producto](../api/productos.md)**

    Proporciona información detallada sobre los productos disponibles.

-   **[:material-chart-pie: Segmento](../api/segmentos.md)**

    Ofrece información sobre los diferentes segmentos de clientes y productos.

-   **[:material-archive: Stock](../api/stock.md)**

    Ofrece información sobre la disponibilidad y cantidad de productos en stock.

-   **[:material-cash-multiple: Override](../api/sobrescrituras.md)**

    Proporciona información sobre ajustes o modificaciones especiales.

-   **[:material-tag-multiple: Promoción](../api/promociones.md)**

    Proporciona información sobre las promociones, descuentos y ofertas disponibles.

-   **[:material-credit-card-check: Pago](../api/pagos.md)**

    Proporciona información sobre los pagos realizados y pendientes.

-   **[:material-account-supervisor: Supervisor](../api/supervisores.md)**

    Proporciona información sobre los supervisores.

-   **[:material-account-tie: Vendedor](../api/vendedores.md)**

    Proporciona información sobre los vendedores y sus asignaciones.

-   **[:material-link-variant: Asignación de Vendedor](../api/asignacion-vendedores.md)**

    Contiene información sobre las asignaciones de vendedores a comercios.

-   **[:material-receipt: Documento Tributario](../api/documentos-tributarios.md)**

    Ofrece información sobre los documentos financieros.

-   **[:material-warehouse: Centro de Distribución](../api/centro-distribucion.md)**

    Proporciona información sobre los centros de distribución.

-   **[:material-heart-pulse: Health Check](#)**

    Verifica el estado del API y asegura que los servicios están operativos.

</div>

---

## Tabla Resumen

| Entidad                 | Endpoint                   | Descripción                                                                                                              |
| :---------------------- | :------------------------- | :----------------------------------------------------------------------------------------------------------------------- |
| **Health Check**        | `/api/health-check`        | Verifica el estado del API y asegura que los servicios están operativos.                                               |
| [:material-store: Comercio](../api/comercios.md) | `/api/commerce`            | Proporciona información detallada sobre los comercios asociados, incluyendo datos de contacto y direcciones.         |
| [:material-package-variant: Producto](../api/productos.md) | `/api/product`             | Proporciona información detallada sobre los productos disponibles, sus características y detalles relevantes para la comercialización. |
| [:material-account-tie: Vendedor](../api/vendedores.md)| `/api/seller`              | Proporciona información sobre los vendedores, sus detalles y asignaciones.                                            |
| [:material-account-supervisor: Supervisor](../api/supervisores.md)| `/api/supervisor`          | Proporciona información sobre los supervisores.                                                                        |
| [:material-archive: Stock](../api/stock.md)      | `/api/stock`               | Ofrece información sobre la disponibilidad y cantidad de productos en stock.                                           |
| [:material-link-variant: Asignación de Vendedores](../api/asignacion-vendedores.md)| `/api/seller-assignment` | Contiene información sobre las asignaciones de vendedores a diferentes comercios.                                   |
| [:material-cash-multiple: Sobrescritura](../api/sobrescrituras.md)| `/api/override`            | Proporciona información sobre ajustes o modificaciones especiales aplicadas a los productos o precios.                |
| [:material-tag-multiple: Promoción](../api/promociones.md)| `/api/promotion`           | Proporciona información sobre las promociones, descuentos y ofertas disponibles para los productos.                 |
| [:material-chart-pie: Segmento](../api/segmentos.md)  | `/api/segment`             | Ofrece información sobre los diferentes segmentos de clientes y productos.                                             |
| [:material-credit-card-check: Pago](../api/pagos.md)        | `/api/payment`             | Proporciona información sobre los pagos realizados y pendientes.                                                       |
| [:material-receipt: Documento Tributario](../api/documentos-tributarios.md)| `/api/tax-document`      | Ofrece información sobre los documentos financieros de revisión, aprobación o cobro.                                   |
| [:material-warehouse: Centro de Distribución](../api/centro-distribucion.md)| `/api/distribution-center` | Proporciona información sobre los centros de distribución, incluyendo sus ubicaciones y capacidades.                   |
| [:material-cart: Orden](../api/ordenes.md)      | `/api/order`               | Proporciona información sobre las órdenes de compra, incluyendo detalles de productos y estados de las órdenes.           |

---

**Pasos anteriores**
!!! info ""
    [<-- Requisitos técnicos](requisitos-tecnicos.md)

**Siguientes pasos**
!!! success ""
    [Implementación -->](implementacion.md) 