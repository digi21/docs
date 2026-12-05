# Ejemplo 3: Movimiento de tierras entre dos cartografías
<!-- id: ejemplo3 -->

[Ejemplos](/mdtopx/ejemplos/)

Este ejemplo se abre desde el botón **?**, opción **Ejemplos**. En el cuadro de los ejemplos, el botón **Abrir datos iniciales** abre los ficheros de la carpeta *datos* y el botón **Abrir resultados esperados** abre los de la carpeta *resultados*.

* Categoría: Obra civil.
* Nivel: Intermedio.
* Duración: 15 minutos.

## Objetivo

Calcular el volumen de tierras movido en una zona comparando su cartografía en dos épocas, con los perfiles de la cubicación a lo largo de unas líneas.

## Ficheros iniciales

En la carpeta *datos*:

* *Terreno1.DXF*: la cartografía de la época anterior.
* *Terreno2.DXF*: la cartografía de la época posterior.
* *Limite.dxf*: el límite de la zona que se quiere cubicar.
* *Perfiles.dxf*: las líneas por las que se quieren los perfiles de la cubicación.

## Proceso

1. Abra los datos iniciales con el botón **Abrir datos iniciales** y active la ventana de *Terreno2.DXF*.
2. Triangule la cartografía posterior: pestaña **Herramientas MDT**, grupo **TIN**, botón **Triangular**. En el cuadro puede elegir qué líneas son de ruptura y cuáles entran en el modelo. Vea [Triangulación](../como/como-triangulacion.md).

   ![cuadro de diálogo Triangulación](../../images/pantalla1-ejemplo3.jpg)

3. Guarde la triangulación en la carpeta *datos* con el nombre que propone el programa (*Triangulación de Terreno2*).

   ![triangulación de Terreno2](../../images/pantalla3-ejemplo3.jpg)

4. Active la ventana de *Terreno1.DXF* y triangúlela igual que la anterior. Vea [Triangulación](../como/como-triangulacion.md).

   ![triangulación de Terreno1](../../images/pantalla2-ejemplo3.jpg)

5. Con la triangulación de *Terreno1* activa, calcule la cubicación: pestaña **Herramientas MDT**, grupo **Productos civil**, botón **Cubicación**. Indique como segundo modelo la *Triangulación de Terreno2* guardada en el paso 3 y como límite *Limite.dxf*. En la configuración de los perfiles de la cubicación, elija *Perfiles.dxf*. Vea [Cubicación](../como/como-cubicacion.md).

   ![cuadro de diálogo Cubicación](../../images/pantalla5-ejemplo3.jpg)

   ![cuadro de diálogo Perfiles de cubicación](../../images/pantalla4-ejemplo3.jpg)

6. Se abren la cubicación, los perfiles y su planta, y se escribe el informe. Compárelos con los resultados esperados (botón **Abrir resultados esperados**; los ficheros *.asc*, desde **Abrir carpeta**).

## Resultados esperados

* *Cubicación de Triangulación de Terreno1 y Triangulación de Terreno2*: los prismas de desmonte y terraplén.

  ![cubicación](../../images/pantalla7-ejemplo3.jpg)

* *Perfiles de Perfiles* y su planta: los perfiles de la cubicación.

  ![perfiles de la cubicación](../../images/pantalla6-ejemplo3.jpg)

  ![planta de los perfiles](../../images/pantalla8-ejemplo3.jpg)

* *Informe.asc*: el informe de la cubicación. El que se incluye da unos 8.315 m³ de terraplén y 21.018 m³ de desmonte; los suyos pueden variar según las líneas de ruptura y las opciones que elija.
* *Cubicacion Perfiles.asc*: las superficies de desmonte y terraplén de cada perfil.

En la carpeta *resultados* están *Triangulación de Terreno1.MDT*, *Triangulación de Terreno2.MDT*, *Informe.asc*, *Cubicacion Perfiles.asc* y *Planta de perfiles de Cubicación.KML*.
