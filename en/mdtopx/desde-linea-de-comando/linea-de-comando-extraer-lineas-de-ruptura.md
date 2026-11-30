# Extract breaklines
<!-- id: linea-de-comando-extraer-lineas-de-ruptura -->
<!-- origen: d31ca9870e734b795059e54d2e1e9007af665afa -->

[Extract breaklines](/mdtopx/modulo-virtualand/extraer-lineas-de-ruptura.md)

To run this tool from the command line, enter:

```bash
MDTopX [archivo de entrada] /RUP [archivo de salida]
```

The output file is mandatory. If you do not specify the output file, MDTopX does not run the command and writes to MDTopX.LOG the message "La orden /RUP tiene argumentos obligatorios ausentes o no válidos. MDTopX termina sin procesar el archivo." (with MDTopX in English, "The /RUP command has missing or invalid required arguments. MDTopX ends without processing the file.").

The input file is a DEM file (digital elevation model as a grid, DEM extension) that has been smoothed with the interface tool [Smoothing](/mdtopx/modulo-virtualand/suavizado.md). MDTopX calculates the valley lines, ridge lines and points of interest of the terrain with the classic or the hydrological method (key **Metodo**, below). With an unsmoothed DEM or a variable-cell DEM, MDTopX calculates nothing and does not create the output file. With a triangulation file (MDT extension), the command has no effect.

The output file contains the calculated breaklines and points of interest. MDTopX selects the format from the file name extension: for example, BIN (DIGI) with .bin, Shape with .shp or GeoPackage with .gpkg. With the hydrological method, the result carries an attribute table (see [Extract breaklines](/mdtopx/modulo-virtualand/extraer-lineas-de-ruptura.md)): with .bin, MDTopX writes it to a .dbf file with the same name; with .shp, it creates name_L.shp (lines) and name_P.shp (points), each with its table, without the elevation texts; with .gpkg, a single file with the line, point and text layers (the texts, with no fields).

License: the tool requires the MDTopX license; without it, MDTopX exits without running the command. MDTopX also needs the VirtuaLand module to save the output file. Without that module, MDTopX calculates the breaklines but does not create the output file.

To configure the calculation, add the **\[LineasRuptura]** section to MDTopX.ini with the following keys. If a key is missing or empty, MDTopX uses the value stored in the user's configuration (the last value used in the dialog of the MDTopX interface) or, if none is stored, the default value shown:

* **Metodo**: 0 (classic method) or 1 (hydrological method). Default: 0.

Keys of the classic method:

* **Escala**: scale denominator of the result, an integer. MDTopX uses it to calculate the sampling step inside each DEM cell: the scale multiplied by 0.00004 meters, limited to between 1/100 and 1/10 of the cell size. Default: 1000.
* **CambiarAutoTol**: 1 (the generalization tolerances come from Escala: Escala × 0.00004 meters the linear one and Escala × 0.0002 square meters the area one, ignoring TolLineal and TolSuperficial) or 0 (MDTopX uses TolLineal and TolSuperficial). Default: 1.
* **TolLineal**: linear generalization tolerance in meters, only with CambiarAutoTol = 0. With 0, MDTopX does not generalize and the calculation can take much longer. Default: 0.04.
* **TolSuperficial**: area generalization tolerance in square meters, only with CambiarAutoTol = 0. Default: 0.2.
* **CurvaturaMinima**: absolute curvature value below which an element is not considered a breakline. Default: 0.
* **DistanciaMinima**: minimum length in meters of a breakline. MDTopX deletes shorter lines. Default: 0.

Keys of the hydrological method:

* **AreaMinimaValle**: area of valley bottom, in square meters, that must drain towards a point for a valley line to start there. With 0, MDTopX uses 0.2 % of the DEM area with data. Default: 0.
* **PersistenciaMinima**: minimum persistence, in meters, of the summits, bottoms and saddles included. Default: 1.
* **CodigoPorOrden**: 0 (lines are recorded with their code) or 1 (with their code without its trailing digits followed by their order, 1 to 9: A1, A2…). Default: 0.

Keys of both methods:

* **CodigoVaguadas**: code in which MDTopX records valley lines. Default: A0.
* **CodigoDivisorias**: code in which MDTopX records ridge lines. Default: R0.
* **CodigoCumbres**: code in which MDTopX records summit points. Default: R0.
* **CodigoFondos**: code in which MDTopX records bottom points. Default: A0.
* **CodigoCollados**: code in which MDTopX records saddle points. Default: V0.
* **IncluirPuntos**: 0 (no points of interest and no texts) or 1 (includes the summits, bottoms and saddles as points and, if AlturaCota is not 0, an elevation text next to each one). Default: 1.
* **AlturaCota**: height in meters of the elevation text. With the value 0, MDTopX adds no texts even if IncluirPuntos is 1. Default: 1.
* **DxCota**: horizontal offset in meters of the text from the point. Default: 0.5.
* **DyCota**: vertical offset in meters of the text from the point. Default: 0.5.
* **IncrX** and **IncrY**: MDTopX reads these keys, but the breakline calculation does not use them. Defaults: 1 and 1.

With the classic method:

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

With the hydrological method:

```ini
[LineasRuptura]
Metodo = 1
AreaMinimaValle = 0
PersistenciaMinima = 1
CodigoPorOrden = 1
CodigoVaguadas = A0
CodigoDivisorias = R0
IncluirPuntos = 1
AlturaCota = 1
```

MDTopX does not distinguish between uppercase and lowercase in section and key names.

See also:

* [Introduction to the command line](./)
