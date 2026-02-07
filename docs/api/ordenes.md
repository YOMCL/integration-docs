---
title: Órdenes
description: Documentación del endpoint de Órdenes de la API de YOM
---

# Órdenes

Las órdenes representan las solicitudes de compra realizadas por los comercios a través de la plataforma YOM. Esta entidad maneja toda la información relacionada con los pedidos, incluyendo productos, cantidades, precios, descuentos y estado de la orden.

## Estructura de Datos

```json
{
  // Identificadores
  "orderId": "string",            // Identificador único de la orden (not null)
  "commerceId": "string",         // ID del comercio (not null)
  "sellerId": "string",           // ID del vendedor (not null)
  "status": "string",             // Estado de la orden (PENDIENTE, CONFIRMADA, EN_PROCESO, ENTREGADA, CANCELADA)
  "type": "string",               // Tipo de orden (NORMAL, URGENTE, PROGRAMADA)

  // Fechas
  "createdAt": "timestamp",       // Fecha de creación (not null)
  "updatedAt": "timestamp",       // Última actualización (not null)
  "deliveryDate": "date",         // Fecha de entrega programada
  "confirmedAt": "timestamp",     // Fecha de confirmación
  "cancelledAt": "timestamp",     // Fecha de cancelación

  // Items
  "items": [{
    "productId": "string",        // ID del producto
    "name": "string",             // Nombre del producto
    "quantity": "number",         // Cantidad solicitada
    "unitPrice": "number",        // Precio unitario
    "discounts": [{               // Descuentos aplicados
      "type": "string",           // Tipo de descuento
      "value": "number",          // Valor del descuento
      "description": "string"     // Descripción del descuento
    }],
    "subtotal": "number"          // Subtotal del item
  }],

  // Montos
  "amounts": {
    "subtotal": "number",         // Subtotal de la orden
    "tax": "number",              // Impuestos
    "shipping": "number",         // Costo de envío
    "total": "number",            // Total de la orden
    "currency": "string"          // Moneda
  },

  // Envío
  "shipping": {
    "address": {
      "street": "string",         // Calle y número
      "city": "string",           // Ciudad
      "region": "string",         // Región o estado
      "country": "string",        // País
      "postalCode": "string"      // Código postal
    },
    "contactName": "string",      // Nombre del contacto
    "contactPhone": "string",     // Teléfono del contacto
    "notes": "string"             // Notas de entrega
  },

  // Notas
  "notes": {
    "internal": "string",         // Notas internas
    "customer": "string",         // Notas para el cliente
    "delivery": "string"          // Notas de entrega
  },

  // Metadatos
  "metadata": {
    "source": "string",           // Origen de la orden
    "channel": "string",          // Canal de venta
    "tags": ["string"],           // Etiquetas para clasificación
    "references": {               // Referencias externas
      "po": "string",             // Número de orden de compra
      "invoice": "string"         // Número de factura
    }
  }
}
```

## Campos Detallados

### Identificadores

| Campo      | Tipo   | Requerido | Descripción                    |
|------------|--------|-----------|--------------------------------|
| orderId    | string | Sí        | Identificador único            |
| commerceId | string | Sí        | ID del comercio                |
| sellerId   | string | Sí        | ID del vendedor                |
| status     | string | Sí        | Estado de la orden             |
| type       | string | Sí        | Tipo de orden                  |

### Fechas

| Campo        | Tipo      | Requerido | Descripción                    |
|--------------|-----------|-----------|--------------------------------|
| createdAt    | timestamp | Sí        | Fecha de creación              |
| updatedAt    | timestamp | Sí        | Última actualización           |
| deliveryDate | date      | No        | Fecha de entrega programada    |
| confirmedAt  | timestamp | No        | Fecha de confirmación          |
| cancelledAt  | timestamp | No        | Fecha de cancelación           |

### Items

| Campo      | Tipo   | Requerido | Descripción                    |
|------------|--------|-----------|--------------------------------|
| productId  | string | Sí        | ID del producto                |
| name       | string | Sí        | Nombre del producto            |
| quantity   | number | Sí        | Cantidad solicitada            |
| unitPrice  | number | Sí        | Precio unitario                |
| discounts  | array  | No        | Descuentos aplicados           |
| subtotal   | number | Sí        | Subtotal del item              |

### Montos

| Campo     | Tipo   | Requerido | Descripción                    |
|-----------|--------|-----------|--------------------------------|
| subtotal  | number | Sí        | Subtotal de la orden           |
| tax       | number | Sí        | Impuestos                      |
| shipping  | number | Sí        | Costo de envío                 |
| total     | number | Sí        | Total de la orden              |
| currency  | string | Sí        | Moneda                         |

