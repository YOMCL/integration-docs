---
title: Centro de Distribución
description: Documentación del endpoint de Centro de Distribución de la API de YOM
---

# Centro de Distribución

Los centros de distribución son las instalaciones donde se almacenan y distribuyen los productos de la plataforma YOM. Esta entidad maneja la información de ubicación, capacidad, operaciones y relaciones con otros elementos del sistema.

## Estructura de Datos

```json
{
  // Identificadores
  "distributionCenterId": "string", // Identificador único del centro (not null)
  "name": "string",                // Nombre del centro (not null)
  "code": "string",                // Código interno
  "type": "string",                // Tipo de centro (PRINCIPAL, SECUNDARIO)
  "status": "string",              // Estado del centro (ACTIVO, INACTIVO, MANTENIMIENTO)

  // Ubicación
  "location": {
    "address": {
      "street": "string",          // Calle y número
      "city": "string",            // Ciudad
      "region": "string",          // Región o estado
      "country": "string",         // País
      "postalCode": "string"       // Código postal
    },
    "coordinates": {
      "latitude": "number",        // Latitud
      "longitude": "number"        // Longitud
    },
    "timezone": "string"           // Zona horaria
  },

  // Capacidad
  "capacity": {
    "totalArea": "number",         // Área total en m²
    "storageArea": "number",       // Área de almacenamiento en m²
    "loadingDocks": "number",      // Número de muelles de carga
    "parkingSpaces": "number",     // Espacios de estacionamiento
    "maxPallets": "number"         // Capacidad máxima de pallets
  },

  // Operaciones
  "operations": {
    "workingHours": {
      "monday": { "open": "string", "close": "string" },
      "tuesday": { "open": "string", "close": "string" },
      "wednesday": { "open": "string", "close": "string" },
      "thursday": { "open": "string", "close": "string" },
      "friday": { "open": "string", "close": "string" },
      "saturday": { "open": "string", "close": "string" },
      "sunday": { "open": "string", "close": "string" }
    },
    "holidays": ["string"],        // Fechas de días festivos
    "contact": {
      "name": "string",            // Nombre del contacto
      "email": "string",           // Correo electrónico
      "phone": "string"            // Teléfono
    }
  },

  // Zonas de Cobertura
  "coverage": {
    "regions": ["string"],         // Regiones cubiertas
    "cities": ["string"],          // Ciudades cubiertas
    "radius": "number",            // Radio de cobertura en km
    "deliveryTime": "number"       // Tiempo de entrega en horas
  },

  // Metadatos
  "metadata": {
    "manager": "string",           // ID del gerente
    "staff": "number",             // Número de empleados
    "equipment": ["string"],       // Equipamiento disponible
    "certifications": ["string"]   // Certificaciones
  },

  // Marcas temporales
  "createdAt": "timestamp",        // Fecha de creación (not null)
  "updatedAt": "timestamp"         // Última actualización (not null)
}
```

## Campos Detallados

### Identificadores

| Campo               | Tipo   | Requerido | Descripción                    |
|---------------------|--------|-----------|--------------------------------|
| distributionCenterId| string | Sí        | Identificador único            |
| name                | string | Sí        | Nombre del centro              |
| code                | string | No        | Código interno                 |
| type                | string | Sí        | Tipo de centro                 |
| status              | string | Sí        | Estado del centro              |

### Ubicación

| Campo         | Tipo   | Requerido | Descripción                    |
|---------------|--------|-----------|--------------------------------|
| street        | string | Sí        | Calle y número                 |
| city          | string | Sí        | Ciudad                         |
| region        | string | Sí        | Región o estado                |
| country       | string | Sí        | País                           |
| postalCode    | string | No        | Código postal                  |
| latitude      | number | Sí        | Latitud                        |
| longitude     | number | Sí        | Longitud                       |
| timezone      | string | Sí        | Zona horaria                   |

### Capacidad

| Campo          | Tipo   | Requerido | Descripción                    |
|----------------|--------|-----------|--------------------------------|
| totalArea      | number | Sí        | Área total en m²               |
| storageArea    | number | Sí        | Área de almacenamiento en m²   |
| loadingDocks   | number | Sí        | Número de muelles de carga     |
| parkingSpaces  | number | No        | Espacios de estacionamiento    |
| maxPallets     | number | Sí        | Capacidad máxima de pallets    |

### Operaciones

| Campo      | Tipo   | Requerido | Descripción                    |
|------------|--------|-----------|--------------------------------|
| workingHours| object | Sí        | Horario de operación           |
| holidays   | array  | No        | Fechas de días festivos        |
| contact    | object | Sí        | Información de contacto        |

### Zonas de Cobertura

