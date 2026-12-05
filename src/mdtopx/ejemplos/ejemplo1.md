# Ejemplo 1: Curvado a partir de un taquimétrico
<!-- id: ejemplo1 -->

[Ejemplos](/mdtopx/ejemplos/)

Este ejemplo se abre desde el botón **?**, opción **Ejemplos**. En el cuadro de los ejemplos, el botón **Abrir datos iniciales** abre los ficheros de la carpeta *datos* y el botón **Abrir resultados esperados** abre los de la carpeta *resultados*.

* Categoría: Curvado.
* Nivel: Básico.
* Duración: 5 minutos.

## Objetivo

Obtener las curvas de nivel de una zona a partir de los puntos de un levantamiento taquimétrico, recortadas por el límite de la zona.

## Ficheros iniciales

En la carpeta *datos*:

* *Radia.pts*: puntos del taquimétrico en formato TopCal.
* *limite.DXF*: límite de la zona que se quiere curvar. Es una línea cerrada.

## Proceso

1. Abra los datos iniciales con el botón **Abrir datos iniciales**. Se abren dos ventanas: los puntos (*Radia.pts*) y el límite (*limite.DXF*). Active la ventana de *Radia.pts*.
2. Triangule los puntos: pestaña **Herramientas MDT**, grupo **TIN**, botón **Triangular**. Los puntos no tienen líneas de ruptura, así que basta con aceptar el cuadro. Se crea un modelo digital del terreno con multitud de triángulos. Vea [Triangulación](../como/como-triangulacion.md).

   ![cuadro de diálogo Triangulación](../../images/pantalla1-ejemplo1.jpg)

3. Con la ventana de la triangulación activa, calcule el curvado: pestaña **Herramientas MDT**, grupo **Productos civil**, botón **Curvado**. Indique la equidistancia y, como límite, el fichero *limite.DXF* de la carpeta *datos*. Vea [Curvado](../como/como-curvado.md).

   ![cuadro de diálogo Curvado](../../images/pantalla4-ejemplo1.jpg)

4. Compare su curvado con el resultado esperado (botón **Abrir resultados esperados**). Puede guardarlo en BIN, DXF o DGN.

## Resultados esperados

* *Triangulación de Radia*: el modelo digital del terreno, en el formato propio de MDTopX.

  ![triangulación de Radia](../../images/pantalla3-ejemplo1.jpg)

* *Curvado de Triangulación de Radia*: las curvas de nivel dentro del límite.

  ![curvado de la triangulación de Radia](../../images/pantalla5-ejemplo1.jpg)

En la carpeta *resultados* está el curvado esperado: *Curvado de Triangulación de Radia.BIN*.
