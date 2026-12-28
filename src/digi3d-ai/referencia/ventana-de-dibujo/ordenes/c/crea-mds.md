# CREA\_MDS
<!-- id: crea-mds -->

Calcula por correlación densa el modelo digital de superficies (MDS) del par estereoscópico cargado, en la zona común de las dos imágenes, en un rectángulo o en el interior de la zona delimitada por una línea cerrada seleccionada, lo guarda en un GeoTIFF y lo carga como archivo de referencia. CREA\_MDS sustituye a la orden [MDTPC](/digi3d-ai/referencia/ventana-de-dibujo/ordenes/m/mdtpc.md), que ya no existe. Si se activa la nube de puntos, la orden escribe además junto al GeoTIFF una nube de puntos LAS con un punto por celda con altura y el color de la imagen izquierda.

La correlación densa compara las dos imágenes del par para obtener la altura de cada celda de una rejilla regular. El resultado es un ráster (imagen formada por celdas) de alturas en metros, con celdas cuadradas cuyo lado es el lado de celda indicado.

## Parámetros

La orden tiene cinco formas. Digi3D.AI elige la forma según los parámetros escritos. Los parámetros se escriben después del nombre de la orden y de un signo de igual, separados por espacios; un texto con espacios va entre comillas. Los números decimales llevan punto como separador decimal.

### Forma 1: sin parámetros

```text
CREA_MDS
```

