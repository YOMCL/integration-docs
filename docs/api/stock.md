---
title: Stock
description: Documentación del endpoint de Stock de la API de YOM
---

# Stock

El stock representa el inventario disponible de productos en los centros de distribución de la plataforma YOM. Esta entidad maneja la información de disponibilidad, ubicación, movimientos y alertas de inventario.

## Estructura de Datos

```json
{
  // Identificadores
  "stockId": "string",           // Identificador único del registro (not null)
  "productId": "string",         // ID del producto (not null)
  "distributionCenterId": "string", // ID del centro de distribución (not null)
  "status": "string",            // Estado del stock (DISPONIBLE, RESERVADO, AGOTADO)

  // Cantidades
  "quantities": {
    "available": "number",       // Cantidad disponible
    "reserved": "number",        // Cantidad reservada
    "inTransit": "number",       // Cantidad en tránsito
    "damaged": "number",         // Cantidad dañada
    "total": "number"            // Cantidad total
  },

  // Ubicación
  "location": {
    "warehouse": "string",       // Almacén
    "aisle": "string",           // Pasillo
    "rack": "string",            // Estante
    "shelf": "string",           // Repisa
    "position": "string"         // Posición
  },

  // Control
  "control": {
    "minStock": "number",        // Stock mínimo
    "maxStock": "number",        // Stock máximo
    "reorderPoint": "number",    // Punto de reorden
    "reorderQuantity": "number", // Cantidad de reorden
    "shelfLife": "number",       // Vida útil en días
    "expirationDate": "date"     // Fecha de expiración
  },

  // Movimientos
  "movements": [{
    "type": "string",            // Tipo de movimiento
    "quantity": "number",        // Cantidad
    "reference": "string",       // Referencia (orden, transferencia, etc.)
    "timestamp": "timestamp",    // Fecha y hora
    "notes": "string"            // Notas adicionales
  }],

  // Metadatos
  "metadata": {
    "lastCount": "timestamp",    // Último conteo físico
    "nextCount": "timestamp",    // Próximo conteo programado
    "lastAudit": "timestamp",    // Última auditoría
    "tags": ["string"]           // Etiquetas para clasificación
  },

  // Marcas temporales
  "createdAt": "timestamp",      // Fecha de creación (not null)
  "updatedAt": "timestamp"       // Última actualización (not null)
}
```

## Campos Detallados

### Identificadores

| Campo               | Tipo   | Requerido | Descripción                    |
|---------------------|--------|-----------|--------------------------------|
| stockId             | string | Sí        | Identificador único            |
| productId           | string | Sí        | ID del producto                |
| distributionCenterId| string | Sí        | ID del centro de distribución  |
| status              | string | Sí        | Estado del stock               |

### Cantidades

| Campo      | Tipo   | Requerido | Descripción                    |
|------------|--------|-----------|--------------------------------|
| available  | number | Sí        | Cantidad disponible            |
| reserved   | number | Sí        | Cantidad reservada             |
| inTransit  | number | Sí        | Cantidad en tránsito           |
| damaged    | number | Sí        | Cantidad dañada                |
| total      | number | Sí        | Cantidad total                 |

### Ubicación

| Campo     | Tipo   | Requerido | Descripción                    |
|-----------|--------|-----------|--------------------------------|
| warehouse | string | Sí        | Almacén                        |
| aisle     | string | Sí        | Pasillo                        |
| rack      | string | Sí        | Estante                        |
| shelf     | string | Sí        | Repisa                         |
| position  | string | Sí        | Posición                       |

### Control

| Campo           | Tipo   | Requerido | Descripción                    |
|-----------------|--------|-----------|--------------------------------|
| minStock        | number | Sí        | Stock mínimo                   |
| maxStock        | number | Sí        | Stock máximo                   |
| reorderPoint    | number | Sí        | Punto de reorden               |
| reorderQuantity | number | Sí        | Cantidad de reorden            |
| shelfLife       | number | No        | Vida útil en días              |
| expirationDate  | date   | No        | Fecha de expiración            |

### Movimientos

