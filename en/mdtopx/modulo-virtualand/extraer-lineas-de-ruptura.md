# Extract breaklines
<!-- id: extraer-lineas-de-ruptura -->
<!-- origen: e08ed40daa4d1ac4b8c953382ac1d43cdeffe11b -->

[VirtuaLand General](/mdtopx/fichas-de-herramientas/ficha-de-herramientas-virtualand/virtualand-general.md)

![Breaklines dialog](../../images/image-110.png)

This tool calculates the breaklines of a grid digital terrain model (DEM): the valley lines, the ridge lines and the points of interest of the relief (summits, bottoms and saddles). The DEM must be [smoothed](/mdtopx/modulo-virtualand/suavizado.md). The tool displays a dialog with the following fields.

## Method

* **Classic**: in each cell of the smoothed surface, finds the points where the slope along rows or along columns changes sign, and joins them into lines. It gives many lines, including small details, with no hierarchy and depending on the grid orientation.
* **Hydrological (hierarchy and attributes)**: calculates how water drains over the DEM and obtains:
  * the **valley lines** as a stream network with its hierarchy, fitted to the bottom of the smoothed surface (they do not depend on the grid orientation);
  * the **ridge lines** as the boundaries between basins, only where there is a crest;
  * the significant **summits, bottoms and saddles**, filtered by their persistence.

  Each line and each point carries its data in the attribute table of the drawing (see [Result](#result)).

## Classic method

* **Scale**: scale denominator of the result. Press [**Advanced...**](../herramientas-mdt/curvado/curvado-avanzado.md) to view or change the linear and area generalization tolerances. With **Change automatically the tolerances when the scale is changed** checked, the tolerances always come from the scale (at 1:1000, 0.04 m and 0.2 m²); unchecked, the values you enter are used.
* **Limit of curvature**: curvature value below which an element is not considered a breakline.
* **Minimum distance**: minimum length of the lines, in meters.

## Hydrological method

* **Minimum valley area (0: auto)**: area of valley bottom, in square meters, that must drain towards a point for a valley line to start there. The smaller it is, the more and shorter valley lines. With 0, MDTopX uses 0.2 % of the DEM area with data.
* **Minimum point persistence**: in meters. A summit is included if it rises at least that height above the saddle joining it to a higher one; a bottom, if it is at least that deep below the point where it would overflow; a saddle, if the summit or bottom it separates meets it.
* **Line code by order (A1, A2...)**: valley and ridge lines are recorded with their code, without its trailing digits, followed by their order (1 to 9). With the code A0, a valley line of order 3 is recorded in A3. Useful to symbolize the network by importance.

## Both methods

* **Include important points**: includes the summits, bottoms and saddles as points and, next to each one, a text with its elevation. Specify the text height (0: no texts) and its position relative to the point (dX and dY), in meters. Unchecked, the result has neither points nor texts.
* **Codes**: codes in which the valley lines, ridge lines, summits, bottoms and saddles are recorded.

## Result

The result is a new drawing with the breaklines and the points of interest. Save it in any of the MDTopX drawing formats: DIGI BIN, AutoCAD DXF, MicroStation DGN, ESRI Shape, GeoPackage…

With the hydrological method, the drawing carries an attribute table with one row per line and per point; in the drawing, the elevation text of a point shares the row of its point. To keep the table, save the drawing as:

* **BIN**: MDTopX writes the table to a .dbf file with the same name.
* **Shape**: lines and points go to two files (name_L.shp and name_P.shp), each with its table. Shape does not save the texts.
* **GeoPackage**: a single file with the line and point layers, each with its table, and the text layer, with no fields.

The fields are:

| Field | Content |
| --- | --- |
| TIPO | VAGUADA (valley line), DIVISORIA (ridge line), CIMA (summit), HOYA (bottom) or COLLADO (saddle). |
| ID | Number of the line or point. |
| ABAJO | Valley lines: ID of the valley line it flows into; −1 if it leaves the model. |
| ORDEN | Valley lines: Strahler order. Ridge lines: the order of the valley line where the two basins it separates meet. |
| SHREVE | Valley lines: number of sources upstream. |
| HORTON | Valley lines: Horton order (the main stream keeps the highest order up to its source). |
| HACK | Valley lines: Hack order (1 on the main stream, 2 on its tributaries…). |
| AFLUENTES | Valley lines: number of valley lines flowing into it. |
| AREA_INI, AREA_FIN | Valley lines: area, in m², draining through its first and its last point. |
| LONGITUD | Length in plan, in meters. |
| DESNIVEL | Elevation difference between the first and the last point, in meters. |
| PEND_MED | Mean slope: DESNIVEL / LONGITUD. |
| CAMBIO_PEN | Mean change of slope from one side of the line to the other: the higher, the sharper the break. |
| AJUSTADA | Fraction of the vertices (0 to 1) lying on a bottom or a crest of the surface. |
| PESO | Importance of the line, from 0 to 1, from the change of slope and the order. Useful to filter or symbolize. |
| COTA | Points: elevation, in meters. |
| PERSIST | Points: persistence, in meters. Empty for the highest summit (for that of each area with data, if there are several). |
| AREA, VOLUMEN | Bottoms: area (m²) and volume (m³) that would be flooded before overflowing. Summits: those above their saddle; for the highest summit, the whole area with data and volume 0. |

## On a triangulation (TIN)

![Search breaklines dialog box of a triangulation](../../images/buscar-lineas-de-ruptura-tin.png)

In a triangulation view, the same command opens the **Search breaklines** dialog box, with two methods:

* **Slope changes**: groups the neighboring triangles with a similar inclination (those that differ less than the **Minimum slope angle**) into zones and draws the borders between zones with the **Change code**, generalized with the **Generalization tolerance**.
* **Hydrological (hierarchy and attributes)**: the same method as on a DEM, on the triangles, with the same fields (they are the same data: what is changed here is seen in the DEM dialog box, and vice versa). Nothing needs to be smoothed:
  * valley and ridge lines follow the edges of the triangulation, and summits, bottoms and saddles are vertices;
  * the drawing has the same attribute table; in AJUSTADA, a vertex counts if the terrain rises on both sides of the line (valley lines) or falls on both sides (ridge lines);
  * with **Minimum valley area** set to 0, MDTopX uses 0.2 % of the area of the triangulation.

For both methods:

* **Add breaklines to the triangulation**: with the hydrological method, marks the edges of the valley and ridge lines as breaklines of the triangulation, with their code (with **Line code by order**, that of their order). Edges that were already breaklines keep their code. As the lines follow edges, the triangles do not change.
* **Generate drawing document with breaklines**: opens a new drawing with the result.

This tool can also be run [from the command line](/mdtopx/desde-linea-de-comando/linea-de-comando-extraer-lineas-de-ruptura.md).
