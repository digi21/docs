# Mapa de Tintas hipsométricas
<!-- id: mapa-de-tintas-hipsometricas -->

[Mapa de tintas hipsométricas](/mdtopx/desde-linea-de-comando/linea-de-comando-mapa-de-tintas-hipsometricas.md)

![Cuadro de diálogo Mapa de tintas hipsométricas](../../../images/image-63.png)

En este cuadro de diálogo aparecen los siguientes campos a rellenar:

* **Tamaño del píxel**: Tamaño en metros de los píxeles que formarán el mapa ráster de tintas hipsométricas. Cuanto más grande sea el tamaño del píxel peor calidad de imagen se obtendrá, aunque no es recomendable dar un tamaño demasiado pequeño por el aumento de espacio necesario en memoria y disco para el archivo.
* **Cota máxima y mínima**: Cota máxima y mínima del modelo digital, para ofrecer información al usuario para elaborar la tabla de intervalos de altura.
* **Nombre de la gama**: Nombre de la gama de colores a utilizar. Las tablas podrán ser añadidas, eliminadas o duplicadas con otro nombre, para ser utilizadas en diferentes archivos.
* **Valores por defecto**: Añade a la lista las gamas que trae el programa. No cambia las del usuario; si se ha modificado alguna de las del programa, recupera sus valores. Ver [Gamas por defecto](#gamas-por-defecto).
* **Tabla de intervalos de altura**: Se podrán establecer en esta tabla la relación entre colores y diferentes alturas. Los intervalos podrán ser Añadidos, Eliminados o Editados, para adaptarse al rango de cotas del documento. Aquellas superficies que sean superiores a la cota superior o menores a la cota inferior de esta tabla, no serán coloreadas.
* **Ajustar a rango de altitudes**: Existe la opción de poder ajustar una tabla de intervalos a unos límites de cota especificados por el usuario, mediante este [cuadro de diálogo](ajustar-a-rango-de-altitudes.md)
* [**Curva hipso**](../../otras-herramientas/curva-hipsometrica.md): Se podrá mostrar la distribución de superficies del fichero en función de la cota con el objetivo de poder diseñar mejor la gama de color.
* **Utilizar sombreado**: Si se selecciona esta opción, se generará un mapa de tintas hipsométricas combinado con un sombreado oblicuo del modelo digital, para representar con mayor realidad el relieve. El sombreado oblicuo será calculado con color negro. Para más información, ver la utilidad [Sombreado](/mdtopx/desde-linea-de-comando/linea-de-comando-sombreado.md).
* **Configurar rayo**: En el caso de elegir Utilizar sombreado, éstas podrán ser configuradas desde este [cuadro de diálogo](../sombreado/configurar-rayo.md)
* **Utilizar degradación entre tintas**: Esta opción indica al programa que promedie el valor de los colores para cada valor de altitud calculado, de tal forma, que se produce una transición entre los diferentes intervalos de color. Con esta opción se obtienen resultados visualmente aceptables, pero imposibilita saber el rango de altitudes en las que se encuentra un punto por el color, ya que no se producen colores puros, si no mezclas.
* **Grabar límites de los intervalos vectorialmente**: Esta opción permite al usuario grabar los límites entre los intervalos seleccionados vectorialmente, de tal manera, que se podrían colorear con algún otro programa, ya que se generar superficies cerradas. Se puede pulsar el botón a la derecha para indicar la ubicación del archivo. Este fichero podrá ser en formato de:
  * DIGI para lo cual se indicará la extensión BIN.
  * AutoCad para lo cual se indicará la extensión DXF.
  * MicroStation para lo cual se indicará la extensión DGN.
* **Fichero con límite**: Se podrá utilizar un fichero con el límite de la zona de la cuál se desea el mapa de tintas. El formato de este fichero puede ser BIN de DIGI, DXF de AutoCad, DGN de MicroStation o un fichero ASCII con las coordenadas que forman el límite. El límite podrá estar compuesto por una o varias líneas cerradas. En el caso del fichero ASCII sólo podrá ser leída una línea.

Para poder utilizar esta herramienta es necesario tener activo un documento de tipo modelo digital de triangulación.

## Gamas por defecto

Todas se reparten entre la cota mínima y la máxima del modelo digital, menos «Cotas absolutas», que tiene cotas fijas.

| Gama | Colores | Uso |
| --- | --- | --- |
| Relieve mundial | Verde, ocre, marrón y blanco | Relieve en general |
| Elevación | Turquesa, verde, amarillo, naranja, marrón y gris | Distinguir bien las cotas |
| Terreno | Azul, verde, amarillo, marrón y blanco | Como un mapa físico, con lo más bajo en azul |
| Mapa topográfico | Verdes, ocres y marrones suaves, y blanco | Fondo sobre el que se dibuja otra información |
| De azul a rojo | Azul, verde, amarillo y rojo | La habitual en nubes de puntos |
| Viridis | Morado, azul, verde y amarillo | La claridad crece con la cota; también vale para quien no distingue el rojo del verde |
| Grises, de negro a blanco | Grises | Impresión en blanco y negro |
| Cotas absolutas | Azules por debajo de la cota 0; verde, ocres, grises y blanco por encima | Comparar modelos de zonas distintas: cada color es siempre la misma cota |

## La gama se guarda con la imagen

Al guardar la imagen, la gama con la que se ha generado se escribe en su [archivo ORT](../../herramientas-para-imagenes/editar-orientacion-de-imagen.md), con la cota y el color de cada intervalo. Así se puede saber más adelante qué altitud representa cada color.

Si después se cambian los colores de la imagen (invertirlos, brillo, histograma, segmentar, clasificar u otro filtro), la gama se quita, porque ya no corresponde a lo que se ve. Al deshacer el cambio, vuelve.

## Ejemplo

Una buena gama para un fichero entre 0 y 950 metros combinado con sombreado sería:

| Cota | Rojo | Verde | Azul |
| ----- | ----- | ------ | ----- |
|  0    |  2    |  78    |  253  |
|  10   |  1    |  44    |  26   |
|  40   |  2    |  44    |  1    |
|  80   |  89   |  111   |  2    |
|  160  |  143  |  126   |  3    |
|  280  |  145  |  77    |  2    |
|  650  |  57   |  27    |  9    |
|  850  |  56   |  12    |  10   |
|  950  |  245  |  224   |  224  |

Esto significa que a la cota 0 se le asignará el color 2-78-253 (expresado en cantidad de rojo, verde y azul) y a la cota 10 se le asignará el color 1-44-26. A las cotas intermedias se les asignará un color progresivo entre estos límites.

Si hubiera valores menores de 0 o mayores de 950 metros, no se les asignaría ningún valor.
