# Gálibos FFCC
<!-- id: galibos-ffcc -->

[FFCC](./)

Mide los gálibos de las vías en una nube ya clasificada. En cada vía coloca uno o varios contornos (por ejemplo, el límite óptimo y el pésimo de ADIF), con el peralte medido en los carriles, y dice:

* dónde los invade algo, y qué es (la clase de los puntos);
* en ancho ibérico, si lo que invade un contorno cumple el gálibo que la Instrucción Ferroviaria de Gálibos da a esa sección, con su radio, su peralte y su insuficiencia de peralte;
* a qué distancia queda lo más cercano de cada lado, en normal, en horizontal y en vertical;
* el entreeje con la vía de al lado y la distancia entre los contornos colocados en las dos;
* en los andenes, su distancia al eje (bq) y su altura sobre el plano de rodadura (hq), comparadas con las de la Instrucción Ferroviaria de Gálibos.

Saca una tabla por PK, una serie de secciones en DXF como las de TuView, las secciones críticas de cada vía, el mapa longitudinal de cada vía (como el CLMAP de TuView) en hojas A3 a 1:200 y un informe en una página web. La nube no cambia.

## Cómo se usa

**Con un fichero.** Abra la nube. En la cinta **MMS**, grupo **FFCC**, pulse **Gálibos FFCC**. Rellene el cuadro de diálogo y pulse **Aceptar**. Al terminar se abre el informe en el navegador.

**Con un proyecto.** Desde la vista del proyecto, pulse **Gálibos FFCC**, rellene el cuadro de diálogo y elija los ficheros. Se miden todos a la vez, de modo que las vías siguen de un fichero al siguiente. Los ficheros se leen del disco (o los cargados) y no cambian; solo se escribe, junto a cada uno, su `.OBJ` con los objetos de conflicto.

La nube tiene que estar clasificada con [Clasificación FFCC](clasificacion-ffcc.md). Las vías salen de los carriles clasificados, como en Vectorial FFCC, con las clases del cuadro de Clasificación FFCC (botón **Clases LiDAR...** de ese cuadro). No hace falta la trayectoria.

## Cómo se colocan los contornos

Los contornos van en coordenadas de vía, como los .THP de TuView: x hacia la derecha, y hacia arriba, y el origen en el eje a la cota de los carriles. En cada fila de la medición (cada 0,25 m por defecto), el origen es el punto medio de las cabezas de los dos carriles, en el plano de rodadura, y el contorno se gira con el peralte medido. **Espejo** lo refleja (x por −x), como el «Mirror THP» de TuView.

Un contorno puede ser:

* un .THP de TuView;
* un dibujo que lea MDTopX (DXF, BIN, DWG...) con el contorno como una polilínea cerrada, con el último vértice en el primero. Si hay varias, se toma la de más área.

