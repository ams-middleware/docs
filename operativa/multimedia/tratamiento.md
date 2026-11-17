---
description: Qué controles pasa una imagen al cargarla y cómo se transforma para cada canal.
---

# Cómo se procesan las imágenes

Usted carga una sola versión de cada imagen. Al publicar, la plataforma genera para cada canal una
copia con el tamaño, el formato y el fondo que ese canal pide. El original no se modifica nunca.

## 1. Al cargar: controles de calidad

Una imagen entra al set solo si cumple estos límites:

| Regla | Límite |
|---|---|
| Peso | hasta **3 MB** |
| Lado más corto | al menos **500 px** |
| Lado más largo | hasta **4000 px** |
| Imágenes por set | hasta **10** |

Se mide el lado corto y el largo, no el ancho y el alto: una foto vertical y una horizontal reciben
la misma respuesta.

Si una imagen no cumple, se rechaza al elegirla y el mensaje dice por qué. Las imágenes que ya están
guardadas no se vuelven a controlar: puede guardar un set sin tocarlo aunque tenga fotos viejas.

{% hint style="warning" %}
⚠️ **Quitar fondo** y **Recortar** generan una imagen nueva, y esa imagen nueva sí pasa por los
controles. Si la foto original es chica, el resultado puede quedar por debajo del mínimo.
{% endhint %}

## 2. Al publicar: el tratamiento

Cada canal tiene su configuración de imagen: **Ancho**, **Alto**, **Formato**, **Calidad**, **Fondo**
y **Margen**. La define el administrador en el conector, y es la misma para todos los productos de
ese canal.

Con esa configuración, cada imagen pasa siempre por los mismos cuatro pasos:

1. **Recorte al producto.** Se toma como fondo el color de la esquina superior izquierda y se recortan
   los bordes de ese color. Queda solo el producto, sin el aire que traía la foto.
2. **Escala.** El producto se agranda o se achica, sin deformarlo, hasta que entra justo en el lienzo
   menos el margen.
3. **Lienzo.** Se centra en un lienzo de exactamente **Ancho × Alto**, y lo que sobra se pinta con el
   color de **Fondo**. El fondo también cubre las partes transparentes de un PNG.
4. **Formato y calidad.** Se guarda en el **Formato** elegido (webp, jpeg, png o avif) con la
   **Calidad** indicada.

El modo de ajuste es uno solo y no se elige: todas las imágenes de todos los canales se tratan igual.

{% hint style="info" %}
📸 **Captura pendiente — `prod-multimedia-tratamiento-01`** · PNG

Tres versiones de la misma foto, una al lado de la otra: el original (producto chico con mucho fondo
alrededor), el resultado con **Margen 0 %** (producto tocando arriba y abajo del lienzo) y el resultado
con **Margen 5 %** (franja de fondo pareja alrededor). Rotular cada una.
{% endhint %}

## 3. Qué resultado esperar

- La imagen sale **siempre del tamaño exacto** que pide el canal, aunque el original tenga otra
  proporción.
- El producto queda **centrado** y ocupa todo el lado que lo limita: el alto si es más alto que
  ancho para ese lienzo, o el ancho si es más ancho. En el otro lado queda fondo.
- Todas las fotos de un mismo canal quedan **parejas**, porque el producto ocupa lo mismo en todas sin
  importar cuánto fondo traía cada original.

El **Margen** es un porcentaje del lado más corto del lienzo. Por ejemplo, en un lienzo de 1000 × 1250:

| Margen | Qué pasa |
|---|---|
| 0 % | El producto toca el borde del lienzo en su lado más largo |
| 5 % | Queda una franja de fondo de 50 px como mínimo alrededor del producto |

Si el canal define solo el **Ancho**, no hay lienzo: la imagen sale de ese ancho, con el producto
recortado y el alto que le corresponda. El margen no se aplica.

## Qué mirar

{% hint style="warning" %}
⚠️ **El recorte necesita un fondo parejo.** Sombras, degradés, reflejos o un piso visible cuentan
como parte del producto y no se recortan. Si la foto tiene fondo irregular, use **Quitar fondo**
antes de publicar.
{% endhint %}

- **Fotos con modelo cortado en el borde**, por ejemplo un torso o unas piernas: con margen mayor a
  0 % el cuerpo queda "flotando" sobre una franja de fondo. Para esas fotos conviene margen 0 %.
- **Elija como Fondo el color real de sus fotos.** Si las fotos tienen fondo gris claro y el canal pide
  blanco, se va a notar el corte entre la foto y el relleno.
- **Agrandar tiene un límite.** Una foto chica se agranda para llenar el lienzo, pero pierde nitidez.
  Cargue siempre la versión más grande que tenga.
- **Los cambios no son retroactivos en el canal.** Si se cambia la configuración de imagen de un
  conector, las plataformas toman la versión nueva recién cuando se vuelve a enviar la multimedia de
  los productos.

## Previsualizar el resultado

En el set, el panel **Parámetros** muestra en el **Visualizador** cómo va a quedar la imagen. Sirve
para probar valores antes de pedirlos para un canal; no cambia la configuración del conector.

1. Abra el set desde **Productos → Multimedia** y elija una imagen.
2. En **Parámetros**, elija una **Proporción** (por ejemplo **4:5 (VTEX)**) o escriba **Ancho** y
   **Alto**.
3. Ajuste **Formato**, **Calidad**, **Fondo** y **Margen**. El margen aparece solo cuando hay ancho y
   alto.
4. Use **Copiar** para pasarle los parámetros al administrador, o **Descargar** para bajar las
   imágenes ya transformadas.

{% hint style="info" %}
💡 Si la imagen tiene una edición sin guardar (fondo quitado o recorte), los parámetros se aplican
sobre la versión guardada. Guarde los cambios para ver la versión nueva.
{% endhint %}

{% hint style="info" %}
📸 **Captura pendiente — `prod-multimedia-tratamiento-02`** · PNG

Detalle de un set con el panel **Parámetros** abierto: proporción **4:5 (VTEX)**, ancho 1000, alto
1250, margen 5 % y el **Visualizador** mostrando el resultado. Resaltar los campos **Margen** y
**Fondo**.
{% endhint %}
