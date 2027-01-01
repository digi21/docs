# Mapa de Pendientes
<!-- id: mapa-de-pendientes -->

[Mapa de pendientes](/mdtopx/como/como-mapa-de-pendientes.md)

![Cuadro de diálogo Mapa de pendientes](../../images/image-67.png)

En este cuadro de diálogo aparecen los siguientes campos a rellenar:

* **Tamaño del píxel**: Tamaño en metros de los píxeles que formarán el mapa ráster de pendientes. Cuanto más grande sea el tamaño del píxel peor calidad de imagen se obtendrá, aunque no es recomendable dar un tamaño demasiado pequeño por el aumento de espacio necesario en memoria y disco para el archivo.
* **Nombre de la gama**: Nombre de la gama de colores a utilizar. Las tablas podrán ser añadidas, eliminadas o duplicadas con otro nombre, para ser utilizadas en diferentes archivos.
* **Valores por defecto**: Añade a la lista las gamas que trae el programa. No cambia las del usuario; si se ha modificado alguna de las del programa, recupera sus valores. Ver [Gamas por defecto](#gamas-por-defecto).
* **Tabla de intervalos de pendientes**: Se podrán establecer en esta tabla la relación entre colores y diferentes pendientes. Los intervalos podrán ser Añadidos, Eliminados o Editados. La pendiente se indicará en grados sexagesimales.
* **Utilizar sombreado**: Si se selecciona esta opción, se generará un mapa de pendientes combinado con un sombreado oblicuo del modelo digital, para representar con mayor realidad el relieve. El sombreado oblicuo será calculado con color negro. Para más información, ver la utilidad [Sombreado](../como/como-sombreado.md).
* **Configurar rayo**: En el caso de elegir Utilizar sombreado, éstas podrán ser configuradas desde este [cuadro de diálogo](sombreado/configurar-rayo.md)
* **Utilizar degradación entre tintas**: Esta opción indica al programa que promedie el valor de los colores para cada valor de pendiente calculado, de tal forma, que se produce una transición entre los diferentes intervalos de color. Con esta opción se obtienen resultados visualmente aceptables, pero imposibilita saber el rango de pendientes en las que se encuentra un punto por el color, ya que no se producen colores puros, si no mezclas.
* **Grabar límites de los intervalos vectorialmente**: Esta opción permite al usuario grabar los límites entre los intervalos seleccionados vectorialmente, de tal manera, que se podrían colorear con algún otro programa, ya que se generar superficies cerradas. Se puede pulsar el botón a la derecha para indicar la ubicación del archivo. Este fichero podrá ser en formato de:
  * DIGI para lo cual se indicará la extensión BIN.
  * AutoCad para lo cual se indicará la extensión DXF.
  * MicroStation para lo cual se indicará la extensión DGN.
* **Fichero con límite**: Se podrá utilizar un fichero con el límite de la zona de la cuál se desea el mapa de pendientes. El formato de este fichero puede ser BIN de DIGI, DXF de AutoCad, DGN de MicroStation o un fichero ASCII con las coordenadas que forman el límite. El límite podrá estar compuesto por una o varias líneas cerradas. En el caso del fichero ASCII sólo podrá ser leída una línea.

Para poder utilizar esta herramienta es necesario tener activo un documento de tipo modelo digital de triangulación.

## Gamas por defecto

| Gama | Cortes en grados | Uso |
| --- | --- | --- |
| Pendientes | 2, 5, 10, 15, 30 y 50 | Colores muy distintos entre sí |
| De verde a rojo, cada 5 grados | Cada 5, hasta 45 | Pendiente en general |
| Clases de la FAO | 0,11; 0,29; 0,57; 1,15; 2,86; 5,71; 8,53; 16,70 y 30,96 | Terrenos llanos y uso agrícola. Son los cortes de la FAO: 0,2; 0,5; 1; 2; 5; 10; 15; 30 y 60 % |
| Clases geomorfológicas | 2, 5, 15, 35 y 55 | Mapas geomorfológicos |
| Terreno de aludes | 30, 35, 40, 45 y 50 | Laderas donde se pueden producir aludes; por debajo de 30, en blanco |
| Grises, de blanco a negro | Cada 10 | Impresión en blanco y negro |

Si se quiere ver cada clase con un solo color, hay que desmarcar **Utilizar degradación entre tintas**.

## La gama se guarda con la imagen

Al guardar la imagen, la gama con la que se ha generado se escribe en su [archivo ORT](../herramientas-para-imagenes/editar-orientacion-de-imagen.md), con la pendiente y el color de cada intervalo. Así se puede saber más adelante qué pendiente representa cada color.

Si después se cambian los colores de la imagen (invertirlos, brillo, histograma, segmentar, clasificar u otro filtro), la gama se quita, porque ya no corresponde a lo que se ve. Al deshacer el cambio, vuelve.
