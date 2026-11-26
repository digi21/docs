# Clasificar regiones
<!-- id: clasificar-regiones -->

[Calcular](/mdtopx/fichas-de-herramientas/ficha-de-herramientas-imagen/imagen-calcular.md)

Esta herramienta divide una imagen en regiones y da a cada región una clase: calzada, acera, edificio, vegetación, agua… Después dibuja los polígonos de cada clase con su código. Además del color de la imagen, puede usar el infrarrojo cercano de otra imagen de la misma rejilla y la altura sobre el suelo de una nube de puntos, que es lo que separa una cubierta de la calzada o el césped de la copa de un árbol.

Se usa desde la vista de una imagen: una ortofoto o una imagen cónica.

![Cuadro de diálogo de Clasificar regiones](../../images/image-189.png)

## Cómo funciona

1. **Bandas.** La herramienta parte del color RGB de la imagen y le añade, si se piden:
   * el infrarrojo cercano (NIR) de otra imagen con el mismo tamaño en píxeles, como la imagen CIR de una cámara aérea, y con él el índice de vegetación NDVI;
   * la cota: la altura sobre el suelo de los puntos de una nube con el suelo clasificado (clase 2). En una ortofoto, cada píxel toma la altura del punto más alto que cae en él; en una imagen cónica, la del punto más cercano a la cámara de los que se ven desde ella. El suelo es una rejilla de 1 m con el punto de suelo más bajo de cada celda; bajo los edificios, toma la cota de la celda con suelo más cercana. Las ocultaciones se calculan igual que en [Asignar color RGB a puntos](../modulo-laser/editar/asignar-color-rgb-a-puntos.md). Los píxeles sin punto toman la altura del píxel con punto más cercano.
2. **Regiones.** Los píxeles se agrupan en regiones pequeñas con el mismo algoritmo que [Segmentar imagen](segmentar-imagen.md), con el color y la cota. Si se pide, las regiones vecinas se funden por escala, de la que menos aumenta la heterogeneidad a la que más, con todas las bandas y con la forma de la región (el método de Baatz y Schäpe de la segmentación multirresolución). Con más escala, las regiones son más grandes: una cubierta, un tramo de calle.
3. **Clases.** De cada región se calculan rasgos: la media y la desviación típica de cada banda, el tamaño, la compacidad y el alargamiento.
   * **Con muestras**: las regiones que tocan las muestras, de un dibujo o de una nube clasificada, enseñan al clasificador, y este clasifica las demás. Con pocas muestras por clase (menos de cinco regiones en alguna) se usan los k vecinos más cercanos; con más, un bosque aleatorio.
   * **Sin muestras**: las regiones se agrupan en el número de grupos que se pida con k-medias. Cada grupo sale con un código, GRUP01, GRUP02…, para que se le dé después el que corresponda.
4. **Polígonos.** Las regiones vecinas de la misma clase se unen, y las de menos superficie que la **Superficie mínima** pasan a la vecina con la que comparten más borde. Los polígonos cubren la imagen sin huecos ni solapes, como en Segmentar imagen.

Los píxeles negros o blancos puros unidos al borde de la imagen no tienen dato: lo que queda fuera de una ortofoto girada, por ejemplo. Los de dentro de la imagen, como una cubierta blanca saturada, sí tienen dato. Ninguna región mezcla píxeles con dato y sin dato, y las regiones sin dato no se clasifican ni dan polígono.

La herramienta necesita unos 100 bytes de memoria por píxel: una imagen aérea de 106 millones de píxeles, unos 11 GB. Si la memoria libre no basta, avisa antes de empezar y pregunta si se quiere seguir.

## Las clases y sus códigos

La tabla del cuadro relaciona cada clase LAS con el código de sus polígonos. Por defecto lleva las clases urbanas con los códigos del catálogo:

| Clase LAS | Código |
|---|---|
| 11 Calzada | LIMCAL |
| 64 Acera | LIMACE |
| 66 Otro asfalto | LIMOAS |
| 6 Edificación | HUELLA |
| 5 Vegetación alta | COPA |
| 4 Vegetación media | ARBUST |
| 3 Vegetación baja | ZVERDE |
| 2 Suelo | SUELO |
| 9 Agua | AGUA |

Las filas se pueden añadir, cambiar y quitar. **Por defecto** vuelve a poner la tabla del catálogo.

## Las muestras

Las muestras pueden salir de un dibujo o de una nube de puntos ya clasificada.

### De un dibujo

Las muestras se dibujan en un documento de dibujo con los códigos de la tabla, por ejemplo sobre la imagen puesta de fondo ([Imagen de fondo](../modulo-mms/imagen-de-fondo.md)):

* un polígono cerrado marca todos los píxeles que tiene dentro;
* una línea abierta marca los píxeles por los que pasa;
* un punto marca su píxel.

