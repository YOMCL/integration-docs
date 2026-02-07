---
title: Supervisores
description: Documentación del endpoint de Supervisores de la API de YOM
---

# Supervisores

Los supervisores son responsables de la gestión y supervisión de los vendedores en YOM. Esta entidad maneja la estructura jerárquica de ventas y el seguimiento de objetivos.

## Estructura de Datos

```json
{
  // Identificadores
  "supervisorId": "string",     // Identificador único del supervisor (not null)
  "name": "string",            // Nombre del supervisor (not null)
  "email": "string",           // Correo electrónico del supervisor
  "phone": "string"            // Teléfono del supervisor
}
```

## Campos Detallados

### Identificadores

| Campo         | Tipo   | Requerido | Descripción                    |
|--------------|--------|-----------|--------------------------------|
| supervisorId | string | Sí        | Identificador único            |
| name         | string | Sí        | Nombre del supervisor          |
| email        | string | No        | Correo electrónico            |
| phone        | string | No        | Teléfono de contacto          |

## Validaciones

### Validaciones Generales

#### Identificadores
* `supervisorId` debe ser único
* `name` no puede estar vacío
* `email` debe ser válido si está presente
* `phone` debe seguir formato internacional si está presente

## Ejemplos

### Supervisor Activo

```json
{
  "supervisorId": "S001",
  "name": "Ana López",
  "email": "ana.lopez@example.com",
  "phone": "+5656987654321"
}
```

## Integración con Otros Sistemas

### APIs

#### Endpoints Principales

```http
GET /api/supervisor
```

## Flujo de Integración
- **Anterior**: [Vendedores](vendedores.md)
- **Siguiente**: [Asignación Vendedores](asignacion-vendedores.md) 