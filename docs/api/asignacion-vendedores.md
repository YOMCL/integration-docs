---
title: Asignación Vendedores
description: Documentación del endpoint de Asignación Vendedores de la API de YOM
---

# Asignación Vendedores

## Descripción General
Una vez creados los Comercios y Vendedores, es posible asociarlos. La entidad Asignación Vendedores facilita la asignación de Vendedores a Comercios específicos dentro del sistema de gestión de YOM. Esto permite una organización efectiva del equipo de ventas y una mejor atención a los clientes comerciales.

## Endpoint
```http
GET /api/seller-assignment
```

## Campos del Objeto SellerAssignment

| Campo | Tipo | Carácter | Descripción | Ejemplos |
|-------|------|----------|-------------|-----------|
| sellerId | Texto | 🟢 Requerido | Identificador único del Vendedor | "VND001" |
| commerceId | Texto | 🟢 Requerido | Identificador único del Comercio | "USR001" |

## Formato de Respuesta

```json
{
    "sellerId": "VND001",
    "commerceId": "USR001"
}
```

## Flujo de Integración
- **Anterior**: [Supervisores](supervisores.md)
- **Siguiente**: [Segmentos](segmentos.md) 