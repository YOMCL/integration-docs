# Guías de integración

!!! success "Versión" 
    1.4.1

Para comenzar a utilizar las soluciones que ofrece **Yom**, es necesario integrar los datos de tu empresa de manera regular. Esto incluye sincronizar la información de sus **Clientes**, **Productos**, **Ordenes**, **Stock**, entre otros.

## 🔁 Flujos

Para funcionar con YOM es necesario desarrollar integraciones en dos direcciones: **Carga de datos** e **Inyección de datos**.

*   ➡️ **Carga de datos**
*   ⬅️ **Inyección de datos**

Cada empresa tiene diferentes **necesidades** y **capacidades técnicas**. Por eso, ofrecemos varios métodos distintos de integración para facilitar la transferencia de datos entre sus sistemas y los nuestros. Estos se encuentran documentados en las siguientes secciones:

!!! info "Carga de datos"

    === "Archivos"
        _(Archivo SFTP - enlace eliminado temporalmente)_

    === "API Programada"
        **[API Programada](api-programada.md)**

!!! info "Inyección de datos"

    === "Webhooks"
        _(Webhooks - enlace eliminado temporalmente)_

A continuación explicamos los casos de uso de cada método.

## ➡️ Carga de datos

---

### 📂 **Integración por Transferencia de Archivos (SFTP)**

**Descripción** → Este método está diseñado para empresas que no poseen una capacidad de desarrollo técnico significativa pero que tienen reportes en forma de archivos o la capacidad de generarlos periódicamente. Usted deposita sus documentos de comercios, productos y órdenes en un servidor SFTP designado. Nuestro sistema consultará estos archivos diariamente, procesando y actualizando la información en nuestros sistemas.

**Ideal para** →

*   Empresas con infraestructura SFTP establecida.
*   Organizaciones que manejan grandes volúmenes de datos en lotes.
*   Aquellas que prefieren una solución simple y efectiva para la transferencia de datos sin necesidad de desarrollo técnico avanzado.

### 📤 **Integración por API Programada**

**Descripción** → Este enfoque es ideal para empresas que tienen la capacidad de desarrollo técnico para disponibilizar sus datos mediante endpoints API, pero que no pueden ejecutar las acciones de carga en tiempo real. En este método, nosotros realizamos solicitudes HTTP **GET** a los endpoints que usted nos proporciona, obteniendo los datos necesarios con la regularidad que definamos juntos.

**Ideal para** →

*   Empresas que pueden ofrecer endpoints API robustos.
*   Organizaciones que prefieren delegar la frecuencia de las actualizaciones a nuestro sistema.
*   Aquellas que buscan una solución intermedia que no requiere carga en tiempo real pero sí una actualización regular y automatizada.

## ⬅️ Inyección de datos

---

### 🪝 Webhooks

**Descripción** → Los *webhooks* permiten que nuestra plataforma notifique automáticamente a su sistema cada vez que ocurra un evento relevante, como la creación de una nueva **Orden**, una actualización de **Pagos**, entre otros eventos disponibles y configurables. Esto se realiza mediante el envío de una solicitud HTTP **POST** a una URL especificada por usted cada vez que ocurre uno de estos eventos.

**Ideal para** →

*   Empresas que desean recibir actualizaciones en tiempo real sobre eventos específicos en sus sistemas.
*   Organizaciones que pueden manejar solicitudes entrantes HTTP y responder a ellas de manera eficiente.
*   Aquellas que buscan una solución proactiva donde YOM les notifica automáticamente en lugar de tener que consultar los datos continuamente. 