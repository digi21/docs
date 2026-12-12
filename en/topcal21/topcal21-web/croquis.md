# Sketches
<!-- id: topcal21-web-croquis -->
<!-- origen: 8684754ec15df2110c5491cb6b93ff04de5bd310 -->

A sketch (`.crq`) contains the drawing entities of a project (lines, arcs, symbols, texts and sheets) and the paths of the point files it is linked to. Topcal21 web opens, draws, edits, saves and exports sketches with the rules of [Topcal21 for Windows](../estructura-de-archivos/fichero-de-croquis.md).

## Opening and creating a sketch

* A sketch of the project opens when you click its icon in the [project panel](espacio-de-trabajo.md).
* **File › Open...** (**OpenFile** button) opens the "My files" selector with the `.pts`, `.obs` and `.crq` files of the current folder. The website adds the sketch to the "Other files" group.
* The **Open in Topcal21** button of a `.crq` file in [My files](mis-archivos.md) opens the sketch in the workspace.
* **File › New...** opens the "New file" dialog box. The **Sketch** type is in the list only when a project is open. Type the name of the sketch, without the `.crq` extension, and click **OK**. The website adds the sketch, with no elements, to the open project and to its folder; the sketch has unsaved changes until you run **Save** or **Save project**. After creating the sketch, the website opens the "Link Point files" dialog box.

The name of the sketch cannot be empty or contain the characters `\ / : * ? " < > |`, and it cannot match the name of another file of the project or a file that already exists in the project folder in "My files".

