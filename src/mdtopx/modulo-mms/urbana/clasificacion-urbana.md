# Clasificación urbana
<!-- id: clasificacion-urbana -->

[Ficha de herramientas MMS Urbana](README.md)

Clasifica una nube de puntos urbana (calzada, acera, bordillo, fachadas, árboles, mobiliario, marcas viales, tapas, cables aéreos…) y genera las líneas de rotura y el inventario urbano como entidades vectoriales.

Funciona con un archivo de nube de puntos abierto o con un proyecto. Requiere licencia MMS.

## Qué genera

* **Líneas de rotura**: bordillo abajo y arriba, pie de fachada y rígola. Con un MMS también se generan los bordillos inferidos bajo los coches aparcados y el bordillo de una fila de coches.
* **Inventario urbano**: marcas viales (el eje de las lineales y el contorno de las superficiales), tapas de registro, alcorques, sumideros, troncos y copas de árbol, fachadas con sus puertas, ventanas, balcones y otros elementos, objetos (farolas, postes, bolardos, papeleras, bancos, vehículos, peatones, contenedores, barreras, vallas, señales) y cables aéreos. Las barreras y las vallas salen como una línea, su eje.
* **Clasificación de los puntos**: la clase LiDAR de cada punto de la nube. Ver [Barreras y vallas](#barreras-y-vallas).
* **Ortofotos de fachada** y **ortofoto del suelo** (opcionales): imágenes con el color o la intensidad de la nube, una por fachada sobre su plano vertical y una en planta del suelo. Ver [Ortofotos](#ortofotos).

Las líneas de rotura y el inventario se crean en un documento nuevo llamado *Clasificación urbana de …*. La clase de cada punto se escribe en la propia nube. Las ortofotos se escriben como archivos junto a la nube.

## El cuadro de diálogo

### Sensor

* **MMS de vehículo (por la calzada)**: un sistema móvil sobre un coche, que circula por la calzada.
* **Escáner SLAM a mano (también aceras)**: una mochila o un escáner de mano, con un recorrido más irregular que puede ir también por las aceras.
* **Trayectoria (opcional, solo MMS)**: el archivo con la trayectoria del vehículo. Puede ser un archivo de viales (se usa su trazado) o cualquier archivo que lea MDTopX. Se usa la línea más larga del archivo; si el archivo no tiene líneas (por ejemplo, las posiciones de las fotografías panorámicas), se usan sus puntos en el orden del archivo. Dos posiciones o vértices a más de 15 m se toman como un hueco de la trayectoria (el vehículo no grabó ahí), salvo en una línea cuando el tramo sigue en línea recta con el anterior y el siguiente (un eje de la calle dibujado con rectas largas). La trayectoria sirve para buscar las filas de coches aparcados y el lado de la vía de cada barrera y, en un proyecto, decide qué archivo se queda con cada tramo. Si la trayectoria pasa lejos de casi toda la calzada de la nube, MDTopX avisa al acabar, porque seguramente es la de otra calle.
* **Densidad (0: la estimada)**: los puntos por metro cuadrado en el suelo junto al sensor. Con 0, se estima a partir de la nube. Junto con el sensor, fija el tamaño del vóxel.
* **Intensidad comparable entre pasadas**: márquelo si la intensidad de los puntos es comparable entre haces y pasadas. No lo marque con sensores que no la calibran (por ejemplo, Velodyne).
* **Margen de contexto (proyecto SLAM)**: en un proyecto SLAM, cada archivo se procesa con los puntos de los demás que quedan a esta distancia de su límite. Solo se usa en proyectos con escáner SLAM.

### Umbrales

Todos en metros.

| Umbral | Por defecto | Significado |
|---|---|---|
| Altura máxima de árbol | 20 | No hay copas por encima de esta altura: lo que llega más alto con forma de pared es edificación. Tiene que ser 2 o más. |
| Altura mínima de copa | 2 | Lo que está por debajo no es copa de árbol (coches, personas). |
| Altura mínima de edificio | 3 | Una agrupación de edificación más baja no se clasifica como edificación. |
| Fondo de edificio | 30 | Por detrás del plano de la fachada, se clasifica como edificación hasta esta distancia. |
| Vuelo de elementos de fachada | 2 | Los elementos de fachada (balcones, toldos, aparatos de aire acondicionado) sobresalen del muro como mucho esto. Tiene que ser 100 o menos. |
| Altura de elementos de fachada | 2,2 | Los elementos de fachada están por encima de esta altura. |
| Altura mínima de cable | 3,5 | Los cables aéreos están, como poco, a esta altura sobre el suelo. |
| Largo mínimo de cable | 3 | Un cable aéreo mide esto o más. |
| Hueco de bordillo (MMS) | 12 | El bordillo se sigue a través de huecos (coches aparcados) de hasta esta longitud. Solo con MMS. |
| Paso de vóxel (0: auto) | 0 | El lado del vóxel. Con 0, el que corresponde al sensor y a la densidad. En un proyecto, con 0 se usa el menor de los de todos sus archivos. |
| Umbral de pintura (0: auto) | 0 | La intensidad de la pintura respecto a la del asfalto. Con 0, la calibrada para el MMS (o 1,6). |
| Profundidad bajo pavimento | 1 | Lo que queda más de esto por debajo del pavimento de alrededor se clasifica como «bajo el pavimento» (por ejemplo, un pozo). |

### Generar

* **Líneas de rotura**, **Inventario urbano**, **Clasificación de los puntos**: lo que se genera (ver arriba).
* **Conservar la clase de los puntos ya clasificados**: los puntos que ya tienen clase (distinta de 0, nunca clasificado, y de 1, sin clasificar) la conservan. Solo se clasifican los demás. Los puntos que quedan fuera de lo procesado también conservan su clase.
* **Añadir los puntos sintéticos del suelo que tapan los coches (MMS)**: se añaden a la nube puntos del suelo en las sombras de los coches aparcados, con su clase (calzada, acera, bordillo o suelo «inferidos»). Solo con MMS y con la clasificación de los puntos. No tienen color, pero sí tiempo GPS: el del coche u objeto que tapa ese suelo (el punto medido que no es suelo más cercano, a 5 m como mucho), para poder seleccionarlos por tiempo GPS junto con él. Se reconocen porque tienen número de retorno 0 (no son un eco del láser) y una de las clases inferidas. Si vuelve a clasificar la nube, los sintéticos de la vez anterior no se procesan ni se reclasifican; con esta casilla marcada, se sustituyen por los nuevos; sin ella, se conservan. Para poder reconocerlos, los puntos medidos de la nube tienen que tener número de retorno y las cuatro clases inferidas tienen que ser distintas de las demás clases de la tabla y de la 0. Si no se cumple, no se añaden puntos sintéticos.

* **Clasificar como ruido los puntos detrás de las fachadas, a través de las ventanas**: los puntos que el láser midió dentro de los edificios a través de las ventanas, los escaparates, las rejas y las puertas cerradas o entornadas pasan a la clase de ruido (la 7 por defecto, que se puede cambiar en **Clases LiDAR…**). También el suelo y las paredes de dentro. Para decidirlo se mira por dónde pasó el sensor: es interior lo que, desde cualquier punto de la trayectoria, queda detrás de una fachada. Por eso hace falta la trayectoria. El interior de los pasos por los que se puede entrar desde la calle y el suelo que se ve por un portón se quedan como estaban, igual que las terrazas y los balcones, la pared lateral de una esquina y lo que se ve por encima de una fachada (un tejado, un ático o la medianera del edificio de al lado). Sin esta casilla, los puntos de detrás de las fachadas que saldrían como edificación se clasifican como **Elemento de fachada**. Solo se usa con la clasificación de los puntos. Desactivada por defecto.
* **Ortofotos de fachada**: una ortofoto por fachada detectada. Desactivada por defecto.
* **Ortofoto del suelo**: una ortofoto en planta del suelo. Desactivada por defecto.
* **Color RGB** / **Intensidad**: el dato con que se pintan las ortofotos (las dos usan el mismo). Con intensidad, se pintan con la paleta de «Generar raster», y salen aunque la nube no tenga color.
* **Píxel** (0,05 m por defecto): el tamaño del píxel de las ortofotos.
* **Relleno máx. (0: sin rellenar)** (1 m por defecto): los huecos entre los puntos se rellenan si miden menos que esto. Con 0, no se rellenan.

Las tres últimas opciones solo se activan con alguna de las dos casillas de ortofotos marcada.

### Clases LiDAR… y Códigos vector…

Abren las tablas con la clase LiDAR de cada tipo de punto y el código vector de cada línea o elemento del inventario. Ver [Clases y códigos](clasificacion-urbana/clases-y-codigos.md).

## Un archivo

Abra la nube de puntos y pulse **Clasificación urbana**. La nube se clasifica en memoria. Si se clasifican los puntos, se puede deshacer (salvo en nubes muy grandes, de las que MDTopX no guarda copia).

## Generar otra vez las entidades y las ortofotos

Si corrige a mano la clase de algunos puntos de una nube ya clasificada, use el botón **Vectorial urbano**. Con esa clasificación, sin volver a clasificar los puntos, genera otra vez las líneas de rotura, el inventario urbano y, si se marcan, las ortofotos de fachada y la del suelo. Las fachadas salen solo de los puntos de las clases de edificación y de elementos de fachada: si quita esas clases a una parte de una fachada, esa parte deja de salir. Las ortofotos se escriben con los mismos nombres y sustituyen a las anteriores. Si ahora salen menos fachadas, las ortofotos que sobran no se borran.

## Un proyecto

Con un proyecto abierto, pulse **Clasificación urbana** y elija los archivos que se van a procesar. Los archivos se procesan uno a uno, para no cargar el proyecto entero en memoria.

* **Puntos de contexto**: cada archivo se procesa con puntos de sus vecinos, para que las superficies no se corten en el borde. Con MMS, se toman del archivo anterior y del siguiente los puntos del 10 % de la duración del archivo antes de su primer tiempo GPS y después del último (como en el Asfalto). Sin tiempo GPS, se toman los puntos de sus máximas ampliadas un 10 %. Con SLAM, se toman de los archivos que tocan su límite ampliado con el **margen de contexto**.
* **Reparto**: lo que queda en la zona común de dos archivos sale una sola vez. Con MMS y trayectoria, cada tramo de trayectoria es del archivo con más puntos cerca de él. Sin trayectoria (SLAM), cada celda de 1 m es del archivo con más puntos alrededor.
* **Paso de vóxel**: es el mismo para todos los archivos (el menor de los de cada uno), para que todos detecten lo mismo.
* **Salida**: la clase de cada punto se guarda en cada archivo (con licencia MMS). Las líneas de rotura y el inventario de todos se unen en un solo documento nuevo: las líneas que cruzan la frontera entre dos archivos se empalman y los contornos repetidos salen una vez.
* Con MMS, el proyecto se ordena por tiempo GPS antes de procesarlo, como en el Asfalto.
* Si algún archivo no se puede procesar, al final aparece la lista.

## Qué es fachada y qué es elemento de fachada

La fachada (**edificación**) es el plano que forma la mayor parte del muro. Lo que queda por delante o por detrás de él (balcones, miradores, cornisas, toldos, ventanas y puertas retranqueadas, y lo que se ve a través de ellas) se clasifica como **Elemento de fachada**.

* Si los pisos altos vuelan sobre la planta baja a lo ancho del edificio, la fachada de esos pisos es el plano del vuelo, y la de la planta baja, su propio muro. Una terraza metida en medio de esos pisos no cambia nada. Si la planta baja apenas tiene muro (unos locales de escaparate, los pilares de un soportal), hace falta la trayectoria del vehículo para saber en qué lado está la calle: sin ella, los pisos altos pueden quedar sin clasificar o como **Elemento de fachada**. En el lateral de un edificio que da a una calle por la que no pasó el vehículo, el lado de la calle se toma de la fachada con la que hace esquina, o de la que sigue su misma línea.
* Una fachada puede tener dos frentes: el de los pisos altos y el de una planta baja retranqueada, por ejemplo la de unos locales comerciales. Los dos son **edificación** si el muro de la planta baja está a 2 m como mucho por detrás y ocupa el 60 % de la fachada, u 8 m. Si los pilares y el escaparate van en dos planos, cuentan los dos. Un portal, un garaje o el cierre de un solo local son una entrada retranqueada: **Elemento de fachada**, igual que los toldos.
* Un mirador o una cornisa junto a un árbol se distingue de la copa por el color. En una nube sin color, o con los árboles sin hojas, puede salir como vegetación.
* En un soportal, los pilares, el techo y el fondo siguen como edificación, y lo que hay debajo no pasa a la clase de ruido. Las paredes y los pilares de dentro también son edificación: lo que sube seguido hasta el techo, y los pilares y los planos verticales de 1 m o más de ancho que pasan de 2,4 m de alto. Un soportal es un paso cubierto con dos o más pilares seguidos y tres o más huecos abiertos hasta el suelo. Un local con tres huecos seguidos hasta el suelo, en cuyos cristales no se haya medido nada, se trata igual: su interior no pasa a ruido. Con un solo pilar, o ninguno, es una entrada retranqueada: sus puertas y su armazón son **Elemento de fachada**.
* Lo que no forma un edificio ni un muro no se queda en edificación: el bordillo de una valla, un trípode, un cartel pequeño, las hojas de un árbol. Pasa a sin clasificar, o a **Elemento de fachada** si está con los muebles de un local. Se queda lo que llega a 3 m de alto y los muros, los muretes y las tapias de 2 m o más de largo que estén llenos desde el suelo. Un murete de menos de 0,6 m de alto que esté suelto, lejos de cualquier edificio, puede quedar sin clasificar.
* Las vallas publicitarias (un panel lleno sobre patas, de 3 m de alto o más) y los tótems (de 5 m de alto o más) tampoco son edificación: pasan a **Poste y otros** con sus patas y su estructura, y no se dibuja una fachada en ellos. Si tienen un edificio a menos de 3 m, pueden quedarse con él. El panel de flechas de la entrada de una glorieta, con su disco en el centro, es una **Señal**.
* Una fachada cuyo pie no se ve, porque lo tapa una tapia, un seto o una fila de coches, también se reconoce si mide 6 m o más de largo y 5,5 m o más de alto.
* Siguen como edificación lo que asoma por encima de una fachada (un ático, la medianera del edificio de al lado), la pared lateral de un edificio que se ve desde fuera y las paredes de las que no se ha podido medir la fachada, por ejemplo en el borde de la nube.

## Vegetación suelta

Solo se clasifican como **Vegetación** los puntos que forman un árbol, un seto, una mata o una franja de hierba. Los que no, cambian de clase:

* Los que están repartidos por un muro, o en alto y pegados a él, pasan a la clase de ese muro: edificación o elemento de fachada.
* Los pegados a un vehículo, o encima de él sin hueco (la parte alta de una furgoneta), pasan a **Vehículo**.
* Las manchas de vegetación mezcladas con puntos sin clasificar, a poca altura sobre la calzada o la acera, no son plantas: suelen ser un coche en marcha, una moto o un quiosco. Si están en la calzada y miden lo que un vehículo, pasan enteras a **Vehículo**, con lo que se ha medido dentro de él a través de las lunas y con los trozos suyos que habían salido como **Poste y otros**, si son menos que el resto; si no, quedan sin clasificar.
* Las superficies lisas no son plantas, aunque sean verdes: una persiana pintada, la chapa de un coche o una bionda. Pasan a la clase del vehículo o del muro que tocan; si no tocan ninguno, quedan sin clasificar. Un seto recortado con menos de 5 cm de rugosidad, medido solo por una cara, también puede quedar sin clasificar.
* Los demás puntos sueltos, en alto o junto al suelo, quedan sin clasificar.

La hierba de un borde, un seto bajo y un arbusto medidos con detalle se quedan en **Vegetación** aunque estén junto a un coche o en una mediana. Para distinguirlos hace falta color: en una nube sin color, la hierba lisa queda sin clasificar.

## Puntos sin clasificar que completan un objeto

Al final, los grupos de puntos sin clasificar que son parte de un objeto ya identificado pasan a su clase y a su agrupación:

* El brazo, la luminaria y la parte baja de una **farola**, y las cabezas de un **semáforo**. También una farola entera sin clasificar, si se ve el fuste y un brazo que acaba en una luminaria. Lo que hay de una rama encima del poste o de su brazo, y las cabezas pegadas a él que habían salido como vegetación, pasan también al poste, salvo que sigan en la copa de un árbol.
* Lo que está en el plano de una fachada, a **edificación**; y lo que vuela de ella, a **elemento de fachada**. También es edificación el muro que sigue en ese plano más allá del final de la fachada: por ejemplo, el peto de una nave que asoma por encima de un cuerpo más bajo.
* Lo que rodea un **vehículo** o un mueble, y la otra cara de una **barrera**.

Los cables, las ramas sin hojas, los toldos y lo que está apoyado en una fachada (una bicicleta, por ejemplo) quedan sin clasificar.

## Antenas y barandillas de las azoteas

Las antenas y las barandillas que asoman por encima de los edificios no forman una superficie. Se clasifican como **Elemento de fachada** (la 89 por defecto, que se puede cambiar en **Clases LiDAR…**), no como edificación:

* Una barandilla: los pasamanos de 13 cm de alto o menos y sus postes.
* Una antena: el mástil y lo que lleva sujeto (parabólicas y varillas), si mide 3 m o menos.

Solo cuenta lo que está a 3,5 m o más sobre el suelo y no tiene edificación por encima. Las chimeneas, los petos, los aleros, la barandilla de un balcón metido en la fachada y la carpintería de las ventanas se quedan en edificación. Con vóxeles de más de 8 cm no se buscan, porque una barandilla no se distingue.

## Barreras y vallas

Con MMS, se detectan las barreras a lo largo de la vía y junto a la calzada: quitamiedos (biondas), barreras de hormigón (New Jersey), también las de obra en bloques sueltos alineados, y pretiles de puente. Se clasifican como **Barrera**. Las vallas de malla y las barandillas a lo largo de la vía, de hasta 3 m de alto, se clasifican como **Valla**.

También se buscan las vallas y las barandillas de barrotes o de malla medidas a trozos, las que cruzan un arbusto o tienen un seto detrás y las de obra. Tienen que medir 5 m o más de largo y de 0,75 a 2,4 m de alto, con la cima a la misma altura, y dejar ver a través. El bordillo o el zócalo en que está la valla, de hasta 0,3 m de alto, va con ella. Un murete, una tapia o un seto recortado, que no dejan ver a través, no son vallas. Las de menos de 5 m y las muy curvas pueden quedar sin clasificar. Una tapia lejana, medida con muy pocos puntos, puede salir como valla.

Al otro lado de una barrera (el contrario a la trayectoria o, sin ella, al de más calzada) no hay calzada:

* La calzada pegada a la barrera por fuera pasa a **otro suelo**, salvo que mida 3 m o más de ancho (la otra calzada, tras la barrera de una mediana). La acera pegada, igual, salvo que mida 1,5 m o más.
* Hasta 30 m por fuera, la calzada y la acera de un terreno que no es pavimento (se reconoce por dos de estas tres señales: no es plano, es rugoso, tiene color de tierra) pasan a **otro suelo**. Una calle o una senda pavimentada que llega hasta la barrera se queda como está.

Las barreras alineadas una tras otra, con huecos de hasta 10 m, se tratan como una sola.

## Ortofotos

Las ortofotos salen de la nube de puntos con la clasificación de esta misma herramienta: cada píxel toma el color medio (o la intensidad media) de los puntos que caen en él. Los huecos entre los puntos (por ejemplo, entre las pasadas de un MMS) se rellenan interpolando entre los píxeles de alrededor, como en «Generar raster»: se triangulan los píxeles con dato y se rellenan los huecos que quedan dentro de un triángulo con todos los lados más cortos que el **Relleno máx.** Lo que queda sin dato es **transparente**: los archivos son GeoTIFF con canal alfa. MDTopX muestra la transparencia en negro; los programas que leen el canal alfa la muestran transparente.

Con **Intensidad**, cada ortofoto se pinta con la paleta de «Generar raster»: de rojo (la intensidad más baja de esa ortofoto) a magenta (la más alta).

Al terminar, la ventana de resultados indica cuántas ortofotos de cada tipo se han escrito y dónde. Si la nube no está guardada en disco, no se escriben (no hay carpeta donde ponerlas) y se avisa.

### Ortofotos de fachada

Una por cada fachada que detecta la clasificación, sobre el plano vertical de la fachada y vista desde la calle (no sale en espejo). Solo se usan los puntos clasificados como **edificación** y como **elemento de fachada** (balcones, toldos, aparatos de aire acondicionado…), de modo que no salen los árboles ni los coches que hay delante: lo que tapan queda como hueco (relleno si es más pequeño que el **Relleno máx.**).

Se escriben en la carpeta **`fachadas`** junto a la nube, como `<nombre de la nube>_fachada_NNN.tif`. Son GeoTIFF con la georreferencia sobre el plano de la fachada (la matriz de transformación del modelo, con la coordenada Z). MDTopX las abre como imágenes sobre un plano: cargadas como imagen de referencia, se ven en 3D en su sitio. Otros programas SIG solo leen la parte en planta de esa georreferencia, así que en ellos una fachada vertical sale como una línea.

### Ortofoto del suelo

Una ortofoto en planta del suelo, con los puntos de las clases del suelo a la vista: calzada, acera, bordillo, otro suelo, marcas viales (lineales y superficiales), tapas de registro y sumideros, alcorques y rejillas de pozo. No se usan los puntos sintéticos (no tienen color) ni lo que está bajo el pavimento (el fondo de un pozo). Los coches, árboles y farolas no salen: lo que tapan queda como hueco.

Se escribe en la carpeta **`suelo`** junto a la nube, como `<nombre de la nube>_suelo.tif`, con su `.ORT` y su `.TFW`. La esquina de la imagen está en un múltiplo del píxel, así que, en un proyecto, las ortofotos de los distintos archivos (una por archivo, con su zona) encajan sin solaparse.

Se puede cargar como textura del modelo digital del terreno con [Cargar texturas](../../modulo-virtualand/cargar-texturas/README.md) e [integrarla en él](../../modulo-virtualand/integrar-texturas.md).

Una calle muy grande y densa puede necesitar mucha memoria para rellenar los huecos de la ortofoto del suelo. Si no hay memoria suficiente, la ortofoto del suelo no se genera y la clasificación sigue.

## Limitaciones

* Los puntos sintéticos se añaden sin color (RGB 0, 0, 0).
* La resolución real de las ortofotos es la del vóxel de la clasificación (por ejemplo, 7 cm), aunque el píxel sea más pequeño.
* Las ortofotos reproducen los defectos del color de la nube: con un MMS es habitual que el suelo bajo un coche tenga el color del coche, porque la cámara no lo veía.
* Si la clasificación toma por edificación parte de un árbol pegado a la fachada, ese trozo sale en la ortofoto de fachada.
* Se procesa la nube entera; no se tiene en cuenta la selección.
* Tras una barrera, la arena compacta y lisa, sin color de tierra, puede quedar como calzada: no se distingue del pavimento.
