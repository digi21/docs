# Clasificación FFCC
<!-- id: clasificacion-ffcc -->

[FFCC](./)

Clasifica la nube de una línea de ferrocarril o de metro tomada con un sistema de cartografía móvil (MMS) y genera su vectorial. Detecta las vías con sus carriles, traviesas y contracarriles, la plataforma y el balasto, el suelo, los andenes, los muros, los techados de andenes y estaciones, los túneles, la catenaria (hilos, péndolas, postes, ménsulas y conexiones transversales), la vegetación, las señales de la vía y sus objetos (piquetes, balizas, cajas de registro y armarios). Si se pide, rellena con puntos sintéticos los huecos de los carriles y del suelo y genera el trazado de las vías (.VIA) y la base de datos del inventario.

Solo cambia lo que tiene que ver con la vía. El resto de los puntos conserva su clase.

## Cómo se usa

**Con un fichero.** Abra la nube. En la cinta **MMS**, grupo **FFCC**, pulse **Clasificación FFCC**. Rellene el cuadro de diálogo y pulse **Aceptar**. La nube queda clasificada en memoria; guárdela para conservar el resultado.

**Con un proyecto.** Desde la vista del proyecto, pulse **Clasificación FFCC**, rellene el cuadro de diálogo y elija los ficheros. Las vías se buscan en todos los ficheros a la vez, de modo que siguen de un fichero al siguiente. Del fichero anterior y del siguiente de cada uno (los vecinos en el proyecto) se usa una franja del 10 % como contexto: da continuidad en los extremos, pero esos puntos ni se clasifican ni se guardan. Cada fichero clasificado se guarda al acabar.

Hace falta la trayectoria del vehículo, o el eje de la línea, en cualquier formato que lea MDTopX (por ejemplo, un .BIN). Las vías se buscan a lo largo de ella.

## Qué genera

