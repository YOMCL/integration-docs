---
title: Productos
description: Documentación del endpoint de Productos de la API de YOM
---

# Productos

Los productos representan los artículos disponibles para la venta en la plataforma YOM. Esta entidad maneja toda la información relacionada con los productos, incluyendo sus características, precios base, restricciones de venta y relaciones con otros elementos del sistema.

## Estructura de Datos

```json
{
  // Identificadores
  "productId": "string",      // Identificador único del producto (not null)
  "name": "string",          // Nombre del producto (not null)
  "description": "string",   // Descripción detallada
  "brand": "string",         // Marca del producto
  "category": "string",      // Categoría principal
  "subcategory": "string",   // Subcategoría

  // Información de Precio
  "basePrice": "number",     // Precio base del producto
  "currency": "string",      // Moneda del precio (CLP por defecto)
  "unit": "string",         // Unidad de medida (KG, UN, CAJA, etc.)

  // Empaque
  "packaging": {
    "weight": "number",      // Peso del producto
    "weightUnit": "string",  // Unidad de peso (KG, G)
    "dimensions": {          // Dimensiones del producto
      "length": "number",    // Largo
      "width": "number",     // Ancho
      "height": "number",    // Alto
      "unit": "string"       // Unidad de medida (CM, M)
    },
    "unitsPerCase": "number", // Unidades por caja
    "casesPerPallet": "number" // Cajas por pallet
  },

  // Multimedia
  "images": [{
    "url": "string",         // URL de la imagen
    "type": "string",        // Tipo de imagen (PRINCIPAL, SECUNDARIA)
    "alt": "string"          // Texto alternativo
  }],

  // Atributos
  "attributes": {
    "flavor": "string",      // Sabor (si aplica)
    "color": "string",       // Color
    "material": "string",    // Material
    "allergens": ["string"], // Alérgenos
    "nutritionalInfo": {     // Información nutricional
      "calories": "number",
      "protein": "number",
      "carbohydrates": "number",
      "fat": "number"
    }
  },

  // Restricciones
  "constraints": {
    "minUnit": "number",     // Unidad mínima de compra
    "stepSize": "number",    // Incremento de unidades
    "maxUnit": "number",     // Unidad máxima de compra
    "restrictions": ["string"] // Restricciones adicionales
  },

  // Metadatos
  "metadata": {
    "distributionCenter": "string", // Centro de distribución
    "segment": "string",            // Segmento objetivo
    "tags": ["string"]              // Etiquetas para búsqueda
  },

  // Estado
  "status": "string",        // Estado del producto (ACTIVO, INACTIVO, DESCONTINUADO)

  // Marcas temporales
  "createdAt": "timestamp",   // Fecha de creación (not null)
  "updatedAt": "timestamp"    // Última actualización (not null)
}
```

## Campos Detallados

### Identificadores

| Campo       | Tipo   | Requerido | Descripción                    |
|-------------|--------|-----------|--------------------------------|
| productId   | string | Sí        | Identificador único            |
| name        | string | Sí        | Nombre del producto            |
| description | string | No        | Descripción detallada          |
| brand       | string | No        | Marca del producto             |
| category    | string | Sí        | Categoría principal            |
| subcategory | string | No        | Subcategoría                   |

### Información de Precio

| Campo      | Tipo   | Requerido | Descripción                    |
|------------|--------|-----------|--------------------------------|
| basePrice  | number | Sí        | Precio base del producto       |
| currency   | string | No        | Moneda del precio              |
| unit       | string | Sí        | Unidad de medida               |

### Empaque

| Campo           | Tipo   | Requerido | Descripción                    |
|-----------------|--------|-----------|--------------------------------|
| weight          | number | No        | Peso del producto              |
| weightUnit      | string | No        | Unidad de peso                 |
| dimensions      | object | No        | Dimensiones del producto       |
| unitsPerCase    | number | No        | Unidades por caja              |
| casesPerPallet  | number | No        | Cajas por pallet               |

### Multimedia

| Campo  | Tipo   | Requerido | Descripción                    |
|--------|--------|-----------|--------------------------------|
| url    | string | Sí        | URL de la imagen               |
| type   | string | Sí        | Tipo de imagen                 |
| alt    | string | No        | Texto alternativo              |

### Atributos

| Campo           | Tipo   | Requerido | Descripción                    |
|-----------------|--------|-----------|--------------------------------|
| flavor          | string | No        | Sabor del producto             |
| color           | string | No        | Color del producto             |
| material        | string | No        | Material del producto          |
| allergens       | array  | No        | Alérgenos presentes            |
| nutritionalInfo | object | No        | Información nutricional        |