Una región da muestra de la clase con más píxeles de muestra en ella, si son al menos la mitad de sus píxeles de muestra. Basta con unas pocas muestras de cada clase, bien repartidas: en sombra y al sol, en las distintas calles y cubiertas.

### De una nube clasificada

Las muestras salen de los puntos de una nube clasificada, en LAS, LAZ o E57, que tienen las clases LAS de la tabla. Cada píxel toma la clase del punto que se ve en él, como en la cota: en una ortofoto, el más alto; en una imagen cónica, el más cercano a la cámara de los que se ven desde ella. Un punto de una clase que no está en la tabla tapa lo que tiene debajo, pero no da muestra: un coche sin clasificar sobre la calzada no da muestra de calzada. Los píxeles sin punto tampoco dan muestra.

Una región da muestra de una clase si al menos el 80 % de sus píxeles con punto, sea cual sea su clase, son de esa clase. Los píxeles con un punto de una clase que no está en la tabla cuentan en contra. Así solo enseñan las regiones claras, y el clasificador decide las mezcladas y las que no tienen puntos. Como la imagen tiene más resolución que la nube, los bordes entre clases quedan donde están en la imagen.

Las clases de la tabla que no están en la nube no salen nunca. Por ejemplo, si la nube tiene todo el suelo en la clase 2, la calzada (11) y la acera (64) no tienen muestras, y todo el suelo sale con el código de la clase 2.

Si la nube de las muestras es la misma que la de la cota, se lee una sola vez. Al elegir esta opción con el campo vacío, se propone la nube de la cota.

Para la cota o las muestras de una nube, la imagen tiene que ser una ortofoto o una imagen cónica.

## Resultados

* **Polígonos**: se abre un documento de dibujo nuevo, «Clases de» y el nombre de la imagen. El contorno exterior de cada polígono lleva el código de su clase, y sus islas, el código LIMINT. El dibujo lleva una tabla con una fila por polígono, y cada polígono tiene un atributo con su fila. Las columnas son:
  * `index`: número de la región.
  * `claseLAS`: clase LAS (-1 en los grupos sin muestras).
  * `grupo`: fila de la tabla de clases, o número del grupo.
  * `cPixel`: número de píxeles.
  * `mR`, `mG`, `mB` y, si están, `mNIR`, `mNDVI` y `mheight`: media de cada banda (la cota, en metros).
