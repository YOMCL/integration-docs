---
title: Documentos Tributarios
description: Documentación del endpoint de Documentos Tributarios de la API de YOM
---

# Documentos Tributarios

Los documentos tributarios representan las facturas, boletas y otros documentos fiscales generados en la plataforma YOM. Esta entidad maneja toda la información relacionada con los documentos tributarios, incluyendo detalles fiscales, montos, impuestos y referencias.

## Estructura de Datos

```json
{
  // Identificadores
  "documentId": "string",          // Identificador único del documento (not null)
  "orderId": "string",             // ID de la orden asociada (not null)
  "commerceId": "string",          // ID del comercio (not null)
  "type": "string",                // Tipo de documento (FACTURA, BOLETA, NOTA_CREDITO, NOTA_DEBITO)
  "status": "string",              // Estado del documento (BORRADOR, EMITIDO, ANULADO)

  // Fechas
  "createdAt": "timestamp",        // Fecha de creación (not null)
  "updatedAt": "timestamp",        // Última actualización (not null)
  "issuedAt": "timestamp",         // Fecha de emisión
  "cancelledAt": "timestamp",      // Fecha de cancelación

  // Numeración
  "numbering": {
    "type": "string",              // Tipo de numeración (AUTO, MANUAL)
    "prefix": "string",            // Prefijo del documento
    "number": "string",            // Número del documento
    "series": "string"             // Serie del documento
  },

  // Detalles Fiscales
  "taxDetails": {
    "taxId": "string",             // RUT del emisor
    "taxName": "string",           // Razón social
    "taxAddress": "string",        // Dirección fiscal
    "taxActivity": "string",       // Giro
    "taxCategory": "string",       // Categoría tributaria
    "exempt": "boolean",           // Indica si está exento
    "taxes": [{                    // Impuestos aplicados
      "type": "string",            // Tipo de impuesto
      "rate": "number",            // Tasa aplicada
      "amount": "number",          // Monto del impuesto
      "base": "number"             // Base imponible
    }]
  },

  // Items
  "items": [{
    "productId": "string",         // ID del producto
    "name": "string",              // Nombre del producto
    "quantity": "number",          // Cantidad
    "unitPrice": "number",         // Precio unitario
    "discounts": [{                // Descuentos aplicados
      "type": "string",            // Tipo de descuento
      "value": "number",           // Valor del descuento
      "description": "string"      // Descripción del descuento
    }],
    "subtotal": "number",          // Subtotal del item
    "taxes": [{                    // Impuestos del item
      "type": "string",            // Tipo de impuesto
      "rate": "number",            // Tasa aplicada
      "amount": "number"           // Monto del impuesto
    }]
  }],

  // Montos
  "amounts": {
    "subtotal": "number",          // Subtotal neto
    "tax": "number",               // Total impuestos
    "total": "number",             // Total documento
    "currency": "string"           // Moneda
  },

  // Referencias
  "references": {
    "order": "string",             // Referencia a la orden
    "payment": "string",           // Referencia al pago
    "parent": "string",            // Documento padre (para notas)
    "related": ["string"]          // Documentos relacionados
  },

  // Metadatos
  "metadata": {
    "source": "string",            // Origen del documento
    "channel": "string",           // Canal de emisión
    "tags": ["string"],            // Etiquetas para clasificación
    "notes": "string"              // Notas adicionales
  }
}
```

## Campos Detallados

### Identificadores

| Campo      | Tipo   | Requerido | Descripción                    |
|------------|--------|-----------|--------------------------------|
| documentId | string | Sí        | Identificador único            |
| orderId    | string | Sí        | ID de la orden                 |
| commerceId | string | Sí        | ID del comercio                |
| type       | string | Sí        | Tipo de documento              |
| status     | string | Sí        | Estado del documento           |

### Fechas

| Campo       | Tipo      | Requerido | Descripción                    |
|-------------|-----------|-----------|--------------------------------|
| createdAt   | timestamp | Sí        | Fecha de creación              |
| updatedAt   | timestamp | Sí        | Última actualización           |
| issuedAt    | timestamp | No        | Fecha de emisión               |
| cancelledAt | timestamp | No        | Fecha de cancelación           |

### Numeración

| Campo   | Tipo   | Requerido | Descripción                    |
|---------|--------|-----------|--------------------------------|
| type    | string | Sí        | Tipo de numeración             |
| prefix  | string | No        | Prefijo del documento          |
| number  | string | Sí        | Número del documento           |
| series  | string | No        | Serie del documento            |

### Detalles Fiscales

| Campo       | Tipo    | Requerido | Descripción                    |
|-------------|---------|-----------|--------------------------------|
| taxId       | string  | Sí        | RUT del emisor                 |
| taxName     | string  | Sí        | Razón social                   |
| taxAddress  | string  | Sí        | Dirección fiscal               |
| taxActivity | string  | Sí        | Giro                          |
| taxCategory | string  | Sí        | Categoría tributaria           |
| exempt      | boolean | Sí        | Indica si está exento          |
| taxes       | array   | No        | Impuestos aplicados            |

