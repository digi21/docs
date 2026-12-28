# Simulación 2D
<!-- id: hidrologia-simulacion-2d -->

[VirtuaLand Hidrología](/mdtopx/fichas-de-herramientas/ficha-de-herramientas-virtualand/virtualand-hidrologia.md)

Esta herramienta simula cómo corre sobre el DEM el agua de una tormenta, minuto a minuto: por dónde baja, dónde se junta, con qué calado, a qué velocidad y cuándo llega a cada sitio. El resultado principal son unos mapas del terreno con el agua en colores y su leyenda, y un informe que lo explica.

El [encharcamiento](encharcamiento.md) da dónde acaba el agua de una lluvia; la simulación 2D da además cómo y cuándo llega.

## Cómo calcula

Resuelve las ecuaciones de aguas someras con el esquema inercial local de Bates, Horritt y Fewtrell (2010), el de LISFLOOD-FP:

1. Cada nodo del DEM es una celda con su calado de agua. Entre cada dos celdas vecinas pasa un caudal que depende de la diferencia de cota del agua y del rozamiento del terreno (n de Manning).
2. El paso de tiempo se ajusta solo, según el calado máximo, para que el cálculo sea estable (condición de Courant).
3. La lluvia cae a la vez en todo el DEM, según el hietograma, y el método de pérdidas se queda con su parte.
4. El agua que llega al borde del DEM, o a un nodo sin dato, sale con el caudal de calado normal, si así se elige.
5. Con flujo rápido en cauces empinados, el esquema se vuelve inestable: por eso el caudal de cada lado se limita al de un número de Froude (1 por omisión).

El volumen se conserva: la lluvia es igual a las pérdidas, más lo que sale del DEM, más lo que queda.

## Cuadro de diálogo

* **Lluvia**
  * **Hietograma**: la intensidad de la lluvia, en mm/h, de cada bloque de tiempo, separadas por espacios. Por omisión, «20 60 100 40» con bloques de 10 minutos: una tormenta de 36,7 mm en 40 minutos, con la punta en el tercer bloque. Después del último bloque no llueve.
  * **Duración de cada bloque**: en minutos.
* **Pérdidas**
  * **Ninguna**: escurre toda la lluvia.
  * **P0 (5.2-IC)**: el umbral de escorrentía P0, en mm (5 por omisión). Mientras la lluvia acumulada P no pasa de P0 no escurre nada; después, la lluvia neta acumulada es (P − P0)² / (P + 4 · P0), como en la Instrucción 5.2-IC. Con un P0 alto para la lluvia apenas escurre agua y no se ve inundación: con P0 = 10 mm, de 18 mm de lluvia escurre poco más de 1 mm.
  * **Horton**: la capacidad de infiltración baja con el tiempo, f(t) = fc + (f0 − fc) · e^(−k·t), con f0 y fc en mm/h y k en 1/h. Se infiltra del agua que hay en cada celda.
* **Flujo**
  * **Tiempo simulado**: en minutos. Puede ser más largo que la lluvia, para ver cómo se vacía el terreno después.
  * **n de Manning**: el rozamiento, el mismo en todo el DEM. Valores orientativos: 0,015 en asfalto, 0,03 en pastos y tierras de labor y de 0,05 a 0,1 en matorral y bosque.
  * **Froude máx. (0: sin límite)**: el límite de la velocidad en cada lado, u ≤ Fr · √(g · h). Con 1 el cálculo es lo más estable posible, y en los cauces empinados el agua va algo más despacio y más honda de lo real; con 2 baja más deprisa. Con 0 no hay límite, y en las pendientes fuertes el agua se apila de forma irreal.
  * **Sale por el borde** e **y por los huecos sin datos**: si se desmarcan, el borde o los huecos son paredes y el agua se queda.
* **Resultados**
  * **Zonas: calado mínimo** y **Zonas: área mínima**: lo que cuenta como inundado (por omisión, más de 5 cm de agua) y las zonas más pequeñas que no salen en el dibujo.
  * **Mapa: calado máximo**, **Mapa: peligrosidad** y **Mapa: tiempo de llegada**: una imagen nueva por cada uno, georreferenciada, con el terreno sombreado, el agua en colores y la leyenda a la derecha. Es lo que mejor se lee; por omisión salen los dos primeros. Se pueden guardar en TIFF.
  * **Dibujo con las zonas**: un dibujo con el contorno de las zonas inundadas y los puntos de control, con su tabla, para llevarlo a un plano o a un SIG.
  * **DEM: calado máximo**, **DEM: velocidad máxima**, **DEM: tiempo de llegada** y **DEM: calado final**: los valores de cada celda como DEM nuevos, para calcular con ellos o exportarlos. Vistos como un DEM no se leen bien: para mirar el resultado, use los mapas.