* **Imagen de clases**: si se marca **Abrir la imagen de clases**, se abre un documento de imagen nuevo con cada píxel del color de su clase LAS en la tabla de clases. En ella se pueden [picar clases](#picar-clases).
* **Informe**: si se escribe un nombre de fichero, se guarda un informe con las bandas, los parámetros, las muestras, el método de clasificación y, por clase, el número de polígonos y la superficie. Si el nombre acaba en `.html` o `.htm`, sale en HTML; si no, en texto. Por defecto se propone el nombre de la imagen seguido de `_clases.html`, en la carpeta de la imagen.

Los vértices se pasan a terreno como en [Segmentar imagen](segmentar-imagen.md#georreferencia-de-los-poligonos).

## Picar clases

En la imagen de clases se pueden corregir las clases a mano y recalcular sin volver a segmentar:

![Cuadro de diálogo de Picar clases](../../images/image-191.png)

1. Con la imagen de clases activa, pulse **Picar clases** (cinta Imagen, grupo Calcular). Se abre un cuadro con las clases de la tabla.
2. Elija una clase y pique en la imagen las regiones que son de ella. Cada región picada toma la clase y su color al momento. Con Ctrl + clic, la región pierde la clase picada.
3. **Recalcular** vuelve a clasificar todas las regiones con las muestras de la herramienta y las picadas. No vuelve a segmentar, así que es inmediato. Las regiones picadas conservan la clase que se les ha dado.
4. **Polígonos** genera un documento de dibujo nuevo con los polígonos de las clases de ahora, con su tabla, y vuelve a escribir el informe si se pidió uno. Si se ha picado algo después de recalcular, antes recalcula.

Las regiones que se pican son las de antes de unir las de la misma clase: un trozo de cubierta, de calle o de copa. Se puede empezar sin muestras (k-medias) y picar unas pocas regiones de cada clase: al recalcular, la clasificación pasa a hacerse con muestras y con los códigos de la tabla.

Picar clases solo funciona en la imagen de clases que acaba de crear la herramienta, mientras está abierta. Si se cierra, hay que volver a lanzar Clasificar regiones.

## Clases a la nube

Con la imagen de clases activa, **Clases a la nube** (cinta Imagen, grupo Calcular) pasa las clases de la imagen a los puntos de una nube de puntos abierta. Sirve, por ejemplo, para repartir el suelo de una nube aérea entre calzada, acera y otro asfalto, que en la imagen se distinguen por el color y en la nube no.

![Cuadro de diálogo de Clases a la nube](../../images/image-190.png)

1. Abra la nube que recibe las clases: un documento de dibujo con puntos.
2. Con la imagen de clases activa, pulse **Clases a la nube** y rellene el cuadro:
   * **Nube**: el documento abierto que recibe las clases.
   * **Clases de los puntos que pueden cambiar**: las clases LAS de los puntos que pueden tomar otra, separadas por comas. Por defecto, 2, 11, 64, 66: el suelo y los pavimentos. Los puntos de las demás clases (edificios, vegetación, ruido…) no cambian nunca.
   * **Clases que puede dar la imagen**: las clases de la tabla que pasan a los puntos. Por defecto, calzada (11), acera (64) y otro asfalto (66). Un punto que cae en una región de otra clase no cambia.
   * **Lejos de los bordes entre clases**: el punto solo cambia si todos los píxeles a esa distancia, en píxeles, son de la misma clase que el suyo. Así, un pequeño desajuste entre la nube y la imagen no da al punto la clase de la región vecina. Con 0, basta con su píxel.
   * **En una ortofoto, tapa a un punto otro más alto que**: en una ortofoto se ve lo que está más arriba. Un punto queda tapado si otro punto de la nube, en su píxel o en uno vecino, está más alto que esa altura, en metros: la calle bajo el tablero de un paso elevado o el suelo junto a un coche. Los puntos tapados no cambian.
3. Al terminar, un mensaje da cuántos puntos caen en la imagen, cuántos están tapados, cuántos son de las clases de origen, cuántos están en una región de una clase de destino y cuántos cambian de clase, por clase.

Los puntos toman la clase que se ve en la imagen de clases, con las regiones picadas. Si se ha picado algo después de recalcular, antes recalcula. En una imagen cónica, un punto se ve si no lo tapa la propia nube, con las ocultaciones de [Asignar color RGB a puntos](../modulo-laser/editar/asignar-color-rgb-a-puntos.md). El cambio se deshace en la nube con **Deshacer**.

Por defecto el suelo (2) no está entre las clases que puede dar la imagen: si las clases de la imagen se han calculado con las muestras de la misma nube, la imagen acierta menos que la nube en las clases que la nube ya tiene, y devolvería a suelo parte de la calzada. Lo que aporta la imagen es lo que la nube no distingue, como la acera o el otro asfalto: para eso, pique en la imagen de clases algunas regiones de esas clases y recalcule antes de pasarlas a la nube.

Las clases de la imagen tienen que tener una clase LAS. Si se clasificó sin muestras (grupos de k-medias), hay que picar antes alguna región de cada clase y recalcular.

## Parámetros

### Bandas

* **Infrarrojo cercano (NIR) de otra imagen de la misma rejilla**: la imagen con el infrarrojo. Tiene que tener el mismo tamaño en píxeles que la imagen.
* **Canal**: el canal de esa imagen que lleva el infrarrojo. En una imagen CIR suele ser el rojo (R).
* **Añadir el NDVI**: añade el índice de vegetación (NIR − R) / (NIR + R), con el rojo de la imagen.
* **Cota**: la nube de puntos, en LAS, LAZ o E57, con el suelo en la clase 2.
* **Un metro de cota pesa como**: los niveles de color (de 0 a 255) que vale un metro de altura al agrupar y fundir las regiones. Con 10, un metro de diferencia de altura cuenta como 10 niveles de diferencia de color.

### Regiones

* **Suavizado (sigma)**, **Escala (k)** y **Región mínima**: los de [Segmentar imagen](segmentar-imagen.md#parametros). Aquí conviene una escala menor que en Segmentar (200), porque después se funden las regiones.
* **Fundir por escala**: la escala de la fusión de regiones. Con más escala, regiones más grandes.
* **Peso de la forma**: de 0 a 0,9. Con 0 solo cuenta el color; con más, también la forma, y las regiones salen más compactas y con el borde más suave.

### Clases

* **Muestras de un dibujo con los códigos de la tabla**: el dibujo con las muestras.
* **Muestras de una nube con las clases LAS de la tabla**: la nube clasificada, en LAS, LAZ o E57.
* **Sin muestras: k-medias con … grupos**: el número de grupos, de 2 a 64. Sin muestras la tabla de clases no se usa.

### Resultados

* **Superficie mínima**: superficie en m² por debajo de la cual una región pasa a la vecina con la que comparte más borde. Con 0 no pasa ninguna.
* **Abrir la imagen de clases**: crea el documento de imagen con las clases.
* **Informe**: el fichero del informe. Si se deja vacío, no hay informe.
* **Valores por defecto**: pone los valores habituales en el cuadro. No cambia los ficheros ni la tabla de clases.

Vea también:

* [Segmentar imagen](segmentar-imagen.md)
* [NDVI](ndvi.md)