* **La clase de cada punto**, con las clases de la tabla de abajo.
* **Puntos sintéticos** (opcional) en los huecos de los carriles (sobre el carril ajustado, como el del vectorial) y del suelo. Llevan la clase de lo que rellenan y la marca de punto sintético, de modo que en otra pasada se reconocen y se sustituyen.
* **Objetos de «Editar objetos»**: uno por cada carril, traviesa, andén, muro, túnel, contracarril, poste de la catenaria (con su ménsula), hilo de la catenaria, mata de vegetación, techado, señal, piquete, baliza, caja de registro, armario y farola. En un proyecto se guardan en el .OBJ de al lado de cada fichero.
* **El vectorial** (opcional), en un documento nuevo: los ejes de los carriles y de las vías (ajustados: los dos carriles de cada vía, paralelos y sin quiebros, también por los huecos donde no se ven; un desvío o el extremo de un carril sin ver, como se siguieron), las traviesas y los contornos de los carriles y de las traviesas, la cara de los andenes hacia la vía (un plano vertical: su borde, a la cota de su superficie, y su pie), la cara de los muros (un plano vertical cerrado, uno solo por muro, también cortado en el borde de un fichero de un proyecto: su coronación y su pie, que siguen la pendiente; el de un muro de andén, en su losa), el contorno de cada techado (la marquesina de un andén, el techado de una estación: una línea cerrada en planta, de lados rectos y con los quiebros en ángulo recto, a la cota del techado, que se rellena si su código tiene marcado [Rellenar si está cerrada](../../otras-herramientas/lista-de-codigos/codigo-nuevo.md)), los perfiles de los túneles, los contracarriles, los hilos de la catenaria, las péndolas, los postes (el prisma de su planta), las ménsulas, las conexiones transversales y el prisma de cada señal, piquete, baliza, caja de registro y armario (su planta abajo y arriba, y sus cuatro aristas) y los dos de cada farola (ver [abajo](#las-farolas)). Con una base de datos de sus objetos, a la que enlaza cada línea (ver [abajo](#los-objetos-del-vectorial)).
* **El trazado** (opcional), en un documento de viales nuevo: la geometría de las vías, con su sección tipo y sus perfiles, como en [Ajustar geometría de eje](ajustar-geometria-de-eje.md).
* **La base de datos del inventario** (opcional), en el fichero que se elija en el cuadro (de texto o, con extensión .html o .htm, una página web): una fila por poste de la catenaria, pórtico, túnel, muro, señal, piquete, baliza, caja de registro, armario, farola, andén, desvío y mata de vegetación cercana a la vía. Y en el fichero de al lado, con «_PK» antes de la extensión, una tabla por PK de cada vía con su ancho, su peralte, su entreeje, sus gálibos y la distancia a la vegetación. Ver [abajo](#la-base-de-datos-del-inventario).

## El cuadro de diálogo

| Campo | Significado |
|---|---|
| Trayectoria (o eje de la línea) | El fichero con la trayectoria del vehículo o con el eje de la línea. |
| Buscar vías hasta esta distancia a cada lado (m) | Hasta dónde se buscan vías a cada lado de la trayectoria. Por defecto, 20 m. |
| Clasificación de los puntos | Pone la clase a cada punto. Sin ella solo se genera el vectorial. |
| Conservar lo que ya está clasificado | Los puntos que ya tienen una clase (ni 0 ni 1) no se tocan. |
| Puntos sintéticos en los huecos de los carriles y del suelo | Añade los puntos sintéticos. Los de una pasada anterior se sustituyen. |
| Vectorial | Genera el vectorial en un documento nuevo. |
| Trazado con su geometría y sección tipo (.VIA) | Genera también el trazado. **Parámetros...** abre los de [Ajustar geometría de eje](ajustar-geometria-de-eje.md), que son los mismos. |
| Base de datos del inventario (BBDD MMS) y tabla por PK | Escribe la base de datos del inventario en el fichero de debajo (elíjalo con el botón **...**): un .txt o, con extensión .html o .htm, una página web. Por defecto, una página web junto a los datos, con su nombre y «_BBDD»: de `Metro33.las`, `Metro33_BBDD.html`; de un proyecto, junto al fichero del proyecto. El que había se respeta si está en la carpeta de los datos y su nombre empieza por el de ellos; si no, se cambia por el de por defecto, para no sobrescribir el de otros datos. La tabla por PK va en el fichero de al lado, con «_PK» antes de la extensión. En página web, las dos se abren en el navegador al terminar. Se puede pedir sin clasificar y sin el vectorial: entonces sale de las clases que ya tengan los puntos. Hace falta la llave del módulo MMS. |
| Una fila de la tabla por PK cada (m) | Cada cuántos metros va una fila de cada vía en la tabla por PK. Por defecto, 10 m. |
| Clases LiDAR... | La clase de cada elemento. Ver [Clases LiDAR de la clasificación FFCC](clases-lidar-ffcc.md). |
| Códigos vector... | El código de cada elemento del vectorial. Ver [Códigos vector de la clasificación FFCC](codigos-vector-ffcc.md). |
| Valores por defecto | Vuelve a los valores por defecto de los campos del cuadro (no de las clases ni de los códigos, que tienen su propio botón en su tabla). |

### Las clases

La clase de cada elemento y la de por defecto, en [Clases LiDAR de la clasificación FFCC](clases-lidar-ffcc.md). Cada elemento tiene que tener una clase distinta de los demás; solo las de la catenaria pueden repetirse entre ellas.

### Los códigos del vectorial

El código de cada elemento y el de por defecto, en [Códigos vector de la clasificación FFCC](codigos-vector-ffcc.md).

## Vectorial FFCC

En la cinta **MMS**, grupo **FFCC**, **Vectorial FFCC** genera el vectorial desde una nube ya clasificada, sin cambiarla, con el mismo cuadro de diálogo sin los campos de la clasificación ni la trayectoria. Si se piden, también el trazado y la base de datos del inventario. Sirve con un fichero y con un proyecto, como Clasificación FFCC.

Las vías salen de los carriles clasificados, sin la trayectoria. Saca lo mismo que Clasificación FFCC (las vías, las traviesas, la catenaria, los túneles, la cara de los andenes y la de los muros, el contorno de los techados, las señales y sus objetos, y las farolas) de los puntos de su clase, de modo que recoge las correcciones a mano y vale para una nube clasificada con otro programa:

* Un andén o un muro con 2 m o más de sus puntos pasados a otra clase sale partido en ese tramo. Los huecos de 3 m o menos sin puntos se saltan.
* Un techado sale entero, con el mismo contorno que en Clasificación FFCC, mientras el 40 % o más de su superficie siga teniendo puntos de su clase; si no, no sale.
* Lo que está en la clase de una señal, un piquete, una baliza, una caja de registro, un armario o una farola y no reconoce ningún detector (puesto a mano, por ejemplo) sale como un prisma por cada grupo de 10 puntos o más.

Sin la trayectoria, el marco de las vías es algo distinto: los extremos de los andenes y de los muros pueden moverse hasta 1 m respecto a los de Clasificación FFCC, y las señales y las farolas, unos centímetros.

## Los andenes

Un andén es una superficie plana a lo largo de la vía, de 0,4 a 1,4 m sobre el carril y de 1,2 m de ancho o más y de 20 m de largo o más, con su borde a 5 m o menos del eje de la vía. Su borde se busca desde la vía: una ranura junto a él, por la que se ve más abajo, no lo corta, ni lo que se ve debajo de un andén volado sobre su refugio; lo que no es una superficie (una mata delante del andén) no es andén. La cara del andén, de su borde al pie, es andén. Sus extremos llegan hasta donde llega su losa; en el borde de un fichero, el andén sigue en el de al lado.

El muro del borde de fuera de un andén (una pared de 2 m de alto o más sobre su losa, a lo largo de la vía) es muro, también su remate inclinado hacia fuera, aunque se vea algo detrás de él o la nube acabe en él.

Sobre la losa de un andén (hasta 4 m por encima) no hay vegetación: los pilares de la marquesina son techado; los carteles con el nombre de la estación (sobre dos postes o colgados entre pilares) y los paneles de información sobre dos postes, señal, con su prisma en el vectorial; lo demás (un banco, una persona, un panel colgado de un pilar), sin clasificar. Esto vale también para los puntos que ya traían otra clase, salvo con **Conservar lo que ya está clasificado**. La copa de un árbol de fuera que cuelga sobre el andén sí es vegetación. Un cartel de menos de 1,5 m de largo (1 m, si es un panel sobre dos postes), o de través a la vía, queda sin clasificar.

## Los muros

Un muro es muro de arriba abajo, también por encima de un entrante de su cara de 1 m de alto o menos, por poco metido que esté (unas rejillas, un nicho) si encima la cara sigue en su plano; lo de dentro del entrante puede quedar sin clase. Lo que está en el plano de la cara con aire detrás (un cartel, el canto de un paso superior) no es muro.

Una valla sobre un muro bajo es muro entera, con sus dos capas si las tiene (también una capa de atrás de barrotes ralos, que solo se ve desde arriba); lo que hay pegado detrás de ella (una copa, un seto) no.

Un muro o una valla a lo largo de la vía es muro de un extremo al otro de su alineación: también los tramos cortos, o los que quedan junto al borde de la nube, que siguen a otro; los paños del zócalo entre los pilares, y los huecos de 3 m o menos entre dos tramos de la misma alineación; también un tramo entre dos de ellos por el que se ve lo de detrás (una valla). Cada uno es muro por donde va de verdad, aunque haga un quiebro o se acerque o se aparte de la vía, con el poste de su extremo; más allá de él, hasta el muro con el que se junta, o 3 m como mucho si no se junta con ninguno. Lo que tapa la cara (una mata o un poste pegados a ella) y lo que hay detrás, no.

Los cables que van pegados al pie de un muro, a lo largo de él, son muro. Un muro o una valla de través (en la esquina de otro) es muro en todo su largo, también al otro lado del muro que cruza, salvo un seto. Un muro con vegetación pegada a una parte de él (detrás o delante) es muro en lo demás. Lo que cubre lo alto de un muro por los dos lados sin venir del suelo (una mata más ancha que él) no es muro, pero la cresta del muro sí.

## Los hilos de la catenaria

Los trozos de un mismo hilo de una vía (el contacto o el sustentador) se unen en uno aunque entre ellos haya un tramo sin ver, si casan respecto a la vía (su descentramiento y su altura sobre el plano de rodadura): el hueco sigue la vía y pasa por los puntos del hilo que se ven en él. Un trozo a otra altura que los demás se salta; uno que va por dentro del contacto unido, a otra altura, es otro cable.

Una vía sin hilo de contacto visto, junto a otra que lo tiene (en un túnel, la vía por la que va el vehículo, cuyo contacto queda sobre el escáner y apenas se ve), tiene el suyo: a la altura que dan sus pocos puntos, cerca de la del contacto de la otra, y solo donde esos puntos lo confirman. Y un hilo a la altura del sustentador de su vía, sin el contacto debajo, es el sustentador.

Una péndola se lleva lo que hay entre el contacto y el sustentador a 8 cm o menos de ella de través y a 20 cm o menos a lo largo (el sistema de cartografía móvil alarga a lo largo lo vertical); junto a un poste (a 1,5 m o menos), a 8 cm también a lo largo: lo de al lado es de su ménsula.

## Los objetos del vectorial

El vectorial de Clasificación FFCC y el de Vectorial FFCC llevan una base de datos con una fila por objeto: cada vía, contracarril, traviesa, hilo o cable de la catenaria, poste, pórtico, ménsula, túnel, andén, muro, techado, señal, piquete, baliza, caja de registro, armario y farola. Cada línea del dibujo enlaza con la fila de su objeto, y las líneas de un mismo objeto (los dos carriles, el eje y los contornos de una vía; los dos prismas de una farola), con la misma.

Las columnas, vacías donde no hay dato:

| Columna | Qué es |
| --- | --- |
| ID | El número del objeto, desde 1. |
| CODIGO | Su código en el vectorial. Sus líneas pueden llevar además otros, como los contornos de los carriles de una vía. |
| OBJETO | Su nombre: Vía, Poste, Andén… |
| VIA | El número de su vía, desde 1. |
| PK_INI, PK_FIN | Donde empieza y donde acaba, como «2 + 555». |
| M_INI, M_FIN | Los mismos PK, en metros, para ordenar y filtrar. |
| LADO | El lado de la línea: Izq, Der, Ambos o Centro. |
| X_INI, Y_INI, X_FIN, Y_FIN | Las coordenadas de sus extremos. |
| Z_BAJA | Su cota más baja. |
| ALTURA | Lo que sube sobre su pie. En un muro o un andén, la media a lo largo de él, sin la pendiente de la vía. |
| LONGITUD, AREA | En metros y metros cuadrados. El área queda vacía en un andén o un techado cortado por el límite de los ficheros. |
| DIST_EJE | La distancia media a la línea. |
| DETALLE | Lo propio de cada objeto: el ancho y el peralte de una vía, la altura de un hilo sobre el carril, los postes de un pórtico… |

* **La tabla entera**: cinta **Editar**, grupo **Bases de datos**, **Base de datos**.
* **El objeto de una línea**: con la línea seleccionada, **Información** (cinta **Editar**, grupo **Elementos**) y el botón **[Ver atr](../../otras-herramientas/editar-elementos/informacion-de-atributos.md)**, que da su registro y su ficha, con todas las columnas. El registro empieza en 0: el 311 es el objeto con ID 312.
* **Las líneas de un objeto**: **Sel. según atributos** (cinta **Editar**, grupo **Bases de datos**), con la tabla 2 y su registro.

Al guardar el vectorial en .bin, DXF, DWG o DGN, la base de datos va al lado, en un .dbf con el mismo nombre, y se lee al abrirlo. En DXF, DWG y DGN, si en la carpeta hay un Shapefile con ese nombre, el .dbf es suyo: la base de datos no se guarda y el panel lo avisa. Su ALTURA no es la de la [base de datos del inventario](#la-base-de-datos-del-inventario), que en un objeto largo cuenta también lo que sube la vía.

## La base de datos del inventario

Sale de la nube con sus clases: las que acaba de poner la clasificación o, sin clasificar (o en **Vectorial FFCC**), las que ya tenían los puntos, también las corregidas a mano. En un proyecto, de todos los ficheros elegidos a la vez: un muro que sigue de un fichero al siguiente es una sola fila. El PK es la distancia a lo largo de la línea (la trayectoria o el eje) desde su principio.

**Los objetos**, en el fichero elegido, con el formato de la [base de datos de carreteras](../trazado/clasificacion-de-carreteras.md#la-base-de-datos-del-inventario): las mismas columnas, CODIGO, PK_INI, PK_FIN, LADO, X_UTM_INI, Y_UTM_INI, X_UTM_FIN, Y_UTM_FIN, Z_BAJA, ALTURA, LONGITUD, AREA y DIST_EJE. Cada objeto son los puntos de su clase que se tocan (en cubos de 0,5 m): un poste de la catenaria, con el código del poste (un pórtico, con sus postes y su dintel, es una sola fila: **Ambos** si cruza la línea), un túnel, un muro, una señal, un piquete, una baliza, una caja de registro, un armario y un andén, cada uno con el código de su vectorial (el del andén, el de su borde). Y, con su propio código, los desvíos (**DESVIO**) y la vegetación cercana (**VEGETA**).

* **Z_BAJA**: lo más bajo de sus puntos. **ALTURA**: lo que sube sobre eso.
* **LONGITUD**: lo que abarca a lo largo de la línea o de través, lo mayor.
* **AREA**: la de su planta, en cuadros de 0,5 m.
* **DIST_EJE**: la media de la distancia de sus puntos a la línea.

Un túnel, un muro o un andén de menos de 1 m² en planta no sale: es un trozo suelto.

**Los desvíos** salen de las vías detectadas: donde el eje de una vía que se aparta, prolongado, corta el de otra. Cada uno va del corte (sus coordenadas, en el PK de ese lado) a donde la vía desviada ya se detecta como vía, con sus carriles. **LADO** es el de la vía desviada respecto de la otra (nunca «Centro», aunque el corte quede junto a la línea); **Z_BAJA**, la cota del eje en el corte; **LONGITUD**, la distancia a lo largo entre los dos PK; y **DIST_EJE**, la del corte a la línea. **ALTURA** y **AREA** van a 0. Un escape entre dos vías paralelas son dos desvíos.

**La vegetación cercana** es cada mata de vegetación (sus puntos que se tocan, en cubos de 0,5 m) con algo a 6 m o menos en horizontal de un carril, a cualquier altura (también en un hueco en que no se ha detectado la vía, de hasta 25 m: lo que la tapa). En ella, **DIST_EJE** es esa distancia mínima al carril más cercano (0 si hay vegetación entre los carriles), no la distancia a la línea. Solo cuenta la vegetación de esa banda de 6 m: de un bosque junto a la vía sale lo que queda en ella. Una mata de menos de 1 m² en planta no sale. Su **LADO** es el de la línea en que está, aunque esté junto a ella.

Las filas van por tipo, en ese orden (los desvíos y la vegetación, al final), y dentro de cada tipo por PK.

**La tabla por PK**, en el fichero de al lado y en el mismo formato: de cada vía detectada (todas, no solo la recorrida), una fila cada 10 m (lo que diga el cuadro). Lo de cada carril va en dos columnas, la del izquierdo y la del derecho, en el sentido de la línea. Una casilla sin medida lleva «-».

| Columna | Significado |
|---|---|
| VIA | El número de la vía. |
| RECORRIDA | **Si** en la vía por la que va el vehículo. |
| PK | En «km + m». |
| X_UTM, Y_UTM, Z_CARRIL | El eje de la vía en ese PK, con la cota del plano de rodadura (la media de los dos carriles). |
| ANCHO | El ancho de vía: la mediana de lo medido en los metros de la fila. |
| PERALTE | La cota del carril izquierdo menos la del derecho: la mediana en los metros de la fila. |
| ENTREEJE_IZQ, ENTREEJE_DER | La distancia del eje de la vía al de la vía de al lado, a la izquierda y a la derecha. |
| H_CONTACTO_IZQ, H_CONTACTO_DER | La altura del hilo de contacto sobre cada carril, en vertical: la mediana en los metros de la fila. |
| GALIBO_V_IZQ, GALIBO_V_DER | El gálibo libre vertical de cada carril: de él a lo más bajo que tiene encima, a 0,25 m o menos de él de través: la bóveda de un túnel, un techado, el dintel de un pórtico, un muro o una señal. Lo sin clasificar (un paso superior) solo cuenta 0,3 m o más por encima del hilo de contacto, porque debajo puede haber un tren y junto al hilo un pantógrafo (sin catenaria, por encima de 4,5 m), y si está sobre los dos carriles a la vez, a 1 m o menos de altura uno de otro: lo que está sobre un carril solo suele ser un cable. No cuentan los hilos, las péndolas, los cables, las ménsulas ni las conexiones de la catenaria, ni los elementos del túnel, ni la vegetación. |
| GALIBO_L_IZQ, GALIBO_L_DER | El gálibo libre lateral: en horizontal, del carril izquierdo a lo más cercano a su izquierda y del derecho a lo más cercano a su derecha, hasta 4 m sobre el carril y a 6 m o menos de él: un poste, un muro, un andén, un techado, un túnel o sus elementos, una señal, un piquete, una caja de registro o un armario. Entre dos vías solo cuenta lo que queda antes de la otra, también hasta 2 m más allá de donde la otra empieza o acaba y donde solo se ve uno de sus carriles; lo sin clasificar (un tren) y la vegetación no cuentan. |
| DIST_VEGETACION_IZQ, DIST_VEGETACION_DER | La distancia a la vegetación: en horizontal, del carril izquierdo a la más cercana a su izquierda y del derecho a la más cercana a su derecha, a cualquier altura y hasta 6 m. Como en el gálibo lateral, entre dos vías solo cuenta la que queda antes de la otra. |

Los metros de una fila son los que tienen su centro de 5 m antes a 5 m después de su PK (cada metro va en una sola fila). Los gálibos y la distancia a la vegetación son el mínimo en ellos; el ancho, el peralte y la altura del contacto, la mediana de lo medido en ellos; el eje y el entreeje, los de su PK.

## Los postes de la catenaria

Un poste es una columna llena de 1,5 a 5 m sobre el plano de la vía, a entre 1,2 y 4 m del eje de la vía más cercana y más alta que el hilo de contacto, con su ménsula hasta el hilo (el más cercano que va sobre una vía; en un desvío, si la ménsula sostiene también la catenaria de la otra vía, a 0,8 m o menos detrás de ese hilo, hasta ella). Sin ménsula, también es poste si tiene pegados (a 0,6 m o menos) dos cables de la catenaria o más, vistos en 20 m o más, es fino (su lado menor, de 0,45 m o menos) y no tiene una copa a su alrededor: los postes de los feeders, o uno con señales que lleva sus cables. También es poste, sin ménsula, uno en el que acaban dos hilos de la catenaria o más, vistos en 3 m o más, con su extremo a 1,5 m o menos de él y sin que sigan al otro lado (un árbol que tapa los cables no es un poste): un poste de anclaje o de compensación. Su equipo (lo unido a él a 1,2 m o menos, desde 0,5 m sobre el plano de la vía, y lo que cuelga debajo: los contrapesos y las ruedas; no lo pegado a él que no sube de 2,5 m y abarca más de 0,6 m, como un matorral, un seto o un armario) sale como poste, y sus riendas (también dos una sobre otra), como otros cables. Un poste sin ménsula pegado a él (un contrapeso que llena sus columnas) es el mismo poste. Un poste con ménsula en el que acaban dos hilos o más así, sin copa a su alrededor (uno de compensación que sostiene también la catenaria de otra vía), lleva también su equipo y sus riendas. Una farola o una señal alta pegadas a dos cables de la catenaria también salen poste. Donde una vía se parte (en un paso entablado, con un carril enrasado que no se ve), su eje sigue, hasta 15 m, por el carril que se ve: el poste de ese tramo no se pierde.

## Las señales de la vía

Se detectan los postes con una placa (carteles y postes kilométricos o hectométricos) y las señales luminosas altas (un mástil con la caja de los focos). Las medidas salen del Catálogo de señales ferroviarias (BOE-A-2017-556): las señales se colocan a unos 2,8 m del eje de la vía; la caja de una señal alta, con su foco más bajo a 2,5 m sobre el carril; las placas, con su borde de abajo a 1,2-1,65 m.

Una señal es un objeto suelto, a entre 1,3 y 4,5 m del eje de la vía más cercana, con un poste fino y vertical y una cabeza encima:

* **Placa**: una cabeza fina, con su borde de abajo a 2 m o menos sobre el carril. También una cabeza pequeña (de 0,35 m o menos de ancho), aunque no sea fina, sobre un poste más fino que ella; por eso, el remate de un poste algo más ancho que él y de 15 cm de alto o más también sale placa.
* **Señal alta**: una caja más alta que ancha, desde 2 m sobre el carril.
* **Placa en un poste de la catenaria**: una placa fina (de 0,15 m de ancho o más y 0,9 m de largo o menos, y de 15 cm de grueso o menos) colgada de un poste de la catenaria, vertical y no más de cuatro veces más larga que ancha, a entre 1 y 6 m del suelo: discos, rombos o carteles. El poste sigue siendo poste. Un contrapeso visto solo por su cara también sale placa; un rombo de 0,9 m o más, una placa de doble cara o una vista de canto pueden no salir.

* **Placas una sobre otra en un poste**: cuando las placas de un poste se tocan (dos rombos por sus puntas, discos tangentes), el poste las parte en dos alas o el herraje las engorda, las piezas que no pasan solas también salen placa si caen en el plano de una placa del mismo poste, o en uno paralelo a 0,4 m o menos (la de la otra cara), son verticales, miden hasta 2,7 x 1 m y tienen al menos dos esquinas vacías: rombos, discos y sus alas. Un contrapeso plano, una pletina o un cable (rectángulos) no; la hiedra plana pegada al poste junto a una placa puede salir placa.
* **Semáforo**: un mástil solo, de 3,5 a 7 m, que arranca a 1,5 m o menos del suelo (puede estar sobre su zócalo), con su escalera inclinada (recta, con sus dos largueros paralelos y sus peldaños cada 0,2-0,4 m, de 0,25 a 0,7 m de ancho y a entre 6° y 45° de la vertical; un tirante de la escalera al mástil o las cajas colgadas del mástil no la estropean; una rienda, un puntal o una rama, no son escalera) y la plataforma con la señal en sus 2,5 m de arriba. Sale como señal alta; su zócalo, si no toca el mástil, como caja de registro. Una escalera vertical, con la mitad de los peldaños sin ver, vista a trozos o con la plataforma más abajo puede no salir; un árbol de dos tallos con ramitas cruzadas a trechos regulares puede salir semáforo.
* **Torre**: una señal alta con su jaula y su escalera, de 3,5 a 7 m de alto y de 2,5 m o menos en planta, hecha de montantes verticales (las columnas de la jaula, la escalera y el mástil), con el mástil 0,4 m o más por encima del resto o con todos sus montantes juntos, a 0,5 m o menos (un poste en H con señales). Sale como señal alta.

No son señales un poste solo, una farola, un armario (tiene su propia clase), una papelera en su poste, la copa de un árbol joven sobre su tronco, un árbol (no tiene montantes), ni el pie de un poste de la catenaria.

Todavía no se detectan las señales luminosas bajas ni las colgadas de una pared o de un hastial. Tampoco una señal pegada a una valla o a un arbusto.

## Los objetos bajos de la vía

Cada uno, con su clase:

* **Piquete**: una estaca suelta de 0,35 a 0,9 m de alto y de 0,3 m o menos en planta, maciza y sin nada encima, a entre 1,9 y 4,5 m del eje de la vía. A veces sus 15-20 cm de abajo quedan como suelo.
* **Baliza**: un objeto entre los dos carriles de una vía, de 0,2 a 2 m de largo y de 0,7 m o menos de ancho, con su cima entre 30 cm por debajo y 10 cm por encima de la cabeza de los carriles. Solo en las vías que se detectan (en el hueco entre dos trozos de una misma vía, también): si una vía no sale, sus balizas tampoco.
* **Caja de registro de vía**: una caja de 0,3 a 1 m de alto y de 0,4 a 2,5 m de lado, con la tapa plana y el pie en el suelo, a 8 m o menos del eje. Puede llevar un poste encima. Lo que tiene esa forma también sale como caja de registro: una caja sobre un poste corto, un banco sin respaldo, una papelera con tapa o un seto recortado.
* **Armario de vía**: una caja de 1,1 a 2,5 m de alto y de 0,3 a 1,5 m de lado, con el techo plano, paredes y nada encima, con el pie en el suelo y a 8 m o menos del eje, fuera de los andenes. Lo que tiene esa forma también sale armario: un contenedor, un arcón, un seto recortado, un pilar o una caseta pequeña. Un armario girado respecto a la vía, con la puerta abierta o de menos de 0,3 m de fondo puede no salir.

La baliza, la caja de registro y el armario se clasifican enteros: lo que hay en su planta, desde 8 cm sobre el suelo, es de ellos aunque lo hubieran cogido el suelo, el balasto o una traviesa.

No son objetos de la vía una mata de hierba (tiene pocos puntos por vóxel), una piedra, una mata redonda ni el pie de una pilona o de una papelera.

Lo que ya era de la clase de las señales (por ejemplo, de la [clasificación urbana](../urbana/clasificacion-urbana.md)) y ahora no sale como señal pasa a sin clasificar, pero solo donde podría haber una señal de la vía (de 0,55 a 5,25 m del eje de una vía y hasta unos 7,5 m de alto). Lo que era piquete, baliza o caja de registro, en toda la franja donde se buscan.

## Las farolas

Es farola un poste fino (de 0,35 m o menos) de 3 m de alto o más sobre lo que pisa (en un andén, su losa), con un brazo arriba de 0,5 m o más (la luminaria) o de 9 m o más sin él, lejos de los postes de la catenaria y a entre 3,5 y 15 m del eje de la vía más cercana (más cerca van los postes de la catenaria y las señales). El fuste tiene que ser uno, fino y recto; un cartel, una banderola o una rama pegados a él no importan. No son farolas un árbol (su copa es gruesa, o su tronco se tuerce o se abre en ramas), un pilar de una marquesina o de una estación bajo tierra (bajo un techado o la bóveda de un túnel, a 1 m o menos sobre su cima, o pegado a ellos) ni lo que va pegado a un muro. Tampoco es farola un cartel en lo alto de un poste de 5 m o menos, aunque esté fuera del andén (un panel fino, de 1,2 m de largo y 0,4 m de alto o más, como el nombre de una estación en banderola): es señal, con su prisma en el vectorial.

Lo que ya era farola (por ejemplo, de la [clasificación urbana](../urbana/clasificacion-urbana.md)) y ahora no sale pasa a sin clasificar, pero solo en el corredor de las vías.

En el vectorial, cada farola son dos prismas, como en la clasificación urbana y en la de carreteras: el fuste, de su pie a la cabeza, y la cabeza (el brazo con la luminaria), orientada a lo largo del brazo. La cabeza es lo ancho que llega a lo alto: una caja o una placa pequeña pegada al fuste más abajo no lo es, pero otra luminaria más baja sí. Las farolas iguales de una estación (seguidas a lo largo de la vía, a 25 m o menos unas de otras, de un alto parecido y tres o más, de los dos lados) se dibujan todas con el mismo modelo, el de sus medidas medianas: cada una en su sitio, con su pie y con el brazo hacia su lado (el de las demás de su andén, o hacia el otro andén). Así los puntos de más de una farola no deforman su dibujo. Las que no son de ninguna serie, con sus propias medidas.

## La vegetación

Es vegetación lo que queda sin otra clase a 0,25 m o más sobre el suelo y tiene la forma de una copa, de un arbusto o de una mata (sus puntos, repartidos en el espacio), con las ramas de dentro y de fuera y los troncos que hay debajo; no la obra, aunque tenga esquinas: un muro, una valla de malla, un murete o un armario.

Una valla de alambre con postes no es vegetación, aunque sus alambres sean ralos o tenga una mata pegada: se queda con la clase que tenía. Es una valla una fila de cuatro postes o más (columnas finas, llenas de 0,3 a 0,8 m sobre el suelo y de 0,8 a 2 m de alto) a entre 1,2 y 6,5 m uno de otro (también si falta alguno), con la cima a la misma altura, en línea (también si la valla gira) y con el alambre de arriba de un poste al siguiente, sin nada a sus lados justo debajo de él (la hierba alta no cuenta). No son una valla un seto ni una fila de árboles. Un trozo de valla tapado por una mata alta puede seguir saliendo como vegetación.

## Los túneles

* **Qué es un túnel**: un tramo de vía cerrado por encima y a los lados (una bóveda o una losa, con sus hastiales) de 20 m o más. Uno más corto es un paso superior, salvo bajo una bóveda (su techo cambia de altura a lo ancho de la vía): desde 6 m, es un túnel. Un paso de techo plano no lo es, aunque tenga cartelas en las esquinas.

* **Las vías**: bajo la bóveda se detectan todas, también la que en la sombra de sus carriles solo deja ver la bóveda.

* **Su clase**: el revestimiento, a 0,2 m o menos del contorno de su sección, es túnel; lo que va pegado a él por dentro, hasta 1 m (cables, bandejas, soportes), elementos del túnel. Por fuera del contorno, a 3 m o más de las bocas, el revestimiento que la sección no recoge (las juntas entre anillos, un rebaje, un nicho) también es túnel. Lo que queda a menos de 10 cm sobre el pie de los hastiales (la solera y sus cunetas) es la plataforma de la vía, con sus propias clases; pero una cuneta o un canal (una cara que acaba 0,3 m o más por debajo de la vía) es muro, también bajo la bóveda y de boca a boca aunque dentro no se vea.

* **Lo que cuelga del techo**: los soportes de la catenaria son ménsula: lo que cuelga 0,4 m o más por debajo del revestimiento, lo toca, va de través (no mide más a lo largo que de través), sobre la vía, de 1,5 m o menos a lo largo y a 2 m o más de las bocas. No lo es lo que corre a lo largo (los hilos, los cables, el carril conductor) ni lo que va a lo largo de la vía (una luminaria).

* **Las bocas**: el frente (la pared de la boca encima y alrededor de la bóveda, de través a la vía, también colgado sobre ella en un paso) y los muros de la boca, a lo largo de la vía, son muro.

El fondo de un nicho a más de 1 m del contorno queda sin clasificar, y un techo plano con las esquinas muy redondeadas se toma por una losa.