* **Informe**
  * **Puntos de control (fichero, opcional)**: un fichero de puntos (Shape, DXF, DGN, BIN, GeoPackage, KML, TXT o CSV). En cada punto se guarda el calado unas 120 veces durante la simulación, y el informe dibuja cómo sube y baja el agua. Si se deja vacío, no hay puntos de control.
  * **Informe HTML**: la página que lo explica todo: qué ha pasado, en frases; los tres mapas con su leyenda; el hidrograma de cada punto de control; la lluvia, el balance del agua, las zonas mayores y los parámetros. Se propone junto al DEM; el botón **...** permite elegir otro fichero. Si se escribe solo un nombre, sin carpeta, va a la carpeta del DEM. Si el fichero existe, se sustituye. Al terminar, el informe se abre en el navegador.

Al pulsar **Aceptar** se comprueban el hietograma, que exista el fichero de puntos de control (si se ha escrito) y la carpeta del informe; si algo falla, el cuadro sigue abierto con el campo marcado. Durante el cálculo, la barra de progreso avanza con el tiempo simulado, y se puede cancelar.

## Resultado

* Los mapas que se hayan marcado, como imágenes nuevas: «Mapa de calados de», «Mapa de peligrosidad de» y «Mapa de llegada de», seguidos del nombre del DEM.
* En la ventana de información, lo que ha pasado en unas frases: cuánto ha llovido y cuánto ha escurrido, cuántas hectáreas se inundan y lo hondo que llega el agua, cuántas tienen peligrosidad alta, cuándo llega el agua y qué parte sale del DEM. Si casi no escurre agua, lo dice y explica por qué.
* Si se marcó, el informe HTML, que se abre en el navegador.
* Si se marcaron, el dibujo y los DEM con los datos. El dibujo («Simulación 2D de» y el nombre del DEM) tiene los códigos **INUN2D** (el contorno de cada zona) y **CONTROL** (los puntos de control), enlazados con su fila de la tabla **SIMULACION_2D**:

  | Campo | Contenido |
  |---|---|
  | ZONA | Número de la zona, de mayor a menor área (0 en los puntos de control) |
  | PUNTO | Nombre del punto de control (vacío en las zonas) |
  | AREA | Área de la zona, en m² |
  | CALADO_MAX | Calado máximo, en m |
  | VELOC_MAX | Velocidad máxima, en m/s |
  | LLEGA_MIN | Minutos hasta que llegó el agua (1 cm); −1 si no llegó |

## Cómo leer el resultado

![Mapa de calados de una tormenta de 36,7 mm en un DEM de 1,1 km de lado](../../../images/hidrologia-simulacion-ejemplo.png)

* **El mapa de calados** es el terreno sombreado con el agua más honda que hubo en cada sitio durante la simulación. Los azules muy claros que siguen las laderas son la lámina de agua que corre, de 1 a 5 cm. Los azules más oscuros son el agua que se junta en los fondos de valle, en los cauces y en las depresiones; la leyenda dice el calado de cada color.
* **El mapa de peligrosidad** marca en rojo donde el agua es peligrosa para las personas y los bienes: donde el calado pasa de 1 m, la velocidad de 1 m/s o su producto de 0,5 m²/s (el criterio de la zona de flujo preferente del Reglamento del Dominio Público Hidráulico). En azul, el resto de lo inundado.
* **El mapa de llegada** colorea lo inundado según el minuto en que empezó a llegar el agua: los colores claros se inundan antes.
* En el ejemplo, la tormenta por omisión (36,7 mm en 40 minutos, P0 = 5 mm, n = 0,05) sobre un DEM de 1,1 km de lado con paso de 1 m: escurren 17,7 mm de media; se inundan 6,9 ha con más de 5 cm de agua y el agua más honda llega a 2,2 m, en una depresión; 1,9 ha tienen peligrosidad alta, casi todas en los cauces principales; el agua llega a la mitad de lo inundado antes del minuto 22, y del agua que escurre sale del DEM el 27 %.
* Para seguir un sitio concreto, póngalo como punto de control: el informe dibuja cómo sube y baja el agua allí.

## Límites

* El esquema no tiene el término advectivo de las ecuaciones de aguas someras. Vale para llanuras de inundación y flujo lento. En los cauces empinados, el límite de Froude lo mantiene estable, a costa de que el agua vaya más despacio y algo más honda de lo real.
* Junto al borde del DEM o a un hueco sin datos, donde el terreno no baja hacia fuera, el agua sale despacio (con la pendiente mínima de 0,001) y se acumulan unos centímetros que no son reales: deje un margen alrededor de la zona que interesa.
* Junto a una salida, en laderas con flujo rápido, el calado puede alternar de una celda a la siguiente, un 5 o un 10 % por encima y por debajo.
* Cada nodo del DEM es una celda, y el paso de tiempo baja cuando sube el calado máximo: un DEM grande con paso fino tarda. En el ejemplo, 40 minutos simulados tardaron unos cuatro minutos y medio.
