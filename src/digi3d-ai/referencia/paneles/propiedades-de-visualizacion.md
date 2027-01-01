# Propiedades de visualización
<!-- id: propiedades-de-visualizacion -->

![Panel Propiedades de visualización](../../../images/panel-propiedades-de-visualizacion.png)

Este panel modifica cómo se dibujan las imágenes y los vectores en la ventana fotogramétrica activa.

Si el contenido del panel no cabe en su altura, el panel muestra una barra de desplazamiento vertical. Mientras la barra está visible, la rueda del ratón sobre las listas desplegables cerradas, los controles deslizantes y los cuadros numéricos desplaza el panel y no modifica los valores de esos controles.

## Campos

* **Intercambiar ojos**: muestra la imagen izquierda al ojo derecho y la imagen derecha al ojo izquierdo.
* **Mostrar imágenes**: si se desactiva, la ventana fotogramétrica solo dibuja los vectores. Los controles de radiometría se deshabilitan.
* **Imágenes a las que aplicar el cambio**: imágenes a las que se aplican el brillo, el contraste, la gamma, el negativo, los tonos de gris, la interpolación bilineal, el escalado de color y los controles de la sección [Bandas](#bandas): **Ambas imágenes**, **Imagen izquierda** o **Imagen derecha**.
* **Brillo**: de -100 a 100. El valor predeterminado es 0.
* **Contraste**: de -100 a 100. El valor predeterminado es 0.
* **Gamma**: de 0 a 300, en centésimas (100 equivale a una gamma de 1,0). El valor predeterminado es 100.
* **Predeterminar**: devuelve el brillo a 0, el contraste a 0 y la gamma a 100, activa la interpolación bilineal y vuelve a la combinación de bandas **Color natural**. No cambia el [orden de las bandas](#orden-de-las-bandas).
* **Negativo**: invierte los colores de las imágenes.
* **Tonos de gris**: dibuja las imágenes en escala de grises.
* **Interpolación bilineal**: suaviza los píxeles al ampliar la imagen. Si se desactiva, cada píxel se dibuja como un cuadrado de color uniforme.
* **Escalar color**: número de bits significativos de las imágenes de 16 bits por banda. Digi3D.AI multiplica el valor de cada píxel para que ocupe el rango completo de 16 bits. Por ejemplo, con **Imagen de 11 bits** cada valor se multiplica por 32. Con **No escalar color** no se modifica. Con **Automático**, el valor predeterminado, Digi3D.AI calcula el contraste de cada imagen al cargar el modelo. En una imagen de 8 bits por banda no modifica los valores. En una imagen de 16 bits por banda, como las de los satélites o las de ICEYE, lee una ventana central de hasta 1024 × 1024 píxeles del nivel piramidal más pequeño, calcula el percentil 1 y el percentil 99,5 de cada banda y dibuja cada banda entre esos dos límites: los valores iguales o inferiores al percentil 1 se ven negros, y los iguales o superiores al percentil 99,5, con la intensidad máxima. El brillo no recupera el detalle de esos valores. El cálculo no cuenta los píxeles con todas las bandas a 0, con todas las bandas a 65535 o con la banda de transparencia a 0. Si algún nivel piramidal de la imagen no tiene 16 bits por banda o no tiene todas las bandas, Digi3D.AI multiplica todas las bandas por un mismo factor: calcula el número de bits del percentil 99,5 de los valores de píxel distintos de 0, limita ese número al intervalo de 9 a 16 bits, ambos incluidos, y obtiene el factor a partir de ese número.
* **Color de fondo**: color de las zonas de la ventana fotogramétrica que no cubre ninguna imagen.
* **Mostrar vectores**: dibuja las entidades de los archivos de dibujo sobre las imágenes.
* **Mostrar puntos medidos**: dibuja los puntos medidos en las orientaciones.
* **Mostrar solo puntos comunes**: dibuja solo los puntos medidos en las dos imágenes del modelo. Se habilita al activar **Mostrar puntos medidos**.
* **Color de los puntos medidos**: color de los círculos con los que la ventana fotogramétrica dibuja los puntos medidos. El color elegido se aplica a todas las ventanas fotogramétricas sin volver a cargar el modelo y conserva la transparencia definida en **Configuración**.
  * **De apoyo**: color de los puntos de apoyo y, en el sensor satelital, también de los puntos de paso. Con un panel de orientación abierto, es además el color de las cruces de los puntos medidos que no están seleccionados. El selector **De apoyo** modifica el mismo color que la opción [Puntos de apoyo](../cuadros-de-dialogo/configuracion/puntos-medidos/puntos-de-apoyo.md) de **Configuración**.
  * **De aerotriangulación**: color de los puntos de aerotriangulación del sensor de cámara cónica. El selector **De aerotriangulación** modifica el mismo color que la opción [Puntos de aerotriangulación](../cuadros-de-dialogo/configuracion/puntos-medidos/puntos-de-aerotriangulacion.md) de **Configuración**.
* **Mostrar puntos calculados**: dibuja las marcas de los puntos calculados mientras hay abierto un panel de orientación, como [Ajuste en bloque de RPCs](../ventana-fotogrametrica/sensores/rpc/ajuste-en-bloque-de-rpcs.md), [ORI\_ABSOLUTA](../ventana-fotogrametrica/ordenes/o/ori-absoluta.md) u [ORI\_NUBE](../ventana-fotogrametrica/ordenes/o/ori-nube.md). Desactiva la casilla si las marcas tapan la zona de la imagen en la que tienes que colocar el índice. Digi3D.AI mantiene el mismo estado de activación en **Mostrar puntos calculados** del panel **Propiedades de visualización** y en **Mostrar los puntos calculados** de los paneles de orientación.

Digi3D.AI guarda el brillo, el contraste, la gamma, el negativo, el escalado de color y la interpolación bilineal en el registro del usuario, y los aplica al abrir la siguiente ventana fotogramétrica. Digi3D.AI también guarda en el registro del usuario el estado de **Mostrar puntos calculados** y los dos colores de los puntos medidos.

## Bandas

Esta sección elige qué bandas de las imágenes se dibujan en los canales rojo, verde y azul de la ventana fotogramétrica. La orden [COMBINACION\_DE\_BANDAS](../ventana-fotogrametrica/ordenes/c/combinacion-de-bandas.md) también cambia la combinación.

La sección admite imágenes TIFF, ECW (*Enhanced Compression Wavelet*), JPEG 2000 y NITF (*National Imagery Transmission Format*) con dos o más bandas que no sean de transparencia. Los controles **Combinación**, **Rojo**, **Verde** y **Azul** están deshabilitados en estos casos:

* **Mostrar imágenes** está desactivado.
* Alguna de las imágenes seleccionadas en **Imágenes a las que aplicar el cambio** tiene una sola banda que no es de transparencia o está en otro formato, como MrSID, JPEG, WMS (*Web Map Service*) o WMTS (*Web Map Tile Service*).
* El sensor dibuja sus propios datos: [PointCloud](../ventana-fotogrametrica/sensores/point-cloud.md), [Modelos 3D](../ventana-fotogrametrica/sensores/modelos-3d.md) u [Ortofoto estereoscópica](../ventana-fotogrametrica/sensores/ortofoto-estereoscopica.md).
* Los archivos de niveles piramidales de un NITF (`imagen.ntf.2`, `imagen.ntf.4`, etc.) tienen un número de bandas distinto del de la imagen. En ese caso, Digi3D.AI lee como máximo tres bandas. Para elegir entre todas las bandas, borra esos archivos.

### Combinaciones

| Combinación | Canal rojo | Canal verde | Canal azul |
| :--- | :--- | :--- | :--- |
| **Color natural** | Banda roja | Banda verde | Banda azul |
| **Falso color infrarrojo** | Infrarrojo 1 | Rojo | Verde |
| **Agua y costa** | Verde | Azul | Costa |
| **Una banda en grises** | La banda elegida | La banda elegida | La banda elegida |
| **Personalizada** | La banda elegida en **Rojo** | La banda elegida en **Verde** | La banda elegida en **Azul** |

* **Color natural** es la combinación predeterminada. Una imagen de dos bandas se dibuja en gris con la primera. Si Digi3D.AI no identifica las bandas roja, verde y azul, dibuja las tres primeras bandas; en un NITF sin compresión JPEG 2000, las bandas 3, 2 y 1.
* **Falso color infrarrojo** usa la banda **Infrarrojo 2** si la imagen no tiene **Infrarrojo 1**.
* **Una banda en grises** usa la lista **Rojo**, cuya etiqueta cambia a **Banda**.
* **Personalizada** habilita las listas **Rojo**, **Verde** y **Azul**. Cada elemento muestra el número y la función de la banda, por ejemplo **5 · Rojo**, o **Banda 3** si la banda no tiene una función identificada. La banda de transparencia no aparece en las listas.

La lista **Combinación** solo ofrece las combinaciones que admiten todas las imágenes seleccionadas. **Personalizada** necesita tres bandas que no sean de transparencia.

Al seleccionar **Una banda en grises** o **Personalizada**, el panel recupera las últimas bandas que has elegido en las listas para esa combinación en la misma ventana fotogramétrica. Si no has elegido bandas para la combinación que seleccionas, o si alguna de las bandas recordadas no se puede dibujar en todas las imágenes seleccionadas, el panel selecciona las bandas que se están dibujando en la imagen seleccionada o, con **Ambas imágenes**, en la izquierda. Con **Ambas imágenes**, si las bandas que se están dibujando en la imagen izquierda no se pueden dibujar en las dos imágenes, el panel selecciona otras bandas de la imagen izquierda: con **Una banda en grises**, la primera que se puede dibujar en las dos y que cambia las bandas dibujadas en alguna de ellas; con **Personalizada**, las del color natural.

La combinación guarda la función de cada banda elegida. Con **Ambas imágenes**, Digi3D.AI busca en la imagen derecha una banda con la misma función que la banda elegida en la imagen izquierda, aunque ocupe otra posición. Si la imagen derecha no tiene esa función y su banda de la misma posición está sin identificar, dibuja esa banda; en otro caso, dibuja la imagen derecha en color natural. Una banda sin función identificada se elige por su número. Si a una imagen le falta una banda de **Falso color infrarrojo** o de **Agua y costa**, esa imagen se dibuja en color natural. Con **Ambas imágenes**, las listas de bandas muestran las de la imagen izquierda. Si las dos imágenes tienen combinaciones distintas y alguna no se dibuja en color natural, la lista **Combinación** no muestra ningún elemento seleccionado.

La combinación pertenece a la ventana fotogramétrica: se conserva al cambiar de modelo en esa ventana y no se guarda al cerrarla.

La combinación elegida solo cambia lo que se dibuja. La correlación, la [Z automática](../ventana-fotogrametrica/ordenes/z/z-automatica.md), el modelo digital de superficies (MDS) de [CREA\_MDS](../ventana-de-dibujo/ordenes/c/crea-mds.md) y la ortofoto de [CAL\_ORTO](../ventana-de-dibujo/ordenes/c/cal-orto.md) usan las bandas del color natural. La ortofoto conserva todas las bandas de la imagen.

Con la disposición estereoscópica de anáglifo, el panel muestra el aviso **Con el anáglifo, cada ojo recibe bandas distintas. Activa «Tonos de gris» para ver el relieve.** cuando alguna imagen seleccionada se dibuja con **Falso color infrarrojo**, **Agua y costa** o **Personalizada** y **Tonos de gris** está desactivado.

### Orden de las bandas

La lista **Orden de las bandas** corrige la función que Digi3D.AI asigna a cada banda de una imagen. Úsala si Digi3D.AI asigna funciones incorrectas a las bandas de una imagen, por ejemplo si el rojo y el azul aparecen intercambiados.

El elemento **Automático** usa las funciones que indican los metadatos de la imagen o, si no las indican, las que Digi3D.AI supone. La lista muestra cuál de los dos casos se aplica, por ejemplo **Automático (BGRN, supuesto)** o **Automático (RGBN, según los metadatos)**. Las letras indican la función de cada banda en el orden del archivo: R (rojo), G (verde), B (azul), N (infrarrojo cercano) y A (transparencia). En una imagen de cuatro bandas sin metadatos, Digi3D.AI supone BGRN (azul, verde, rojo, infrarrojo) en los NITF y con los sensores de satélite RPC (coeficientes polinómicos racionales), y RGBN (rojo, verde, azul, infrarrojo) en los demás casos y en los TIFF declarados como RGB.

Las opciones dependen del número de bandas de la imagen:

| Bandas | Opciones además de **Automático** |
| :--- | :--- |
| 2 | **Gris y transparencia**, **Dos bandas** |
| 4 | **RGBN**, **BGRN**, **RGB y transparencia**, **Sin identificar** |
| 8 | **WorldView**, **Sin identificar** |
| Otro número, a partir de 3 | **Sin identificar** |

Para corregir el orden de las bandas de una imagen:

1. Selecciona **Imagen izquierda** o **Imagen derecha** en **Imágenes a las que aplicar el cambio**.
2. Selecciona el orden en la lista **Orden de las bandas**.

La lista está habilitada cuando hay una sola imagen seleccionada y **Mostrar imágenes** está activado.

Digi3D.AI guarda el orden en el registro del usuario para esa imagen y lo aplica cada vez que la abre. La ruta del archivo identifica la imagen; en una imagen remota, la dirección sin los parámetros de acceso. Si mueves o renombras el archivo, la corrección no se aplica. Digi3D.AI no modifica la imagen. Para eliminar la corrección, selecciona **Automático**.

Digi3D.AI aplica el orden corregido en cada ventana fotogramétrica abierta que muestra esa imagen. Lo usan el color natural y las demás combinaciones, la correlación, la Z automática, [CREA\_MDS](../ventana-de-dibujo/ordenes/c/crea-mds.md) y [CAL\_ORTO](../ventana-de-dibujo/ordenes/c/cal-orto.md).

## DEM

Esta sección dibuja sobre las imágenes los puntos de un modelo digital de elevaciones (DEM). Con llave de protección, solo aparece si en el registro del usuario hay un alias de alguna de estas órdenes de DEM: guardar DEM, proyectar DEM, proyectar línea sobre DEM, mover Z sobre DEM, deshacer cambios del DEM, detectar errores del DEM o revisar DEM. Con licencias de software, solo aparece si el equipo tiene la licencia del editor de DEM. Los controles de la sección DEM están deshabilitados si la ventana de dibujo no tiene cargado un DEM en formato TIFF.

* **Mostrar puntos de DEM**: dibuja los puntos del DEM en la ventana fotogramétrica.
* **Distancia entre puntos**: distancia entre los puntos dibujados. El desplegable ofrece de 1 a 40 veces el tamaño de celda del DEM. Al cargar el DEM se selecciona 40 veces el tamaño de celda.
* **Escalar distancia en función del zoom**: multiplica la distancia entre puntos por el factor de reducción de la imagen que se está dibujando. Al alejar el zoom, los puntos se dibujan más separados.
* **Color del DEM**: color de los puntos.
* **Tamaño de los puntos**: tamaño de los puntos, de 1 a 10.
* **Mostrar triángulos**: dibuja el DEM con triángulos.
* **Mostrar errores del DEM**: dibuja un cuadrado en los nodos del DEM cuya cota difiere más que la tolerancia de la altura de la superficie calculada por correlación. El lado del cuadrado mide 3 píxeles más que el de los puntos del DEM. Los errores se dibujan aunque **Mostrar puntos de DEM** esté desactivada. En las zonas con muchos errores juntos, Digi3D.AI dibuja solo el de mayor diferencia de cada grupo de nodos; al acercar el zoom, cada grupo contiene menos nodos y se dibujan más errores.
* **Color de los errores**: color de los cuadrados que marcan los errores.
* **Tolerancia (m)**: diferencia máxima permitida, en metros, entre la cota de un nodo del DEM y la altura de la superficie calculada por correlación. El nodo se marca como error si la diferencia supera la tolerancia. El valor nuevo se aplica al pulsar Intro o al salir del cuadro de texto, sin volver a calcular la superficie.
* **Mostrar malla de revisión**: dibuja, en la ventana fotogramétrica y en la ventana de dibujo, la malla con la que se marcan las zonas del DEM ya revisadas. Las celdas marcadas se rellenan con el color de la malla y una opacidad del 30 %. En la ventana fotogramétrica, la malla solo se dibuja con los sensores cónico y satelital.
* **Color de la malla**: color de los lados de las celdas y del relleno de las celdas marcadas.

**Mostrar errores del DEM**, **Color de los errores** y **Tolerancia (m)** están deshabilitados hasta que se detectan los errores del DEM cargado en la ventana de dibujo activa. Después de cargar otro DEM hay que detectar los errores del DEM nuevo.

**Mostrar malla de revisión** y **Color de la malla** están deshabilitados si el DEM cargado en la ventana de dibujo activa no tiene malla de revisión. Digi3D.AI guarda la malla en la carpeta del DEM, en un archivo cuyo nombre es el del DEM seguido de `.revision.json`, y la carga al abrir el DEM. Si Digi3D.AI no puede escribir en la carpeta del DEM, guarda la malla en `%LOCALAPPDATA%\Digi21\Digi3D.NET\RevisionDelMdt`.

Digi3D.AI guarda en el registro del usuario el color y el tamaño de los puntos, el color de los errores, la tolerancia, el color de la malla y si están activadas las casillas **Escalar distancia en función del zoom**, **Mostrar triángulos**, **Mostrar errores del DEM** y **Mostrar malla de revisión**.

## Mostrar el panel

Selecciona la opción del menú **Ventana fotogramétrica/Propiedades de visualización...**.

## Ejemplo

Consulta [Cambiando la radiometría de las imágenes de la ventana fotogramétrica](../../primeros-pasos/comenzando-a-utilizar-digi3d.ai/comenzando-con-la-ventana-fotogrametrica/cambiando-radiometria-ventana-foto.md).
