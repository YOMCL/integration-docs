---
title: Pagos
description: Documentación del endpoint de Pagos de la API de YOM
---

# Pagos

Los pagos representan las transacciones financieras asociadas a las órdenes en la plataforma YOM. Esta entidad maneja toda la información relacionada con los pagos, incluyendo métodos, montos, estados y referencias.

## Estructura de Datos

```json
{
  // Identificadores
  "paymentId": "string",           // Identificador único del pago (not null)
  "orderId": "string",             // ID de la orden asociada (not null)
  "commerceId": "string",          // ID del comercio (not null)
  "status": "string",              // Estado del pago (PENDIENTE, APROBADO, RECHAZADO, REEMBOLSADO)
  "type": "string",                // Tipo de pago (EFECTIVO, TRANSFERENCIA, TARJETA, CHEQUE)

  // Fechas
  "createdAt": "timestamp",        // Fecha de creación (not null)
  "updatedAt": "timestamp",        // Última actualización (not null)
  "approvedAt": "timestamp",       // Fecha de aprobación
  "rejectedAt": "timestamp",       // Fecha de rechazo
  "refundedAt": "timestamp",       // Fecha de reembolso

  // Montos
  "amounts": {
    "total": "number",             // Monto total del pago
    "currency": "string",          // Moneda del pago
    "exchangeRate": "number",      // Tipo de cambio aplicado
    "fees": [{                     // Comisiones aplicadas
      "type": "string",            // Tipo de comisión
      "amount": "number",          // Monto de la comisión
      "description": "string"      // Descripción de la comisión
    }]
  },

  // Método de Pago
  "paymentMethod": {
    "type": "string",              // Tipo de método (EFECTIVO, TRANSFERENCIA, TARJETA, CHEQUE)
    "details": {                   // Detalles específicos del método
      "accountNumber": "string",   // Número de cuenta (para transferencias)
      "bank": "string",            // Banco (para transferencias)
      "cardLastDigits": "string",  // Últimos dígitos (para tarjetas)
      "checkNumber": "string"      // Número de cheque
    },
    "reference": "string"          // Referencia del pago
  },

  // Notas
  "notes": {
    "internal": "string",          // Notas internas
    "customer": "string",          // Notas para el cliente
    "rejection": "string"          // Motivo de rechazo
  },

  // Metadatos
  "metadata": {
    "source": "string",            // Origen del pago
    "channel": "string",           // Canal de pago
    "tags": ["string"],            // Etiquetas para clasificación
    "references": {                // Referencias externas
      "transaction": "string",     // ID de transacción
      "receipt": "string"          // Número de recibo
    }
  }
}
```

## Campos Detallados

### Identificadores

| Campo      | Tipo   | Requerido | Descripción                    |
|------------|--------|-----------|--------------------------------|
| paymentId  | string | Sí        | Identificador único            |
| orderId    | string | Sí        | ID de la orden                 |
| commerceId | string | Sí        | ID del comercio                |
| status     | string | Sí        | Estado del pago                |
| type       | string | Sí        | Tipo de pago                   |

### Fechas

| Campo       | Tipo      | Requerido | Descripción                    |
|-------------|-----------|-----------|--------------------------------|
| createdAt   | timestamp | Sí        | Fecha de creación              |
| updatedAt   | timestamp | Sí        | Última actualización           |
| approvedAt  | timestamp | No        | Fecha de aprobación            |
| rejectedAt  | timestamp | No        | Fecha de rechazo               |
| refundedAt  | timestamp | No        | Fecha de reembolso             |

### Montos

| Campo        | Tipo   | Requerido | Descripción                    |
|--------------|--------|-----------|--------------------------------|
| total        | number | Sí        | Monto total                    |
| currency     | string | Sí        | Moneda                         |
| exchangeRate | number | No        | Tipo de cambio                 |
| fees         | array  | No        | Comisiones aplicadas           |

### Método de Pago

