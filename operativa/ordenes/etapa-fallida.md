---
description: Qué hacer cuando una etapa del workflow de una orden falla y la orden queda detenida.
---

# Cuando una etapa falla

Si una etapa del [workflow](../../configuracion/workflows.md) falla y ya no le quedan reintentos, la
orden se detiene ahí. El detalle de la orden lo avisa arriba de todo con un recuadro rojo: **El paso
«…» falló**, con el motivo debajo.

{% hint style="info" %}
📸 **Captura pendiente — `ord-etapa-fallida-01`** · PNG

Detalle de una orden con el recuadro rojo de etapa fallida arriba. Resaltar los botones **Ver
workflow**, **Reintentar** y **Marcar como resuelto**.
{% endhint %}

Tiene tres salidas. Elija según qué causó el fallo.

| Situación | Qué usar |
|---|---|
| El error se puede corregir (un dato de la orden, un canal caído que ya volvió) | **Reintentar** |
| Usted decide seguir sin esa etapa, o ya hizo a mano lo que la etapa hacía | **Marcar como resuelto** |
| El sistema le avisa que el workflow no puede seguir avanzando | **Reprocesar orden** |

## Reintentar

1. Lea el error en el recuadro o en la pestaña **Workflow** (**Ver workflow**).
2. Corrija la causa. Por ejemplo, con **Editar** si el problema es un dato de la orden.
3. Presione **Reintentar** y confirme.

{% hint style="warning" %}
⚠️ Reintentar sin corregir la causa da el mismo error.
{% endhint %}

## Marcar como resuelto

Da la etapa por terminada **sin volver a ejecutarla**, y la orden sigue con la siguiente.

1. Presione **Marcar como resuelto** en el recuadro rojo, o en el menú **⋮** de la etapa fallida en
   la pestaña **Workflow**.
2. Escriba el **Motivo**: qué verificó y por qué la da por resuelta (mínimo 10 caracteres).
3. Presione **Marcar como resuelto**.

La etapa queda como **Saltada**, y en el historial de la orden queda registrado quién la resolvió,
cuándo, qué etapa era y el motivo.

{% hint style="info" %}
📸 **Captura pendiente — `ord-etapa-fallida-02`** · PNG

Modal **Marcar como resuelto** con un motivo escrito en el campo **Motivo**.
{% endhint %}

{% hint style="warning" %}
⚠️ Lo que la etapa hacía **no va a ocurrir**. Si era facturar, la orden queda sin factura; si era
validar los datos, la orden sigue aunque estén mal. Úselo solo si ya lo resolvió por otro lado o si
decide procesar la orden así.
{% endhint %}

El botón solo aparece en las etapas que se pueden saltar y si su rol tiene el permiso para saltar
etapas.

## Reprocesar orden

A veces la etapa ya no se puede retomar: el motor que ejecuta el workflow ya no la tiene. Al
presionar **Marcar como resuelto**, el modal le avisa que **el workflow no puede seguir avanzando** y
le ofrece **Reprocesar orden**.

1. Presione **Reprocesar orden**.
2. La plataforma elimina el workflow actual y arranca uno nuevo **desde la primera etapa**.

El historial guarda el workflow eliminado completo, el nuevo y quién lo reprocesó.

{% hint style="danger" %}
🛑 El workflow nuevo vuelve a ejecutar **todas** las etapas. Si alguna ya había hecho algo fuera de
la plataforma —generar la etiqueta, informar al canal—, se va a repetir. Revise la pestaña
**Workflow** antes de reprocesar.
{% endhint %}

Reprocesar pide dos permisos: eliminar el workflow y procesar órdenes. Si le falta alguno, el modal se
lo indica. No se puede reprocesar una orden **Completada** ni **Cancelada**.