### Restricciones

| Campo        | Tipo   | Requerido | Descripción                    |
|--------------|--------|-----------|--------------------------------|
| minUnit      | number | No        | Unidad mínima de compra        |
| stepSize     | number | No        | Incremento de unidades         |
| maxUnit      | number | No        | Unidad máxima de compra        |
| restrictions | array  | No        | Restricciones adicionales      |

### Metadatos

| Campo              | Tipo   | Requerido | Descripción                    |
|-------------------|--------|-----------|--------------------------------|
| distributionCenter| string | No        | Centro de distribución         |
| segment           | string | No        | Segmento objetivo              |
| tags              | array  | No        | Etiquetas para búsqueda        |

## Validaciones

### Validaciones Generales

#### Identificadores
* `productId` debe ser único
* `name` no puede estar vacío
* `category` debe existir en el catálogo de categorías
* `subcategory` debe existir en el catálogo de subcategorías si está presente

#### Precios
* `basePrice` debe ser mayor a 0
* `currency` debe ser una moneda válida
* `unit` debe ser una unidad de medida válida

#### Empaque
* `weight` debe ser mayor a 0 si está presente
* `weightUnit` debe ser una unidad de peso válida
* `dimensions` deben ser mayores a 0 si están presentes
* `unitsPerCase` debe ser mayor a 0 si está presente
* `casesPerPallet` debe ser mayor a 0 si está presente

### Validaciones de Negocio

#### Gestión de Productos
* Un producto solo puede estar en un centro de distribución
* Las imágenes deben cumplir con los requisitos de resolución
* Los atributos deben ser consistentes con la categoría

#### Restricciones de Venta
* `minUnit` debe ser menor o igual a `maxUnit`
* `stepSize` debe ser un divisor de `maxUnit - minUnit`
* Las restricciones deben ser válidas según el tipo de producto

## Ejemplos

### Producto Activo

```json
{
  "productId": "P001",
  "name": "Aceite de Oliva Extra Virgen",
  "description": "Aceite de oliva extra virgen, prensado en frío",
  "brand": "Olivos del Sur",
  "category": "ACEITES",
  "subcategory": "ACEITE DE OLIVA",
  "basePrice": 15000,
  "currency": "CLP",
  "unit": "BOTELLA",
  "packaging": {
    "weight": 0.5,
    "weightUnit": "KG",
    "dimensions": {
      "length": 8,
      "width": 8,
      "height": 25,
      "unit": "CM"
    },
    "unitsPerCase": 12,
    "casesPerPallet": 60
  },
  "images": [
    {
      "url": "https://cdn.yom.com/products/aceite-oliva.jpg",
      "type": "PRINCIPAL",
      "alt": "Aceite de Oliva Extra Virgen"
    }
  ],
  "attributes": {
    "flavor": "SUAVE",
    "color": "VERDE DORADO",
    "material": "VIDRIO",
    "allergens": [],
    "nutritionalInfo": {
      "calories": 900,
      "protein": 0,
      "carbohydrates": 0,
      "fat": 100
    }
  },
  "constraints": {
    "minUnit": 1,
    "stepSize": 1,
    "maxUnit": 100,
    "restrictions": ["TEMPERATURA_CONTROLADA"]
  },
  "metadata": {
    "distributionCenter": "CD001",
    "segment": "RETAIL",
    "tags": ["ACEITE", "OLIVA", "EXTRA_VIRGEN"]
  },
  "status": "ACTIVO",
  "createdAt": "2024-03-20T15:30:00.000Z",
  "updatedAt": "2024-03-20T16:45:00.000Z"
}
```

## Notas de Implementación

### Gestión de Productos

#### Catálogo
* Mantener consistencia en categorías
* Validar atributos por tipo
* Gestionar versiones de productos

#### Precios
* Actualizar precios según políticas
* Manejar descuentos por volumen
* Controlar precios por segmento

### Optimización

#### Caché
* Catálogo de productos activos
* Información de precios
* Estructura de categorías

#### Consultas
* Índices por `productId` y categoría
* Búsqueda por atributos
* Filtrado por disponibilidad

## Integración con Otros Sistemas

### APIs

#### Endpoints Principales

```http
GET /api/products
```

## Flujo de Integración
- **Anterior**: [Comercios](comercios.md)
- **Siguiente**: [Centro de Distribución](centro-distribucion.md) 