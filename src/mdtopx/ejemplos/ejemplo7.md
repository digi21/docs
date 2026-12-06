# Ejemplo 7: Vuelo sobre un modelo digital y vídeo
<!-- id: ejemplo7 -->

[Ejemplos](/mdtopx/ejemplos/)

Este ejemplo se abre desde el botón **?**, opción **Ejemplos**. En el cuadro de los ejemplos, el botón **Abrir datos iniciales** abre los ficheros de la carpeta *datos*. Este ejemplo no trae resultados para comparar: el vídeo lo genera usted al seguir el proceso.

* Categoría: Mapas y visualización 3D.
* Nivel: Básico.
* Duración: 10 minutos.

## Objetivo

Recorrer en 3D un modelo digital de elevaciones y grabar un vídeo en el que la cámara sigue una trayectoria.

## Ficheros iniciales

En la carpeta *datos*:

* *radia.DEM*: el modelo digital de elevaciones.
* *Trayectoria para radia.BIN*: la línea que debe seguir la cámara.
* *7780.DEM* y *NORTE-50.DEM*: otros dos modelos para practicar la vista 3D. Ábralos desde **Abrir carpeta**.

## Proceso

1. Abra los datos iniciales con el botón **Abrir datos iniciales** y active la ventana de *radia.DEM*.
2. Gire y acerque el modelo con el ratón para verlo en 3D.
3. Genere el vídeo: pestaña **VirtuaLand**, grupo **Generar vídeo**, botón **Generar vídeo**. Indique el archivo de salida (en la carpeta del ejemplo), las imágenes por segundo y el tamaño. En **Configuración** elija **Cargando trazado desde archivo** con el fichero *Trayectoria para radia.BIN* de la carpeta *datos*, proyectado sobre el modelo con una altura sobre el terreno y un cabeceo para que la cámara mire hacia abajo. Vea [Generar vídeo](../modulo-virtualand/generar-video.md).
4. Abra el vídeo AVI desde **Abrir carpeta**.

## Resultados esperados

* Un vídeo AVI con el vuelo de la cámara a lo largo de la trayectoria.
