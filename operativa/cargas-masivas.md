---
icon: layer-group
description: El historial de todo lo que corre en segundo plano y el estado de cada carga.
---

# 🗂️ Gestión masiva

Acá aterrizan las importaciones, las exportaciones, las acciones masivas y las sincronizaciones. Cada
una es un **proceso** con su resultado. Hay una Gestión masiva por módulo: **Productos → Gestión
masiva** (incluye multimedia) y **Órdenes → Gestión masiva**; cada una muestra solo los procesos de su
módulo.

{% hint style="info" %}
📸 **Captura pendiente — `bulk-listado-01`** · PNG

Listado de Gestión masiva con procesos de distinto origen (importación, exportación, sincronización)
y distintos estados.
{% endhint %}

## Qué muestra cada línea

| | |
|---|---|
| **Origen** | Qué lo generó: una importación, una exportación, una acción masiva. |
| **Estado** | Ver [Procesos en segundo plano](../comunes/procesos.md). |
| **Registros** | Cuántos se procesaron, cuántos fallaron. |
| **Usuario y fecha** | Quién lo lanzó y cuándo. |

## Ver el detalle

Al abrir un proceso ve **fila por fila** qué pasó. Las que fallaron traen el motivo.

{% hint style="info" %}
💡 Filtre por estado **Completado con errores** para encontrar rápido lo que quedó a medias. Ver
[Filtrado avanzado](../comunes/filtrado-avanzado.md).
{% endhint %}

## Lanzar una carga

No hace falta entrar acá para cargar o sacar datos: **Exportar** e **Importar** están en el listado
de cada módulo. Una exportación se descarga sola al terminar; acá queda el historial y la puede volver
a descargar. El paso a paso y el formato del archivo están en
[Importar y exportar](../comunes/importar-exportar.md).

## Paquete de procesamiento

Para aplicar una acción a muchos productos de una vez —sincronizarlos con un canal, eliminarlos— arme
un **paquete** con los productos que tiene filtrados:

1. En Productos, filtre hasta dejar solo los que quiere procesar.
2. Menú **⋮ → Paquete de procesamiento**. La ventana le recuerda cuántos productos van a entrar: los
   que está viendo, con los filtros de la tabla.
3. Ponga un **nombre** y elija **qué hacer con el paquete**:
   - **Solo crear el paquete:** queda en Gestión masiva y lo procesa después, desde su detalle, con
     **Procesar**.
   - **Un proceso** (por ejemplo, *Sincronizar a plataforma externa*): apriete **Siguiente** y complete
     las opciones —tienda, conector, acción y qué datos enviar—, igual que al procesar un paquete.
4. **Crear paquete** o **Crear y procesar**. Lo lleva al detalle del paquete, donde ve el avance.

{% hint style="info" %}
📸 **Captura pendiente — `bulk-paquete-01`** · GIF (10 s)

Productos filtrados → ⋮ → Paquete de procesamiento: aviso de cuántos productos entran, nombre, elegir
*Sincronizar a plataforma externa*, Siguiente, elegir tienda, conector y acción, **Crear y procesar** y
el detalle del paquete en curso.
{% endhint %}

{% hint style="info" %}
💡 Para exportar o importar no hace falta un paquete: use **Exportar** e **Importar** del listado. Los
procesos que encadena un paquete requieren el permiso de procesar paquetes; si no lo tiene, solo puede
crearlo.
{% endhint %}

{% hint style="warning" %}
⚠️ Un archivo grande puede tardar. No lo vuelva a subir porque "no pasó nada": revise primero el
estado del proceso. Subirlo dos veces duplica el trabajo y puede duplicar registros.
{% endhint %}


## Cargar desde su propio sistema

Además del archivo, puede crear productos y actualizar stock y precios por API, de a lotes. Ver
[Productos](https://docs.e-middleware.dev/public-api/productos) en la documentación técnica.
