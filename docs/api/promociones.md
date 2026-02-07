---
title: Promociones
description: Documentación del endpoint de Promociones de la API de YOM
---

# Promociones

Las **Promociones** en **YOM** representan las estrategias sobre el *pricing* que se aplican sobre los **Productos** de un **Segmento** específico con el fin de incentivar las ventas. Este modelo permite definir **descuentos**, **regalos**, y otras reglas promocionales asociadas a **Comercios**, **Segmentos** o grupos de **Productos**.

*¿Qué objetivo tiene una Promoción?*

Es una forma de promover e incentivar el consumo de ciertos **Productos**. También es una forma de premiar a los **Comercios**.

## Duración

Cada **Promoción** tiene un período de validez definido mediante un **rango de fechas**. Esto permite controlar cuándo estará activa la **Promoción** en la plataforma según las estrategias comerciales.

## Alcance

Las promociones pueden dirigirse a diferentes **grupos de Productos** o **Segmentos comerciales**, según las necesidades del negocio. A continuación se explican sus diferentes objetivos.

::: info
**Productos**

*Aplica sobre un **Producto** o conjunto de **Productos** según su identificador único o SKU.*

***Ejemplo** → Descuentos sobre el **Producto** Leche `PROD006` y Detergente `PROD124`*
:::

::: info
**Segmentos**

*Permite dirigir **Promociones** a un **Segmento** definido de **Comercios** que comparten características específicas.*

***Ejemplo** → Descuentos sobre el **Segmento** Panaderías `SEG001` o Mayoristas `SEG100`.*
:::

::: info
**Categorías**

*Aplica sobre los **Productos** que pertenecen a una o más **Categorías**.*

***Ejemplo** → Descuentos sobre la **Categoría** Lácteos `CAT001` o Aseo `CAT102`.*
:::

::: info
**Marcas**

*Aplica sobre los **Productos** de una **marca** en particular.*

***Ejemplo** → Descuentos sobre los **Productos** de marca `Adidas`.*
:::

> **Este alcance también podemos verlo como filtros, donde vamos a tener el filtro por comercio (`Segmentos`) y el filtro por productos (`Productos`, `Categorías` y `Marcas`). Dentro de los filtros por producto se pueden hacer combinaciones para acotar el alcance de la promoción como por ejemplo:**

::: warning
Este alcance aplica para todos los tipos de promociones **exceptuando** `Bundles`. Los `bundles` sólo se agrupan a nivel de `productIds`.
:::

::: tip
Todos los productos de categorías específicas. *Si se quiere una sola categoría, sería un arreglo de un elemento con el `id` de esa categoría*:
:::

::: tip
Todos los productos de una marca específica:
:::

```json
"categoryIds": ["CAT001", "CAT002", "CAT003"]
```

```json
"brand": "BRA001"
```

::: tip
Productos específicos de una de una categoría específica. *Puede ser una o más categorías:*
:::

::: tip
Productos específicos de una marca específica:
:::

```json
"categoryIds": ["CAT001"],
"productIds": ["PROD001", "PROD002", "PROD003"] 
```

```json
"brand": "BRA001",
"productIds": ["PROD001", "PROD002", "PROD003"] 
```

::: tip
Sólo productos específicos:
:::

::: tip
Todos los productos de categorías específicas y de una de una marca específica:
:::

```json
"productIds": ["PROD001", "PROD002", "PROD003"] 
```

```json
"brand": "BRA001",
"categoryIds": ["CAT001", "CAT002"] 
```

::: warning
**Todos estos ejemplos son extractos del archivo `json` de una promoción y aplican para todos los tipos de promociones**
:::

## Tipos

::: info
**Catálogo**

*Representa descuentos o precios especiales sobre el catálogo de **Productos**.*
:::

::: info
**Escalonado**

*Indica una estructura de descuento creciente según el volumen de compra.*
:::

::: info
**Regalo**

*Directamente relacionado con ofrecer un obsequio como incentivo.*
:::

::: info
**Bundle**

*Refleja un conjunto de **Productos** ofrecidos como una **Promoción**.*
:::

## Reglas de Promoción

