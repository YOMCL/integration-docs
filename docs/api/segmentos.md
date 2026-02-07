---
title: Segmentos
description: Documentación del endpoint de Segmentos de la API de YOM
---

# Segmentos

## Descripción General
Un Segmento es la definición de prioridad para cada Comercio. Los Segmentos permiten categorizar Comercios y definir prioridades para la aplicación de precios y otros beneficios asociados. La entidad Segmentos contiene información clave sobre cada Segmento, incluyendo su nombre, identificador externo del Comercio y prioridad.

## Endpoint
```http
GET /api/segment
```

## Campos del Objeto Segment

| Campo | Tipo | Carácter | Descripción | Ejemplos |
|-------|------|----------|-------------|-----------|
| segmentId | Texto | 🟢 Requerido | Identificador único del Segmento | "SEG001" |
| name | Texto | 🟢 Requerido | Nombre del Segmento | "Segmento VIP" |
| commerceId | Texto | 🟢 Requerido | Identificador externo del Comercio. Debe coincidir con el campo userId en la carga de Comercios | "EXT001" |
| priority | Número | 🟢 Requerido | Prioridad del segmento, se utiliza para definir la prioridad de todos los precios asociados. *Si un Comercio tiene más de un Segmento, se impondrá el que tiene el menor número de prioridad (1 > 2). *Si los Segmentos están vinculados a distintos productos, ambos se aplicarán para el producto que corresponda. | 1 |

## Formato de Respuesta

```json
{
    "segmentId": "SEG001",
    "name": "Segmento VIP",
    "commerceId": "EXT001",
    "priority": 1
}
```

## Flujo de Integración
- **Anterior**: [Asignación Vendedores](../asignacion-vendedores)
- **Siguiente**: [Centro de Distribución](../centro-distribucion) 