# Ejemplo 4: Mapa de tintas hipsométricas
<!-- id: ejemplo4 -->

[Ejemplos](/mdtopx/ejemplos/)

Este ejemplo se abre desde el botón **?**, opción **Ejemplos**. En el cuadro de los ejemplos, el botón **Abrir datos iniciales** abre los ficheros de la carpeta *datos* y el botón **Abrir resultados esperados** abre los de la carpeta *resultados*.

* Categoría: Mapas y visualización 3D.
* Nivel: Básico.
* Duración: 10 minutos.

## Objetivo

Obtener el mapa de tintas hipsométricas (colores por altitud, con sombreado) de una cartografía, recortado por un límite.

## Ficheros iniciales

En la carpeta *datos*:

* *hoja1.DXF*: la cartografía.
* *limite.DXF*: el límite de la zona de la que se quiere el mapa.

## Proceso

1. Abra los datos iniciales con el botón **Abrir datos iniciales** y active la ventana de *hoja1.DXF*.
2. Triangule la cartografía: pestaña **Herramientas MDT**, grupo **TIN**, botón **Triangular**. En el cuadro puede elegir qué líneas son de ruptura y cuáles entran en el modelo. Vea [Triangulación](../como/como-triangulacion.md).

   ![cuadro de diálogo Triangulación](../../images/pantalla1-ejemplo4.jpg)

3. Con la triangulación activa, genere el mapa: pestaña **Herramientas MDT**, grupo **Productos ráster**, botón **Tintas Hipsométricas**. Configure la gama de colores, el sombreado y, como límite, *limite.DXF*. Vea [Mapa de tintas hipsométricas](../como/como-mapa-de-tintas-hipsometricas.md).

   ![cuadro de diálogo Tintas hipsométricas](../../images/pantalla2-ejemplo4.jpg)

4. Se abre una imagen con el mapa. Puede guardarla en TIFF, BMP o JPEG; el fichero *.ORT* y el *.TFW* la georreferencian. Compárela con el resultado esperado (botón **Abrir resultados esperados**).

## Resultados esperados

* *Triangulación de hoja1*: el modelo digital del terreno.

  ![triangulación de hoja1](../../images/pantalla4-ejemplo4.jpg)

* *Tintas hipsométricas de Triangulación de hoja1*: la imagen del mapa, con su *.ORT* y su *.TFW*.

  ![mapa de tintas hipsométricas](../../images/pantalla3-ejemplo4.jpg)

En la carpeta *resultados* están *Triangulación de hoja1.MDT* y la imagen *Tintas hipsométricas de Triangulación de hoja1.TIF*, con sus ficheros *.ORT* y *.TFW*.
