# CAPTURAR\_ESTEREO\_SBS
<!-- id: capturar-estereo-sbs -->

Guarda en un archivo JPEG lo que muestra la ventana fotogramétrica, dibujado fuera de pantalla con el ancho y el alto que elijas, en uno de estos dos tipos de estereoscopía:

* **Lado a lado completo** (SBS, del inglés *side-by-side*): el JPEG contiene la imagen del ojo izquierdo en su mitad izquierda y la imagen del ojo derecho en su mitad derecha.
* **Anaglifo rojo-cian**: el JPEG contiene una sola imagen que combina los dos ojos con el método de Dubois. Digi3D.AI codifica el ojo izquierdo en el canal rojo y el ojo derecho en los canales verde y azul (cian). La imagen se ve en 3D con gafas con el filtro rojo en el ojo izquierdo y el filtro cian en el ojo derecho.

La orden no exige una disposición concreta en la opción [Estereoscopía](/digi3d-ai/referencia/cuadros-de-dialogo/configuracion/ventana-fotogrametrica/estereoscopia.md) ni unas gafas 3D conectadas. El tamaño en píxeles del archivo es el que eliges, no el de la ventana.

## Parámetros

| Número de parámetro | Descripción | Opcional |
| :--- | :--- | :--- |
| 1 | `output_file`: ruta del archivo JPEG de salida. Si la ruta no tiene extensión, la orden añade `.jpg`. Si indicas el parámetro, la orden no muestra ningún cuadro de diálogo | Sí |
| 2 | `stereo_format`: tipo de estereoscopía. `sbs` guarda lado a lado completo y `anaglyph` guarda un anaglifo rojo-cian. No distingue mayúsculas de minúsculas | Sí |
| 3 | `width`: ancho del archivo en píxeles. Con `sbs`, el ancho incluye los dos ojos, así que cada ojo ocupa la mitad. Debe ser un número entero par de al menos 64 | Sí |
| 4 | `height`: alto del archivo en píxeles. Debe ser un número entero par de al menos 64 | Sí |

Sin parámetros, la orden muestra el cuadro de configuración y el cuadro de guardar archivo. Si omites un parámetro opcional, la orden usa el valor que guardó la propia orden en el registro de Windows de tu usuario y, si no hay ninguno, el valor predeterminado. Si omites `width` o `height`, la orden usa el tamaño guardado para el tipo de estereoscopía que indica `stereo_format`. La orden no guarda en el registro los valores que indicas como parámetros.

Los parámetros se separan con espacios, tabuladores o el signo `=`. Escribe entre comillas dobles una ruta que contenga espacios.

Con la interfaz desatendida (por ejemplo, la que usa un guion de Python), Digi3D.AI no muestra cuadros de diálogo: si ejecutas la orden sin parámetros con esa interfaz, la orden no guarda ningún archivo. Con esa interfaz, indica al menos `output_file`.

### Ejemplo:

```
CAPTURAR_ESTEREO_SBS "C:\Mis capturas\modelo 1.jpg" anaglyph 1920 1080
```

## Observaciones

### Cuadro de configuración

El cuadro **Capturar imagen estereoscópica** contiene estos controles:

| Control | Función |
| :--- | :--- |
| **Tipo de estereoscopía** | Elige entre **Lado a lado completo (SBS)** y **Anaglifo rojo-cian** |
| **Ancho (píxeles)** y **Alto (píxeles)** | Contienen el ancho y el alto del archivo. Cada flecha suma o resta 2 píxeles al valor del cuadro, entre 64 píxeles y el tamaño máximo que permite OpenGL en tu tarjeta gráfica para el tipo elegido. Si el valor escrito es impar, la flecha suma o resta 2 píxeles y redondea el resultado hacia abajo al número par más cercano |
| **Cada ojo: X × Y píxeles** | Muestra el tamaño de la imagen de cada ojo. Con lado a lado completo, X es la mitad del ancho; con anaglifo, X es el ancho completo |

La orden conserva un tamaño para cada tipo de estereoscopía: al cambiar de tipo, los cuadros **Ancho** y **Alto** muestran el tamaño que corresponde al nuevo tipo. Pulsa **F1** en el cuadro para abrir esta página.

Al pulsar **Aceptar**, la orden comprueba los valores:

* Si el ancho o el alto no es un número entero positivo, muestra el mensaje «Escribe el ancho y el alto como números enteros de píxeles.» y pone el foco en el cuadro con el valor no válido.
* Si la orden no puede capturar la imagen con la configuración indicada (por ejemplo, un tamaño impar o mayor que el máximo de OpenGL), muestra el motivo, que aparece en la tabla de mensajes de error, y el cuadro sigue abierto.

### Valores predeterminados y valores que se recuerdan

| Valor | Predeterminado |
| :--- | :--- |
| Tipo de estereoscopía | Lado a lado completo |
| Tamaño con lado a lado completo | 3840 × 1080 píxeles (1920 × 1080 píxeles por ojo) |
| Tamaño con anaglifo rojo-cian | 1920 × 1080 píxeles |

La orden guarda en el registro de Windows de tu usuario el tipo de estereoscopía, el tamaño de cada tipo y la última carpeta en la que guardaste un archivo. La orden guarda estos valores solo cuando eliges el archivo en el cuadro de guardar archivo. Si pulsas **Cancelar** en el cuadro de configuración o en el cuadro de guardar archivo, la orden no guarda nada. Los valores de esta orden son independientes de los de [GRABAR\_VIDEO\_ESTEREO](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/g/grabar-video-estereo.md).

Si un ancho o un alto guardado en el registro no es par o queda fuera del intervalo de 64 a 16.384 píxeles, ambos incluidos, la orden usa el ancho o el alto predeterminado del tipo.

### Cuadro de guardar archivo y nombre del archivo

Si no indicas el parámetro 1, la orden abre un cuadro de guardar archivo para imágenes JPEG. El cuadro propone el nombre `Digi3D_AAAAMMDD_HHMMSS_SBS.jpg` con lado a lado completo o `Digi3D_AAAAMMDD_HHMMSS_Anaglifo.jpg` con anaglifo, donde AAAAMMDD y HHMMSS son la fecha y la hora locales en las que ejecutaste la orden. El cuadro se abre en la última carpeta en la que guardaste una captura con esta orden o, si todavía no has guardado ninguna, en la carpeta Imágenes de tu usuario. Si eliges un archivo que ya existe, el cuadro pide confirmación antes de sustituirlo. Si pulsas **Cancelar**, la orden no guarda ningún archivo.

Con el parámetro 1, la orden sustituye sin pedir confirmación el archivo que ya exista en esa ruta.

### Espera a que se carguen los datos

Antes de guardar el archivo, la orden dibuja la escena fuera de pantalla y espera a que se carguen los datos visibles, hasta un máximo de 4 segundos desde el primer dibujo:

* **Con imágenes**: al terminar cada dibujo, la orden comprueba si alguna tesela visible sigue sin cargarse. Una tesela es un fragmento de la imagen que Digi3D.AI carga por separado. La orden comprueba las teselas del nivel piramidal de la captura, que es la versión de la imagen con la resolución adecuada al tamaño de la captura. Si falta alguna, espera 100 milisegundos y vuelve a dibujar.
* **Con sensores que dibujan ellos mismos** ([PointCloud](/digi3d-ai/referencia/ventana-fotogrametrica/sensores/point-cloud.md), [Modelos 3D](/digi3d-ai/referencia/ventana-fotogrametrica/sensores/modelos-3d.md) y [Ortofoto estereoscópica](/digi3d-ai/referencia/ventana-fotogrametrica/sensores/ortofoto-estereoscopica.md)): después de cada dibujo, la orden espera 150 milisegundos y consulta si el sensor tiene datos pendientes de cargar. Con el sensor PointCloud, la orden vuelve a dibujar solo si el dibujo anterior incorporó nodos recién cargados: si la lectura de un nodo dura más que un dibujo, por ejemplo con una nube remota, la imagen puede guardarse con menos detalle y sin aviso.

La orden guarda la imagen del último dibujo cuando no falta ningún dato o cuando se cumplen los 4 segundos. Si al cumplirse los 4 segundos todavía faltan datos, el globo final muestra un icono de advertencia y añade el texto «Al terminar la espera de 4 segundos, algunas teselas visibles seguían sin cargarse, así que puede faltar parte de la imagen. Vuelve a capturar la imagen cuando se hayan cargado las teselas.». En ese caso, repite la captura cuando termine la carga.

### Contenido de la imagen

La imagen contiene lo que la ventana dibuja para cada ojo: las imágenes, las entidades, el índice y los puntos del modelo digital del terreno (MDT) que la ventana muestra. No contiene el cursor de Windows. La captura no inicia la proyección de puntos del MDT en segundo plano: contiene solo los puntos que ya estaban proyectados.

