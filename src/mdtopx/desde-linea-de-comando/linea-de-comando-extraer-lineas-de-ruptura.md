# Extraer líneas de ruptura
<!-- id: linea-de-comando-extraer-lineas-de-ruptura -->

[Extraer líneas de ruptura](/mdtopx/modulo-virtualand/extraer-lineas-de-ruptura.md)

Para ejecutar esta herramienta desde la línea de comando, escribe:

```bash
MDTopX [archivo de entrada] /RUP [archivo de salida]
```

El archivo de salida es obligatorio. Si no indicas el archivo de salida, MDTopX no ejecuta la orden y escribe en MDTopX.LOG el mensaje «La orden /RUP tiene argumentos obligatorios ausentes o no válidos. MDTopX termina sin procesar el archivo.» (con MDTopX en inglés, «The /RUP command has missing or invalid required arguments. MDTopX ends without processing the file.»).

El archivo de entrada es un archivo DEM (modelo digital de elevaciones en rejilla, extensión DEM) que esté suavizado con la herramienta [Suavizado](/mdtopx/modulo-virtualand/suavizado.md) de la interfaz. MDTopX calcula las vaguadas, las divisorias y los puntos de interés del terreno con el método clásico o con el hidrológico (clave **Metodo**, abajo). Con un DEM sin suavizar o con un DEM de celda variable, MDTopX no calcula nada y no crea el archivo de salida. Con un archivo de triangulación (extensión MDT), la orden no tiene efecto.

El archivo de salida contiene las líneas de ruptura y los puntos de interés calculados. MDTopX elige el formato por la extensión del nombre: por ejemplo, BIN (DIGI) con .bin, Shape con .shp o GeoPackage con .gpkg. Con el método hidrológico, el resultado lleva una tabla de atributos (ver [Extraer líneas de ruptura](/mdtopx/modulo-virtualand/extraer-lineas-de-ruptura.md)): con .bin, MDTopX la escribe en un archivo .dbf con el mismo nombre; con .shp, crea nombre_L.shp (líneas) y nombre_P.shp (puntos), cada uno con su tabla, sin los textos de cota; con .gpkg, un solo archivo con las capas de líneas, puntos y textos (los textos, sin campos).

Licencia: la herramienta requiere la licencia de MDTopX; sin ella, MDTopX termina sin ejecutar la orden. MDTopX necesita además el módulo VirtuaLand para guardar el archivo de salida. Sin ese módulo, MDTopX calcula las líneas de ruptura, pero no crea el archivo de salida.

Para configurar el cálculo, añade a MDTopX.ini la sección **\[LineasRuptura]** con las claves siguientes. Si una clave no existe o está vacía, MDTopX usa el valor guardado en la configuración del usuario (el último que se usó en el cuadro de diálogo de la interfaz de MDTopX) o, si no hay ninguno guardado, el valor predeterminado indicado:

* **Metodo**: 0 (método clásico) o 1 (método hidrológico). Valor predeterminado: 0.

Claves del método clásico:

* **Escala**: denominador de la escala del resultado, un número entero. MDTopX lo usa para calcular el paso de muestreo dentro de cada celda del DEM: la escala multiplicada por 0,00004 metros, limitado a entre 1/100 y 1/10 del tamaño de la celda. Valor predeterminado: 1000.
* **CambiarAutoTol**: 1 (las tolerancias de generalización salen de Escala: Escala × 0,00004 metros la lineal y Escala × 0,0002 metros cuadrados la superficial, sin mirar TolLineal ni TolSuperficial) o 0 (MDTopX usa TolLineal y TolSuperficial). Valor predeterminado: 1.
* **TolLineal**: tolerancia de generalización lineal en metros, solo con CambiarAutoTol = 0. Con 0, MDTopX no generaliza y el cálculo puede tardar mucho más. Valor predeterminado: 0,04.
* **TolSuperficial**: tolerancia de generalización superficial en metros cuadrados, solo con CambiarAutoTol = 0. Valor predeterminado: 0,2.
* **CurvaturaMinima**: valor absoluto de la curvatura por debajo del cual un elemento no se considera línea de ruptura. Valor predeterminado: 0.
* **DistanciaMinima**: longitud mínima en metros de una línea de ruptura. MDTopX borra las líneas más cortas. Valor predeterminado: 0.

