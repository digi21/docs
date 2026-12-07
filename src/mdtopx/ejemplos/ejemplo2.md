# Ejemplo 2: Perfiles longitudinales y transversales de una traza
<!-- id: ejemplo2 -->

[Ejemplos](/mdtopx/ejemplos/)

Este ejemplo se abre desde el botón **?**, opción **Ejemplos**. En el cuadro de los ejemplos, el botón **Abrir datos iniciales** abre los ficheros de la carpeta *datos* y el botón **Abrir resultados esperados** abre los de la carpeta *resultados*.

* Categoría: Obra civil.
* Nivel: Intermedio.
* Duración: 10 minutos.

## Objetivo

Obtener los perfiles longitudinales y transversales de una traza sobre el modelo digital del terreno de un taquimétrico, con la cubicación del movimiento de tierras de la traza.

## Ficheros iniciales

En la carpeta *datos*:

* *Radia.pts*: puntos del taquimétrico en formato TopCal.
* *Linea.DXF*: la traza, calculada en gabinete, con sus coordenadas X, Y, Z de proyecto.

## Proceso

1. Abra los datos iniciales con el botón **Abrir datos iniciales** y active la ventana de *Radia.pts*.
2. Triangule los puntos: pestaña **Herramientas MDT**, grupo **TIN**, botón **Triangular**. Los puntos no tienen líneas de ruptura, así que basta con aceptar el cuadro. Vea [Triangulación](../como/como-triangulacion.md).
3. Con la ventana de la triangulación activa, calcule los perfiles: pestaña **Herramientas MDT**, grupo **Productos civil**, botón **Perfiles**. Elija como traza el fichero *Linea.DXF* de la carpeta *datos* y active las opciones que quiera ver: guitarras, **Sacar rasantes** (la cota de proyecto de la traza; sin ella no hay movimiento de tierras ni informe), perfiles transversales y cubicación de la traza. La traza se sale un poco del terreno levantado: si MDTopX avisa de que no todos los perfiles entran dentro de los límites del MDT, conteste **Sí**. Vea [Perfiles](../como/como-perfiles.md).

   ![cuadro de diálogo Perfiles](../../images/pantalla1-ejemplo2.jpg)

   ![cuadro de diálogo Perfiles transversales](../../images/pantalla2-ejemplo2.jpg)

   ![cuadro de diálogo de configuración de la guitarra](../../images/pantalla3-ejemplo2.jpg)

4. Al terminar se muestra el movimiento de tierras (desmonte y terraplén) y se abren los documentos que haya pedido: perfil longitudinal, transversales, la traza proyectada, el terreno con la traza y la cubicación. Además se escriben en disco el informe y los transversales en formato ASCII.
5. Compare sus resultados con los esperados (botón **Abrir resultados esperados**). Los ficheros *.asc* se pueden abrir con cualquier editor de texto desde **Abrir carpeta**.

## Resultados esperados

* *Perfiles de Linea*: el perfil longitudinal, con su guitarra.

  ![perfil longitudinal](../../images/pantalla4-ejemplo2.jpg)

* *Transversales de Linea*: los perfiles transversales.

  ![perfiles transversales](../../images/pantalla5-ejemplo2.jpg)

* *Proyección de Linea*: la planta de la traza proyectada sobre el terreno.

  ![traza proyectada](../../images/pantalla6-ejemplo2.jpg)

* *Traza de Linea* y *Cubicación de Linea*: el terreno con la traza y la cubicación entre los dos.

  ![terreno con la traza](../../images/pantalla7-ejemplo2.jpg)

  ![cubicación de la traza](../../images/pantalla8-ejemplo2.jpg)

* *Informe.asc*: por cada transversal, su PK y las superficies y volúmenes de desmonte y terraplén.
* *Transver.asc*: los transversales en el formato de TopCal (distancia al eje y cota).

En la carpeta *resultados* están *Proyección de Linea.BIN*, *Informe.asc* y *Transver.asc*.
