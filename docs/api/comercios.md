---
title: Comercios
description: Documentación del endpoint de Comercios de la API de YOM
---

# Comercios

Los comercios son las empresas que utilizan la plataforma YOM para realizar compras B2B. Esta entidad maneja la información comercial, ubicación, contactos y relaciones con otros elementos del sistema.

## Estructura de Datos

```json
{
  // Identificadores
  "commerceId": "string",     // Identificador único del comercio (not null)
  "name": "string",          // Nombre del comercio (not null)
  "type": "string",          // Tipo de comercio (not null)
  "taxId": "string",         // RUT o identificación tributaria
  "status": "string",        // Estado del comercio (ACTIVO, INACTIVO, BLOQUEADO)

  // Información de Contacto
  "contact": {
    "name": "string",        // Nombre del contacto principal
    "email": "string",       // Correo electrónico
    "phone": "string",       // Teléfono de contacto
    "position": "string"     // Cargo o posición
  },

  // Direcciones
  "addresses": [{
    "type": "string",        // Tipo de dirección (FACTURACIÓN, ENVÍO)
    "street": "string",      // Calle y número
    "city": "string",        // Ciudad
    "region": "string",      // Región o estado
    "country": "string",     // País
    "postalCode": "string",  // Código postal
    "coordinates": {         // Coordenadas geográficas
      "latitude": "number",
      "longitude": "number"
    }
  }],

  // Información de Pago
  "paymentInfo": {
    "creditLimit": "number",     // Límite de crédito
    "paymentTerms": "number",    // Días de pago
    "bankInfo": {                // Información bancaria
      "bankName": "string",      // Nombre del banco
      "accountType": "string",   // Tipo de cuenta
      "accountNumber": "string", // Número de cuenta
      "accountHolder": "string"  // Titular de la cuenta
    }
  },

  // Metadatos
  "metadata": {
    "segment": "string",         // Segmento del comercio
    "distributionCenter": "string", // Centro de distribución asignado
    "sellerId": "string",        // ID del vendedor asignado
    "tags": ["string"]           // Etiquetas para clasificación
  },

  // Marcas temporales
  "createdAt": "timestamp",   // Fecha de creación (not null)
  "updatedAt": "timestamp"    // Última actualización (not null)
}
```

## Campos Detallados

### Identificadores

| Campo      | Tipo   | Requerido | Descripción                    |
|------------|--------|-----------|--------------------------------|
| commerceId | string | Sí        | Identificador único            |
| name       | string | Sí        | Nombre del comercio            |
| type       | string | Sí        | Tipo de comercio               |
| taxId      | string | No        | RUT o identificación tributaria|
| status     | string | Sí        | Estado del comercio            |

### Contacto

| Campo      | Tipo   | Requerido | Descripción                    |
|------------|--------|-----------|--------------------------------|
| name       | string | No        | Nombre del contacto principal  |
| email      | string | No        | Correo electrónico            |
| phone      | string | No        | Teléfono de contacto          |
| position   | string | No        | Cargo o posición              |

### Direcciones

| Campo        | Tipo   | Requerido | Descripción                    |
|--------------|--------|-----------|--------------------------------|
| type         | string | Sí        | Tipo de dirección              |
| street       | string | Sí        | Calle y número                 |
| city         | string | Sí        | Ciudad                         |
| region       | string | Sí        | Región o estado                |
| country      | string | Sí        | País                           |
| postalCode   | string | No        | Código postal                  |
| coordinates  | object | No        | Coordenadas geográficas        |

### Información de Pago

| Campo           | Tipo   | Requerido | Descripción                    |
|-----------------|--------|-----------|--------------------------------|
| creditLimit     | number | No        | Límite de crédito              |
| paymentTerms    | number | No        | Días de pago                   |
| bankInfo        | object | No        | Información bancaria           |

### Metadatos

