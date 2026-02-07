---
title: Vendedores
description: Documentación del endpoint de Vendedores de la API de YOM
---

# Vendedores

Los vendedores son los usuarios que gestionan las relaciones comerciales con los comercios en la plataforma YOM. Esta entidad maneja la información de contacto, zonas de trabajo y métricas de desempeño.

## Estructura de Datos

```json
{
  // Identificadores
  "sellerId": "string",        // Identificador único del vendedor (not null)
  "supervisorId": "string",    // ID del supervisor asignado (not null)
  "name": "string",           // Nombre del vendedor (not null)
  "email": "string",          // Correo electrónico del vendedor
  "phone": "string",          // Teléfono de contacto
  "status": "string",         // Estado del vendedor (ACTIVO, INACTIVO, VACACIONES)

  // Información de Trabajo
  "zone": {
    "name": "string",         // Nombre de la zona (not null)
    "region": "string",       // Región o estado (not null)
    "cities": ["string"],     // Ciudades que cubre (not null)
    "coordinates": [{         // Polígono que define la zona
      "latitude": "number",
      "longitude": "number"
    }]
  },

  // Métricas
  "metrics": {
    "monthlyGoal": "number",      // Meta de ventas mensual
    "currentProgress": "number",  // Progreso actual
    "visitGoal": "number",        // Meta de visitas mensual
    "visitProgress": "number",    // Visitas realizadas
    "lastMonthPerformance": "number" // Desempeño del mes anterior
  },

  // Horario
  "schedule": {
    "workDays": ["string"],    // Días laborales
    "startTime": "string",     // Hora de inicio
    "endTime": "string",       // Hora de término
    "timezone": "string",      // Zona horaria
    "exceptions": [{           // Excepciones al horario
      "type": "string",       // Tipo de excepción
      "startDate": "timestamp", // Fecha de inicio
      "endDate": "timestamp",   // Fecha de término
      "description": "string"   // Descripción de la excepción
    }]
  },

  // Metadatos
  "metadata": {
    "yearsOfExperience": "number", // Años de experiencia
    "specialties": ["string"]      // Especialidades
  },

  // Marcas temporales
  "createdAt": "timestamp",   // Fecha de creación (not null)
  "updatedAt": "timestamp"    // Última actualización (not null)
}
```

## Campos Detallados

### Identificadores

| Campo         | Tipo   | Requerido | Descripción                    |
|--------------|--------|-----------|--------------------------------|
| sellerId     | string | Sí        | Identificador único            |
| supervisorId | string | Sí        | ID del supervisor asignado     |
| name         | string | Sí        | Nombre del vendedor            |
| email        | string | No        | Correo electrónico            |
| phone        | string | No        | Teléfono de contacto          |
| status       | string | Sí        | Estado del vendedor           |

### Zona

| Campo         | Tipo   | Requerido | Descripción                    |
|--------------|--------|-----------|--------------------------------|
| name         | string | Sí        | Nombre de la zona              |
| region       | string | Sí        | Región o estado                |
| cities       | array  | Sí        | Ciudades que cubre             |
| coordinates  | array  | No        | Polígono que define la zona    |

### Métricas

| Campo                 | Tipo   | Requerido | Descripción                    |
|----------------------|--------|-----------|--------------------------------|
| monthlyGoal          | number | No        | Meta de ventas mensual         |
| currentProgress      | number | No        | Progreso actual                |
| visitGoal            | number | No        | Meta de visitas mensual        |
| visitProgress        | number | No        | Visitas realizadas             |
| lastMonthPerformance | number | No        | Desempeño del mes anterior     |

### Horario

| Campo         | Tipo   | Requerido | Descripción                    |
|--------------|--------|-----------|--------------------------------|
| workDays     | array  | No        | Días laborales                 |
| startTime    | string | No        | Hora de inicio                 |
| endTime      | string | No        | Hora de término                |
| timezone     | string | No        | Zona horaria                   |
| exceptions   | array  | No        | Excepciones al horario         |

