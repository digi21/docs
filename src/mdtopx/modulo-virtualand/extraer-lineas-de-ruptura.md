# Extraer líneas de ruptura
<!-- id: extraer-lineas-de-ruptura -->

[VirtuaLand General](/mdtopx/fichas-de-herramientas/ficha-de-herramientas-virtualand/virtualand-general.md)

![Cuadro de diálogo Líneas de ruptura](../../images/image-110.png)

Esta herramienta calcula las líneas de ruptura de un modelo digital del terreno en rejilla (DEM): las vaguadas, las divisorias y los puntos de interés del relieve (cumbres, fondos y collados). El DEM tiene que estar [suavizado](/mdtopx/modulo-virtualand/suavizado.md). Al llamar a la herramienta se muestra un cuadro de diálogo con los campos siguientes.

## Método

* **Clásico**: busca, en cada celda de la superficie suavizada, los puntos donde la pendiente por filas o por columnas cambia de signo, y los une en líneas. Da muchas líneas, también las de detalle, sin jerarquía y dependiendo de la orientación de la rejilla.
* **Hidrológico (jerarquía y atributos)**: calcula cómo drena el agua por el DEM y obtiene:
  * las **vaguadas** como una red de cauces con su jerarquía, ajustadas al fondo de la superficie suavizada (no dependen de la orientación de la rejilla). Cada cauce es una sola línea, desde su cabecera hasta donde sale del modelo o desemboca en otro;
  * las **divisorias** como los límites entre cuencas, solo donde hay una cresta;
  * las **cumbres, fondos y collados** importantes, filtrados por su persistencia.

  Cada línea y cada punto lleva sus datos en la tabla de atributos del dibujo (ver [Resultado](#resultado)).

## Método clásico

* **Escala**: denominador de la escala del resultado. Pulsando [**Avanzado...**](../herramientas-mdt/curvado/curvado-avanzado.md) se pueden ver o cambiar las tolerancias de generalización lineal y superficial. Con la opción **Cambiar automáticamente las tolerancias al cambiar el factor de escala** marcada, las tolerancias salen siempre de la escala (con 1:1000, 0,04 m y 0,2 m²); desmarcada, se usan las que se escriban.
* **Límite de curvatura**: valor de la curvatura por debajo del cual un elemento no se considera línea de ruptura.
* **Distancia mínima**: longitud mínima de las líneas, en metros.

## Método hidrológico

* **Área mínima de valle (0: auto)**: superficie de fondo de valle, en metros cuadrados, que tiene que drenar hacia un punto para que empiece una vaguada. Cuanto menor sea, más vaguadas y más cortas. Con 0, MDTopX usa el 0,2 % de la superficie con datos del DEM.
* **Persistencia mínima de puntos**: en metros. Una cumbre se incluye si se eleva al menos esa altura sobre el collado que la une a otra más alta; un fondo, si tiene al menos esa profundidad hasta el punto por donde rebosaría; un collado, si la cumbre o el fondo que separa la cumple.
* **Código de las líneas por su orden (A1, A2...)**: las vaguadas y las divisorias se registran con su código, sin las cifras finales, seguido de su orden (de 1 a 9). Con el código A0, una vaguada de orden 3 se registra en A3. Sirve para simbolizar la red según su importancia.

## Para los dos métodos

* **Distancia máxima de unión**: en metros. Las líneas con un hueco entre ellas de hasta esta distancia se unen en una sola. Al abrir el cuadro propone diez veces el paso de la rejilla; con 0 no se une nada.
  * Con el método hidrológico se unen los trozos de las divisorias, que se cortan donde la cresta se pierde. Primero, los de la misma divisoria, siguiendo su trazado; después, los de divisorias distintas, por los extremos que son el más cercano el uno del otro. No se une nada que cruce una vaguada, ni dos líneas que se doblarían sobre sí mismas.
  * Con el método clásico se unen las líneas del mismo código por sus extremos más cercanos, como en [Juntar entidades cercanas](/mdtopx/otras-herramientas/editar-elementos/juntar-entidades-cercanas.md).
* **Incluir puntos importantes**: incluye las cumbres, los fondos y los collados como puntos y, junto a cada uno, un texto con su cota. Se indica la altura del texto (con 0, sin textos) y su posición respecto al punto (dX y dY), en metros. Desmarcada, el resultado no lleva puntos ni textos. Además, con el método hidrológico MDTopX no los busca, y en un modelo grande tarda mucho menos; las líneas son las mismas.
* **Códigos**: códigos en los que se registran las vaguadas, las divisorias, las cumbres, los fondos y los collados.

## Resultado

El resultado es un dibujo nuevo con las líneas de ruptura y los puntos de interés. Se puede guardar en cualquiera de los formatos de dibujo de MDTopX: BIN de DIGI, DXF de AutoCAD, DGN de MicroStation, Shape de ESRI, GeoPackage…

Con el método hidrológico, el dibujo lleva una tabla de atributos con una fila por cada línea y por cada punto; en el dibujo, el texto de la cota de un punto comparte la fila de su punto. Para conservar la tabla, guarda el dibujo en:

* **BIN**: MDTopX escribe la tabla en un archivo .dbf con el mismo nombre.
* **Shape**: las líneas y los puntos van en dos archivos (nombre_L.shp y nombre_P.shp), cada uno con su tabla. Shape no guarda los textos.
* **GeoPackage**: un solo archivo con las capas de líneas y de puntos, cada una con su tabla, y la de textos, sin campos.

Los campos son:

| Campo | Contenido |
| --- | --- |
| TIPO | VAGUADA, DIVISORIA, CIMA, HOYA o COLLADO. |
| ID | Número de la línea o del punto. |
| ABAJO | Vaguadas: ID de la vaguada en la que desemboca; −1 si sale del modelo. |
| ORDEN | Vaguadas: orden de Strahler. Divisorias: el orden de la vaguada en la que se juntan las dos cuencas que separa; en una divisoria unida, el mayor de los de sus trozos. |
| SHREVE | Vaguadas: número de cabeceras que tiene aguas arriba. |
| HORTON | Vaguadas: orden de Horton (el cauce principal conserva el orden mayor hasta su cabecera). |
| HACK | Vaguadas: orden de Hack (1 en el cauce principal, 2 en sus afluentes…). |
| AFLUENTES | Vaguadas: número de vaguadas que desembocan en ella. |
| AREA_INI, AREA_FIN | Vaguadas: superficie, en m², que drena por su primer y por su último punto. |
| LONGITUD | Longitud en planta, en metros. |
| DESNIVEL | Diferencia de cota entre el primer y el último punto, en metros. |
| PEND_MED | Pendiente media: DESNIVEL / LONGITUD. |
| CAMBIO_PEN | Cambio de pendiente medio a un lado y otro de la línea: cuanto mayor, más marcada es la ruptura. Los huecos cerrados no cuentan. |
| AJUSTADA | Parte de los vértices (de 0 a 1) que caen en un fondo o en una cresta de la superficie. Baja en las líneas con huecos cerrados. |
| PESO | Importancia de la línea, de 0 a 1, a partir del cambio de pendiente y del orden. Sirve para filtrar o simbolizar. |
| COTA | Puntos: cota, en metros. |
| PERSIST | Puntos: persistencia, en metros. Vacío en la cumbre más alta (en la de cada zona con datos, si hay varias). |
| AREA, VOLUMEN | Fondos: superficie (m²) y volumen (m³) que se inundarían hasta rebosar. Cumbres: los que quedan por encima de su collado; en la cumbre más alta, toda la zona con datos y volumen 0. |

## Sobre una triangulación (TIN)

![Cuadro de diálogo Buscar líneas de ruptura de una triangulación](../../images/buscar-lineas-de-ruptura-tin.png)

En una vista de triangulación, la misma orden abre el cuadro **Buscar líneas de ruptura**, con dos métodos:

* **Cambios de pendiente**: agrupa los triángulos vecinos de inclinación parecida (los que difieren menos que el **Ángulo mínimo de pendiente**) en zonas y dibuja los límites entre zonas con el **Código de cambio**, generalizados con la **Tolerancia de generalización**.
* **Hidrológico (jerarquía y atributos)**: el mismo método que en un DEM, sobre los triángulos, con los mismos campos (son los mismos datos: lo que se cambie aquí se ve en el cuadro del DEM, y al revés). No hace falta suavizar nada:
  * las vaguadas y las divisorias van por las aristas de la triangulación, y las cumbres, los fondos y los collados son vértices;
  * el dibujo lleva la misma tabla de atributos; en AJUSTADA, un vértice cuenta si el terreno sube a los dos lados de la línea (vaguadas) o baja a los dos lados (divisorias);
  * con **Área mínima de valle** a 0, MDTopX usa el 0,2 % de la superficie de la triangulación;
  * con **Distancia máxima de unión**, dos divisorias distintas se unen solo si hay un camino por aristas de hasta esa distancia. El cuadro propone diez veces el lado medio de los triángulos.

Para los dos métodos:

* **Añadir las líneas de ruptura a la triangulación**: con el método hidrológico, marca como líneas de ruptura de la triangulación las aristas de las vaguadas y de las divisorias, con su código (con **Código de las líneas por su orden**, el de su orden). Las aristas que ya eran de ruptura conservan su código. Como las líneas van por aristas, los triángulos no cambian.
* **Generar documento de dibujo con las líneas de ruptura**: abre un dibujo nuevo con el resultado.

Esta herramienta se puede ejecutar también [desde la línea de comando](/mdtopx/desde-linea-de-comando/linea-de-comando-extraer-lineas-de-ruptura.md).