| Campo              | Tipo   | Requerido | Descripción                    |
|-------------------|--------|-----------|--------------------------------|
| segment           | string | No        | Segmento del comercio          |
| distributionCenter| string | No        | Centro de distribución         |
| sellerId          | string | No        | ID del vendedor asignado       |
| tags              | array  | No        | Etiquetas para clasificación   |

## Validaciones

### Validaciones Generales

#### Identificadores
* `commerceId` debe ser único
* `name` no puede estar vacío
* `type` debe ser uno de los tipos válidos
* `taxId` debe seguir formato de RUT chileno si está presente
* `status` debe ser uno de: ACTIVO, INACTIVO, BLOQUEADO

#### Contacto
* `email` debe ser válido si está presente
* `phone` debe seguir formato internacional si está presente

#### Direcciones
* Debe existir al menos una dirección de facturación
* Debe existir al menos una dirección de envío
* `coordinates` deben ser válidas (latitud: -90 a 90, longitud: -180 a 180)

#### Información de Pago
* `creditLimit` debe ser mayor a 0 si está presente
* `paymentTerms` debe ser mayor a 0 si está presente

### Validaciones de Negocio

#### Gestión de Comercios
* Un comercio solo puede estar asignado a un vendedor
* Un comercio solo puede estar asignado a un centro de distribución
* Las direcciones deben estar en zonas cubiertas por el centro de distribución

#### Crédito y Pagos
* El límite de crédito no puede exceder el máximo permitido por segmento
* Los términos de pago deben estar dentro de los rangos permitidos
* La información bancaria debe ser válida para transferencias

## Ejemplos

### Comercio Activo

```json
{
  "commerceId": "C001",
  "name": "Supermercado El Buen Sabor",
  "type": "SUPERMERCADO",
  "taxId": "76.555.555-5",
  "status": "ACTIVO",
  "contact": {
    "name": "Juan Pérez",
    "email": "juan.perez@buensabor.cl",
    "phone": "+56987654321",
    "position": "Gerente de Compras"
  },
  "addresses": [
    {
      "type": "FACTURACIÓN",
      "street": "Av. Principal 123",
      "city": "Santiago",
      "region": "Región Metropolitana",
      "country": "Chile",
      "postalCode": "7500000",
      "coordinates": {
        "latitude": -33.4569,
        "longitude": -70.6483
      }
    },
    {
      "type": "ENVÍO",
      "street": "Av. Principal 123",
      "city": "Santiago",
      "region": "Región Metropolitana",
      "country": "Chile",
      "postalCode": "7500000",
      "coordinates": {
        "latitude": -33.4569,
        "longitude": -70.6483
      }
    }
  ],
  "paymentInfo": {
    "creditLimit": 5000000,
    "paymentTerms": 30,
    "bankInfo": {
      "bankName": "Banco Estado",
      "accountType": "CORRIENTE",
      "accountNumber": "123456789",
      "accountHolder": "Supermercado El Buen Sabor"
    }
  },
  "metadata": {
    "segment": "RETAIL",
    "distributionCenter": "CD001",
    "sellerId": "V001",
    "tags": ["SUPERMERCADO", "RETAIL", "SANTIAGO"]
  },
  "createdAt": "2024-03-20T15:30:00.000Z",
  "updatedAt": "2024-03-20T16:45:00.000Z"
}
```

## Notas de Implementación

### Gestión de Comercios

#### Asignación de Recursos
* Validar disponibilidad del vendedor
* Verificar cobertura del centro de distribución
* Actualizar métricas de segmento

#### Gestión de Crédito
* Calcular límites según historial
* Monitorear pagos pendientes
* Actualizar términos según comportamiento

### Optimización

#### Caché
* Datos de comercios activos
* Información de contacto
* Estructura de segmentos

#### Consultas
* Índices por `commerceId` y `taxId`
* Agregación por segmento
* Filtrado por estado y tipo

## Integración con Otros Sistemas

### APIs

#### Endpoints Principales

```http
GET /api/commerces
```

## Flujo de Integración
- **Anterior**: [Vendedores](../vendedores)
- **Siguiente**: [Productos](../productos) 