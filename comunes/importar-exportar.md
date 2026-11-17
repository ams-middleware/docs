---
description: Sacar datos a un archivo y cargarlos desde uno.
---

# Importar y exportar

## Exportar

1. Deje el listado con el filtro que quiere llevarse.
2. **Exportar**, en el toolbar.
3. Ponga un nombre (viene uno sugerido) y elija las hojas que quiere en el Excel. En Productos: base,
   variaciones, conectores y multimedia; en Órdenes: ítems, pagos y ajustes de precio.
4. **Exportar**. Mientras se genera ve el aviso *Exportando…*, y apenas está listo **el archivo se
   descarga solo** (`.xlsx`). No hace falta hacer nada más, aunque tarde.

{% hint style="info" %}
💡 Puede seguir trabajando en otras pantallas mientras se exporta: el archivo se descarga igual. Si
cierra o recarga la plataforma antes de que termine, lo encuentra en **Gestión masiva** de su módulo
(Productos → Gestión masiva, Órdenes → Gestión masiva) para descargarlo a mano.
{% endhint %}

{% hint style="info" %}
💡 Se exporta **todo lo filtrado**, no solo la página que está viendo. Si necesita el catálogo
completo, exporte sin filtros.
{% endhint %}

{% hint style="info" %}
💡 También puede pedírselo al [asistente](asistente.md): *"exportame las órdenes pendientes"*. Le arma
el filtro y le muestra una tarjeta con **Ver en el listado** para que revise los registros; si es lo
que pidió, apriete **Generar Excel** y el archivo se descarga solo, igual que desde el botón.
{% endhint %}

{% hint style="info" %}
📸 **Captura pendiente — `comunes-exportar-01`** · GIF (8 s)

Desde un listado de Productos: abrir Exportar, elegir hojas, confirmar, aviso *Exportando…* y el
archivo descargándose.
{% endhint %}

## Importar

1. **Importar**, en el toolbar de Productos.
2. **Descargue la plantilla** desde la misma ventana: elija **Plantilla general (sin conector)** o un
   conector para bajar la plantilla con las columnas de ese canal, y apriete **Descargar plantilla**.
   El selector muestra solo los conectores en los que se cargan productos.
3. Complete el archivo respetando los encabezados. No agregue, borre ni renombre columnas.
4. Vuelva a **Importar** y suba el archivo. La plataforma lo lleva al proceso, donde ve cuántos
   productos va a crear, cuántos va a actualizar y cuáles tienen errores, y confirma.
5. Revise el resultado del proceso: la plataforma informa fila por fila qué se cargó y qué se rechazó.

{% hint style="info" %}
📸 **Captura pendiente — `comunes-importar-01`** · PNG

Ventana **Importar productos**: arriba el selector de plantilla con un conector elegido y el botón
**Descargar plantilla**; abajo la zona para subir el archivo.
{% endhint %}

{% hint style="warning" %}
⚠️ La columna que identifica al registro —normalmente el **SKU**— es la que decide si se **crea** uno
nuevo o se **actualiza** el existente. Un SKU mal escrito no da error: crea un producto duplicado.
{% endhint %}

{% hint style="danger" %}
🛑 Una importación puede modificar miles de registros de una vez y **no tiene deshacer**. Pruebe
siempre con un archivo de 3 o 4 filas antes de subir el archivo completo.
{% endhint %}

## Formato

| | |
|---|---|
| Formatos | Excel (`.xlsx`) y CSV |
| Codificación | UTF-8. Si ve caracteres raros en los acentos, el archivo se guardó en otra codificación. |
| Decimales | Punto como separador decimal. Sin separador de miles. |
| Fechas | `AAAA-MM-DD` |

El detalle de cada tipo de carga y el seguimiento de los archivos está en
[Gestión masiva](../operativa/cargas-masivas.md).