Cada **Promoción** está compuesta por un conjunto de **Reglas**, las cuales definen cómo se aplican los descuentos o beneficios. A continuación se explican sus características.

### Tipo de descuento

::: info
**Fijo**

*Monto fijo de descuento sobre el precio del **Producto***
:::

::: info
**Porcentual**

*Descuento porcentual sobre el precio del **Producto***
:::

::: info
**Nuevo Precio**

*Reemplaza el precio del **Producto***
:::

::: info
**Regalo**

***Producto** de regalo*
:::

### Condiciones de aplicación

::: info
**Cantidad mínima y máxima**

*Rango de unidades de **Producto** sobre las que se aplica la **Promoción**.*
:::

::: info
**Orden**

*Define en qué secuencia se aplican las **Reglas** **de Promoción** en caso de que existan varias.*
:::

## Carpeta y nombre de archivos

**Entidad** → `promotion`

```
/<nombre_cliente>
        /production
                /load
                        /pending-document
                                /all
                                        20240201_180000_promotion.csv
                                        ...
                                /created
                                        ...
                                /updated
                                        ...
        /development
                ...
```

## Campos

### Promotion

El esquema de **Promociones** define los atributos principales de una **Promoción** en la plataforma **Yom**. Estos campos permiten identificar la **Promoción**, establecer su **tipo**, **alcance** y **duración**, así como asociarla a **Productos**, **Categorías** o **Segmentos** específicos.

| Campo | Tipo | Carácter | Descripción | Ejemplo |
|-------|------|----------|-------------|-----------|
| `promotionId` | 📝 Texto | 🟢 Requerido | Identificador único de la **Promoción**. | `"PROMO123"` |
| `name` | 📝 Texto | 🟢 Requerido | Nombre de la **Promoción**. | `"Descuento de Verano"` |
| `type` | 📝 Texto | 🟢 Requerido | Tipo de **Promoción**.<br/><br/>`catalog` → Catálogo / Precio tachado<br/><br/>`step` → Escalonado <br/><br/>`mixed_step` → Escalonado Combinado <br/><br/>`gift` → Regalo<br/><br/>`bundle` → Conjunto | `catalog`<br/><br/>`step`<br/><br/>`mixed_step`<br/><br/>`gift`<br/><br/>`bundle` |
| **`promotionRules`** | 📦 Lista de Objetos → **PromotionRule** | 🟢 Requerido | Listado de reglas que definen la **Promoción**. | |
| `segmentIds` | 🔡 Lista de Textos | 🟡 Opcional | Identificadores únicos de los **Segmentos** de **Comercio** a los cuales va dirigida la **Promoción**. | `["SEG001"]` |
| `productIds` | 🔡 Lista de Textos | 🟡 Opcional | Identificadores únicos de los **Productos** asociados a la **Promoción**. | `["PROD001", "PROD002", "PROD003"]` |
| `categoryIds` | 🔡 Lista de Textos | 🟡 Opcional | Identificadores únicos de las **Categorías** del **Producto** o **Productos** asociados a la **Promoción**. | `["CAT001", "CAT002"]` |
| `brand` | 📝 Texto | 🟡 Opcional | Marca asociada a la **Promoción**. | `"Marca XYZ"` |
| `startDate` | 📅 Fecha | 🟡 Opcional | Fecha de inicio de la **Promoción**.<br/><br/>*La fecha debe estar en formato ISO 8601.* | `"2024-07-01T00:00:00.000Z"` |
| `endDate` | 📅 Fecha | 🟡 Opcional | Fecha de término de la **Promoción**.<br/><br/>*La fecha debe estar en formato ISO 8601.* | `"2024-08-31T23:59:59.000Z"` |
| **`isInactive`** | 🔘 Bool | 🟡 Opcional | ¿Está desactivada la **Promoción**? | `False` |
| `bundleId` | 📝 Texto | 🟡 Opcional | Identificador único del **Producto** que representa al *bundle*.<br/><br/>*Es necesario incluirlo en la carga de **Producto*** | `"BUNDLE001"` |

### PromotionRule

El esquema de **Regla de Promociones** detalla las reglas que determinan cómo se aplica una **Promoción**. Cada **Regla** incluye el **tipo** de descuento, el **rango** de unidades a las que se aplica y el **orden de prioridad** en relación con otras **Reglas de Promoción**.