| Campo      | Tipo      | Requerido | Descripción                    |
|------------|-----------|-----------|--------------------------------|
| type       | string    | Sí        | Tipo de movimiento             |
| quantity   | number    | Sí        | Cantidad                       |
| reference  | string    | Sí        | Referencia                     |
| timestamp  | timestamp | Sí        | Fecha y hora                   |
| notes      | string    | No        | Notas adicionales              |

### Metadatos

| Campo      | Tipo      | Requerido | Descripción                    |
|------------|-----------|-----------|--------------------------------|
| lastCount  | timestamp | No        | Último conteo físico           |
| nextCount  | timestamp | No        | Próximo conteo programado      |
| lastAudit  | timestamp | No        | Última auditoría              |
| tags       | array     | No        | Etiquetas para clasificación   |

## Validaciones

### Validaciones Generales

#### Identificadores
* `stockId` debe ser único
* `productId` debe existir
* `distributionCenterId` debe existir
* `status` debe ser uno de: DISPONIBLE, RESERVADO, AGOTADO

#### Cantidades
* Todas las cantidades deben ser mayores o iguales a 0
* `total` debe ser igual a la suma de todas las cantidades
* `available` debe ser menor o igual a `total`

#### Ubicación
* Todos los campos de ubicación son requeridos
* La ubicación debe ser válida en el centro de distribución

### Validaciones de Negocio

#### Control
* `minStock` debe ser menor que `maxStock`
* `reorderPoint` debe estar entre `minStock` y `maxStock`
* `reorderQuantity` debe ser mayor a 0

#### Movimientos
* Los movimientos deben mantener el balance del stock
* Las cantidades negativas no están permitidas
* Los tipos de movimiento deben ser válidos

## Ejemplos

### Stock Disponible

```json
{
  "stockId": "S001",
  "productId": "P001",
  "distributionCenterId": "CD001",
  "status": "DISPONIBLE",
  "quantities": {
    "available": 1000,
    "reserved": 200,
    "inTransit": 500,
    "damaged": 0,
    "total": 1700
  },
  "location": {
    "warehouse": "WH01",
    "aisle": "A01",
    "rack": "R01",
    "shelf": "S01",
    "position": "P01"
  },
  "control": {
    "minStock": 500,
    "maxStock": 2000,
    "reorderPoint": 800,
    "reorderQuantity": 1000,
    "shelfLife": 365,
    "expirationDate": "2025-03-20"
  },
  "movements": [
    {
      "type": "RECIBO",
      "quantity": 1000,
      "reference": "PO001",
      "timestamp": "2024-03-20T15:30:00.000Z",
      "notes": "Recepcion inicial"
    },
    {
      "type": "RESERVA",
      "quantity": 200,
      "reference": "O001",
      "timestamp": "2024-03-20T16:00:00.000Z",
      "notes": "Reserva para orden"
    }
  ],
  "metadata": {
    "lastCount": "2024-03-19T10:00:00.000Z",
    "nextCount": "2024-04-19T10:00:00.000Z",
    "lastAudit": "2024-03-01T09:00:00.000Z",
    "tags": ["ALIMENTOS", "NO_PERECIBLE"]
  },
  "createdAt": "2024-03-20T15:30:00.000Z",
  "updatedAt": "2024-03-20T16:00:00.000Z"
}
```

## Notas de Implementación

### Gestión de Stock

#### Control de Inventario
* Monitorear niveles de stock
* Gestionar reservas
* Controlar movimientos

#### Alertas
* Notificar stock bajo
* Alertar sobre expiración
* Reportar discrepancias

### Optimización

#### Caché
* Niveles de stock actuales
* Ubicaciones de productos
* Historial de movimientos

#### Consultas
* Índices por `productId` y centro
* Búsqueda por ubicación
* Filtrado por estado

## Integración con Otros Sistemas

### APIs

#### Endpoints Principales

```http
GET /api/stock
```

## Flujo de Integración
- **Anterior**: [Centro de Distribución](centro-distribucion.md)
- **Siguiente**: [Sobrescrituras](sobrescrituras.md) 