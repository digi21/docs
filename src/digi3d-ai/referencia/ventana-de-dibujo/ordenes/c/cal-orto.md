# CAL\_ORTO
<!-- id: cal-orto -->

Efectúa el cálculo para generar ortofotografías.

## Parámetros

La orden tiene cuatro formas. Los parámetros se escriben después del nombre de la orden y de un signo de igual, separados por espacios; un texto con espacios va entre comillas.

| Forma | Zona que cubre la ortofoto | Muestra el cuadro de diálogo |
| :--- | :--- | :--- |
| `CAL_ORTO` | El interior de la línea que selecciones | Sí |
| `CAL_ORTO=modelo` | El terreno visible en las dos imágenes del modelo | Sí |
| `CAL_ORTO=imagen` | El terreno visible en la imagen elegida en el cuadro de diálogo | Sí |
| `CAL_ORTO=tipo archivo código [transparencia]` | El interior de la primera línea con el código indicado | No |

### Sin línea de límite: modelo e imagen

Las formas `modelo` e `imagen` no piden ninguna línea. La orden calcula la zona con los modelos digitales cargados y muestra el cuadro de diálogo. La ortofoto es el rectángulo que envuelve:

* con `modelo`, el terreno con cota en los modelos digitales y visible en las dos imágenes del modelo;
* con `imagen`, el terreno con cota en los modelos digitales y visible en la imagen elegida en el campo **Imagen de la que extraer la ortofoto**.

Para calcular la zona, la orden incluye únicamente el terreno conectado con la zona próxima al origen del modelo fotogramétrico. La distorsión de una cámara puede proyectar dentro de la imagen puntos alejados que no son visibles en la fotografía; la orden descarta esos puntos.

Los píxeles del rectángulo que corresponden a terreno sin cota en los modelos digitales, o a terreno no visible en las imágenes requeridas, quedan sin datos: valen 0 y son transparentes si se guarda el canal alpha.

La orden inicia la búsqueda del terreno en el origen del modelo fotogramétrico y continúa mientras el terreno sea visible en las imágenes requeridas. Si el origen no es visible en esas imágenes, la orden inicia la búsqueda en el punto visible más próximo al origen dentro de un cuadrado centrado en el origen, cuyo lado es seis veces la longitud que cubre en el terreno la mayor dimensión de las imágenes.

La forma `modelo` necesita un modelo con dos imágenes. Si los modelos digitales cargados no tienen cotas en la zona del modelo fotogramétrico, la orden muestra un mensaje de error y termina. En la forma `imagen`, si el terreno con cota es visible únicamente en la imagen derecha, el cuadro de diálogo se abre con esa imagen elegida. Si eliges una imagen sin terreno visible con cota, los campos de ancho, alto y peso estimado muestran 0. Al pulsar **Comenzar**, la orden muestra el mensaje de error sin cerrar el cuadro de diálogo.

```text
CAL_ORTO=modelo
CAL_ORTO=imagen
```

### Con línea de límite y parámetros del cálculo

| Número de parámetro | Descripción | Opcional |
| :--- | :--- | :--- |
| 1 | Tipo de interpolación: 0 vecino más próximo, 1 bilineal, 2 bicúbica | Sí |
| 2 | Nombre del archivo TIFF (Tag Image File Format, formato de archivo de imagen con etiquetas) de salida | Sí |
| 3 | Código de la línea que delimita la ortofoto | Sí |
| 4 | Almacenar transparencia: 0 para no almacenarla y 1 para almacenarla. Por defecto, 1 | Sí |

Los tres primeros parámetros se indican juntos. Sin ningún parámetro, la orden solicita que selecciones la línea que delimita la ortofoto y muestra un cuadro de diálogo con las opciones del cálculo.

```text
CAL_ORTO
CAL_ORTO=2 "c:\ortofotos\hoja.tif" LIMITE 1
```

## Cuadro de diálogo Creación de Ortofotos

![Cuadro de diálogo Creación de Ortofotos](../../../../../images/cal-orto.png)

**Parámetros de la ortofoto**

* **Imagen de la que extraer la ortofoto**: imagen del modelo estereoscópico que se proyecta.
* **Tamaño del píxel**: en las unidades del sistema de referencia del dibujo, que se muestran a la derecha.
* **Tipo de interpolación**: vecino más próximo, bilineal o bicúbica.
* **Hilos de ejecución**: número de hilos que calculan la ortofoto en paralelo.
* **Tamaño de imagen resultante** y **Peso estimado de la imagen**: indican las dimensiones en píxeles y el tamaño de almacenamiento estimado. Ambos se calculan a partir del rectángulo que cubre la ortofoto y del tamaño del píxel.

**Parámetros GeoTIFF**

* **Ruta al archivo GeoTIFF a crear**: pulsa el botón **...** para elegir la ruta.
* **Guardar canal alpha (de transparencia)**: añade al TIFF un canal de transparencia.
* **Tamaño de las teselas**: tamaño en píxeles de los mosaicos del TIFF.
* **Nivel piramidal máximo a crear** y **Niveles piramidales autocontenidos**: niveles de resolución reducida de la ortofoto. Con la opción **Niveles piramidales autocontenidos** activada, se guardan dentro del TIFF; desactivada, en archivos separados con el nombre del TIFF seguido de `_` y el nivel (`foto.tif_2`, `foto.tif_4`…). **Niveles piramidales autocontenidos** se habilita si el nivel máximo no es 0.

**Archivos de georreferenciación adicionales**

* **Almacenar también un archivo Tiff World File**: genera el archivo `.tfw`.
* **Almacenar también una superposición en KML**: genera un archivo KML. **Nombre de la capa** y **Descripción** se habilitan con esta opción.

## Observaciones

La orden requiere un modelo estereoscópico cargado y al menos un archivo de dibujo que permita proyectar (por ejemplo, un modelo digital del terreno) para obtener la Z de cada píxel.

Con los parámetros `tipo archivo código`, la orden busca la primera línea con el código indicado y calcula la ortofoto sin pedir datos. El tamaño del píxel es el valor de la variable [DA](/digi3d-ai/referencia/ventana-de-dibujo/variables/d/da.md), en unidades del sistema de referencia del dibujo. La imagen de origen es la izquierda. Junto al TIFF se genera el archivo de georreferenciación `.tfw`. Si el tipo de interpolación es mayor que 2 o no hay ninguna línea con ese código (también cuando el dibujo está vacío), la orden muestra un mensaje de error.

Si el tamaño del píxel no es mayor que 0, la orden muestra un mensaje de error y no calcula la ortofoto.

## Características de la orden

| Tipo de orden | [Orden interactiva](/digi3d-ai/referencia/ordenes/ordenes-interactivas.md) sin parámetros; [orden inmediata](/digi3d-ai/referencia/ordenes/ordenes-no-interactivas.md) con parámetros |
| :--- | :--- |
| Repite automáticamente | No |
| Opción del menú donde aparece la orden | Ortofoto/Crear ortofoto...<br>Ortofoto/Crear ortofoto del solape del modelo...<br>Ortofoto/Crear ortofoto de una imagen completa... |
| Barra de herramientas en la que aparece la orden | _Esta orden no tiene asociado ningún botón en ninguna barra de herramientas_ |
| Extensión | DigiNG.OrdenesRaster.dll |
| Implementación | Nativa |
| Variables relacionadas | [DA](/digi3d-ai/referencia/ventana-de-dibujo/variables/d/da.md) — distancia activa |
| Órdenes relacionadas | No tiene órdenes relacionadas |
| Nombre interno | {47972709-ACC5-4F6E-8B04-DEB6F73554B0} |