| Campo | Tipo | Carácter | Descripción | Ejemplo |
|-------|------|----------|-------------|-----------|
| `discountType` | 📝 Texto | 🟢 Requerido | Tipo de descuento aplicado por la **Regla de Promoción**.<br/><br/>`fixed` → Monto fijo<br/><br/>`percentage` → Porcentaje<br/><br/>`gift` → Regalo<br/><br/>`new_price` → Precio nuevo<br/><br/> | `fixed`<br/><br/>`percentage`<br/><br/>`gift`<br/><br/>`new_price` |
| `discountValue` | 🔢 Número | 🟢 Requerido | Valor que se descuenta o reemplaza según el tipo de descuento de la **Regla de Promoción**.<br/><br/>*Para PromotionRule de tipo `percentage` debe ser de 0 a 1.* | `12`<br/><br/>`0.15` |
| `index` | 🔢 Número | 🟢 Requerido | Posición de la **Regla de Promoción** dentro del listado de **Reglas de Promoción**. Indica el orden en el cual se aplican las mismas. | `1` |
| `amountMinValue` | 🔢 Número | 🟢 Requerido | Cantidad mínima de unidades de **Producto** desde la cual se comienza a aplicar la **Regla de Promoción**. | `3` |
| `amountMaxValue` | 🔢 Número | 🟡 Opcional | Cantidad máxima de unidades de **Producto** hasta la cual se comienza a aplicar la **Regla de Promoción**. | `10` |
| `productId` | 📝 Texto | 🟡 Opcional | Identificador único del **Producto** sobre el cual se aplica la **Promoción**. | `prod12314` |

## Ejemplos

### 🏷️ Catálogo

* Esta **Promoción**, denominada **"Descuento en catálogo de Verano"**, es un ejemplo de **Promoción** tipo **Catálogo**.

  Aplica un descuento directo del **15%** sobre el precio de los **Productos** de las **Categorías** `CAT001` y `CAT002` dentro del **Segmento** de **Comercio** `SEG001`. Es válida desde el 1 de julio al 31 de agosto. No hay un mínimo de unidades requerido para activar el descuento.

```json
{
    "promotionId": "PROMO001",
  "name": "Descuento en catálogo de Verano",
  "type": "catalog",
  "promotionRules": [
    {
      "discountType": "percentage",
      "discountValue": 0.15,
      "index": 1,
      "amountMinValue": 0
    }
  ],
  "segmentIds": ["SEG001"],
  "categoryIds": ["CAT001", "CAT002"],
  "startDate": "2024-07-01T00:00:00.000Z",
  "endDate": "2024-08-31T23:59:59.000Z",
  "isInactive": false
}
```

### 📈 Escalonado

::: tip
**¿En qué se diferencia el Escalonado Simple del Escalonado Combinado?**

Ambos tipos de **Promoción** se diferencian en **cómo calculan las escalas**.

* Para **Escalonado Simple**, las reglas se aplican para cada **Producto** de manera individual.
* Para **Escalonado Combinado**, las reglas se aplican según la suma de unidades de los Productos considerados en la Promoción.
:::

* Esta **Promoción**, denominada **"Descuento simple por volumen"**, es un ejemplo de **Promoción Escalonada Simple**. Su objetivo es incentivar a los **Comercios** a comprar mayores cantidades de un **Producto** específico mediante la aplicación de descuentos progresivos basados en el volumen adquirido.

  Aplica un descuento del 10% cuando el **Comercio** adquiere entre 10 y 20 unidades, y un 15% de descuento entre 21 y 50 unidades. Para 51 unidades o mas, el descuento se aplica solo a los primeros 50 **Productos**.

```json
{
  "promotionId": "PROMO002",
  "name": "Descuento simple por volumen",
  "type": "step",
  "promotionRules": [
    {
      "discountType": "percentage",
      "discountValue": 0.10,
      "index": 1,
      "amountMinValue": 10,
      "amountMaxValue": 20
    },
    {
      "discountType": "percentage",
      "discountValue": 0.15,
      "index": 2,
      "amountMinValue": 21,
      "amountMaxValue": 50
    }
  ],
  "productIds": ["PROD001", "PROD002"],
  "startDate": "2024-07-01T00:00:00.000Z",
  "endDate": "2024-08-31T23:59:59.000Z",
  "isInactive": false
}
```

