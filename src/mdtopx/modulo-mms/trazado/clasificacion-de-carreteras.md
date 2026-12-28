# Clasificación de carreteras
<!-- id: clasificacion-de-carreteras -->

[Trazado](./)

Clasifica la nube de una carretera tomada con un sistema de cartografía móvil (MMS) y, si se pide, genera su vectorial y la base de datos de su inventario. Sustituye a las herramientas [Suelo](clasificar-suelo-de-trazado.md), [Asfalto](clasificar-lineas-de-vial.md), [Líneas vial](buscar-lineas-de-vial/) e [Inventario carreteras](buscar-objetos-en-el-trazado.md) con una sola lectura de la nube.

Detecta los elementos siguientes:

* la calzada, los arcenes (de la línea de borde continua a la barrera o al borde de la plataforma), las marcas viales (lineales y superficiales), el otro asfalto (accesos, apartaderos; también con una marca vial o un parcheo más oscuro dentro), la mediana (entre las dos calzadas), las cunetas, los taludes y el resto del suelo;
* los vehículos sobre la calzada (también uno visto solo por un costado y uno que va a la velocidad del sensor, que sale estirado); el asfalto que se ve por debajo de ellos, calzada;
* los pasos superiores y los túneles;
* los pórticos y banderolas de señalización, con los pilares que los sostienen;
* las barreras: las biondas (con la pantalla de protección de motoristas de debajo de la valla, si la llevan, y las de doble
  altura; también los trozos que, vistos desde el suelo, parecen un muro, si van unidos y alineados con la bionda) y los muros
  (New Jersey, pretiles);
* las farolas, las señales y los carteles sobre postes (también una farola pegada a un seto o tras una bionda y una señal con dos placas giradas);
* los bolardos (las balizas cilíndricas de plástico que separan los carriles) y los hitos de arista;
* los cables aéreos (las líneas eléctricas y telefónicas que cruzan la carretera o van a lo largo), solo con la clase de sus
  puntos: no van al vectorial ni a la base de datos;
* la vegetación baja y el ruido bajo el suelo.

La mediana, las cunetas, los taludes, el otro asfalto y el resto del suelo toman en cada sitio lo más abundante en 5 m a lo
largo de la carretera: así no salen a rayas.

Una cuneta con un trozo sin reconocer en medio, de 60 m o menos, sigue por él si la hondonada también sigue; un apartadero, un
acceso o un paso a ras, no. Donde llega hasta ella el asfalto de un ramal, acaba en él. El borde del pavimento, con tierra o con el hormigón de la cuneta, no es una marca vial.

Lo de detrás de la barrera del borde es suelo, cuneta o talud, salvo que sea una calzada o un ramal: con una línea pintada de
20 m o más, unido a la plataforma en una nariz, de 6 m o más de ancho, que sale a ella por un hueco de la barrera o que sigue
en su plano, liso, 6 m o más (la calzada de enfrente, tras la mediana). La berma al pie de un desmonte, de 1,5 m o menos, es
talud.

Si se pide, rellena con puntos sintéticos los huecos que dejan en la calzada los vehículos. Un hueco que linda con el terreno,
como el triángulo de entre dos calzadas, se rellena de suelo (o de mediana), con la cota interpolada entre sus dos lados.

Solo cambia lo que tiene que ver con la carretera: fuera del corredor, cada punto conserva su clase. Dentro, lo que no se
reconoce queda sin clasificar. Donde no hay suelo debajo (la sombra de un New Jersey o de un muro, lo alto de un talud), se toma
el de al lado, a 3 m o menos, para lo que queda a más de 0,5 m por encima de él: así sale una señal detrás de un New Jersey.
Para los postes, hasta 8 m: así sale entero un cartel ancho detrás de un muro. Lo de la altura de ese suelo o por debajo (el terreno al que no se ha llegado), o sin suelo cerca, conserva su clase, salvo si es
una de las de la herramienta (de una pasada anterior) que no sea del terreno (suelo, vegetación baja, cuneta o talud): entonces
queda sin clasificar.

**Vectorial de carreteras**, el botón de al lado, hace solo el vectorial y la base de datos a partir de una nube ya clasificada, sin cambiarla. Sirve para una nube clasificada con esta herramienta y corregida después a mano, o para una clasificada con otro programa con las mismas clases.