The computation wizards also create sketches or add the elements of the computation to existing sketches. See [Include into sketch](calculos.md#include-into-sketch).

## The drawing view

With a sketch active, the central area of the [workspace](espacio-de-trabajo.md) shows the sketch in a drawing view of the browser. The bottom computation bar is replaced by the **Drawing** and **Palette** toolbars, and the Drawing menu and the sketch editing commands are enabled. The status bar shows the instructions of the active tool.

The toolbars have a fixed position: you cannot dock or move them.

### Drawing toolbar

The [Drawing](../barras-de-herramientas/barra-de-herramientas-dibujo.md) toolbar has the **Line**, **Circle**, **Square**, **Rectangle**, **Symbol**, **ZoomE**, **ZoomXY**, **Refresh**, **Codes**, **Sketches**, **SimbLib** and **Sheet** buttons. Each button runs the same command as its entry in the Drawing menu or in the Edit menu.

### Palette toolbar

The [Palette](../barras-de-herramientas/barra-de-herramientas-paleta.md) toolbar has the **Pointer**, **Info**, **Zoom**, **Centre**, **Zoom W**, **Move W**, **Delete** and **Rotate** buttons. A palette button is selected while its tool is active. The **Rotate** button is always disabled, as in Topcal21 for Windows.

With the **Pointer** tool, the right mouse button opens a menu with **View preferences...**, **Add sheet...**, **Object properties...** and **Copy** (the last entry stays disabled with a sketch).

### Zoom and panning

| Action | Effect |
|---|---|
| **Drawing › Fit window** (**ZoomE** button) | Adjusts the view to show the whole sketch. |
| **Drawing › Refresh view** (**Refresh** button, **F5** key) | Redraws the sketch. |
| **Drawing › Zoom centered...** (**ZoomXY** button) | Asks for a point or coordinates and centers the view on that point without changing the scale. |
| **Drawing › Zoom in** (**Page Down** key) and **Zoom out** (**Page Up** key) | Change the zoom at the center of the window. |
| **Drawing › Move window** (**Move W** button) | Moves the view while the left button is pressed. Hold down the space bar to use this tool temporarily. |
| **Zoom** tool (**Zoom** button) | The left button zooms in and the right button zooms out. Hold down the **Ctrl** key to use this tool temporarily. |
| **Centre** tool | Centers the view on the point you click with the left button. |
| **Zoom W** tool | The first left click fixes one corner of the window, the second fixes the opposite corner and the right button cancels the selection of the window. |
| Mouse wheel | Each step of the wheel zooms the view in or out at the center of the window. |
| Arrow keys | The left and right arrow keys pan the view by 75% of the window width; the up and down arrow keys, by 75% of its height. |

## Editing the sketch

The commands of the Drawing menu and of the toolbars work as in Topcal21 for Windows; see [Drawing menu](../menus-de-la-aplicacion/menu-dibujo.md). The graphic tools choose points from the point files linked to the sketch.

| Command | Explanation in Topcal21 for Windows |
|---|---|
| Add line (graphic tool and **Add by keyboard › Line...**) | [Draw entity](../dibujo/dibuja-entidad.md) |
| Add square (graphic tool and **Add by keyboard › Square...**) | [Insert square](../dibujo/insertar-cuadrado.md) |
| Add rectangle (graphic tool and **Add by keyboard › Rectangle...**) | [Insert rectangle](../dibujo/insertar-rectangulo.md) |
| Add circle... | [Insert circle](../dibujo/insertar-circulo.md) |
| Add symbol... | [Insert symbol](../dibujo/insertar-simbolo.md) |
| Add sheet... | [Insert sheet](../dibujo/insertar-hoja.md) |
| Split line... and Join lines... | [Drawing menu](../menus-de-la-aplicacion/menu-dibujo.md) |
| Element information (**Info** tool) | [Point information](../dibujo/informacion-del-punto.md), [planimetry accuracy](../dibujo/informacion-de-la-precision-planimetrica.md) and [altimetry accuracy](../dibujo/informacion-de-la-precision-altimetrica.md) |
| Delete entities (**Delete** tool) | [Drawing menu](../menus-de-la-aplicacion/menu-dibujo.md) |
| Reading sketching codes | [Drawing menu](../menus-de-la-aplicacion/menu-dibujo.md) |

In the graphic tools:

* The left mouse button chooses the point under the cursor. A click with no point under the cursor does nothing.
* In the **Line** tool, **Shift** + left button chooses an arc point.
* The **Backspace** key deletes the last chosen point.
* The right button finishes drawing the current entity and opens the dialog box where you choose the layer.
* In the **Delete** tool, the left button selects an entity or, when you drag, all the entities in a window. A later click of the left button deletes the selection.

If the sketch has no linked point file, the insertion commands show an error message.

The **Add parallel...** command is not available on the website.

Sketch edits are steps of the **Undo** and **Redo** history. With a suspended account, the website disables the commands that modify the sketch.

## Linking point files and sketching by codes

**Edit › Link Point files...** opens a dialog box with the point files of the project that are not linked to the sketch and those that are. The **<<** and **>>** buttons move the selected files from one list to the other, and the separator fields indicate how the point codes are read. When you accept, the website offers to add to the sketching code library the point codes that the sketching code library does not contain, and sketches the points again. This command is not a history step: the sketch is left with unsaved changes that **Undo** does not revert. See [Edit menu](../menus-de-la-aplicacion/menu-editar.md).

**Drawing › Reading sketching codes** reads the **Code** field of the linked point files again and recreates the automatic lines.

## Sketch preferences

| Dialog box | Where it is saved | Explanation in Topcal21 for Windows |
|---|---|---|
| **Edit › Preferences of sketch...** | `Preferencias.json` | [Sketch preferences](../opciones-de-visualizacion/preferencias-de-croquis.md) |
| **Edit › Drawing codes list...** (**Codes** button) | `Preferencias.json` | [Drawing code list](../opciones-de-visualizacion/preferencias-de-dibujo/listado-de-codigos-de-dibujo.md) |
| **Edit › Sketching codes list...** (**Sketches** button) | `Libreria de Codigos.ini` | [Code library](../opciones-de-visualizacion/preferencias-de-croquizacion/lista-de-codigos-de-croquizacion.md) |
| **Edit › Symbols library...** (**SimbLib** button) | `Simbolos.dat` | [Symbol library](../opciones-de-visualizacion/preferencias-de-simbolizacion/libreria-de-simbolos.md) |

The files are in the `.topcal21` folder of the [file space](preferencias-instrumentos-y-sistemas-de-referencia.md). Each dialog box saves the changes when you click **OK**. If another process modified the file since the dialog box was opened, the website reports it and does not save. With a suspended account, the website does not save the changes of these dialog boxes.

These buttons are disabled on the website:

* **Load Digi.Tab** and **Load XML** of the "Code list" dialog box.
* **Load from DGN...** of the "Symbols library" dialog box.

The **Load...** buttons of the code lists and libraries read a file from the user's computer. The **Save...** button of the drawing code list downloads the `Codigos_dibujo.txt` file to the computer. The **Save...** button of the sketching code library downloads the `Codigos.txt` file to the computer.

## Exporting a sketch

**File › Export...** is enabled when the active document is a sketch; the website does not export point files or observation files. The "Export file" dialog box asks for:

* The file **Type**: DIGI (`.bin`), DXF (`.dxf`), DXF 2000 (`.dxf`), DIGI ASCII (`.asc`) or KML (`.kml`). The DGN type appears disabled.
* The file name, which the website writes to the sketch folder in "My files". If a file with that name already exists, the website asks for confirmation before replacing it.
* The **Scale denominator**, which the website uses to compute the size of the texts and symbols in ground coordinates. The initial value is the scale denominator of the sketch, and the value must be an integer greater than 0.
* The **Export symbols as points** check box and, with the DXF and DXF 2000 types, the **Export entities in 2 dimensions** check box. The website remembers the state of both check boxes.

The export is canceled if it takes more than 60 seconds or if the resulting file exceeds the maximum file size of the account.

### Exporting to KML

KML is the file format that Google Earth uses to display geographic data. The KML file contains only the points of the sketch: the website does not write the lines, texts or sheets. For each undeleted point of the sketch's own point cloud and of each linked point cloud, the file has a placemark with the point number, the longitude and the latitude in degrees with 6 decimals, and the Z elevation with 3 decimals. With the **Export symbols as points** check box cleared, which is its default value, the file does not include the points that have a symbol in the sketch. The longitude and the latitude are in the WGS 84 geographic system (EPSG:4326) when the source datum is WGS 84 or the transformation to WGS 84 succeeds. If the datum is unknown, the website assumes it is equivalent to WGS 84; if no operation transforms a known datum other than WGS 84, the website keeps the coordinates of the source datum. EPSG is a public catalog of coordinate reference systems.

If the website cannot convert a point to geographic coordinates with crskit, for example because its X or Y coordinates are not finite numbers, it writes "nan" in the longitude and in the latitude of that point. The website computes the longitude and the latitude of each point with the reference system of the point cloud the point belongs to. The sketch's own point cloud and each linked cloud can have a different system.

* **System without a projection.** The website interprets X and Y as UTM coordinates of zone 30 north with the WGS 84 ellipsoid, as Topcal21 for Windows does.
* **System with a projection.** The website converts each point to geographic coordinates with the projection and the ellipsoid of the system. If the system is of the Mercator or Polar Stereographic type and does not have a valid EPSG code, the website does not export the sketch and shows an error with this text: “The reference system «…» has the … projection without a valid EPSG code for a projected coordinate reference system, and Topcal21 cannot convert its coordinates to geographic coordinates. Choose the system in «Reference systems» with «From EPSG...».” See [EPSG catalog reference systems](sistemas-de-referencia-epsg.md).
* **Datum.** The datum is the model of the Earth and the coordinate origin that a reference system uses. If the datum of the system is known and different from WGS 84, the website transforms each point to WGS 84 with the datum transformation operations of EPSG that crskit offers, the coordinate reference system library of Digi21. The datum is known if the system stores it (see [EPSG catalog reference systems](sistemas-de-referencia-epsg.md)) or, if it does not store it, if the ellipsoid is International (ED50) or GRS 1980 (ETRS89). If the datum is not known, the website assumes it is equivalent to WGS 84 and does not transform the points.

For each point, the website sorts the transformation operations from most to least accurate and uses the first one that meets these three conditions: the server has the grid files it needs, the rectangle of latitudes and longitudes of its area of use contains the point, and it transforms the point. If no operation meets the three conditions, the website tries the geocentric translation, Helmert and Molodensky operations, without checking the area of use. If no operation transforms the point, the website writes in the KML the coordinates of the system's datum without transforming them and shows no warning.

With a system without a projection, with a UTM projection or with 1-parallel Lambert, the conversion to geographic coordinates depends on the [geodetic calculation formulas](formulas-de-calculo-geodesico.md): when you export, the website asks you to choose them if the job does not have them yet.

Topcal21 for Windows exports the KML with the same rules as the website: with a system without a projection it interprets X and Y as UTM coordinates of zone 30 north with the WGS 84 ellipsoid, and with a system with a projection it converts the coordinates of each point to geographic coordinates with the projection and the ellipsoid of the system and, if the datum is known and different from WGS 84, transforms the coordinates of the point to WGS 84 with the crskit operations. When it exports a sketch without a saved choice of formulas, Topcal21 for Windows asks you to choose the geodetic calculation formulas if a cloud of the sketch with points that are not deleted uses a system without a projection, UTM or 1-parallel Lambert; see [Geodetic calculation formulas](../otros-comandos/formulas-de-calculo-geodesico.md). A version of Topcal21 for Windows without crskit interprets X and Y of all the points as UTM coordinates of zone 30 north with the WGS 84 ellipsoid, with any reference system, and does not transform the datum.

## Sketch properties

**View › Object properties...** with a sketch active opens the sketch properties dialog box (name, scale, exaggerations and linked point files). See [Sketch file properties](../opciones-de-visualizacion/propiedades-de-los-objetos/propiedades-del-archivo-de-croquis.md) and [Projects](proyectos.md#object-properties).