| Campo        | Tipo   | Requerido | Descripción                    |
|--------------|--------|-----------|--------------------------------|
| regions      | array  | Sí        | Regiones cubiertas             |
| cities       | array  | No        | Ciudades cubiertas             |
| radius       | number | Sí        | Radio de cobertura en km       |
| deliveryTime | number | Sí        | Tiempo de entrega en horas     |

### Metadatos

| Campo         | Tipo   | Requerido | Descripción                    |
|---------------|--------|-----------|--------------------------------|
| manager       | string | Sí        | ID del gerente                 |
| staff         | number | No        | Número de empleados            |
| equipment     | array  | No        | Equipamiento disponible        |
| certifications| array  | No        | Certificaciones                |

## Validaciones

### Validaciones Generales

#### Identificadores
* `distributionCenterId` debe ser único
* `name` no puede estar vacío
* `code` debe ser único si está presente
* `type` debe ser uno de: PRINCIPAL, SECUNDARIO
* `status` debe ser uno de: ACTIVO, INACTIVO, MANTENIMIENTO

#### Ubicación
* `coordinates` deben ser válidas (latitud: -90 a 90, longitud: -180 a 180)
* `timezone` debe ser una zona horaria válida

#### Capacidad
* `totalArea` debe ser mayor a 0
* `storageArea` debe ser menor o igual a `totalArea`
* `loadingDocks` debe ser mayor a 0
* `maxPallets` debe ser mayor a 0

### Validaciones de Negocio

#### Operaciones
* Los horarios de operación deben ser consistentes
* Debe haber al menos un contacto disponible
* Los días festivos deben ser fechas válidas

#### Cobertura
* Debe haber al menos una región cubierta
* El radio de cobertura debe ser mayor a 0
* El tiempo de entrega debe ser realista

## Ejemplos

### Centro de Distribución Activo

```json
{
  "distributionCenterId": "CD001",
  "name": "Centro de Distribución Santiago",
  "code": "CDS",
  "type": "PRINCIPAL",
  "status": "ACTIVO",
  "location": {
    "address": {
      "street": "Av. Industrial 1234",
      "city": "Santiago",
      "region": "Región Metropolitana",
      "country": "Chile",
      "postalCode": "8320000"
    },
    "coordinates": {
      "latitude": -33.4569,
      "longitude": -70.6483
    },
    "timezone": "America/Santiago"
  },
  "capacity": {
    "totalArea": 10000,
    "storageArea": 8000,
    "loadingDocks": 12,
    "parkingSpaces": 50,
    "maxPallets": 5000
  },
  "operations": {
    "workingHours": {
      "monday": { "open": "08:00", "close": "18:00" },
      "tuesday": { "open": "08:00", "close": "18:00" },
      "wednesday": { "open": "08:00", "close": "18:00" },
      "thursday": { "open": "08:00", "close": "18:00" },
      "friday": { "open": "08:00", "close": "18:00" },
      "saturday": { "open": "09:00", "close": "14:00" },
      "sunday": { "open": null, "close": null }
    },
    "holidays": ["2024-01-01", "2024-05-01", "2024-09-18", "2024-09-19", "2024-12-25"],
    "contact": {
      "name": "Carlos Rodríguez",
      "email": "carlos.rodriguez@yom.com",
      "phone": "+56987654321"
    }
  },
  "coverage": {
    "regions": ["Región Metropolitana", "Región de Valparaíso", "Región de O'Higgins"],
    "cities": ["Santiago", "Valparaíso", "Viña del Mar", "Rancagua"],
    "radius": 150,
    "deliveryTime": 24
  },
  "metadata": {
    "manager": "M001",
    "staff": 50,
    "equipment": ["MONTACARGAS", "BANDAS_TRANSPORTADORAS", "SISTEMA_WMS"],
    "certifications": ["ISO_9001", "HACCP"]
  },
  "createdAt": "2024-03-20T15:30:00.000Z",
  "updatedAt": "2024-03-20T16:45:00.000Z"
}
```

## Notas de Implementación

### Gestión de Centros

#### Operaciones
* Monitorear capacidad en tiempo real
* Gestionar horarios y excepciones
* Coordinar entregas y recepciones

#### Cobertura
* Actualizar zonas de cobertura
* Optimizar rutas de entrega
* Calcular tiempos de entrega

### Optimización

#### Caché
* Información de ubicación
* Horarios de operación
* Zonas de cobertura

#### Consultas
* Índices por `distributionCenterId` y región
* Búsqueda por capacidad disponible
* Filtrado por tipo y estado

## Integración con Otros Sistemas

### APIs

#### Endpoints Principales

```http
GET /api/distribution-centers
```

## Flujo de Integración
- **Anterior**: [Productos](productos.md)
- **Siguiente**: [Stock](stock.md) 