Muestra el cuadro de diálogo **Crear MDS por correlación**, con los valores propuestos, y calcula con los valores que aceptes. Al aceptar el cuadro, los parámetros de la orden se sustituyen por los valores elegidos, en la forma 3 o, si se activa la nube de puntos, en la forma 5. Si la casilla **Calcular las alturas automáticamente** está activada, la orden calcula las alturas antes de calcular el MDS (consulta [Cálculo automático de las alturas](#cálculo-automático-de-las-alturas)) y escribe en los parámetros las alturas que ha calculado.

### Forma 2: sin alturas

| Número de parámetro con `modelo` | Número de parámetro con `rectangulo` | Nombre | Descripción | Opcional |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 1 | `zone` | `modelo` para la zona común de las dos imágenes, o `rectangulo` para un rectángulo | No |
| No se escribe | 2 | `min_easting` | Este mínimo del rectángulo, en metros del sistema de referencia de coordenadas (SRC) del terreno | No |
| No se escribe | 3 | `min_northing` | Norte mínimo del rectángulo, en metros del SRC del terreno | No |
| No se escribe | 4 | `max_easting` | Este máximo del rectángulo, en metros del SRC del terreno | No |
| No se escribe | 5 | `max_northing` | Norte máximo del rectángulo, en metros del SRC del terreno | No |
| 2 | 6 | `cell_size` | Lado de celda, en metros | No |
| 3 | 7 | `file` | Ruta del archivo GeoTIFF que se crea | No |

Sin las alturas, la orden calcula las alturas mínima y máxima del terreno de la zona con los puntos del terreno que encuentra en las dos imágenes (consulta [Cálculo automático de las alturas](#cálculo-automático-de-las-alturas)). Si encuentra menos de 100 puntos, la orden muestra un error y termina sin calcular el MDS: usa la forma 3 y escribe `min_height`, `max_height` y `thread_count`. Sin el número de hilos, la orden usa el número de hilos del ordenador menos 1, y como mínimo 1.

```text
CREA_MDS=modelo 10 "c:\mds\par.tif"
CREA_MDS=rectangulo 450000 4500000 451000 4501000 5 "c:\mds\zona.tif"
```

### Forma 3: con alturas e hilos

Los mismos parámetros que la forma 2, seguidos de tres más:

| Número de parámetro con `modelo` | Número de parámetro con `rectangulo` | Nombre | Descripción | Opcional |
| :--- | :--- | :--- | :--- | :--- |
| 4 | 8 | `min_height` | Altura mínima del terreno de la zona, en metros | No |
| 5 | 9 | `max_height` | Altura máxima del terreno de la zona, en metros | No |
| 6 | 10 | `thread_count` | Número de hilos que calculan el MDS en paralelo | No |

```text
CREA_MDS=modelo 10 "c:\mds\par.tif" 600 900 7
CREA_MDS=rectangulo 450000 4500000 451000 4501000 5 "c:\mds\zona.tif" 600 900 7
```

### Forma 4: zona delimitada por una línea cerrada

| Número de parámetro | Nombre | Descripción | Opcional |
| :--- | :--- | :--- | :--- |
| 1 | `zone` | `poligono` | No |

```text
CREA_MDS=poligono
```

La orden pide que selecciones la línea cerrada que delimita la zona y, a continuación, muestra el cuadro de diálogo **Crear MDS por correlación**.

### Forma 5: con alturas, hilos y nube de puntos

Los mismos parámetros que la forma 3, seguidos de uno más:

| Número de parámetro con `modelo` | Número de parámetro con `rectangulo` | Nombre | Descripción | Opcional |
| :--- | :--- | :--- | :--- | :--- |
| 7 | 11 | `colored_point_cloud` | `1` para escribir junto al GeoTIFF la nube de puntos LAS con el color de la imagen izquierda (consulta [Archivo LAS de la nube de puntos](#archivo-las-de-la-nube-de-puntos)), o `0` para no escribirla | No |

```text
CREA_MDS=modelo 10 "c:\mds\par.tif" 600 900 7 1
CREA_MDS=rectangulo 450000 4500000 451000 4501000 0.5 "c:\mds\zona.tif" 600 900 7 1
```

Las formas 2 y 3 no escriben la nube de puntos y no cambian el valor de la casilla **Crear un archivo LAS con el color de la imagen izquierda** que el programa guarda para la siguiente ejecución de CREA_MDS.

### Valores válidos

* El lado de celda es mayor que 0.
* Con `rectangulo`, el este mínimo es menor que el este máximo y el norte mínimo es menor que el norte máximo.
* La altura mínima es menor que la altura máxima.
* El número de hilos está entre 1 y el número de hilos del ordenador, ambos incluidos.
* El parámetro `colored_point_cloud` es `0` o `1`.

## Requisitos

La orden termina con un mensaje de error si no se cumple alguno de estos requisitos:

* La licencia incluye el módulo de fotogrametría.
* Hay un par estereoscópico cargado en la ventana fotogramétrica, con un sensor que admite el cálculo: cámara cónica o satélite estereoscópico con coeficientes polinómicos racionales (RPC, *rational polynomial coefficients*).
* El par está orientado:
  * En una cámara cónica, el modelo tiene las dos cámaras, las dos imágenes y las orientaciones relativa y absoluta. La orientación relativa está calculada. La orientación absoluta está calculada, salvo que la relativa proceda de una aerotriangulación (Inpho, Espa, Summit, ContextCapture o PhotoScan). Si una cámara es analógica, su orientación interna está calculada.
  * En un satélite estereoscópico, los dos RPC y la orientación absoluta están cargados.
* El modelo no se está modificando: con una cámara cónica, no hay ninguna orientación en curso y el panel **Modificar parámetros del modelo** está cerrado; con un satélite estereoscópico, el panel **Ajuste en bloque de RPCs** está cerrado.
* El SRC del terreno del modelo es un SRC proyectado cuya unidad lineal es 1 metro y que tiene un código EPSG (el código del registro de sistemas de referencia de la autoridad EPSG) entre 1 y 65535, ambos incluidos. Es el SRC de la orientación absoluta; si esta no tiene SRC o su SRC horizontal es local, es el SRC horizontal del dibujo.

La tabla de [errores](#errores) contiene los mensajes que muestra la orden y qué hacer en cada caso.

## Cuadro de diálogo Crear MDS por correlación

Con la forma 1 o la forma 4 se muestra este cuadro de diálogo.

* **Zona**: **Zona común de las dos imágenes** o **Rectángulo**. Con la forma 4 solo contiene **Línea cerrada seleccionada** y está deshabilitada.
* **Este mínimo**, **Norte mínimo**, **Este máximo** y **Norte máximo**: límites del rectángulo, en metros del SRC del terreno. Están habilitados solo si **Zona** es **Rectángulo**.
* **Lado de celda (m)**: lado de cada celda del MDS, en metros, escrito con punto decimal. Si el nombre de **Archivo GeoTIFF** termina en `_mds_<número>m`, con o sin extensión, al cambiar el lado de celda el cuadro sustituye ese número por el lado escrito: con un lado de 0.2, `par01_mds_0.5m.tif` pasa a ser `par01_mds_0.2m.tif`. Si el nombre del archivo, sin la extensión, no termina en `_mds_<número>m`, el cuadro no lo modifica.
* **Calcular**: escribe en **Lado de celda (m)** el lado de celda calculado, aunque haya un valor guardado para el modelo cargado; no cambia las demás casillas. Está deshabilitado si no se puede calcular el tamaño del píxel en el terreno.
* Texto bajo **Lado de celda (m)**: «Tamaño en el terreno de un píxel de la imagen izquierda: *tamaño* m. Lado de celda calculado: *lado* m.». *tamaño* es la raíz cuadrada del área que cubre en el terreno el píxel central de la imagen izquierda, a la altura media del intervalo de alturas guardado o propuesto por el sensor (a una altura de 0 m si no hay ningún intervalo disponible), con tres cifras significativas. *lado* es el resultado de multiplicar por cuatro el tamaño del píxel y redondear al valor más próximo, en escala logarítmica, de la serie 1, 2, 2,5, 5 y 10 multiplicada por una potencia de 10. Si no se puede calcular el tamaño del píxel, el texto es «No se puede calcular el tamaño en el terreno de un píxel de la imagen izquierda.».
* **Calcular las alturas automáticamente**: si la casilla está activada, las casillas **Altura mínima (m)** y **Altura máxima (m)** están deshabilitadas, el texto de debajo es «Se calculan al ejecutar la orden», el botón **Aceptar** no comprueba las alturas y la orden calcula el intervalo de alturas al aceptar el cuadro (consulta [Cálculo automático de las alturas](#cálculo-automático-de-las-alturas)). Si la casilla está desactivada, la orden usa las alturas escritas.
* **Altura mínima (m)** y **Altura máxima (m)**: intervalo de alturas del terreno de la zona, en metros. La correlación busca las alturas dentro de este intervalo: el cálculo divide la rejilla en teselas (partes que se calculan por separado), puede acotar y ampliar el intervalo de cada tesela, pero el intervalo de alturas de cada tesela permanece dentro del intervalo indicado. Debajo de estas casillas, un texto indica de dónde proceden los valores propuestos.
* **Número de hilos**: número de hilos que calculan el MDS en paralelo.
* **Archivo GeoTIFF**: ruta del archivo que se crea. El botón **...** abre un cuadro para elegir la ruta de un archivo TIFF. Si el archivo ya existe, el botón **Aceptar** pregunta «El archivo *ruta* ya existe. ¿Quieres sustituirlo?»: con **Sí**, la orden sustituye el GeoTIFF al finalizar correctamente el cálculo; con **No**, el cuadro de diálogo de CREA_MDS sigue abierto.
* **Crear un archivo LAS con el color de la imagen izquierda** (casilla de la fila **Nube de puntos**): si la casilla está activada, la orden escribe también la nube de puntos LAS (consulta [Archivo LAS de la nube de puntos](#archivo-las-de-la-nube-de-puntos)). Si el archivo LAS ya existe, el botón **Aceptar** pregunta «El archivo *ruta del LAS* ya existe. ¿Quieres sustituirlo?»; si el GeoTIFF también existe, pregunta primero por el GeoTIFF. Con **Sí**, la orden sustituye el archivo LAS al finalizar correctamente el cálculo; con **No**, el cuadro de diálogo de CREA_MDS sigue abierto.
* **Archivo LAS**: cuadro de solo lectura con la ruta del archivo LAS que se crea: la ruta de **Archivo GeoTIFF** sin los espacios iniciales y finales, con su extensión sustituida por `.las`, o con `.las` añadido al final si no tiene extensión. Si la ruta de **Archivo GeoTIFF** ya termina en `.las`, se añade otro `.las` al final. El cuadro se actualiza al cambiar **Archivo GeoTIFF**, queda vacío si **Archivo GeoTIFF** está vacío y, junto con su etiqueta, está deshabilitado mientras la casilla **Crear un archivo LAS con el color de la imagen izquierda** está desactivada.
* **Aceptar**: comprueba los valores y empieza el cálculo. **Cancelar**: cierra el cuadro sin calcular.

### Valores propuestos

* **Zona**: la zona de la última ejecución de la orden con una zona distinta de la línea cerrada; si no hay ninguna, **Zona común de las dos imágenes**.
* **Rectángulo**: el rectángulo guardado para el modelo cargado, si es válido; si no, el rectángulo envolvente de la zona común de las dos imágenes, calculada en el intervalo de alturas guardado o propuesto por el sensor, entre su altura mínima y su altura máxima (a una altura de 0 m si no hay ningún intervalo disponible). Con la forma 4, el rectángulo envolvente de la línea seleccionada.
* **Lado de celda**: el último guardado para el modelo cargado. Si no hay ninguno, el lado de celda calculado que muestra el texto bajo la casilla (cuatro veces la raíz cuadrada del área que cubre en el terreno el píxel central de la imagen izquierda, redondeado al valor más próximo, en escala logarítmica, de la serie 1, 2, 2,5, 5 y 10 multiplicada por una potencia de 10). Si no se puede calcular el lado de celda, se propone 1 m.
* **Calcular las alturas automáticamente**: el último valor guardado; si no hay ninguno, activada.
* **Alturas** (visibles cuando se desactiva la casilla **Calcular las alturas automáticamente**), por orden de prioridad: las últimas guardadas para el modelo cargado; el intervalo de alturas de los MDT cargados como archivos de referencia en el rectángulo de la zona propuesta, ampliado 50 m por debajo y por encima; el intervalo que propone el sensor. Si no hay ninguno, las casillas están vacías y el texto pide escribir las alturas.
* **Archivo GeoTIFF**: la última ruta guardada para el modelo cargado. Si no hay ninguna, la ruta formada por el directorio de trabajo del modelo, el nombre del modelo, `_mds_`, el lado de celda propuesto y `m.tif`; por ejemplo, `par01_mds_10m.tif` para el modelo `par01` y un lado de celda de 10 m. Si el nombre del archivo de la ruta guardada, sin la extensión, termina en `_mds_<número>m`, el número se sustituye por el lado de celda propuesto.
* **Número de hilos**: el último guardado, si está entre 1 y el número de hilos del ordenador; si no, el número de hilos del ordenador menos 1, y como mínimo 1.
* **Crear un archivo LAS con el color de la imagen izquierda**: el último valor guardado; si no hay ninguno, desactivada.

El intervalo que propone el sensor es el siguiente:

* Con una cámara cónica, el intervalo de las coordenadas Z de los puntos de la orientación absoluta que usan la coordenada Z, ampliado 50 m por debajo y por encima. Sin esos puntos, el sensor no propone ningún intervalo.
* Con un satélite estereoscópico, el intervalo de alturas que comparten los dos RPC, convertido a coordenada Z del terreno con la orientación absoluta.

Después de validar los parámetros y de calcular las alturas, si procede, y antes de calcular la zona y la rejilla, la orden guarda para la siguiente ejecución de CREA_MDS la zona (si no es la línea cerrada), el número de hilos, si se escribe la nube de puntos y, para el modelo cargado, el lado de celda, las alturas, la ruta del archivo GeoTIFF y, con la zona **Rectángulo**, el rectángulo. Las alturas que guarda son las escritas o las calculadas. La orden guarda estos valores con las cinco formas, salvo dos: el valor que indica si se escribe la nube de puntos y el valor de la casilla **Calcular las alturas automáticamente**. Con las formas 1 y 4 guarda el valor de la casilla **Crear un archivo LAS con el color de la imagen izquierda** y el de la casilla **Calcular las alturas automáticamente**. Con la forma 5 guarda el valor del parámetro `colored_point_cloud`. Con las formas 2 y 3, que no tienen el valor de la nube de puntos, conserva el valor guardado; con las formas 2, 3 y 5, que no tienen el valor de la casilla **Calcular las alturas automáticamente**, conserva el valor guardado. Las formas 2, 3 y 5 no usan los valores guardados: usan los parámetros escritos.

## Cálculo automático de las alturas

La orden calcula el intervalo de alturas de la zona, antes de determinar la zona y la rejilla del MDS, en estos casos:

* Con las formas 1 y 4, si la casilla **Calcular las alturas automáticamente** está activada al aceptar el cuadro de diálogo.
* Con la forma 2, que no tiene `min_height` ni `max_height`.

Las formas 3 y 5, y las formas 1 y 4 con la casilla desactivada, usan las alturas escritas y no ejecutan este cálculo.

El cálculo tiene tres etapas y se ejecuta en un cuadro de progreso que puedes cancelar:

1. **Intervalo de búsqueda.** Es el intervalo de alturas en el que la orden busca puntos del terreno:
   * Con una cámara cónica, va de −500 m a la mayor altura a la que el área común de las huellas de las dos imágenes en el terreno es al menos el 20 % del área de la menor de las dos huellas. La orden explora las alturas desde 9000 m hacia abajo en pasos de 100 m y afina el resultado en pasos de 10 m. Si ninguna altura mayor que −500 m cumple esa condición, la orden no encuentra puntos.
   * Con un satélite estereoscópico, es el intervalo de alturas que comparten los dos RPC, convertido a coordenada Z del terreno con la orientación absoluta (consulta [Valores propuestos](#valores-propuestos)).
2. **Puntos del terreno.** La orden busca puntos homólogos (puntos que identifica en las dos imágenes), con celdas de búsqueda de 64 m de lado, en el rectángulo envolvente de la zona del MDS dentro de la zona común de las dos imágenes a las alturas del intervalo de búsqueda. Con **Rectángulo**, la zona es el rectángulo escrito; con la línea cerrada, el interior de la línea. La orden reparte la búsqueda en bandas de norte a sur, que los hilos procesan en paralelo sin superar el número de hilos elegido.
3. **Intervalo de alturas.** Con al menos 100 puntos, el intervalo va del percentil 0,5 de las alturas de los puntos menos 20 m al percentil 99,5 más 30 m. Los percentiles se interpolan linealmente entre las alturas ordenadas. Con menos de 100 puntos, la orden no obtiene intervalo.

El intervalo calculado sustituye a las alturas en el resto de la orden: la orden calcula con él las huellas, la zona y el MDS, lo guarda para la siguiente ejecución como si lo hubieras escrito, y lo escribe en los parámetros de la orden cuando se usa la forma 1 (que los sustituye por los de la forma 3 o 5).

El cálculo tarda unos segundos: con un par aéreo de gran formato y 8 hilos, unos 3 s la lectura de los niveles de vista general de las imágenes y unos 7 s la búsqueda de puntos del terreno. Si el cálculo de las alturas ha leído los niveles de vista general, el cálculo del MDS no los vuelve a leer. Si cancelas el cálculo de las alturas, la orden muestra «Se ha cancelado el cálculo del MDS.» y termina sin calcular el MDS.

Si la búsqueda encuentra menos de 100 puntos:

* Con las formas 1 y 4, la orden muestra el mensaje «Se han encontrado menos de 100 puntos del terreno, y se necesitan al menos 100 para calcular el intervalo de alturas. Escribe la altura mínima y la máxima.» y abre otra vez el cuadro de diálogo con la casilla **Calcular las alturas automáticamente** desactivada y los demás valores que elegiste.
* Con la forma 2, la orden muestra el mensaje «Se han encontrado menos de 100 puntos del terreno, y se necesitan al menos 100 para calcular el intervalo de alturas. Añade a los parámetros min_height, max_height y thread_count.» y termina.

## Cálculo

1. Si la orden no tiene las alturas, las calcula (consulta [Cálculo automático de las alturas](#cálculo-automático-de-las-alturas)).
2. La orden determina la zona. La zona común de las dos imágenes es la envolvente convexa de la unión de dos intersecciones de las huellas de las dos imágenes en el terreno: la intersección a la altura mínima del intervalo de alturas y la intersección a la altura máxima. Si las huellas solo se solapan a una de las dos alturas, la zona común es la intersección a esa altura. Con **Zona común de las dos imágenes**, la zona es la zona común. Con **Rectángulo**, la zona es la intersección del rectángulo escrito con la zona común. Con la línea cerrada, la zona es el interior de la línea.
3. La orden crea una rejilla que cubre el rectángulo envolvente de la zona (con **Rectángulo**, el rectángulo escrito) y está alineada con los múltiplos del lado de celda: el borde oeste es el mayor múltiplo del lado de celda menor o igual que el este mínimo, y el borde norte es el menor múltiplo mayor o igual que el norte máximo. El ancho es el menor número entero de celdas que llega al este máximo, y el alto, el menor número entero de celdas que llega al norte mínimo.
4. Un cuadro de diálogo de progreso muestra las etapas del cálculo.
5. Cuando el cálculo finaliza correctamente, la orden intenta cargar el archivo GeoTIFF como archivo de referencia y muestra el informe del cálculo. La orden no carga la nube de puntos.

Al cargar el archivo GeoTIFF, con las formas 1 y 4 el programa puede mostrar el cuadro de parámetros de importación del formato si el importador lo pide. Este cuadro no aparece en modo desatendido ni si ya hay parámetros predeterminados guardados para el formato. Si cancelas el cuadro, el archivo no se carga y la orden muestra el informe igualmente. Con las formas 2, 3 y 5 no aparece ningún cuadro de parámetros de importación. Si el programa ya tiene cargado como archivo de referencia un archivo con la misma ruta y el mismo importador, muestra un aviso de error y no lo carga otra vez.

Mientras la orden tiene abierto el cuadro de parámetros o el de progreso, Digi3D.AI no ejecuta otras órdenes, no cambia de modelo ni ejecuta herramientas de los agentes de IA, y aplaza el cierre del programa hasta que termina la orden.

El origen del píxel de las imágenes se toma de la opción [Origen del píxel](/digi3d-ai/referencia/cuadros-de-dialogo/configuracion/ventana-fotogrametrica/origen-del-pixel.md).

### Cuadro de diálogo Calculando el MDS

La orden muestra un cuadro de progreso durante el cálculo de las alturas y otro durante el cálculo posterior del MDS.

* **Texto de la etapa**: etapa en curso. Las etapas del cálculo de las alturas son **Lectura de los niveles de vista general de las imágenes** y **Cálculo del intervalo de alturas de la zona**. Las etapas del cálculo del MDS son **Lectura de los niveles de vista general de las imágenes** (que termina de inmediato si el cálculo de las alturas ya los ha leído), **Detección del relleno de las imágenes** (consulta [Relleno de las imágenes](#relleno-de-las-imágenes)), **Cálculo de los puntos del terreno**, **Cálculo de las teselas del MDS** y **Escritura del GeoTIFF del MDS**.
* **Barra de la etapa** y **Progreso total**: progreso de la etapa en curso y del cálculo completo.
* **Cancelar** o **Esc**: solicita la cancelación, deshabilita el botón y cambia el título del cuadro a «Cancelando el cálculo del MDS...». El cuadro se cierra cuando el cálculo se detiene. **Enter** no cierra el cuadro.

La orden escribe el resultado en `<archivo>.tmp`, junto al archivo GeoTIFF indicado. Al finalizar correctamente el cálculo, la orden renombra `<archivo>.tmp` con la ruta del GeoTIFF indicado y sustituye el GeoTIFF de destino si ya existe. Si cancelas o el cálculo falla, el archivo GeoTIFF no cambia y se elimina `<archivo>.tmp`.

Si está activada la escritura de la nube de puntos, después de crear la rejilla y antes de calcular las alturas, la orden comprueba las dos condiciones siguientes. Si alguna condición falla, la orden muestra el error correspondiente y no inicia el cálculo de las alturas.

* El número de celdas de la rejilla (ancho por alto) no supera 4.294.967.295, el máximo de puntos de un archivo LAS 1.2. El número de celdas de la rejilla es una cota superior del número de puntos, porque la orden no genera puntos para las celdas sin altura ni para las celdas situadas fuera de la zona.
* Si el archivo LAS ya existe, se puede abrir para escribir. Si no se puede, por ejemplo porque está abierto en Digi3D.AI, la orden muestra el error de escritura de la nube con el motivo del sistema.

Con la forma 5 y `colored_point_cloud` igual a `1`, la orden sustituye el archivo LAS existente sin pedir confirmación, igual que el GeoTIFF.

Con la nube de puntos, la orden calcula el color de los puntos y los escribe en `<nube>.tmp` durante la etapa **Cálculo de las teselas del MDS**, cada vez que termina una fila de teselas. Al finalizar correctamente el cálculo, la orden renombra primero `<archivo>.tmp` con la ruta del GeoTIFF indicado y después `<nube>.tmp` con la ruta de la nube, y sustituye la nube de destino si ya existe. Si cancelas o el cálculo falla, la nube de destino no cambia y se elimina `<nube>.tmp`. Si falla el renombrado de la nube después del renombrado del GeoTIFF, el GeoTIFF queda escrito, la orden muestra el error de la nube y no carga el GeoTIFF.

### Relleno de las imágenes

Algunas imágenes tienen la zona con datos rodeada de píxeles de un color constante, el relleno; por ejemplo, una imagen girada al georreferenciarla tiene relleno blanco o negro alrededor del cuadrilátero con datos. La correlación encuentra alturas falsas sobre el relleno, así que la orden deja sin altura las celdas cuya proyección, o alguno de los cuatro puntos situados a 16 píxeles de esa proyección en la misma fila o columna, cae sobre el relleno.

En la etapa **Detección del relleno de las imágenes**, la orden lee el píxel de las cuatro esquinas de cada imagen a resolución completa. Si el valor de cada canal coincide en los cuatro píxeles, esos valores forman el color de relleno de la imagen; si no, la imagen no tiene relleno. En cada fila de una imagen con relleno, son relleno los píxeles del color de relleno contiguos al extremo izquierdo de la fila y los contiguos al extremo derecho. Un píxel del color de relleno rodeado de píxeles con datos, como una cubierta blanca, no es relleno. Una fila en la que todos los píxeles tienen el color de relleno es relleno entera. La orden lee la imagen solo desde cada extremo de la fila hasta el primer píxel con datos.

Durante la etapa **Cálculo de las teselas del MDS**, antes de escribir cada fila de teselas en el GeoTIFF y en la nube de puntos, la orden proyecta en las dos imágenes, con la geometría del par, el centro de cada celda con altura, a la altura de la celda. La celda queda sin altura si, en alguna de las dos imágenes, se cumple una de estas condiciones:

* La geometría no puede proyectar el centro de la celda.
* La proyección cae fuera de la imagen.
* La imagen tiene relleno y la proyección cae sobre el relleno, o alguno de los cuatro puntos situados a 16 píxeles de la proyección, en la misma fila o en la misma columna de la imagen, cae sobre el relleno. Un punto que queda fuera de la imagen no cuenta como relleno.

Con una imagen sin relleno, la orden solo comprueba que la proyección existe y cae dentro de la imagen.

### Celdas aisladas y grupos pequeños elevados

La correlación puede asignar una altura falsa a una celda que solo se ve en una de las dos imágenes; por ejemplo, a una celda del terreno que un edificio alto tapa en la otra imagen. En la nube de puntos, esas celdas aparecen como puntos sueltos por encima de los edificios. Después de comprobar la proyección de las celdas y antes de escribirlas en el GeoTIFF y en la nube de puntos, la orden aplica dos filtros, en este orden:

1. **Celdas aisladas**. Una celda queda sin altura si tiene menos de 60 celdas con altura a una distancia menor o igual que 10 veces el lado de celda. La distancia se mide en tres dimensiones entre los centros de las celdas. La orden aplica este filtro dos veces, y la segunda vez parte del resultado de la primera.
2. **Grupos pequeños elevados**. Un grupo está formado por celdas contiguas cuyas alturas se diferencian en 1 m como máximo. La orden compara cada grupo de menos de 40 m² con su entorno: las celdas de los grupos de 40 m² o más situadas a 10 m o menos, en este y en norte, de alguna celda del grupo. Las celdas del grupo quedan sin altura si la altura mínima del grupo supera la altura máxima del entorno en más de 10 m. Las celdas del grupo también quedan sin altura si la altura mínima del grupo supera la altura máxima del entorno en más de 4 m y, además, el entorno tiene un desnivel de más de 15 m, como ocurre junto a un edificio alto. Un grupo sin entorno conserva sus alturas.

Los filtros también pueden dejar sin altura celdas con alturas correctas de objetos pequeños y altos, como una farola, una grúa o la punta de un árbol. Los valores de los filtros no se pueden cambiar.

La orden no calcula la altura del terreno que un edificio tapa en una de las dos imágenes: esas celdas quedan sin altura en el MDS.

### Archivo GeoTIFF

* Ráster de 32 bits en coma flotante, con las alturas en metros, en teselas de 512 × 512 celdas (estas teselas del archivo no son las teselas de cálculo del informe), comprimido con Deflate. Si el MDS ocupa más de 2 GiB sin comprimir, el archivo usa el formato BigTIFF.
* Georreferencia: la esquina noroeste de la rejilla y celdas cuadradas de lado igual al lado de celda, con el código EPSG del SRC del terreno. Si el SRC vertical tiene código EPSG, el archivo contiene ese código y el metro como unidad vertical. El SRC vertical es el de la orientación absoluta, si esta tiene un SRC compuesto con parte vertical, o, si no, el SRC vertical del dibujo.
* Valor sin datos: -32767 (etiqueta `GDAL_NODATA`). Las celdas para las que el cálculo no obtiene altura contienen ese valor, también las que la orden deja sin altura por el relleno de las imágenes (consulta [Relleno de las imágenes](#relleno-de-las-imágenes)) y las que deja sin altura por estar aisladas o en grupos pequeños elevados (consulta [Celdas aisladas y grupos pequeños elevados](#celdas-aisladas-y-grupos-pequeños-elevados)). Con la zona común, con **Rectángulo** y con la línea cerrada, también contienen el valor sin datos las celdas cuyo centro queda fuera de la zona. Con **Rectángulo**, la rejilla cubre el rectángulo escrito y la zona es la intersección del rectángulo con la zona común de las dos imágenes, de modo que las celdas del rectángulo que quedan fuera de la zona común contienen el valor sin datos.
* Si el archivo se puede importar, se carga como archivo de referencia al terminar.

### Archivo LAS de la nube de puntos

La orden escribe la nube de puntos si se activa la casilla **Crear un archivo LAS con el color de la imagen izquierda** o si el parámetro `colored_point_cloud` de la forma 5 es `1`. En modo fotogrametría, Superficie mágica de MDTopX y de Lot Of Points usa la nube de puntos y su color para separar los edificios de la vegetación.

* Ruta: la ruta del GeoTIFF con la extensión `.las`; por ejemplo, `c:\mds\par.las` para `c:\mds\par.tif`. Si la ruta del GeoTIFF ya termina en `.las`, la orden añade `.las` al final.
* Formato: LAS 1.2 con registros de punto de formato 2 (coordenadas, clase y color rojo, verde y azul, RGB, con 16 bits por canal). Digi3D.AI, MDTopX y Lot Of Points leen este formato.
* Puntos: un punto por cada celda con altura del MDS, en el centro de la celda y a la altura de la celda. Las celdas sin altura no dan punto; con la zona común, con **Rectángulo** y con la línea cerrada, tampoco dan punto las celdas cuyo centro queda fuera de la zona. Los puntos están ordenados por filas de la rejilla, de norte a sur y, en cada fila, de oeste a este.
* Coordenadas: este, norte y altura en metros, guardados como enteros con una escala de 0,001 m. El desplazamiento de las coordenadas este y norte es la esquina noroeste de la rejilla redondeada hacia abajo al metro, y el de la altura es 0.
* Atributos: clase 1 (sin clasificar), retorno 1 de 1, intensidad 0.
* Color: la orden proyecta cada punto en la imagen izquierda con la geometría del par y calcula el color por interpolación bilineal de los cuatro píxeles más próximos de la imagen a resolución completa. En el borde de la imagen, los píxeles vecinos que quedan fuera se sustituyen por el píxel del borde. El color se guarda de 0 a 65535 por canal: con imágenes de 8 bits, el valor del píxel multiplicado por 257; con imágenes de más de 8 bits, el valor del píxel recortado al valor máximo de la imagen y escalado de modo que ese máximo es 65535. Con imágenes de un canal, el rojo, el verde y el azul son iguales. Si el punto se proyecta fuera de la imagen, o la geometría no lo puede proyectar, el punto se escribe con color 0.
* SRC: un registro GeoKeyDirectory con el código EPSG del SRC del terreno y, si el SRC vertical tiene código EPSG, ese código, con el metro como unidad horizontal y vertical, como el GeoTIFF; y un registro con la representación de texto del SRC en formato WKT (Well-Known Text) (el SRC compuesto si el SRC vertical tiene código EPSG).
* Tamaño: 26 bytes por punto. Un archivo LAS 1.2 admite como máximo 4.294.967.295 puntos.

### Informe final

Cuando el cálculo finaliza correctamente, la barra de mensajes muestra «MDS calculado» y un cuadro de mensaje muestra:

* Ruta del archivo GeoTIFF.
* Tiempo del cálculo, en segundos, desde la lectura de los niveles de vista general hasta la escritura del archivo, incluida la detección del relleno de las imágenes.
* Porcentaje de celdas de la rejilla con altura en el GeoTIFF. Las celdas que la orden deja sin altura al comprobar su proyección o al aplicar los filtros forman parte del total de celdas de la rejilla, pero no del número de celdas con altura.
* Número de teselas calculadas, divididas, descartadas y recalculadas. El cálculo divide la rejilla en teselas de 256 × 256 celdas.
  * Calculadas: teselas y subteselas calculadas. Una tesela recalculada cuenta una vez.
  * Divididas: teselas que el cálculo divide en cuatro subteselas porque el residuo máximo de la rectificación de la tesela supera el valor admitido o porque la estimación de memoria de la tesela supera el presupuesto de memoria.
  * Descartadas: teselas cuyo residuo máximo de rectificación supera el valor admitido y que no se pueden dividir. Sus celdas quedan sin altura.
  * Recalculadas: teselas y subteselas que el cálculo vuelve a calcular con el intervalo de alturas ampliado. El cálculo amplía un extremo del intervalo 30 m, sin salir del intervalo de alturas de la zona, si al menos el 3 % de las celdas con altura de la tesela está a 1 m o menos de ese extremo. Cada tesela se recalcula como máximo 3 veces.
* Número de puntos del terreno que la orden calcula antes de las teselas para acotar el intervalo de alturas de cada tesela.
* Intervalo de alturas de la zona, con su origen: si la orden lo ha calculado, el número de puntos del terreno con que lo ha calculado, los percentiles 0,5 y 99,5 de sus alturas y el tiempo del cálculo, en segundos; si lo has escrito, «escrito en el cuadro de diálogo» (formas 1 y 4 con la casilla **Calcular las alturas automáticamente** desactivada) o «escrito en los parámetros de la orden» (formas 3 y 5). El tiempo del cálculo de las alturas no está incluido en el tiempo del cálculo del MDS.
* Número de celdas sin altura porque, en alguna de las dos imágenes, su proyección no existe, cae fuera de la imagen o cae sobre el relleno, o porque alguno de los cuatro puntos situados a 16 píxeles de la proyección en la misma fila o columna cae sobre el relleno (consulta [Relleno de las imágenes](#relleno-de-las-imágenes)). Estas celdas tenían altura calculada antes de la comprobación.
* Número de celdas que los filtros han dejado sin altura por estar aisladas o en grupos pequeños elevados (consulta [Celdas aisladas y grupos pequeños elevados](#celdas-aisladas-y-grupos-pequeños-elevados)). Estas celdas tenían altura calculada antes de aplicar los filtros.
* Con la nube de puntos: ruta de la nube, número de puntos, número de puntos sin color (escritos con color 0) porque su proyección no existe o cae fuera de la imagen izquierda, y tiempo de cálculo del color y escritura de los puntos, en segundos, incluido en el tiempo del cálculo.

Si cancelas el cálculo, la orden muestra «Se ha cancelado el cálculo del MDS.» en la barra de mensajes y en un cuadro de mensaje.

## Errores

La orden muestra cada error en la barra de mensajes y en un cuadro de mensaje, salvo las excepciones que se indican después de la tabla. Los mensajes sobre una imagen añaden, en una línea nueva, el detalle del error si lo hay.

| Mensaje | Qué hacer |
| :--- | :--- |
| Para calcular un MDS, la licencia tiene que incluir el módulo de fotogrametría. | Utiliza una llave de protección con el módulo de fotogrametría. |
| Los parámetros de la orden no corresponden a ninguna de sus formas. | Escribe los parámetros de una de las cinco formas. |
| No hay ningún par estereoscópico cargado en la ventana fotogramétrica. | Carga un modelo en la ventana fotogramétrica. |
| El sensor del par cargado no permite calcular un MDS por correlación. | Utiliza un modelo de cámara cónica o de satélite estereoscópico. |
| La geometría seleccionada no es una línea cerrada con tres vértices como mínimo. | Selecciona una línea cerrada con tres vértices como mínimo y con superficie; la orden sigue pidiendo la línea. |
| El lado de celda tiene que ser mayor que 0. | Escribe un lado de celda mayor que 0. |
| Escribe solo el número del lado de celda, con punto decimal; por ejemplo, 0.25. | Escribe el lado de celda con punto decimal, no con coma, y sin la unidad ni otro texto. |
| El este y el norte mínimos del rectángulo tienen que ser menores que los máximos. | Corrige los límites del rectángulo. |
| La altura mínima tiene que ser menor que la máxima. | Corrige las alturas. |
| Se han encontrado menos de 100 puntos del terreno, y se necesitan al menos 100 para calcular el intervalo de alturas. Escribe la altura mínima y la máxima. | Desactiva la casilla **Calcular las alturas automáticamente** y escribe las alturas del terreno de la zona. La orden abre otra vez el cuadro de diálogo con la casilla desactivada. |
| Se han encontrado menos de 100 puntos del terreno, y se necesitan al menos 100 para calcular el intervalo de alturas. Añade a los parámetros min_height, max_height y thread_count. | Usa la forma 3 y escribe `min_height`, `max_height` y `thread_count`. |
| Escribe la ruta del archivo GeoTIFF del MDS. | Escribe la ruta en el cuadro de diálogo. |
| El número de hilos tiene que estar entre 1 y N, ambos incluidos. | Escribe un número de hilos entre 1 y el número de hilos del ordenador (N). |
| Las huellas de las dos imágenes no se solapan ni a la altura mínima ni a la altura máxima de la zona. | Comprueba las alturas mínima y máxima: la orden calcula las huellas de las imágenes a esas dos alturas. |
| El rectángulo no se solapa con la zona común de las dos imágenes. | Corrige los límites del rectángulo para que se solape con la zona común de las dos imágenes. |
| La rejilla del MDS no es válida: la zona no tiene superficie, o tiene más de 2.147.483.647 celdas de ancho o de alto. | Si la zona es muy grande, aumenta el lado de celda o reduce la zona. |
| No se puede abrir la imagen *nombre*: no existe, su formato no está admitido o está dañada. | Comprueba que la imagen existe y tiene un formato admitido. |
| La imagen *nombre* es un TIFF organizado en tiras, que el cálculo del MDS no lee. Conviértela a un TIFF teselado. | Convierte la imagen a un TIFF teselado. |
| No se puede leer la imagen remota *nombre*. | Comprueba la dirección de la imagen y la conexión con el servidor; el detalle del error aparece en la línea siguiente. |
| Falló la lectura de los datos de la imagen *nombre*. | Lee el detalle del error de la línea siguiente, si lo hay, y comprueba que la imagen no está dañada. |
| No se pudo escribir el GeoTIFF del MDS: *motivo* | Comprueba que la carpeta existe, que puedes escribir en ella y que hay espacio libre. |
| Error al calcular el MDS: *motivo* | Comunica el motivo al soporte de Digi21. |
| No hay memoria suficiente para calcular el MDS. | Cierra otros programas, reduce la zona o aumenta el lado de celda. |
| El cálculo del MDS se ha detenido porque falló la lectura de una imagen: *motivo* | Comprueba que las imágenes están accesibles y no están dañadas. |
| No se pudo escribir la nube de puntos LAS: *ruta*: *motivo* | Comprueba que la carpeta existe, que puedes escribir en ella y que hay espacio libre. Antes de calcular las alturas, la orden muestra este error si otro programa (por ejemplo, Digi3D.AI) impide abrir el archivo LAS existente para escritura: cierra el archivo en ese programa y ejecuta la orden otra vez. |
| La nube de puntos tiene más de 4.294.967.295 puntos, el máximo de un archivo LAS 1.2. Aumenta el lado de celda o reduce la zona. | Aumenta el lado de celda o reduce la zona. Antes de calcular las alturas, la orden muestra este error si el número de celdas de la rejilla supera 4.294.967.295. |
| El cálculo del MDS se ha detenido porque falló la lectura de la imagen izquierda para dar color a la nube de puntos: *motivo* | Comprueba que la imagen izquierda está accesible y no está dañada. El motivo es uno de los mensajes sobre una imagen de esta tabla. |
| No se puede calcular la correlación densa porque hay una orientación del modelo en curso. Termina o cancela la orientación. | Termina o cancela la orientación y vuelve a ejecutar la orden. |
| No se puede calcular la correlación densa porque está abierto el panel Modificar parámetros del modelo. Acepta o cancela los cambios. | Acepta o cancela los cambios del panel y vuelve a ejecutar la orden. |
| No se puede calcular la correlación densa porque está abierto el panel Ajuste en bloque de RPCs. Acepta o cancela el ajuste. | Acepta o cancela el ajuste del panel y vuelve a ejecutar la orden. |
| No se puede calcular la correlación densa porque el modelo no tiene cargadas las dos cámaras, la orientación relativa, la orientación absoluta y las dos imágenes. | Abre un modelo que tenga cargadas las dos cámaras, las dos orientaciones y las dos imágenes. |
| No se puede calcular la correlación densa porque al modelo le falta el RPC de alguna de las dos imágenes o la orientación absoluta. | Carga el RPC o la orientación absoluta que falta. |
| No se puede calcular la correlación densa porque la orientación interna de una cámara analógica del modelo no está calculada. Mide las marcas fiduciales de las dos imágenes. | Mide las marcas fiduciales. |
| No se puede calcular la correlación densa porque la orientación relativa del modelo no está calculada. | Calcula la orientación relativa. |
| No se puede calcular la correlación densa porque la orientación absoluta del modelo no está calculada, así que el modelo no está en coordenadas del terreno. | Calcula la orientación absoluta. |
| No se puede calcular la correlación densa porque la coordenada Z de cámara del origen del modelo no es finita o es cero. Revisa las orientaciones del modelo. | Revisa las orientaciones. |
| No se puede calcular la correlación densa porque las coordenadas del terreno del centro de proyección de una cámara no son válidas. Revisa las orientaciones del modelo. | Revisa las orientaciones. |
| No se puede calcular la correlación densa porque el sistema de referencia de coordenadas del terreno del modelo no es un sistema proyectado en metros con código EPSG. | Con un satélite estereoscópico, asigna a la orientación absoluta un SRC proyectado en metros con código EPSG o, si la orientación absoluta usa un SRC local o no tiene SRC, asigna al dibujo un SRC proyectado en metros con código EPSG. |
| No se puede calcular la correlación densa porque el sistema de referencia de coordenadas del terreno del modelo no es un sistema proyectado en metros con código EPSG. El sistema es el de la orientación absoluta o, si la orientación absoluta no define uno, el del dibujo o el del proyecto. | Con una cámara cónica, asigna a la orientación absoluta un SRC proyectado en metros con código EPSG o, si la orientación absoluta usa un SRC local o no tiene SRC, asigna al dibujo un SRC proyectado en metros con código EPSG. |
| No se puede calcular la correlación densa porque ocurrió un error inesperado al crear la geometría del par. | Comunica el error al soporte de Digi21. |
| No se puede calcular la correlación densa porque ocurrió un error inesperado al crear la geometría del par: *motivo* | Comunica el motivo al soporte de Digi21. |

Excepciones a la regla de que la orden muestra cada error en la barra de mensajes y en un cuadro de mensaje:

* El mensaje «La geometría seleccionada no es una línea cerrada con tres vértices como mínimo.» aparece solo en la barra de mensajes, y la orden sigue esperando la selección de la línea.
* Si el cuadro de diálogo **Crear MDS por correlación** no admite los valores, muestra un cuadro de mensaje con el error y permanece abierto. Esto ocurre con los mensajes «Escribe la ruta del archivo GeoTIFF del MDS.», «El lado de celda tiene que ser mayor que 0.», «El este y el norte mínimos del rectángulo tienen que ser menores que los máximos.» y «La altura mínima tiene que ser menor que la máxima.». Cuando los provoca el cuadro de diálogo, estos mensajes no aparecen en la barra de mensajes. Si el número de hilos no está entre 1 y el número de hilos del ordenador, el cuadro de diálogo muestra el mensaje estándar que pide un número entero entre esos dos valores. Con la casilla **Calcular las alturas automáticamente** activada, el cuadro de diálogo no comprueba las alturas.
* Después del mensaje «Se han encontrado menos de 100 puntos del terreno, y se necesitan al menos 100 para calcular el intervalo de alturas. Escribe la altura mínima y la máxima.», la orden no termina: abre otra vez el cuadro de diálogo **Crear MDS por correlación**.

## Características de la orden

| Tipo de orden | [Orden interactiva](/digi3d-ai/referencia/ordenes/ordenes-interactivas.md) |
| :--- | :--- |
| Repite automáticamente | No |
| Opción del menú donde aparece la orden | MDT/Crear MDS por correlación... |
| Barra de herramientas en la que aparece la orden | Triangulación |
| Extensión | DigiNG.OrdenesMDT.dll |
| Implementación | Nativa |
| Variables relacionadas | No tiene variables relacionadas |
| Órdenes relacionadas | [CREA\_DEM](/digi3d-ai/referencia/ventana-de-dibujo/ordenes/c/crea-dem.md) |
| Nombre interno | {082166F9-DF72-44F5-A637-EE0E41BD4972} |
