---
description: Pedirle al asistente filtros, exportaciones, órdenes, precio y stock, riesgo de sobreventa o ayuda de soporte, y cómo confirmar lo que propone.
---

# El asistente

El asistente es el botón flotante de abajo a la derecha. Está en todas las pantallas y conoce la
plataforma, este manual y sus datos, con **sus mismos permisos**: no ve ni hace nada que usted no
pueda ver o hacer.

{% hint style="info" %}
📸 **Captura pendiente — `asistente-general-01`** · PNG

Listado de Órdenes con el asistente abierto: una pregunta del operador y la respuesta con un enlace
**Ver …** al listado filtrado.
{% endhint %}

## Qué le puede pedir

| Pedido | Ejemplo | Qué hace |
|---|---|---|
| **Llegar a una pantalla** | *"¿Dónde configuro las tiendas?"* | Le da el enlace y le explica el paso a paso. |
| **Filtrar un listado** | *"Productos con error de sincronización"* | Arma el filtro y le da un enlace que abre el listado con el filtro aplicado. Lo puede guardar desde el menú del filtro. |
| **Exportar** | *"Exportame las órdenes pendientes"* | Arma el filtro y le propone la exportación a Excel. |
| **Una acción** | *"Desactivá este producto en Mercado Libre"* | Le propone la acción en una tarjeta para que la confirme. |
| **Consultar datos** | *"¿Por qué no se publicó el SKU ABC123?"* | Revisa el registro, sus conectores y su historial, y le explica. |
| **Revisar una orden** | *"¿Por qué está frenada la orden 00131931S1?"* | Revisa su estado, sus pasos y su historial, y le explica qué pasó. |
| **Trabajar sobre una orden** | *"Corregí la dirección de envío de esta orden"* | Le propone el cambio o la acción (procesar, reprocesar, validar, recalcular) en una tarjeta. |
| **Cambiar precio o stock** | *"Poné el precio de este producto en 45.000"* | Le propone el cambio en una tarjeta; en un producto base, alcanza a todas sus variaciones. |
| **Riesgo de sobreventa** | *"¿Qué productos tienen riesgo de sobreventa?"* | Le arma el listado de productos con stock, a la venta, cuyo stock nadie confirmó hace más de 30 días. |
| **Reportar un problema** | *"Reportá a soporte que no puedo exportar las órdenes"* | Le prepara el reporte a soporte con lo que conversaron y el detalle técnico. |
| **Sugerir una mejora** | *"Enviá a soporte esta sugerencia: …"* | Le prepara el pedido de mejora para el equipo de soporte. |

En un producto, además, completa sus datos con IA: ver [Asistente de producto](../operativa/productos/asistente.md).

## Las tarjetas de confirmación

Lo que cambia datos, exporta o envía un correo **nunca se ejecuta solo**. El asistente le muestra una
tarjeta y usted decide.

- **Arriba, el resumen** de lo que va a hacer, en palabras.
- **Ver en el listado**, cuando la acción trabaja sobre un grupo de registros: abre el listado con el
  mismo filtro para que revise, con todas las columnas, que sean los que pidió.
- **Ver detalle técnico**, plegado: lo que se envía exactamente. Le sirve a soporte; no hace falta
  mirarlo para confirmar.
- **El botón** dice lo que va a pasar: **Generar Excel**, **Enviar a soporte**, **Aplicar a N** o
  **Confirmar**. **Cancelar** la descarta.

{% hint style="info" %}
📸 **Captura pendiente — `asistente-tarjeta-01`** · PNG

Tarjeta de una exportación: resumen, archivo, hojas, botón **Ver en el listado**, enlace **Ver detalle
técnico** plegado y los botones **Cancelar** y **Generar Excel**.
{% endhint %}

{% hint style="warning" %}
⚠️ Escribir *"confirmo"* o *"dale"* en el chat no ejecuta nada: la aprobación es siempre con el botón
de la tarjeta. Se muestra una tarjeta por vez: si le pide varias cosas distintas, las propone de a una.
{% endhint %}

### Exportar desde el asistente

1. Pídale lo que quiere exportar.
2. En la tarjeta, apriete **Ver en el listado** y revise los registros.
3. Si es lo que pidió, **Generar Excel**. El archivo se descarga solo cuando está listo, igual que con
   el botón **Exportar**. Ver [Importar y exportar](importar-exportar.md).

### Órdenes

Con una orden abierta, o diciéndole su número, el asistente puede:

- **Explicarle su situación:** estado, pasos del proceso, errores y el historial de la orden.
- **Proponerle acciones:** procesar o reprocesar, validar, recalcular o normalizar sus datos. No cancela órdenes.
- **Corregir datos:** dirección de envío, datos de facturación y la observación de la orden.

Todo pasa por una tarjeta de confirmación, y solo puede hacer lo que su usuario tiene permitido sobre órdenes.

### Riesgo de sobreventa

Pregúntele *"¿Qué productos tienen riesgo de sobreventa?"*. Le arma el listado de productos que cumplen las tres
condiciones: tienen **stock disponible**, están **a la venta en al menos un canal** y su stock **no se actualizó en los
últimos 30 días** (o nunca se cargó). Puede pedirle otro plazo, por ejemplo *"sin actualizar en 15 días"*, o que se lo
exporte a Excel.

Que un producto aparezca **no significa que su stock esté mal**: hace tiempo que nadie lo confirma y conviene
revisarlo contra el depósito.

### Precio y stock

En un producto puede pedirle que cambie el **precio** o el **stock**. En un producto base, el cambio se aplica a todas
sus variaciones. Como cualquier otro cambio, se aplica recién cuando confirma la tarjeta, y se informa a los canales
de venta.

### Actualizaciones masivas

Si la acción alcanza a muchos registros, la tarjeta le dice **a cuántos**, qué valor pone y le muestra
algunos de ejemplo. El botón es **Aplicar a N**.

{% hint style="danger" %}
🛑 Una actualización masiva sobre productos publicados se propaga a los canales de venta. Revise el
listado antes de aplicar.
{% endhint %}

## Reportar un problema o sugerir una mejora

No hace falta salir de la pantalla en la que está: **pídaselo al asistente**.

- **Si algo no funciona:** *"Reportá a soporte que no puedo exportar las órdenes de esta semana"*.
- **Si tiene una idea:** *"Enviá a soporte esta sugerencia: que el listado de productos muestre la fecha de la
  última venta"*.

El asistente le arma el pedido con lo que conversaron, la pantalla en la que está y el detalle técnico, y se lo
muestra en una tarjeta. Revíselo y apriete **Enviar a soporte**. Si el asistente no sabe o no puede responder algo,
se lo ofrece él mismo. Ver [Contactar a soporte](../acerca-de/soporte.md).

## Qué mirar

- **La conversación es de esta pestaña.** Se conserva mientras siga abierta; con el ícono de refrescar
  empieza de nuevo.
- **Puede equivocarse.** Revise siempre el listado o el resumen antes de confirmar.
- **La respuesta aparece mientras se escribe.** Si el asistente necesita consultar datos, el texto puede
  reiniciarse: espere a que termine.
- **Si no sabe o no puede responder algo**, le ofrece escribirle a soporte.
- **Si dice *"El servicio de IA no respondió"***, pruebe de nuevo en unos segundos. Si se repite, repórtelo a soporte
  desde el botón 🎧 **Contactar a soporte** de la barra superior.