| Campo           | Tipo   | Requerido | Descripción                    |
|-----------------|--------|-----------|--------------------------------|
| type            | string | Sí        | Tipo de método                 |
| accountNumber   | string | No        | Número de cuenta               |
| bank            | string | No        | Banco                          |
| cardLastDigits  | string | No        | Últimos dígitos                |
| checkNumber     | string | No        | Número de cheque               |
| reference       | string | Sí        | Referencia del pago            |

### Notas

| Campo      | Tipo   | Requerido | Descripción                    |
|------------|--------|-----------|--------------------------------|
| internal   | string | No        | Notas internas                 |
| customer   | string | No        | Notas para el cliente          |
| rejection  | string | No        | Motivo de rechazo              |

### Metadatos

| Campo      | Tipo   | Requerido | Descripción                    |
|------------|--------|-----------|--------------------------------|
| source     | string | No        | Origen del pago                |
| channel    | string | No        | Canal de pago                  |
| tags       | array  | No        | Etiquetas para clasificación   |
| references | object | No        | Referencias externas           |

## Validaciones

### Validaciones Generales

#### Identificadores
* `paymentId` debe ser único
* `orderId` debe existir
* `commerceId` debe existir
* `status` debe ser uno de: PENDIENTE, APROBADO, RECHAZADO, REEMBOLSADO
* `type` debe ser uno de: EFECTIVO, TRANSFERENCIA, TARJETA, CHEQUE

#### Montos
* El monto total debe ser mayor a 0
* La moneda debe ser válida
* El tipo de cambio debe ser mayor a 0 si se especifica

### Validaciones de Negocio

#### Método de Pago
* Los detalles deben corresponder al tipo de pago
* La referencia debe ser única
* Los datos bancarios deben ser válidos

#### Estados
* Solo se puede aprobar un pago pendiente
* Solo se puede reembolsar un pago aprobado
* El rechazo debe incluir un motivo

## Ejemplos

### Pago con Transferencia

```json
{
  "paymentId": "PAY001",
  "orderId": "O001",
  "commerceId": "C001",
  "status": "APROBADO",
  "type": "TRANSFERENCIA",
  "createdAt": "2024-03-20T15:30:00.000Z",
  "updatedAt": "2024-03-20T15:35:00.000Z",
  "approvedAt": "2024-03-20T15:35:00.000Z",
  "amounts": {
    "total": 165650,
    "currency": "CLP",
    "exchangeRate": 1,
    "fees": [
      {
        "type": "COMISION",
        "amount": 1656,
        "description": "Comisión por transferencia"
      }
    ]
  },
  "paymentMethod": {
    "type": "TRANSFERENCIA",
    "details": {
      "accountNumber": "123456789",
      "bank": "Banco Estado"
    },
    "reference": "TRX123456"
  },
  "notes": {
    "internal": "Pago verificado",
    "customer": "Gracias por su pago",
    "rejection": null
  },
  "metadata": {
    "source": "APP",
    "channel": "BANCO",
    "tags": ["TRANSFERENCIA", "ORDEN"],
    "references": {
      "transaction": "TRX123456",
      "receipt": "REC001"
    }
  }
}
```

## Notas de Implementación

### Gestión de Pagos

#### Proceso
* Validar método
* Verificar montos
* Procesar pago
* Actualizar estado

#### Seguimiento
* Monitorear estados
* Registrar eventos
* Manejar reembolsos

### Optimización

#### Caché
* Pagos recientes
* Estados por orden
* Historial por comercio

#### Consultas
* Índices por `paymentId` y `orderId`
* Búsqueda por estado
* Filtrado por fechas

## Integración con Otros Sistemas

### APIs

#### Endpoints Principales

```http
GET /api/payments
```

## Flujo de Integración
- **Anterior**: [Órdenes](ordenes.md)
- **Siguiente**: [Documentos Tributarios](documentos-tributarios.md) 