## Cómo se usa

**Con un fichero.** Abra la nube. En la cinta **MMS**, grupo **Trazado**, pulse **Clasificación de carreteras**. Rellene el cuadro de diálogo y pulse **Aceptar**. La nube queda clasificada en memoria; guárdela para conservar el resultado.

**Con un proyecto.** Desde la vista del proyecto, pulse **Clasificación de carreteras**, rellene el cuadro de diálogo y elija los ficheros. El corredor se calcula con todos los ficheros a la vez, de modo que sigue de un fichero al siguiente. Cada fichero clasificado se guarda al acabar.

Hace falta la trayectoria del vehículo, o el eje de la carretera, en cualquier formato que lea MDTopX (por ejemplo, un .BIN). Todo se mide a lo largo de esa línea: el PK es la distancia a lo largo de ella desde su primer vértice. Una trayectoria diezmada o un eje dibujado con tramos largos también sirven.

Para guardar la nube clasificada, el vectorial y la base de datos hace falta la llave del módulo MMS.

## Qué genera

* **La clase de cada punto**, con las clases de la tabla de abajo.
* **Puntos sintéticos** (opcional) en los huecos de la calzada tras los vehículos, sobre la superficie de la calzada. Llevan la clase de la calzada inferida (la del suelo, en los huecos que lindan con el terreno) y la marca de punto sintético, de modo que en otra pasada se reconocen y se sustituyen.
* **Objetos de «Editar objetos»**: uno por vehículo. En un proyecto se guardan en el .OBJ de al lado de cada fichero.
* **El vectorial** (opcional), en un documento nuevo:
  * los límites de la calzada y del otro asfalto;
  * las líneas de los carriles, continuas y discontinuas (también si la trayectoria o el eje no van paralelos a ellas);
  * el eje: uno solo, el de la calzada por la que va la trayectoria (o el eje dado), de punta a punta y siempre por la misma
    referencia (ver [abajo](#el-eje));
  * el fondo de las cunetas;
  * la cabeza y el pie de los taludes;
  * el eje de cada barrera y de cada muro, con su prisma (abajo, en su pie, y arriba, en su cima);
  * cada farola y cada señal, como en la [clasificación urbana](../urbana/clasificacion-urbana.md): el prisma de su fuste (con la orientación de su cabeza), el de su cabeza (el brazo con la luminaria, o la placa) y un punto en su pie;
  * cada bolardo y cada hito, de arista o de vértice: un prisma del suelo a su cima y un punto en su pie;
  * cada flecha y cada ceda el paso: el contorno de su figura de la Norma 8.2-IC, puesto donde está (ver
    [abajo](#las-flechas-y-el-ceda-el-paso));
  * cada cebreado: su zona y sus bandas, regularizadas (ver [abajo](#los-cebreados));
  * lo demás de la marca vial superficial (letras, manchas), el contorno de cada mancha;
  * cada pórtico, banderola o cartel sobre postes: el prisma de cada poste que llega al suelo (de su pie a donde empieza la
    placa o su brazo), el de su placa (los paneles juntos, uno solo) y el de cada brazo o tramo de viga, y un punto en medio de
    sus postes;
  * cada paso superior y cada túnel: su contorno en planta, a la cota de su cara inferior (sigue la rasante); si se le ve el
    canto, el prisma del tablero hasta lo alto de sus bordes (con el pretil, si lo tiene; con 3 m o más de canto, sin
    prisma); y el prisma de cada pila o hastial que llega al suelo, de su pie a la cara inferior del tablero. Lo fino que
    quede de la clase del techo, como un cable, no sale; tampoco un paso de 1 m de ancho o menos (una pasarela muy estrecha), y
    uno de 1,5 m puede no salir. Lo que cuelga del tablero sin llegar al suelo (una viga de borde, el dintel de una pila de
    martillo) es del tablero. Lo que la clasificación deje en la clase del techo, como la copa de un árbol junto al tablero,
    sale como parte del paso.
* **La base de datos de los objetos del vectorial**, con una fila por objeto, enlazada a sus líneas. Ver
  [abajo](#los-objetos-del-vectorial).
* **El trazado del eje** (opcional, con el vectorial), en un documento de viales nuevo, sin guardar, llamado *Trazado de …*:
  la planta (rectas, clotoides y curvas circulares) y el alzado (rasantes y acuerdos) del eje del vectorial, ajustados como con
  [Ajustar geometría de eje](../ffcc/ajustar-geometria-de-eje.md), con su informe si se pide; y, medidas con los límites de la
  calzada y las marcas de carril del vectorial, sus secciones tipo (carriles y arcenes) y su tabla de peraltes; y sus perfiles
  transversales y longitudinal, con el terreno de la nube. Ver [abajo](#el-eje).
* **La base de datos del inventario** (opcional), en el fichero que se elija en el cuadro (de texto o, con extensión .html o
  .htm, una página web): una fila por barrera, muro, farola, señal, cartel, bolardo, hito de arista y paso superior o túnel. Ver [abajo](#la-base-de-datos-del-inventario).

## El cuadro de diálogo

| Campo | Significado |
|---|---|
| Trayectoria (o eje de la carretera) | El fichero con la trayectoria del vehículo o con el eje de la carretera. |
| Conservar lo que ya esté clasificado | Los puntos que ya tienen una clase (ni 0 ni 1) no se tocan. |
| Puntos sintéticos en los huecos de la calzada (tras los vehículos) | Añade los puntos sintéticos. Los de una pasada anterior se sustituyen. |
| Vectorial | Genera el vectorial en un documento nuevo. |
| Trazado con su geometría (.VIA) | Con el vectorial, ajusta su eje y lo abre como trazado en un documento de viales nuevo. El botón **Parámetros…** abre el cuadro de [Ajustar geometría de eje](../ffcc/ajustar-geometria-de-eje.md), con el tipo de vía carretera y el código del eje de la tabla de códigos; sus valores son los mismos que los de esa herramienta. |
| Base de datos del inventario (BBDD MMS) | Escribe la base de datos del inventario en el fichero de debajo (elíjalo con el botón **...**): un .txt o, con extensión .html o .htm, una página web con la misma tabla. Se puede pedir sin el vectorial. Por defecto, junto a los datos: en la carpeta de la nube o del proyecto, con su nombre y `_BBDD.html`. Si el fichero que había en el cuadro es de otros datos, se cambia por ese. |
| Flechas y ceda el paso con la forma medida en la nube (sin marcar: la figura de la norma) | En el vectorial, marcada, cada flecha y cada ceda el paso con la forma medida en la nube: la media de los de su tipo en el fichero, si hay tres o más. Sin marcar, con la figura de la norma 8.2-IC. |
| Clases LiDAR... | La clase de cada elemento. Ver [Clases LiDAR de la clasificación de carreteras](clases-lidar-carreteras.md). |
| Códigos vector... | El código de cada elemento del vectorial y de la base de datos. Ver [Códigos vector de la clasificación de carreteras](codigos-vector-carreteras.md). |
| Valores por defecto | Vuelve a los valores por defecto de las casillas del cuadro (no a los de las clases ni a los de los códigos, que tienen su propio botón en su tabla). |

En **Vectorial de carreteras** solo están la trayectoria, el trazado, la base de datos, la casilla de la forma medida y los
botones de las clases y los códigos.

### Las clases

La clase de cada elemento y la de por defecto, en [Clases LiDAR de la clasificación de carreteras](clases-lidar-carreteras.md).

### Los códigos del vectorial

El código de cada elemento y el de por defecto, en [Códigos vector de la clasificación de carreteras](codigos-vector-carreteras.md).

## Las farolas, las señales y los carteles

Se buscan entre lo que, con todo lo demás ya clasificado, quedaría sin clasificar, a 30 m o menos de la línea. Cada uno es un objeto suelto con el pie en el suelo, sobre la cima de una barrera baja, como las placas de PK que van detrás de la bionda, o tapado hasta 1 m por vegetación baja, un talud o una cuneta. Tiene un fuste fino abajo y una cabeza arriba:

* **Farola**: de 6 m o más, con un brazo de 0,6 m o más en la cabeza; sin brazo, de 9 m o más.
* **Señal**: de 1,4 m o más, con un poste de 0,3 m o menos y una placa de 0,25 m o más de largo y 0,2 m o menos de grueso. También una placa colgada junto a otro poste ya reconocido, aunque no llegue al suelo, o con su propio poste debajo, separado de ella, aunque de él solo se vean trozos entre la hierba (si la placa mide 0,9 m de alto o más); y una placa en lo alto de un New Jersey. Con el pie tapado, solo con una placa fina (0,12 m o menos de grueso): una mata mide más.
* **Cartel sobre postes**: de 2 a 9 m, con un panel de 1,8 m o más de largo y 0,3 m o menos de grueso, en dos postes o más (hasta cuatro, de 0,5 m o menos). Basta con que el pie de uno de sus postes esté en el suelo o tapado: uno ancho puede tener un poste detrás de un muro y otro más allá. Sobre un solo poste, aunque el panel sea grande, es una señal. De 6 m o más, solo si el panel es alto y lleno: los brazos de una farola doble o los largueros de un pórtico, no. Los apoyos de una banderola, que tocan su chapa, son también cartel.

Las señales y los carteles tienen que estar junto a la carretera: con el suelo a 1,5 m o menos por encima o por debajo del del asfalto más cercano. Los que tienen el pie tapado, la placa en una barrera o el poste aparte, y los apoyos de las banderolas, además a 4 m o menos del asfalto. Así no salen las placas que se ven en lo alto de un talud o lejos de la carretera.

Los pórticos y banderolas sobre la calzada se reconocen por su chapa llena por encima del gálibo, y sus pilares toman su clase. Los cables no son pórticos.

No son farolas ni señales un árbol, una mata, un poste liso sin placa, el borde de un muro ni una persona de pie.

Todavía salen mal unos pocos casos:

* unos puntos de un seto pegado a una señal salen como señal;
* un armario pegado al pie de una farola sale, en parte, como farola;
* dos señales a menos de 0,5 m una de otra salen en el vectorial como una sola.

## Los bolardos

Los bolardos de plástico que separan los carriles, como los de una incorporación, también se buscan entre lo que quedaría sin clasificar. Un bolardo es un objeto suelto con el pie en el suelo y de unos 0,6 a 1,2 m de alto. Además:

* es estrecho: de 0,15 a 0,3 m de largo en planta y 0,26 m o menos de grueso;
* tiene puntos de abajo arriba, sin huecos;
* no tiene nada alrededor a su altura, salvo otro bolardo.

Sobre el asfalto también vale uno doblado por un coche, de hasta 0,8 m de largo en planta.

Un cono de obra también sale como bolardo.

No son bolardos un hito de arista (más alto y de perfil más fino), una mata, una rama suelta ni lo que está pegado a una barrera.

En el vectorial, cada bolardo es un prisma del suelo a su cima con un punto en su pie, y tiene su fila en la base de datos. Igual los hitos de arista.

Todavía salen mal unos pocos casos:

* un tallo suelto entre vegetación rala, un hidrante, un poste suelto de 0,15 m o un niño de frente, con la altura y el grueso de un bolardo, salen como bolardo;
* no salen los bolardos que tienen hierba sin clasificar alrededor;
* lejos de la trayectoria, si el escáner deja huecos de más de 0,1 m en altura, puede no salir.

## Los hitos de arista

Los hitos de arista son los postes blancos del borde del arcén, de 1 a 1,2 m de alto, que van uno cada 50 m. También se buscan entre lo que quedaría sin clasificar. Un hito es un objeto suelto con el pie en el suelo y de unos 0,9 a 1,6 m de alto. Además:

* es de perfil fino: 0,2 m o menos de largo en planta y 0,1 m o menos de grueso;
* tiene puntos de abajo arriba, con un hueco de 0,1 m como mucho (el captafaros no siempre da puntos);
* no tiene nada a su lado a su altura;
* no tiene otro igual a menos de 5 m en su misma línea (dos hitos enfrentados a los lados de una calzada estrecha sí salen).

No son hitos los postes de una valla, que van cada pocos metros, ni lo que está pegado a una barrera. Si algo cumple a la vez lo de un hito y lo de una señal, es una señal.

Todavía salen mal unos pocos casos:

* un poste de señal sin placa de 1,2 a 1,5 m, el tutor de un árbol, una caña recta, un poste de nieve o los postes de una valla puestos a más de 5 m salen como hito;
* un hito de 1,15 m o menos visto en oblicuo puede salir como bolardo;
* un hito con hierba sin clasificar alrededor no sale.

## Los hitos de vértice

El hito de vértice es el semicilindro verde que avisa de una bifurcación, en el morro de un ramal. Sale con la clase de los hitos si está sobre el asfalto, mide de 0,7 a 1,6 m de alto y de 0,75 a 2,2 m de largo en planta, y sus paredes son lisas y curvas. Una caja o una mata no lo son. Un contenedor de esquinas redondas o un iglú de vidrio sobre el asfalto sale también como hito.

## Las flechas y el ceda el paso

En el vectorial, lo que tiene la clase de la marca vial superficial se reconoce por su forma. Se buscan estas figuras de la
Norma 8.2-IC:

* la flecha recta M-5.2 (5 m) y la M-5.1 (7,5 m);
* la flecha recta de 16 m (la de los demás carriles junto a una de salida);
* la flecha de salida M-5.3 (16 m, con el ramal hacia la salida);
* la flecha de fin de carril M-5.4;
* las flechas de giro de la M-5.1 (7,5 m) y de la M-5.2 (5 m): «a la derecha» y «de frente o a la derecha», y las mismas a la
  izquierda;
* el ceda el paso M-6.5.

Cada una, en los dos sentidos y hacia los dos lados, y girada hasta 4° respecto a la carretera. Una figura se reconoce si la
pintura cubre la mitad o más de ella y casi toda la pintura de su alrededor cae dentro o a 5 cm de su borde (la pintura medida
sale algo más ancha que la figura). Además, la pintura tiene que llegar a las alas de la punta (o al ramal de la de salida, a
la barba de la de fin de carril, o a cada púa de la punta de giro y a lo que la une al asta) y no seguir más allá de sus
extremos: así, un trazo de una línea discontinua o una banda de un cebreado no salen como flecha. Si dos figuras valen para la
misma pintura, la que más explica: la punta de una flecha de 16 m con huecos en el asta no sale como una M-5.1.

Las flechas suelen estar pintadas en todos los carriles. Por eso, junto a cada flecha reconocida se mira cada carril seguido al
suyo (entre dos líneas de carril de 2,5 a 4,6 m) que no tenga flecha a su altura: si tiene algo de pintura de marca
superficial (0,2 m² o más), se pone la flecha que mejor la explica. La de 16 m puede ser recta o de salida hacia cualquier
lado: es de salida si su ramal tiene pintura. Basta con que la pintura cubra una parte de la figura (la clasificación deja
fuera de la marca vial parte de algunas), pero casi toda la de su alrededor tiene que caer dentro. Las de giro no se ponen en
los demás carriles: en los de al lado suele ir otra.

Con la casilla de la forma medida, cada flecha y cada ceda el paso se dibuja con la media de los de su tipo en el fichero
(puestos unos sobre otros; sin las de los demás carriles, con poca pintura), si hay tres o más; si no, con la figura de la
norma.

Lo que no se reconoce (letras, manchas) sale con el código LB_S, con su contorno.

Todavía no se reconocen:

* una flecha o un ceda el paso del que la clasificación deja como marca superficial menos de la mitad de la pintura: sale el
  contorno de lo que hay;
* una flecha girada más de 4° respecto a la carretera;
* de una flecha de otro carril de la que solo hay pintura en la punta, la posición a lo largo no se sabe con precisión: se
  pone a la altura de la de al lado y, si va por detrás de ella, puede salir hasta 0,8 m adelantada; y si está girada respecto
  a ella hasta 1°, sale con su giro.

## Los cebreados

La clasificación deja como marca vial superficial solo trozos de las bandas de un cebreado (sus bordes, sus vértices), pero
se repiten con un paso fijo. Con esa periodicidad se ajustan las bandas y se dibujan enteras:

* La zona del cebreado: la pintura sin reconocer de 2 m² o más y 12 m o más de largo, entre las dos líneas que la encierran.
  Su pintura tiene que cruzarla (ocupar buena parte de su ancho o más de 1 m de través): una línea discontinua entre dos
  líneas cercanas no es un cebreado.
* Sus bandas: paralelas (todas con el mismo ángulo) o en chevrones (en V, con el vértice en el eje de la zona), con el
  ángulo, el paso a lo largo y la fase en que la pintura se repite más; su ancho, el de la pintura plegada por el paso. Se
  ajustan por tramos de unos 24 m, y los seguidos que casan, juntos; cada uno se alarga luego por sus extremos mientras la
  pintura siga cayendo en sus bandas (hasta la punta de una cuña).

Salen la zona (código ZCEBRA) y cada banda (código CEBREA), recortada por la zona.

Límites:

* donde solo se ve un brazo de cada chevrón (lo otro, tapado o sin puntos), salen bandas paralelas;
* dos cebreados distintos seguidos (chevrones y luego bandas paralelas) pueden salir como uno solo;
* una línea discontinua pegada al final de un cebreado, con el mismo paso que sus bandas, puede quedar dentro de su zona
  unos metros;
* un cebreado con más de 8 m sin pintura a lo largo entre una banda y la siguiente no sale.

## El eje

El eje sale uno solo, de punta a punta: el de la calzada por la que va la trayectoria (o el eje dado). Donde se pierde un
trozo (una isleta que separa unos carriles, la nariz de un ramal, un paso), se rellena. Y va siempre por la misma referencia:
por el centro del carril central, si casi todo es de un número impar de carriles, o por la línea central, si es par. Donde
hay un carril de más o de menos, sigue por el mismo carril o la misma línea, sin saltar. Donde faltan sus marcas, sigue
paralelo a las demás.

Las demás calzadas (la otra calzada de una autovía en el corredor) tienen su eje aparte, si tienen 200 m o más.

Límite: si la trayectoria pasa de una calzada a otra cruzando la mediana, el eje puede saltar de una a otra.

Con **Trazado con su geometría (.VIA)**, cada eje de 100 m o más se ajusta con rectas, clotoides y curvas circulares en planta,
y con rasantes y acuerdos en alzado, y sale como un vial del trazado. El eje del vectorial es una línea medida con sus
ondulaciones (unos 10 cm), de modo que el trazado se separa de él unos decímetros; donde la carretera no sigue una geometría
de proyecto (una incorporación, un cambio de carril, el final de un ramal), algo más. El informe del trazado dice, curva a
curva, cuánto.

### La sección tipo y el peralte

Se miden con las líneas del vectorial cada 2 m de la planta ajustada. En la normal de la planta, desde el eje del vectorial,
se toman el límite de la calzada más cercano a cada lado y las marcas de carril que hay entre ellos (dos marcas a menos de
0,5 m son una: una línea doble). Entre dos marcas hay un carril. Lo de fuera de la última marca es arcén si mide menos de 2,5 m
y carril si mide más (un carril sin línea de borde); si la marca está a menos de 30 cm del límite, no hay arcén.

* **Secciones tipo**: una por tramo con los mismos carriles y arcenes, con la mediana de sus anchos. Un cambio de menos de
  100 m pasa al tramo de al lado. Entre dos tramos, la sección pasa de una a otra en 50 m, centrados en el cambio (en un
  tramo de menos de 100 m, en la mitad de su longitud). Si el eje pasa de la raya central al centro de un carril, la
  sección es otra. Cada elemento (*Carril 1*, *Carril 2*…, *Arcén izquierdo*, *Arcén derecho*) se guarda en la sección
  tipo con sus distancias al eje.
* **Peralte**: el de cada lado del eje es la pendiente de una recta desde el eje con las cotas de las marcas; la del límite
  solo cuenta en un lado sin marcas, porque puede ser la de un bordillo. En cada curva vale la mediana de su arco; en las
  rectas, el bombeo, la mediana de cada recta. La tabla de peraltes del vial, *Peralte medido*, lleva el bombeo de la recta en
  el principio y el final de cada curva con clotoide y el peralte del arco en el círculo. En una curva sin clotoide, el paso
  del bombeo al peralte es una rampa en la recta. Entre los dos arcos de una curva compuesta, no hay bombeo.

El informe del trazado trae la tabla de los tramos, la del peralte de cada curva (con el bombeo de antes y de después) y la
gráfica del peralte medido a cada lado frente al de la tabla. Resalta una curva con el borde interior más alto que el exterior.

Límites: el peralte supone la cumbre en el eje. Si el eje va por el centro de un carril y la cumbre está en la raya central,
el lado de la raya sale sesgado. Sin límite de la calzada a un lado no hay sección en ese punto, pero sí peralte si hay
marcas a los dos lados. Si más allá del límite más cercano siguen marcas de carril, ese límite es el de una isleta dentro de
la calzada y el borde es el siguiente; en una salida o una incorporación, el ramal puede quedar dentro de la sección. Las
cuñas de un carril de aceleración o de deceleración entran en su tramo: su carril sale más estrecho de lo que es.

### Los perfiles

Cada vial del trazado lleva sus perfiles, como el de la [Clasificación FFCC](../ffcc/ajustar-geometria-de-eje.md#perfiles-de-las-vías):

* **Transversales**: uno cada 10 m de PK, de 10 m a cada lado del eje, que son la distancia y los anchos por defecto de los
  perfiles transversales de un documento de viales. La rasante de cada transversal pasa por los límites de la calzada y las
  marcas de carril que corta, para que la guitarra dé la distancia al eje y la cota de cada línea. Dos líneas a menos de 5 cm
  son una. Si a un lado no hay ninguna, la rasante pasa también por el eje, a la cota del longitudinal.
* **Longitudinal**: la rasante del eje.
* **Terreno**: en cada transversal, de un lado al otro, y en el longitudinal, en el eje. Sale de los puntos de suelo de la
  nube clasificada, en celdas de 25 cm: la calzada, los arcenes, las cunetas, los taludes y lo que la clasificación rellenó bajo
  los coches. Donde no hay puntos de suelo, como en una sombra, no hay terreno. Con el terreno, el vial tiene también masas.
* **Pasos superiores y túneles**: donde hay techo sobre el eje (la cara inferior del tablero que mide el vectorial, sin sus
  pilas), hay un paso. Uno de 100 m o menos se llama *Paso superior N*; uno más largo, *Túnel N*. El nombre lleva su gálibo
  mínimo: el menor, cada metro, entre la cara inferior y la rasante de la calzada (recta de una línea a la siguiente). Cada
  paso lleva su techo en el longitudinal y transversales en su entrada, en su salida y cada 2,5 m bajo él, con el techo en
  trozos (las pilas lo cortan). Con **Gálibo** marcado en la configuración de la
  [guitarra](../../herramientas-mdt/perfiles/guitarra.md), la guitarra da el gálibo; y la fila de los puntos del longitudinal
  marca la entrada y la salida de cada paso (*E.PS1* y *S.PS1*, *E.T1* y *S.T1*).

El resumen dice cuántos transversales hay, cuántos cortan alguna línea de la calzada, cuántos llevan terreno y qué pasos
superiores y túneles hay, con su gálibo mínimo.

Límites: con el texto de la guitarra por defecto, de dos líneas a menos de 1 m (un arcén estrecho entre la línea de borde y el
límite de la calzada) puede rotularse solo una. Un escalón, como un bordillo, se reparte en el ancho de una celda.

### Los códigos

El trazado se dibuja con estos códigos (sus colores, los de la lista de códigos; un código que no está en ella sale gris):

* **Planta**: el eje, *EJETRA*; con **Sección tipo** (Ver), el borde de la calzada, *BORCAL*, la separación de los carriles,
  *SEPCAR*, y el borde del arcén, *BORARC*; las marcas y los textos de PK, los de **Rotular trazado**.
* **Perfiles**: la rasante, el terreno y los techos de los pasos superiores y los túneles, los de la configuración de los perfiles.

Con la casilla **Trazado en 3D** (Ver, junto a **Sección tipo**), la planta lleva la cota de la rasante: el eje y, con **Sección tipo**, la
plataforma con su bombeo. Se gira con **Rotar**, que se activa al marcarla. Las marcas y los textos de PK no salen en 3D. Al
quitarla, la planta vuelve a verse desde arriba. Como **Sección tipo**, no se guarda con el documento.

El panel de **Propiedades** del documento de viales los muestra en dos grupos, *Códigos existentes* (los que están en la lista de
códigos) y *Códigos no existentes*, con lo que dibuja cada uno. Con doble clic sobre un código:

* uno de *Códigos existentes* abre su cuadro, con su color y su grosor; al aceptar, se repintan todas las vistas;
* uno de *Códigos no existentes* abre el cuadro para darlo de alta en la lista de códigos (también con el botón de añadir del panel).

Lo mismo en el panel de un documento de dibujo; allí, **Supr** borra del dibujo el código seleccionado (se puede deshacer). La lista
de códigos distingue mayúsculas: un trazado hecho antes del 05/12/2026 tiene el eje con *EjeTra*.

## Los objetos del vectorial

El vectorial de Clasificación de carreteras y el de Vectorial de carreteras llevan una base de datos con una fila por objeto: cada límite de calzada o de otro asfalto, eje, línea de carril, fondo de cuneta, cabeza o pie de talud, barrera, muro, farola, señal, cartel, bolardo, hito, flecha, ceda el paso, cebreado, mancha de marca vial y paso superior o túnel. Cada línea del dibujo enlaza con la fila de su objeto, y las líneas de un mismo objeto (los prismas de los postes y de la placa de un cartel; la zona y las bandas de un cebreado), con la misma.

Las columnas, vacías donde no hay dato, son las de [los objetos del vectorial de FFCC](../ffcc/clasificacion-ffcc.md#los-objetos-del-vectorial) (la de la vía, siempre vacía). Los objetos de la [base de datos del inventario](#la-base-de-datos-del-inventario) llevan aquí sus mismos valores. En **DETALLE**, lo propio de cada uno:

| Objeto | Detalle |
| --- | --- |
| Línea discontinua | El trazo y el vano. |
| Barrera, muro | El ancho. |
| Señal | El largo de su placa y la altura de su borde de abajo. |
| Cartel | Los apoyos que llegan al suelo y, de su placa, el largo, el alto y la altura de su borde de abajo. |
| Paso superior o túnel | Los apoyos y el canto del tablero. |
| Flecha | Hacia dónde va. |
| Cebreado | El número de bandas. |

* **La tabla entera**: cinta **Editar**, grupo **Bases de datos**, **Base de datos**.
* **El objeto de una línea**: con la línea seleccionada, **Información** (cinta **Editar**, grupo **Elementos**) y el botón **[Ver atr](../../otras-herramientas/editar-elementos/informacion-de-atributos.md)**, que da su ficha, con todas las columnas.

Al guardar el vectorial en .bin, DXF, DWG o DGN, la base de datos va al lado, en un .dbf con el mismo nombre, y se lee al abrirlo.

## La base de datos del inventario

Un fichero de texto con el formato de la [Base de datos MMS](base-de-datos-mms.md) de un vectorial: una cabecera y una fila por objeto, con las columnas siguientes. Con extensión .html o .htm, una página web con una tabla de las mismas columnas y los mismos valores, para abrirla con el navegador o con una hoja de cálculo.

| Columna | Significado |
|---|---|
| CODIGO | El código del objeto en el vectorial (FAROLA, PUENTE, BARRER, CARTEL, SENAL, MURO...). |
| PK_INI, PK_FIN | Lo que ocupa a lo largo de la línea, en «km + m»: su principio y su final. |
| LADO | El lado de la línea: **Izq**, **Der** o **Ambos** (un pórtico que la cruza). A menos de 0,5 m de la línea, **Centro**. El de una farola o una señal es el de su pie. |
| X_UTM_INI, Y_UTM_INI, X_UTM_FIN, Y_UTM_FIN | Sus puntos en el PK de su principio y en el de su final. |
| Z_BAJA | La cota de su pie (el suelo bajo él; en un paso superior o un túnel, lo más bajo del suelo de su planta, sin los puntos sueltos). |
| ALTURA | Lo que sube sobre su pie. En una barrera o un muro, la mediana a lo largo; en un paso superior o un túnel, lo que sube sobre el suelo de debajo de cada punto (en un túnel en rampa, sin la rampa). |
| LONGITUD | En planta: la de su eje en una barrera o un muro; el lado largo de su planta en un poste (el brazo de una farola, la placa de una señal); lo que cubre a lo largo de la línea en un paso superior o un túnel. |
| AREA | En planta: la de su eje por su ancho en una barrera o un muro; la de su planta en un poste, en un paso superior o en un túnel. |
| DIST_EJE | La distancia en planta a la línea: la media a lo largo en una barrera o un muro; la de su pie en una farola o una señal; la media de la de sus puntos en un cartel, en un paso superior o en un túnel. |

Las filas van por tipo de objeto, en este orden: farolas, pasos superiores y túneles, barreras, carteles, señales, hitos de arista, bolardos y muros. Dentro de cada tipo van ordenadas por PK. Son los mismos objetos que el vectorial.
