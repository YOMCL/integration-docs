# Requisitos técnicos

A continuación se listan los requisitos técnicos necesarios para implementar una integración **API Programada** con **YOM**.

## **🌐 Endpoints REST API**

---

El cliente debe exponer *endpoints* que permitan a **YOM** realizar *requests* **GET** para obtener los datos. Los endpoints requeridos se listan en la sección [Endpoints a disponibilizar](endpoints-a-disponibilizar.md). Debe indicar la **URL Base** a la cual se dirigirán las *requests*.

*   **URL Base**: `<tu_dominio>`
*   Ejemplo de uso: **GET** `<tu_dominio>/api/commerces`

[Endpoints a disponibilizar](endpoints-a-disponibilizar.md)

## **🔒 Autenticación**

---

Los *endpoints* deben estar protegidos mediante uno de los siguientes mecanismos de autenticación para asegurar la seguridad de los datos:

??? note "**API Token 🔑**"

    *   **Descripción**: Un **API Token** es una cadena única generada por el cliente que se utiliza para autenticar *requests*. Este *token* debe ser incluida en cada *request* para verificar su autenticidad.
    *   **Implementación**:
        *   El cliente debe requerir el **API Token** en la cabecera de la *request* HTTP, bajo el campo `Authorization`.
        *   Ejemplo de uso: `Authorization: Bearer <api_token>`

??? note "**Usuario y Contraseña 👤**"

    *   **Descripción**: Este método implica que el cliente proporciona un *endpoint* para autenticarse con un **nombre de usuario** y una **contraseña**. Si las credenciales son correctas, se retorna un *token* de acceso que se utilizará para autenticar solicitudes posteriores.
    *   **Implementación**:
        *   **Endpoint de Autenticación**: El cliente debe proporcionar un *endpoint* para la autenticación de usuario.
        *   **Ejemplo de uso**:
            *Request*
            ```
            POST /api/auth/login HTTP/1.1
            Host: tu_dominio
            Content-Type: application/json
            Accept: application/json

            {
              "username": "user",
              "password": "password"
            }
            ```
            *Response*
            ```json
            {
              "token": "token"
            }
            ```
        *   **Uso del Token**: Una vez obtenido el token, debe ser incluido en la cabecera de la *request* HTTP para acceder a otros *endpoints*.
        *   **Ejemplo de uso**: `Authorization: Bearer <token>`

## **🦺 Seguridad**

---

Todos los *endpoints* deben ser accesibles únicamente a través de **HTTPS** para asegurar la transmisión cifrada de los datos.

El cliente debe configurar una **whitelist de IPs**, permitiendo acceso solo a las IPs especificadas por YOM.

!!! tip "💡"
    Solicitar IPs de YOM a incluir en la **whitelist** al momento de implementar.

## **📄 Paginación**

---

Se debe implementar **paginación**. Esto permite extraer grandes volúmenes de datos de manera incremental. Se necesita en todos los *endpoints* de extracción de datos.

*   Parámetros de paginación requeridos:
    *   `page` → número de página
    *   `limit` → número de resultados por página
*   Ejemplo de uso: `/api/commerces?page=1&limit=50`

En el cuerpo de la respuesta, se debe incluir el detalle de la paginación con los siguientes campos:

*   `current_page` → número de la página actual.
*   `per_page` → número de resultados por página.
*   `total_pages` → número total de páginas disponibles.
*   `total_items` → número total de resultados disponibles.
*   `next_page` → URL para la siguiente página (si aplica).
*   `prev_page` → URL para la página anterior (si aplica).

Ejemplo de respuesta:

```json
{
    "data": [
        {
            "id": "123",
            "name": "Comercio A",
            "category": "Retail"
        },
        {
            "id": "124",
            "name": "Comercio B",
            "category": "Food"
        }
        // ... más resultados
    ],
    "pagination": {
        "current_page": 1,
        "per_page": 50,
        "total_pages": 10,
        "total_items": 500,
        "next_page": "/api/commerces?page=2&limit=50",
        "prev_page": null
    }
}
```

## **⏱️ Tiempo de respuesta**

---

El tiempo de respuesta máximo permitido para las *requests* **GET** es de **100 segundos**.

## **📋 Formato de Datos**

---

La respuesta debe estar en formato **JSON**. Se recomienda utilizar **UTF-8** para todas las respuestas.

## **🆙 Disponibilidad y Fiabilidad**

---

Los *endpoints* deben ser altamente disponibles y capaces de manejar el tráfico de consultas periódicas de **YOM**.

## **🟢 Completitud de datos**

---

Los *endpoints* deben proporcional acceso al **histórico completo de datos**. Esto significa que deben estar diseñados para incluir tanto entidades **activas** como **inactivas**, permitiendo a **YOM** acceder a la información completa en cualquier momento, independientemente del estado actual.

## **📅 Filtros de fecha**

---

Los *endpoints* deben soportan filtro por **fecha de creación** y **actualización:**

*   `created_from` → Fecha y hora desde la cual se quieren obtener los registros creados.
*   `created_to` → Fecha y hora hasta la cual se quieren obtener los registros creados.
*   `updated_from` → Fecha y hora desde la cual se quieren obtener los registros actualizados.
*   `updated_to` → Fecha y hora hasta la cual se quieren obtener los registros actualizados.

!!! tip "💡"
    Estas fechas corresponden a los datos originales en la fuente de datos externa desde donde se consume la información.

### **Ejemplo de uso**

```
/api/transactions?created_from=2024-01-01T00:00:00-04:00&updated_from=2024-07-05T23:59:59-04:00
```

### **Formato**

Su formato debe ser **ISO 8601** con la posibilidad de manejar zona horaria.

**Fecha** → `YYYY-MM-DD`
**Hora** → `hh:mm:ss`
**Fecha y Hora combinadas** → `YYYY-MM-DDThh:mm:ss`
**Zona Horaria**
    **UTC** → `Z`
    **UTC+** → `+hh:mm`
    **UTC-** → `-hh:mm`

**Ejemplos**
    **Fecha sin zona horaria** → `YYYY-MM-DD`
    **Fecha y hora sin zona horaria** → `YYYY-MM-DDThh:mm:ss`
    **Fecha y hora en UTC** → `YYYY-MM-DDThh:mm:ssZ`
    **Fecha y hora con desplazamiento positivo** → `YYYY-MM-DDThh:mm:ss+hh:mm`
    **Fecha y hora con desplazamiento negativo** → `YYYY-MM-DDThh:mm:ss-hh:mm`

Se requiere el manejo de parámetros de consulta específicos. Estos se detallan en la sección [Endpoints a disponibilizar](endpoints-a-disponibilizar.md).

*   Ejemplo de uso: `/api/transactions?date_from=14032024&date_to=14042024`

---

**Pasos anteriores**
!!! info ""
    [<-- API Programada](api-programada.md)

**Siguientes pasos**
!!! success ""
    [Endpoints a disponibilizar -->](endpoints-a-disponibilizar.md) 