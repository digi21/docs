# Pix4D
<!-- id: pix4d -->

La extensión **Pix4D** lee las orientaciones exteriores y la calibración de la cámara de dos archivos de texto que genera Pix4D:

* `*_calibrated_external_camera_parameters.txt`: orientaciones exteriores de las imágenes.
* `*_pix4d_calibrated_internal_camera_parameters.cam`: calibración de la cámara.

## Archivo de aerotriangulación

En el campo **Archivo de aerotriangulación**, selecciona el tipo **Archivos de calibración externa de Pix4D (\*_calibrated_external_camera_parameters.txt)**. La extensión solo lee archivos cuyo nombre termina en `_calibrated_external_camera_parameters.txt`.

Cada línea del archivo contiene el nombre del archivo de imagen, las coordenadas X, Y y Z del centro de proyección y los giros omega, phi y kappa. Digi3D.AI compara la primera palabra de cada línea con el nombre del archivo de imagen del modelo, con extensión, sin distinguir mayúsculas de minúsculas. Las líneas que no coinciden, como la de cabecera, y las que tienen menos de siete palabras no se leen.

Los giros están en grados sexagesimales y Digi3D.AI construye la matriz de rotación con el orden omega, phi, kappa. Esta extensión no usa la configuración del importador de centros de proyección y giros.

Ejemplo:

```
imageName X Y Z Omega Phi Kappa
IMG_0107.JPG 445210.123 4485012.456 245.678 0.1234 -0.5678 90.1234
IMG_0108.JPG 445230.321 4485013.654 246.012 0.2345 -0.4567 90.2345
```

La extensión no proporciona orientación absoluta.

## Cámara

El archivo de orientaciones exteriores no contiene la calibración de la cámara. Indica como archivo de cámara del modelo el archivo `*_pix4d_calibrated_internal_camera_parameters.cam` del mismo proyecto de Pix4D, o selecciónalo cuando Digi3D.AI lo pida (consulta [Cámara](../README.md#cámara)). En el cuadro de selección de cámara aparece como **Archivos de cámara Pix4D**.

Digi3D.AI lee del archivo de cámara:

* La primera línea, que debe empezar por `Pix4D camera calibration file`.
* La línea que empieza por `#Focal`, con el tamaño del sensor en milímetros escrito como *ancho*`x`*alto*`mm` (por ejemplo, `#Focal Length mm assuming a sensor width of 12.83x8.55mm`). Digi3D.AI calcula el tamaño del píxel dividiendo el ancho y el alto del sensor entre el ancho y el alto de la imagen en píxeles.
* Las líneas que empiezan por `F` (focal en milímetros), `Px` y `Py` (punto principal), `K1`, `K2` y `K3` (distorsión radial) y `T1` y `T2` (distorsión tangencial), con el valor a continuación. Digi3D.AI no distingue mayúsculas de minúsculas en estos nombres.

Ejemplo:

```
Pix4D camera calibration file 0
#Focal Length mm assuming a sensor width of 12.83x8.55mm
F 10.5
Px 6.41
Py 4.27
K1 -0.003
K2 0.01
K3 -0.008
T1 0.0001
T2 -0.0002
```

## Aviso sobre el signo de T2

Según nuestras mediciones, el signo de un término de la fórmula de distorsión que publica Pix4D, el que multiplica a `T2`, es incorrecto. Digi3D.AI aplica la fórmula tal como la publica Pix4D. La diferencia entre las posiciones de imagen calculadas con la fórmula publicada y con el signo corregido depende del valor de `T2`: en algunas cámaras es menor que un píxel y en otras alcanza decenas de píxeles en los bordes de la imagen y produce paralaje vertical.

Si la diferencia máxima es de 1,5 píxeles o más, Digi3D.AI muestra un aviso con esa diferencia al abrir un modelo (`.d3d`) o un proyecto (`.d3dprj`) que usa esa cámara, y ofrece crear un archivo de cámara de Digi3D (`.cam`) con el signo corregido:

* **Sí**: crea el archivo `*_digi3d.cam` en la carpeta del archivo de Pix4D y lo asigna como archivo de cámara al modelo, o a los modelos del proyecto que usan esa cámara. El archivo de Pix4D no se modifica.
* **No**: usa la cámara de Pix4D. Digi3D.AI no vuelve a preguntar por esa cámara hasta que reinicies el programa.
* **No volver a preguntar para esta cámara**: si respondes **No** con esta casilla activada, Digi3D.AI no vuelve a mostrar el aviso con esa cámara.

> Si ya has empezado a medir, lo dibujado cerca de los bordes de las imágenes con la cámara de Pix4D se verá desplazado respecto a la imagen al usar la cámara corregida.

Para volver a usar la cámara de Pix4D en un modelo, crea de nuevo el modelo con el archivo `*_pix4d_calibrated_internal_camera_parameters.cam`, o abre su `.d3d` con un editor de texto y escribe en los elementos `camera` y `cameraD` la ruta del archivo `*_pix4d_calibrated_internal_camera_parameters.cam`. Si Digi3D.AI muestra el aviso al abrir el modelo, responde **No** con la casilla **No volver a preguntar para esta cámara** activada.

Un modelo que estaba abierto cuando se creó el archivo de cámara corregido sigue usando la cámara de Pix4D hasta que lo cierres y lo vuelvas a abrir.

El aviso no aparece en los proyectos remotos, si el modelo toma la cámara del archivo de aerotriangulación ni si las imágenes que usan la cámara tienen tamaños distintos.

## Sistema de referencia de coordenadas

La extensión lee el sistema del archivo `.prj` con el mismo nombre que el archivo de orientaciones exteriores (`proyecto_calibrated_external_camera_parameters.prj`). Si el `.prj` no existe, Digi3D.AI muestra el cuadro [¿Quieres asignar uno?](../sistema-de-referencia-del-modelo.md#sistema-de-referencia-de-coordenadas-horizontal). La extensión no pregunta por el sistema vertical.

## Mensajes de error

* «No se pudo abrir el archivo: *archivo*»: Digi3D.AI no puede abrir el archivo de orientaciones exteriores.
* «No se ha localizado la orientación de la imagen *imagen* en el archivo *archivo*»: ninguna línea de siete palabras o más del archivo corresponde a la imagen izquierda o a la imagen derecha del modelo.
* «La primera línea del archivo no es "Pix4D camera calibration file"»: el archivo de cámara no es de Pix4D.
* «No se ha localizado la línea que comienza por "#Focal Length mm assuming a sensor width of" en el archivo *archivo*» y «La línea que comienza por "#Focal" no tiene el formato esperado (ancho x alto mm) en el archivo *archivo*»: falta el tamaño del sensor o no tiene el formato *ancho*`x`*alto*`mm`.
* «No se ha localizado la línea que indica…»: falta una de las líneas `F`, `Px`, `Py`, `K1`, `K2`, `K3`, `T1` o `T2` del archivo de cámara.
