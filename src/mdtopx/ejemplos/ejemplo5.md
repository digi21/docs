# Ejemplo 5: Curvado más denso a partir de otro curvado
<!-- id: ejemplo5 -->

[Ejemplos](/mdtopx/ejemplos/)

Este ejemplo se abre desde el botón **?**, opción **Ejemplos**. En el cuadro de los ejemplos, el botón **Abrir datos iniciales** abre el fichero de la carpeta *datos*. Este ejemplo no trae resultados para comparar: los obtiene usted al seguir el proceso.

* Categoría: Curvado.
* Nivel: Básico.
* Duración: 5 minutos.

## Objetivo

Obtener el curvado de una zona con equidistancia de 5 metros a partir de una restitución que solo tiene curvas cada 25 metros.

## Fichero inicial

En la carpeta *datos*:

* *78.bin*: la restitución fotogramétrica, en formato BIN de Digi.

## Proceso

1. Abra el dato inicial con el botón **Abrir datos iniciales**.
2. Triangule la restitución: pestaña **Herramientas MDT**, grupo **TIN**, botón **Triangular**. En el cuadro puede elegir qué líneas son de ruptura y cuáles entran en el modelo. Vea [Triangulación](../como/como-triangulacion.md).

   ![cuadro de diálogo Triangulación](../../images/pantalla1-ejemplo5.jpg)

3. Con la triangulación activa, calcule el curvado: pestaña **Herramientas MDT**, grupo **Productos civil**, botón **Curvado**, con equidistancia de 5 metros. Vea [Curvado](../como/como-curvado.md).

   ![cuadro de diálogo Curvado](../../images/pantalla3-ejemplo5.jpg)

## Resultados esperados

* *Triangulación de 78*: el modelo digital del terreno.

  ![triangulación de 78](../../images/pantalla2-ejemplo5.jpg)

* *Curvado de Triangulación de 78*: las curvas cada 5 metros, que siguen a las de 25 metros de la restitución. Puede guardarlo en BIN, DXF o DGN.

  ![curvado cada 5 metros](../../images/pantalla4-ejemplo5.jpg)