### Items

| Campo      | Tipo   | Requerido | Descripción                    |
|------------|--------|-----------|--------------------------------|
| productId  | string | Sí        | ID del producto                |
| name       | string | Sí        | Nombre del producto            |
| quantity   | number | Sí        | Cantidad                       |
| unitPrice  | number | Sí        | Precio unitario                |
| discounts  | array  | No        | Descuentos aplicados           |
| subtotal   | number | Sí        | Subtotal del item              |
| taxes      | array  | No        | Impuestos del item             |

### Montos

| Campo     | Tipo   | Requerido | Descripción                    |
|-----------|--------|-----------|--------------------------------|
| subtotal  | number | Sí        | Subtotal neto                  |
| tax       | number | Sí        | Total impuestos                |
| total     | number | Sí        | Total documento                |
| currency  | string | Sí        | Moneda                         |

### Referencias

| Campo    | Tipo   | Requerido | Descripción                    |
|----------|--------|-----------|--------------------------------|
| order    | string | No        | Referencia a la orden          |
| payment  | string | No        | Referencia al pago             |
| parent   | string | No        | Documento padre                |
| related  | array  | No        | Documentos relacionados        |

### Metadatos

| Campo   | Tipo   | Requerido | Descripción                    |
|---------|--------|-----------|--------------------------------|
| source  | string | No        | Origen del documento           |
| channel | string | No        | Canal de emisión               |
| tags    | array  | No        | Etiquetas para clasificación   |
| notes   | string | No        | Notas adicionales              |

## Validaciones

### Validaciones Generales

#### Identificadores
* `documentId` debe ser único
* `orderId` debe existir
* `commerceId` debe existir
* `type` debe ser uno de: FACTURA, BOLETA, NOTA_CREDITO, NOTA_DEBITO
* `status` debe ser uno de: BORRADOR, EMITIDO, ANULADO

#### Numeración
* El número debe ser único por tipo y serie
* El formato debe cumplir con las reglas fiscales
* La serie debe ser válida para el tipo de documento

### Validaciones de Negocio

#### Detalles Fiscales
* El RUT debe ser válido
* La razón social debe coincidir con el RUT
* Los impuestos deben ser calculados correctamente

#### Items
* Cada item debe tener un producto válido
* Las cantidades deben ser mayores a 0
* Los precios deben ser mayores a 0
* Los descuentos no pueden hacer el subtotal negativo

## Ejemplos

### Factura Electrónica

```json
{
  "documentId": "DOC001",
  "orderId": "O001",
  "commerceId": "C001",
  "type": "FACTURA",
  "status": "EMITIDO",
  "createdAt": "2024-03-20T15:30:00.000Z",
  "updatedAt": "2024-03-20T15:35:00.000Z",
  "issuedAt": "2024-03-20T15:35:00.000Z",
  "numbering": {
    "type": "AUTO",
    "prefix": "F",
    "number": "0001",
    "series": "2024"
  },
  "taxDetails": {
    "taxId": "76.123.456-7",
    "taxName": "YOM SpA",
    "taxAddress": "Av. Principal 123, Santiago",
    "taxActivity": "VENTA DE PRODUCTOS",
    "taxCategory": "EMPRESA",
    "exempt": false,
    "taxes": [
      {
        "type": "IVA",
        "rate": 19,
        "amount": 25650,
        "base": 135000
      }
    ]
  },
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
      "subtotal": 135000,
      "taxes": [
        {
          "type": "IVA",
          "rate": 19,
          "amount": 25650
        }
      ]
    }
  ],
  "amounts": {
    "subtotal": 135000,
    "tax": 25650,
    "total": 160650,
    "currency": "CLP"
  },
  "references": {
    "order": "O001",
    "payment": "PAY001",
    "parent": null,
    "related": []
  },
  "metadata": {
    "source": "APP",
    "channel": "API",
    "tags": ["FACTURA", "ORDEN"],
    "notes": "Factura generada automáticamente"
  }
}
```

## Notas de Implementación

### Gestión de Documentos

#### Proceso
* Validar datos fiscales
* Generar numeración
* Calcular impuestos
* Emitir documento

#### Seguimiento
* Monitorear estados
* Registrar eventos
* Manejar anulaciones

### Optimización

#### Caché
* Documentos recientes
* Estados por comercio
* Historial por tipo

#### Consultas
* Índices por `documentId` y `orderId`
* Búsqueda por estado
* Filtrado por fechas

## Integración con Otros Sistemas

### APIs

#### Endpoints Principales

```http
GET /api/documents
```

## Flujo de Integración
- **Anterior**: [Promociones](promociones.md)
- **Siguiente**: [Siguiente endpoint] 