Con las imágenes de la ventana, el encuadre de cada ojo conserva el centro y la extensión vertical que la ventana muestra cuando ejecutas la orden. La extensión horizontal depende de la proporción entre el ancho y el alto de cada ojo en el archivo.

### Archivo guardado y mensajes

El archivo se guarda con calidad JPEG 95. Contiene los metadatos EXIF (Exchangeable Image File Format) `DateTime`, con la fecha y la hora locales en las que ejecutaste la orden, y `Orientation`, con el valor 1.

Cuando termina, la orden imprime un mensaje y muestra un globo con el texto «Imagen estereoscópica guardada en *ruta* (*ancho* × *alto* píxeles).». Si no puede guardar el archivo, muestra un globo de error con el texto «No se ha podido guardar la imagen estereoscópica en *ruta*: *motivo*» y reproduce el sonido de error. En los fallos que no tienen un motivo en la tabla siguiente (por ejemplo, una carpeta de destino que no existe), el motivo es el texto del error en inglés.

### Mensajes de error

| Mensaje | Causa y solución |
| :--- | :--- |
| El sensor de la ventana fotogramétrica no admite estereoscopía. | El sensor de la ventana no admite estereoscopía o la ventana muestra una sola imagen (visualización monoscópica). Ejecuta la orden en una ventana que muestre un par estereoscópico |
| El ancho y el alto deben ser números pares de al menos 64 píxeles. | El ancho o el alto es impar o menor que 64. Indica valores pares de 64 o más |
| La tarjeta gráfica o su controlador no admiten el dibujo fuera de pantalla que necesita la captura (objetos framebuffer y objetos de búfer de píxeles). | La tarjeta gráfica o su controlador no permiten crear el dibujo fuera de pantalla. Actualiza el controlador de la tarjeta gráfica |
| El tamaño pedido supera los límites de OpenGL o la memoria gráfica disponible. El máximo que permiten los límites de OpenGL es X × Y píxeles; con poca memoria gráfica libre, el máximo real puede ser menor. | El tamaño del archivo es mayor que el máximo que permite OpenGL en tu tarjeta gráfica o que el que cabe en la memoria gráfica libre. Reduce el ancho o el alto |
| El parámetro stereo\_format debe ser sbs o anaglyph, y se ha recibido «*valor*». | El parámetro 2 no es `sbs` ni `anaglyph` |
| El parámetro *width* o *height* debe ser un número entero, y se ha recibido «*valor*». | El parámetro 3 o 4 no es un número entero |
| Esta versión de la ventana fotogramétrica no permite capturar imágenes ni vídeo estereoscópicos. | La ventana en la que ejecutas la orden no ofrece la captura estereoscópica |

Con el cuadro de configuración, la orden muestra los mensajes de las cuatro primeras filas en un cuadro de aviso al pulsar **Aceptar**. Con parámetros, la orden muestra todos los mensajes en un globo de error.

### Gafas XREAL y XREAL Beam Pro

El JPEG lado a lado completo se puede copiar a un XREAL Beam Pro para ver en 3D, con unas gafas XREAL y sin ordenador, la imagen capturada. La galería del Beam Pro muestra en 3D los archivos JPEG cuyo nombre contiene `SBS` sin que tengas que pulsar el botón **3D** de la galería. Si cambias el nombre propuesto, conserva `SBS` en él; si no, pulsa el botón **3D** de la galería para ver la imagen en 3D. Para elegir la disposición de unas gafas 3D, consulta la página [Pantalla completa](/digi3d-ai/referencia/ventana-fotogrametrica/pantalla-completa.md).

## Características de la orden

| Tipo de orden | [Orden inmediata](/digi3d-ai/referencia/ordenes/ordenes-no-interactivas.md) |
| :--- | :--- |
| Repite automáticamente | No |
| Opción del menú donde aparece la orden | Ventana fotogramétrica/Capturar imagen estereoscópica... |
| Barra de herramientas en la que aparece la orden | _Esta orden no tiene asociado ningún botón en ninguna barra de herramientas_ |
| Extensión | Digi3D.CommonCommands.dll |
| Implementación | Nativa |
| Variables relacionadas | No tiene variables relacionadas |
| Órdenes relacionadas | [GRABAR\_VIDEO\_ESTEREO](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/g/grabar-video-estereo.md) |
| Nombre interno | {98A4F191-66AD-4847-B108-7B1AD6553A9C} |