### Envío

| Campo         | Tipo   | Requerido | Descripción                    |
|---------------|--------|-----------|--------------------------------|
| street        | string | Sí        | Calle y número                 |
| city          | string | Sí        | Ciudad                         |
| region        | string | Sí        | Región o estado                |
| country       | string | Sí        | País                           |
| postalCode    | string | No        | Código postal                  |
| contactName   | string | Sí        | Nombre del contacto            |
| contactPhone  | string | Sí        | Teléfono del contacto          |
| notes         | string | No        | Notas de entrega               |

### Notas

| Campo      | Tipo   | Requerido | Descripción                    |
|------------|--------|-----------|--------------------------------|
| internal   | string | No        | Notas internas                 |
| customer   | string | No        | Notas para el cliente          |
| delivery   | string | No        | Notas de entrega               |

### Metadatos

| Campo      | Tipo   | Requerido | Descripción                    |
|------------|--------|-----------|--------------------------------|
| source     | string | No        | Origen de la orden             |
| channel    | string | No        | Canal de venta                 |
| tags       | array  | No        | Etiquetas para clasificación   |
| references | object | No        | Referencias externas           |

## Validaciones

### Validaciones Generales

#### Identificadores
* `orderId` debe ser único
* `commerceId` debe existir
* `sellerId` debe existir
* `status` debe ser uno de: PENDIENTE, CONFIRMADA, EN_PROCESO, ENTREGADA, CANCELADA
* `type` debe ser uno de: NORMAL, URGENTE, PROGRAMADA

#### Items
* Cada item debe tener un `productId` válido
* Las cantidades deben ser mayores a 0
* Los precios unitarios deben ser mayores a 0
* Los subtotales deben ser calculados correctamente

### Validaciones de Negocio

#### Montos
* El subtotal debe ser la suma de los subtotales de los items
* El total debe ser la suma del subtotal, impuestos y envío
* Los descuentos no pueden hacer el total negativo

#### Envío
* La dirección debe estar en una zona cubierta
* El contacto debe tener información válida
* Las fechas de entrega deben ser realistas

## Ejemplos

### Orden Normal

```json
{
  "orderId": "O001",
  "commerceId": "C001",
  "sellerId": "V001",
  "status": "PENDIENTE",
  "type": "NORMAL",
  "createdAt": "2024-03-20T15:30:00.000Z",
  "updatedAt": "2024-03-20T15:30:00.000Z",
  "deliveryDate": "2024-03-25",
  "items": [
    {
      "productId": "P001",
      "name": "Aceite de Oliva Extra Virgen",
      "quantity": 10,
      "unitPrice": 15000,
      "discounts": [
        {
          "type": "VOLUMEN",
          "value": 10,
          "description": "Descuento por volumen"
        }
      ],
      "subtotal": 135000
    }
  ],
  "amounts": {
    "subtotal": 135000,
    "tax": 25650,
    "shipping": 5000,
    "total": 165650,
    "currency": "CLP"
  },
  "shipping": {
    "address": {
      "street": "Av. Principal 123",
      "city": "Santiago",
      "region": "Región Metropolitana",
      "country": "Chile",
      "postalCode": "7500000"
    },
    "contactName": "Juan Pérez",
    "contactPhone": "+56987654321",
    "notes": "Entregar en horario de oficina"
  },
  "notes": {
    "internal": "Cliente preferencial",
    "customer": "Gracias por su compra",
    "delivery": "Coordinar con recepción"
  },
  "metadata": {
    "source": "APP",
    "channel": "VENDEDOR",
    "tags": ["RETAIL", "ACEITES"],
    "references": {
      "po": "PO001",
      "invoice": null
    }
  }
}
```

## Notas de Implementación

### Gestión de Órdenes

#### Proceso
* Validar disponibilidad
* Aplicar descuentos
* Calcular montos
* Gestionar estados

#### Seguimiento
* Monitorear estados
* Actualizar fechas
* Manejar cancelaciones

### Optimización

#### Caché
* Órdenes activas
* Historial reciente
* Estados por comercio

#### Consultas
* Índices por `orderId` y `commerceId`
* Búsqueda por estado
* Filtrado por fechas

## Integración con Otros Sistemas

### APIs

#### Endpoints Principales

```http
GET /api/orders
```

## Flujo de Integración
- **Anterior**: [Sobrescrituras](sobrescrituras.md)
- **Siguiente**: [Pagos](pagos.md) 