Se ponen del más estricto al menos: el primero es el que no se puede invadir (el límite óptimo); los demás, los que hay que revisar (entre el óptimo y el pésimo se revisa con el radio, el peralte y la insuficiencia de peralte: ver [La revisión de cada sección](#la-revisión-de-cada-sección)).

## Qué cuenta y qué no

No cuentan, porque van dentro del gálibo por diseño o no son obstáculos:

* el suelo, el balasto, la plataforma, los carriles, las traviesas y el contracarril;
* el hilo de contacto, el sustentador y las péndolas;
* el ruido.

En la zona del pantógrafo (desde 4,40 m de altura), tampoco las ménsulas, las conexiones transversales de la catenaria ni lo que esté a 10 cm o menos de un hilo de la catenaria, sea cual sea su clase. Tampoco cuenta lo que está junto a la cabeza de un carril (10 cm alrededor), donde va la pestaña de la rueda.

Los andenes se miden aparte (ver [abajo](#los-andenes)) y no cuentan como obstáculo.

Un punto a más de **Alcance** por fuera de un contorno no cuenta para él.

## El estado de cada fila

Por vía y lado, cada fila está en uno de estos estados:

| Estado | Color | Significado |
| --- | --- | --- |
| Invade | Rojo | Hay puntos dentro del primer contorno. |
| Revisar | Naranja | Hay puntos dentro de otro contorno, pero no del primero. |
| Cerca | Amarillo | Sin invadir el último contorno, lo más cercano está a menos de **Cerca**. |
| Libre | Verde | Nada de lo anterior. |

Las filas seguidas de una vía y un lado en el mismo estado forman un tramo (con huecos de hasta 1 m), con su PK inicial y final, su longitud, la peor distancia, la zona (partes bajas, hasta 0,40 m; partes altas; o pantógrafo) y la clase del punto más metido.

## La revisión de cada sección

Los contornos que se dan son los mismos en toda la línea. El gálibo de la Instrucción Ferroviaria de Gálibos (IFG) no: depende del radio, del peralte y de la insuficiencia de peralte de cada sección. Con **Revisar cada sección con su gálibo de la IFG**, en ancho ibérico, la herramienta lo calcula en cada fila de la medición y mira cada punto contra él. Así se resuelve lo que queda entre el contorno óptimo y el pésimo.

De la fila salen:

* el **radio** y el lado de la curva, el **peralte** y el **acuerdo vertical**, medidos en los carriles;
* la **insuficiencia de peralte**, con la velocidad máxima de su tramo: I = L·V²/(g·R) − D, entre 0 y 175 mm. Sin velocidad, lo más desfavorable: el gálibo es el que cubre los de todas las velocidades hasta 220 km/h, la más alta en ancho ibérico. Sale alrededor de 1 cm más ancho en las rectas y hasta unos 10 cm en las curvas: con la velocidad de la línea, el resultado es más ajustado.

El cuadro da lo demás: el gálibo de las partes altas y el de las bajas, el estado de la vía (las oscilaciones) y las velocidades. Se calcula el **gálibo límite** o, con **Vía de construcción o renovación**, el **gálibo nominal**, con sus márgenes (0,20 m a los lados y 0,15 m arriba).

Cada vía y lado queda en uno de estos estados:

| Estado | Significado |
| --- | --- |
| No cumple | Hay puntos dentro del gálibo de la sección, a más de **Precisión de la medida**. |
| Dudoso | Lo más cercano está a **Precisión de la medida** o menos del gálibo, por dentro o por fuera: con la nube no se puede decir. |
| Cumple | Todo queda fuera. |
| Cumple, salvo el pantógrafo | En la tabla de los tramos: cumple en las partes altas y bajas, y además hay algo que invade el contorno en la zona del pantógrafo, que no se calcula. Eso hay que revisarlo aparte. |
| Sin calcular | La sección se sale de la IFG: un radio de menos de 150 m o un acuerdo vertical de menos de 500 m. |

El resultado va en el informe (un apartado con los metros de cada vía en cada estado y los tramos que no cumplen o son dudosos, con su sección, y tres columnas más en la tabla de los tramos), en la tabla por PK (al final) y en las secciones DXF (la capa `limite`). Las secciones críticas empiezan por las de los tramos que no cumplen.

> El semáforo, los mapas y los objetos de conflicto siguen siendo los de los contornos dados.

## Qué genera

Todo va en la **Carpeta de las salidas**, con el nombre de la nube (o del proyecto):

* **La tabla por PK**: `<nombre>_tabla.txt`, `<nombre>_tabla.csv` y `<nombre>_tabla.html`. Una fila por vía cada **Tabla por PK cada** m. Cada fila de la medición va al PK más cercano, y de todas las suyas se toma lo peor, para que no se escape nada de lo que cae entre dos PK. Las columnas:
  * `PK`, `VIA`, `X`, `Y`, `Z` (el eje, a la cota del plano de rodadura), `R` (el radio), `D_MM` (el peralte, en mm) y `ANCHO` (el ancho de vía);
  * `ENTREEJE_IZQ` y `ENTREEJE_DER`: el entreeje con la vía de al lado;
  * por cada contorno n: `Cn_VIA_IZQ` y `Cn_VIA_DER`, la distancia entre ese contorno colocado en las dos vías; `Cn_IZQ`, `Cn_IZQ_H` y `Cn_IZQ_V`, la holgura normal, horizontal y vertical a la izquierda (negativa si invade), y lo mismo a la derecha;
  * por lado, el andén: `BQ_`, `HQ_`, `BANDEN_`, `BLIM_`, su estado (`ANDEN_`) y el de la altura (`HQ_ESTADO_`);
  * con la [revisión de cada sección](#la-revisión-de-cada-sección): `V` (la velocidad), `I_MM` (la insuficiencia de peralte, en mm), `RV` (el radio del acuerdo vertical) y, por lado, `LIM_`, la distancia al gálibo de la sección (negativa si invade), y `LIM_ESTADO_`, su estado.
* **La serie de secciones** (si se pide): en `Vía n\Secciones`, un DXF por PK, de **Serie DXF desde el PK** hasta **hasta** cada **cada** m, como los de TuView: `<objeto>_sn00001.dxf`, `<objeto>_sn00002.dxf`...
* **Las secciones críticas**: en `Vía n\Sección Crítica`, las peores de cada vía (como mucho **Secciones críticas por vía**). Primero las que invaden el contorno más estricto y después las demás, sin repetir las que están a menos de 2 m.
* **Los objetos de conflicto**: en «Editar objetos», uno por cada tramo que invade un contorno, con sus puntos, al final de los que ya tuviera la nube (por ejemplo, los de Clasificación FFCC). Un punto que invade y estaba en otro objeto pasa al de conflicto; el que se queda sin puntos se quita. Sus atributos, en este orden: los seis primeros como los de las señales (el ancho en planta, el centro de sus puntos en x, y y z, el acimut hacia el punto más cercano del eje de la vía, o 0 si está a menos de 1 cm de él, y 0), y después el PK del punto más metido (en mm), la vía, el lado (0 izquierdo, 1 derecho), el contorno, la distancia del punto más metido (en mm, negativa dentro), la zona (0 partes bajas, 1 partes altas, 2 pantógrafo) y el PK del principio y del final del tramo (en mm). Con un fichero, guarde la nube para conservarlos. Con un proyecto, se guardan solos en el `.OBJ` de cada fichero (junto a él), con los objetos que ya tuviera; un tramo que pasa de un fichero a otro da un objeto en cada uno. Se quedan sin ellos, y la ventana de información lo dice, los ficheros que estén cargados en el proyecto (descárguelos y repita), los que no se puedan cargar y aquellos cuyos puntos no sean los que se midieron (por ejemplo, porque se han cambiado en disco mientras tanto, o porque los puntos de sus distintos orígenes van intercalados en el fichero).
* **El mapa longitudinal** (si se pide): `<nombre>_mapa_vía_n.html`, con sus imágenes en `Vía n\Mapa`. Ver [abajo](#el-mapa-longitudinal).
* **El informe**: `<nombre>_informe.html`, que se abre al terminar. Lleva el resumen y el semáforo de cada vía, los tramos, los entreejes, los andenes, la holgura frente al PK de cada lado y las secciones críticas dibujadas, con el enlace a su DXF.

### Las secciones DXF

En el plano de la sección: x en horizontal hacia la derecha, y en vertical, con el origen en el eje a la cota del plano de rodadura (es decir, con el giro del peralte). Capas:

| Capa | Contenido |
| --- | --- |
| prof | Los puntos de la sección: los de una franja de 10 cm a lo largo de la vía (en las críticas, de una fila de la medición como poco). |
| thp1 | El contorno de las cotas (por defecto, el último) colocado en la vía. |
| thp1_<nombre> | Los demás contornos de la vía. |
| thp2, thp2_<nombre>... | Los de las otras vías de la sección, de la más cercana a la más lejana. |
| limite | Con la revisión de cada sección, el gálibo de la IFG calculado para esa sección. |
| measures | Las cotas: del vértice del contorno al punto más cercano, con su distancia. |
| 0 | Los ejes graduados cada metro y el cajetín: la empresa, «Object», «Date of Recording», «Position» (el PK), «radius», «Incl.» (el giro del plano de rodadura, en grados) y «Cant» (el peralte, en mm). |

## El mapa longitudinal

Como el CLMAP de TuView: la nube de cada vía desenrollada alrededor del centro de la vía, a la altura del cuadro sobre los carriles (por defecto, 2 m), frente al PK. En horizontal, el PK; en vertical, el ángulo alrededor del centro, de abajo arriba: el lado derecho, la bóveda y el lado izquierdo (del ángulo de −60° al de 240°: lo de más abajo, el suelo y los carriles, no entra), con los puntos a 8 m o menos del centro.

Cada celda es gris con la intensidad del punto más cercano al centro (el que vería un escáner desde él; en blanco, sin puntos) y, encima, con el color de su punto más metido en el contorno de las cotas (por defecto, el último), con las bandas del CLMAP:

| Color | Distancia al contorno |
| --- | --- |
| Morado | Dentro, más de 0,10 m. |
| Magenta | Dentro, de 0,05 a 0,10 m. |
| Rojo | Dentro, hasta 0,05 m. |
| Azul | Fuera, a menos de 0,05 m. |
| Cian | Fuera, de 0,05 a 0,10 m. |
| Verde | Fuera, de 0,10 a 0,15 m. |

Lo que no cuenta en la medición (ver [arriba](#qué-cuenta-y-qué-no)) sale en gris, sin color.

Las hojas son A3 apaisadas a escala 1:200, con dos tiras de 75 m cada una, la regla del PK, las marcas de los ángulos, la leyenda, la barra de escala y el cajetín (la empresa, el objeto, la fecha, la vía, el PK de la hoja y «Hoja n de N»). Para imprimirlas a escala, imprima la página del navegador en A3 apaisado, sin márgenes y al 100 % (o a PDF): 10 m del PK miden 50 mm.

## Los andenes

De cada andén junto a la vía, por metro y lado: bq, la distancia horizontal del borde al eje de la vía, y hq, la altura del borde sobre el plano de rodadura. Con la **Normativa** se comparan con la cota bandén,lím de la Instrucción Ferroviaria de Gálibos (cuadros 3.13, 3.14 y 3.15 en ancho ibérico, y 3.22 en ancho estándar), según el radio, el peralte y la **Velocidad máxima**, con las tolerancias de una vía de construcción o renovación o de una de mantenimiento. Si la medida está a **Precisión de la medida** o menos de un límite, el andén es «dudoso»: con la nube no se puede decir si cumple.

## El PK

El PK de cada fila es su distancia a lo largo de la línea (desde su principio) más el **PK inicial**.

## El cuadro de diálogo

| Campo | Significado |
| --- | --- |
| Contornos | Hasta tres, del más estricto al menos, con el botón **...** para elegirlos. El primero hace falta. **Espejo**: reflejado. |
| Normativa | La de los andenes, el entreeje y la revisión de cada sección: sin tabla, ancho ibérico (1668) o ancho estándar (1435). |
| Velocidad máxima (km/h) | La de la línea, para los andenes y la insuficiencia de peralte. Con 0, sin ella. |
| Vía de construcción o renovación | Las tolerancias del andén de una vía nueva o renovada, y el gálibo nominal en la revisión; si no, las de mantenimiento y el gálibo límite. |
| Revisar cada sección con su gálibo de la IFG | La [revisión de cada sección](#la-revisión-de-cada-sección). Solo con el ancho ibérico. Por defecto, sí. |
| Partes altas, Partes bajas | El gálibo de la IFG que se calcula: GHE16 (por defecto), GEA16, GEB16 o GEC16 por encima de 0,40 m, y GEI3 (por defecto) o GEI2 por debajo. |
| Vía | Balasto en mal estado (por defecto, lo más desfavorable), balasto en buen estado o vía en placa. |
| Otras velocidades, desde su PK | Si la velocidad máxima cambia a lo largo de la línea, el PK y la velocidad de cada cambio, separados por punto y coma: `19+625:140; 21+000:100`. Antes del primero vale la **Velocidad máxima** (con 0, ninguna: lo más desfavorable). Una primera sin PK vale desde el principio, en lugar de la **Velocidad máxima**: `140; 21+000:100`. |
| Alcance (m) | Un punto a más de esto por fuera de un contorno no cuenta para él. Por defecto, 1 m. |
| Fila de la medición (m) | La longitud de cada fila. Por defecto, 0,25 m. |
| Cerca, a menos de (m) | El estado «cerca». Por defecto, 0,10 m. |
| Precisión de la medida (m) | A esto o menos de un límite, el andén o la sección son dudosos. Por defecto, 0,005 m. |
| PK inicial (m) | El PK del principio de la línea. |
| Tabla por PK cada (m) | Por defecto, 5 m. |
| Serie DXF desde el PK, hasta, cada (m) | La serie de secciones de cada vía. Como mucho, 2000 secciones por vía. |
| Secciones críticas por vía | Por defecto, 10. |
| Cotas del contorno | El contorno de la capa thp1 y de las cotas de los DXF. Por defecto, el último (el pésimo). |
| Empresa, Objeto, Fecha de la toma | El cajetín de los DXF y del mapa. El objeto es también el nombre de los DXF; sin él, el de la nube. |
| Mapa longitudinal, alrededor del centro a esta altura (m) | El [mapa longitudinal](#el-mapa-longitudinal) de cada vía, con el centro a esa altura sobre los carriles. Por defecto, con el mapa y a 2 m. |
| Carpeta de las salidas | Por defecto, junto a los datos, con su nombre y «_Galibos»: de `Metro33.las`, `Metro33_Galibos`. La que había se respeta si es de esos datos; si no, se cambia por la de por defecto, para no sobrescribir las salidas de otros datos. |
| Valores por defecto | Vuelve a los valores por defecto de los números, la normativa, las casillas y la carpeta (no de los contornos ni del cajetín). |

## Limitaciones

* La revisión de cada sección es solo para el ancho ibérico, y no calcula el gálibo del pantógrafo.
* En las curvas de transición, el radio es el medio de los 30 m de alrededor de la fila.
* El PK no se toma todavía de un trazado (.VIA): es la distancia a lo largo de la línea más el PK inicial.
* La catenaria que no está clasificada (o que lo está con otra clase) cuenta como obstáculo en el pantógrafo, salvo la que está a 10 cm de un hilo detectado.

## Desde Python

La misma medición, y el gálibo límite y el del pantógrafo de la Instrucción Ferroviaria de Gálibos calculados por fórmulas, están en el paquete de Python `mdtopx`: ver [Gálibos de ferrocarril](../../programacion/python/mdtopx-galibos-ferrocarril.md).