* Esta **Promoción**, titulada **"Descuento combinado por volumen"**, es un ejemplo de **Promoción Escalonada Combinada**. Su propósito es ofrecer descuentos progresivos basados en el volumen combinado de varios **Productos**, incentivando a los Comercios a adquirir mayores cantidades de un grupo de **Productos** relacionados.

  Aplica un descuento del 12% cuando el volumen total combinado de los **Productos** `PROD003`, `PROD004` y `PROD005` alcanza entre 10 y 20 unidades, y un 18% entre 21 y 50 unidades. Para 51 unidades o mas, el descuento se aplica solo a los primeros 50 **Productos**.

  Los descuentos se ofrecen solo a los **Comercios** que pertenezcan al **Segmento** `SEG002`.

```json
{
  "promotionId": "PROMO003",
  "name": "Descuento combinado por volumen",
  "type": "mixed_step",
  "promotionRules": [
    {
      "discountType": "percentage",
      "discountValue": 0.12,
      "index": 1,
      "amountMinValue": 10,
      "amountMaxValue": 20
    },
    {
      "discountType": "percentage",
      "discountValue": 0.18,
      "index": 2,
      "amountMinValue": 21,
      "amountMaxValue": 50
    }
  ],
  "segmentIds": ["SEG002"],
  "productIds": ["PROD003", "PROD004", "PROD005"],
  "startDate": "2024-07-01T00:00:00.000Z",
  "endDate": "2024-08-31T23:59:59.000Z",
  "isInactive": false
}
```

### 🎁 Regalo

* Esta **Promoción**, titulada **"Regalo por compra"**, es un ejemplo de **Promoción** tipo **Regalo**. Su propósito es incentivar la compra de **Productos** mediante la entrega de un obsequio.

  Se regala el **Producto** `PROD_GIFT001` cuando se compran 5 o más unidades del **Producto** `PROD006`. El este caso el regalo tiene un precio `price` y ese precio se cobra con impuestos `tax`.

::: warning
El regalo puede o no tener precio. Si se informa dentro del objeto `gift`, tendrá precio. Lo mismo con el `tax` si se informa, el precio se cobra con impuesto, si no se informa, el precio es sin impuestos.
:::

```json
{
   "promotionId": "PROMO004",
  "name": "Regalo por compra",
  "type": "gift",
  "promotionRules": [
    {
      "discountType": "gift",
      "index": 1,
      "amountMinValue": 5,
      "gift": {
              "productId": "PROD_GIFT001",
              "price": 100,
              "tax": 0.19
      }
    }
  ],
  "segmentIds": ["SEG003"],
  "productIds": ["PROD006"],
  "startDate": "2024-07-01T00:00:00.000Z",
  "endDate": "2024-08-31T23:59:59.000Z",
  "isInactive": false
}
```

### 📦 Bundle

::: tip
**¿Cómo se muestran los Bundles en la plataforma Yom?**

Los *Bundles* en la Plataforma Yom se comportan como **Producto**, de tipo `bundle`. Es necesario disponibilizarlos con `productId` igual al `bundleId` definido en su **Promoción**.
:::

::: tip
**¿Por qué asociar una Promoción tipo `bundle` a un Producto de tipo `bundle`?**

Si bien el **Producto** tipo `bundle` puede tener asignado un `pricing`, asociarle una **Promoción** permite definir los descuentos aplicados sobre cada **Producto** que lo compone. Esto en caso de que los descuentos deban ser aplicados únicamente sobre un subconjunto de los **Productos** que lo componen.
:::

* Esta **Promoción**, titulada **"Bundle especial de Verano"**, es un ejemplo de **Promoción** tipo **Bundle**. Su propósito es ofrecer un conjunto de **Productos** agrupados con beneficios específicos, como descuentos fijos o precios preferenciales para cada **Producto** incluido en el paquete.

  En la plataforma **Yom**, este **Bundle** se mostrará como un **Producto** con ID `BUNDLE001`. En especifico, el precio del Bundle se calcula desde la suma de sus **Productos**. Aplica un descuento fijo de 1500 sobre cada unidad del **Producto** `PROD007`, y un descuento de 5% sobre cada unidad del **Producto** `PROD008`. Sobre el **Producto** PROD009 no se aplica descuento.

