---
description: Complete los datos de un producto con ayuda de la IA, revisando cada cambio antes de aplicarlo.
---

# Asistente de producto

El asistente le propone los atributos de un producto a partir de una página web o del texto que usted
le pase. Usted revisa la propuesta y decide qué aplicar: nunca cambia nada por su cuenta.

Lo encuentra en el botón flotante, abajo a la derecha, al crear o abrir un producto.

{% hint style="info" %}
📸 **Captura pendiente — `prod-asistente-01`** · GIF (10 s)

Detalle de un producto de prueba: abrir el botón flotante del asistente, apretar **Completar datos**,
pegar una URL y mostrar el avance hasta que aparece la tarjeta **Propuesta**. Resaltar el botón flotante.
{% endhint %}

## Cómo se hace

1. Elija la **categoría** del producto. Sin ella el asistente no sabe qué atributos completar.
2. Abra el asistente y apriete **Completar datos**, o escríbale qué necesita.
3. Pegue la **URL** de la ficha del producto o el **texto** con sus características.
4. Revise la tarjeta **Propuesta** y tilde lo que quiera usar.
5. Apriete **Aplicar seleccionados**.
6. Si el asistente le pide un dato que no encontró, escríbalo en el chat y revise la propuesta nueva.

## Cómo leer la propuesta

Cada fila muestra el valor **Actual** y el **Sugerido**.

| Estado | Qué significa | Selección |
|---|---|---|
| **Nuevo** | El campo está vacío | Viene tildado |
| **Cambia** | Reemplaza un valor ya cargado | Se tilda a mano |
| **Igual** | Coincide con lo cargado | No hace falta aplicarlo |
| **Sin sugerencia** | No encontró el dato | Queda como está |

**Igual** y **Sin sugerencia** aparecen agrupados al final de la tarjeta. Si un valor no se puede
guardar, por ejemplo porque no existe en el catálogo del atributo, el asistente lo descarta y se lo avisa.

{% hint style="info" %}
📸 **Captura pendiente — `prod-asistente-02`** · PNG

Tarjeta **Propuesta** con filas **Nuevo** y **Cambia**, y el botón **Aplicar seleccionados**. Usar un
producto de prueba.
{% endhint %}

## Dónde queda lo que aplica

Depende de cómo tenga abierto el producto:

- **Editando o creando:** los valores van al formulario. No se guardan hasta que apriete **Guardar**.
- **En el detalle:** los valores se guardan en el producto en ese momento.

{% hint style="warning" %}
⚠️ Revise los datos antes de aplicarlos, sobre todo descripciones y atributos técnicos. La IA puede
equivocarse o tomar un dato incorrecto de la página.
{% endhint %}

## Qué mirar

- **No pudo leer la página.** Muchos sitios bloquean la lectura automática. Pegue el texto de la ficha
  en el chat o pruebe con otra URL.
- **Consulta los datos del sistema con sus permisos:** ficha del producto, variaciones, conectores, historial y requisitos de publicación. No puede ver las imágenes en sí.
- **Puede decir qué le falta para publicar en un conector,** pero eso no garantiza que la plataforma acepte la publicación.
- **Puede proponer acciones, como activar o desactivar el producto en un conector.** Nada se aplica hasta que usted apriete **Confirmar** en la tarjeta. La tarjeta resume lo que va a hacer; lo que se envía exactamente queda en **Ver detalle técnico**. También puede cambiar el precio y el stock, con la misma tarjeta; en un producto base el cambio alcanza a todas sus variaciones. No elimina productos. Ver [El asistente](../../comunes/asistente.md).
- **Puede buscar en internet** datos del producto (marca, modelo, características) y le cita los sitios de donde los tomó. Nunca busca con datos de su empresa ni de sus clientes. Si encuentra poco, pásele una URL o el texto de la ficha.
- **Use fuentes autorizadas.** Tome datos de su propia tienda o de marcas con las que trabaja.
- **No aplica desde el chat.** Escribir "aplicá" no cambia nada: la aprobación es siempre con el botón.
- **Otro usuario lo está editando.** Puede ver la propuesta, pero no aplicarla.
- **La conversación es de esta sesión.** Se conserva mientras siga abierta la pestaña. Con el ícono de
  refrescar la empieza de nuevo. No se guarda como historial.
- **Sin permiso de edición** el botón no aparece en un producto existente.

Para pegar varias líneas en el mensaje, use **Shift + Enter**. **Enter** lo envía.

## Mensajes frecuentes

| Mensaje | Qué hacer |
|---|---|
| *La IA de producto no está configurada para este cliente* | Consulte a su administrador o a soporte. |
| *Se agotó el crédito de IA de este cliente* | Consulte a su administrador. El servicio vuelve cuando se renueva o amplía el crédito. |
| *El servicio de IA no respondió* | Pruebe de nuevo en unos segundos. |

{% hint style="info" %}
💡 El asistente todavía no busca imágenes. Hágalo desde [Multimedia](../multimedia.md).
{% endhint %}