Claves del método hidrológico:

* **AreaMinimaValle**: superficie de fondo de valle, en metros cuadrados, que tiene que drenar hacia un punto para que empiece una vaguada. Con 0, MDTopX usa el 0,2 % de la superficie con datos del DEM. Valor predeterminado: 0.
* **PersistenciaMinima**: persistencia mínima, en metros, de las cumbres, los fondos y los collados que se incluyen. Valor predeterminado: 1.
* **CodigoPorOrden**: 0 (las líneas se registran con su código) o 1 (con su código sin las cifras finales seguido de su orden, de 1 a 9: A1, A2…). Valor predeterminado: 0.

Claves de los dos métodos:

* **DistMaximaUnion**: distancia máxima de unión, en metros. Las líneas con un hueco entre ellas de hasta esta distancia se unen en una sola (ver [Extraer líneas de ruptura](/mdtopx/modulo-virtualand/extraer-lineas-de-ruptura.md)). Con 0 no se une nada; con un valor negativo, MDTopX usa diez veces el paso de la rejilla. Valor predeterminado: -1.
* **CodigoVaguadas**: código en el que MDTopX registra las líneas de vaguada. Valor predeterminado: A0.
* **CodigoDivisorias**: código en el que MDTopX registra las líneas divisorias. Valor predeterminado: R0.
* **CodigoCumbres**: código en el que MDTopX registra los puntos de cumbre. Valor predeterminado: R0.
* **CodigoFondos**: código en el que MDTopX registra los puntos de fondo. Valor predeterminado: A0.
* **CodigoCollados**: código en el que MDTopX registra los puntos de collado. Valor predeterminado: V0.
* **IncluirPuntos**: 0 (sin puntos de interés ni textos) o 1 (incluye las cumbres, los fondos y los collados como puntos y, si AlturaCota no es 0, un texto con su cota junto a cada uno). Con 0, el método hidrológico no los busca: en un modelo grande tarda mucho menos y las líneas son las mismas. Valor predeterminado: 1.
* **AlturaCota**: altura en metros del texto con la cota. Con el valor 0, MDTopX no añade textos aunque IncluirPuntos valga 1. Valor predeterminado: 1.
* **DxCota**: desplazamiento horizontal en metros del texto respecto al punto. Valor predeterminado: 0,5.
* **DyCota**: desplazamiento vertical en metros del texto respecto al punto. Valor predeterminado: 0,5.
* **IncrX** e **IncrY**: MDTopX lee estas claves, pero el cálculo de las líneas de ruptura no las usa. Valores predeterminados: 1 y 1.

Con el método clásico:

```ini
[LineasRuptura]
Metodo = 0
Escala = 1000
CambiarAutoTol = 1
CurvaturaMinima = 0.001
DistanciaMinima = 5
CodigoVaguadas = A0
CodigoDivisorias = R0
CodigoCumbres = R0
CodigoFondos = A0
CodigoCollados = V0
IncluirPuntos = 1
AlturaCota = 1
DxCota = 0.5
DyCota = 0.5
```

Con el método hidrológico:

```ini
[LineasRuptura]
Metodo = 1
AreaMinimaValle = 0
PersistenciaMinima = 1
CodigoPorOrden = 1
DistMaximaUnion = 20
CodigoVaguadas = A0
CodigoDivisorias = R0
IncluirPuntos = 1
AlturaCota = 1
```

MDTopX no distingue entre mayúsculas y minúsculas en los nombres de sección y de clave.

Vea también:

* [Introducción a la línea de comandos](./)