```json
{
  "promotionId": "PROMO005",
  "name": "Bundle especial de Verano",
  "type": "bundle",
  "bundleId": "BUNDLE001",
  "promotionRules": [
    {
      "discountType": "fixed",
      "discountValue": 1500,
      "index": 1,
      "amountMinValue": 0,
      "productId": "PROD007"
    },
    {
      "discountType": "percentage",
      "discountValue": 0.05,
      "index": 2,
      "amountMinValue": 0,
      "productId": "PROD008"
    },
    {
      "discountType": "fixed",
      "discountValue": 0,
      "index": 2,
      "amountMinValue": 0,
      "productId": "PROD009"
    }
  ],
  "productIds": ["PROD007", "PROD008", "PROD009"],
  "startDate": "2024-07-01T00:00:00.000Z",
  "endDate": "2024-08-31T23:59:59.000Z",
  "isInactive": false
}
```

## Ejemplo JSON

```json
{
  "name": "Descuento de Verano",
  "brand": "Marca XYZ",
  "line": "Yogurt",
  "category": "Lácteos",
  "matrix": "Distribuidora ABC",
  "skus": ["SKU001", "SKU002"],
  "promotionRules": [
    {
      "amountType": "unidad",
      "amountMinValue": 3,
      "amountMaxValue": null,
      "discountCategory": "percentage",
      "discountValue": 10,
      "priority": 1
    }
  ],
  "customerId": "60c72b2f9b1e8e1a6c8f1b50",
  "segmentId": "60c72b2f9b1e8e1a6c8f1b51",
  "type": "step",
  "startDate": "2024-07-01T00:00:00.000Z",
  "endDate": "2024-08-31T23:59:59.000Z",
  "stock": 100,
  "externalPromotionId": "PROMO2024",
  "inactiveAt": "2024-09-01T00:00:00.000Z"
}
```

### CSV Aplanado

```
name,brand,line,category,matrix,skus_0,skus_1,promotionRules_0_amountType,promotionRules_0_amountMinValue,promotionRules_0_amountMaxValue,promotionRules_0_discountCategory,promotionRules_0_discountValue,promotionRules_0_priority,customerId,segmentId,type,startDate,endDate,stock,externalPromotionId,inactiveAt
Descuento de Verano,Marca XYZ,Yogurt,Lácteos,Distribuidora ABC,SKU001,SKU002,unidad,3,null,percentage,10,1,60c72b2f9b1e8e1a6c8f1b50,60c72b2f9b1e8e1a6c8f1b51,step,2024-07-01T00:00:00.000Z,2024-08-31T23:59:59.000Z,100,PROMO2024,2024-09-01T00:00:00.000Z
```

### Lista de campos CSV

| Columna | Valor |
|---------|-------|
| name | Descuento de Verano |
| brand | Marca XYZ |
| line | Yogurt |
| category | Lácteos |
| matrix | Distribuidora ABC |
| skus_0 | SKU001 |
| skus_1 | SKU002 |
| promotionRules_0_amountType | unidad |
| promotionRules_0_amountMinValue | 3 |
| promotionRules_0_amountMaxValue | null |
| promotionRules_0_discountCategory | percentage |
| promotionRules_0_discountValue | 10 |
| promotionRules_0_priority | 1 |
| customerId | 60c72b2f9b1e8e1a6c8f1b50 |
| segmentId | 60c72b2f9b1e8e1a6c8f1b51 |
| type | step |
| startDate | 2024-07-01T00:00:00.000Z |
| endDate | 2024-08-31T23:59:59.000Z |
| stock | 100 |
| externalPromotionId | PROMO2024 |
| inactiveAt | 2024-09-01T00:00:00.000Z |

## Flujo de Integración
- **Anterior**: [Sobrescrituras](sobrescrituras.md)
- **Siguiente**: [Transacciones](transacciones.md) 