### Metadatos

| Campo              | Tipo   | Requerido | Descripción                    |
|-------------------|--------|-----------|--------------------------------|
| yearsOfExperience | number | No        | Años de experiencia            |
| specialties       | array  | No        | Especialidades                 |

## Validaciones

### Validaciones Generales

#### Identificadores
* `sellerId` debe ser único
* `supervisorId` debe existir en el sistema
* `name` no puede estar vacío
* `email` debe ser válido si está presente
* `phone` debe seguir formato internacional si está presente
* `status` debe ser uno de: ACTIVO, INACTIVO, VACACIONES

#### Zona
* `name` no puede estar vacío
* `region` no puede estar vacío
* `cities` debe contener al menos una ciudad
* `coordinates` deben ser válidas (latitud: -90 a 90, longitud: -180 a 180)

#### Métricas
* Todos los valores numéricos deben ser mayores o iguales a 0
* `lastMonthPerformance` debe estar entre 0 y 100

#### Horario
* `workDays` debe contener días válidos
* `startTime` y `endTime` deben seguir formato 24h
* `timezone` debe ser una zona horaria válida
* Las excepciones no pueden solaparse

### Validaciones de Negocio

#### Gestión de Equipo
* Un vendedor solo puede estar asignado a un supervisor
* Las zonas no pueden solaparse entre vendedores
* Un vendedor no puede tener más de 5 especialidades

#### Métricas
* Las metas deben ser realistas según el historial
* El progreso no puede superar las metas
* El desempeño se calcula sobre los últimos 30 días

## Ejemplos

### Vendedor Activo

```json
{
  "sellerId": "V001",
  "supervisorId": "S001",
  "name": "María González",
  "email": "maria.gonzalez@yom.com",
  "phone": "+56912345678",
  "status": "ACTIVO",
  "zone": {
    "name": "Zona Norte Santiago",
    "region": "Región Metropolitana",
    "cities": ["Santiago", "Quilicura"],
    "coordinates": [
      {
        "latitude": -33.4569,
        "longitude": -70.6483
      }
    ]
  },
  "metrics": {
    "monthlyGoal": 10000000,
    "currentProgress": 7500000,
    "visitGoal": 100,
    "visitProgress": 75,
    "lastMonthPerformance": 95.5
  },
  "schedule": {
    "workDays": ["LUNES", "MARTES", "MIERCOLES", "JUEVES", "VIERNES"],
    "startTime": "09:00",
    "endTime": "18:00",
    "timezone": "America/Santiago",
    "exceptions": [
      {
        "type": "VACACIONES",
        "startDate": "2024-07-01T00:00:00.000Z",
        "endDate": "2024-07-15T23:59:59.999Z",
        "description": "Vacaciones de invierno"
      }
    ]
  },
  "metadata": {
    "yearsOfExperience": 5,
    "specialties": ["ABARROTES", "BEBIDAS"]
  },
  "createdAt": "2024-03-20T15:30:00.000Z",
  "updatedAt": "2024-03-20T16:45:00.000Z"
}
```

## Notas de Implementación

### Gestión de Equipo

#### Asignación de Vendedores
* Validar disponibilidad del supervisor
* Verificar zonas geográficas
* Actualizar métricas automáticamente

#### Seguimiento de Metas
* Calcular proyecciones diarias
* Actualizar métricas en tiempo real
* Generar alertas de bajo rendimiento

### Optimización

#### Caché
* Datos de vendedores activos
* Métricas recientes
* Estructura de equipos

#### Consultas
* Índices por `sellerId` y `email`
* Agregación de métricas
* Filtrado por estado y zona

## Integración con Otros Sistemas

### APIs

#### Endpoints Principales

```http
GET /api/sellers
```

## Flujo de Integración
- **Anterior**: [Supervisores](supervisores.md)
- **Siguiente**: [Comercios](comercios.md) 