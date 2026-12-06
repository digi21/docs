# Computations in Topcal21 web
<!-- id: topcal21-web-calculos -->
<!-- origen: 920e4960015e2a01cc9ae73273e37bfbf4531e95 -->

Topcal21 web computations run on the server with the same constants and convergence criteria as Topcal21 for Windows and, with the **Topcal21 formulas** option of the [Geodetic calculation formulas](formulas-de-calculo-geodesico.md) dialog box, with the same geodetic formulas. The website computes with EPSG formulas that Topcal21 for Windows does not have when you select **EPSG formulas (crskit)**, when the reference system has the "EPSG" type, or when the reference system uses 1-parallel Lambert with a scale factor other than 1. EPSG is a public catalog of coordinate reference systems. crskit is the coordinate reference system library of Digi21. Each wizard has the same steps and asks for the same data as in Windows; this page indicates where each computation starts, which Windows page explains it and what changes in the web version.

The website does not use a dongle: all the computations of the Tools menu and of the Computations menu are available to any active account, and the wizards that write listings always offer the "Computation listing" group.

## Tools

The wizards of the **Tools** menu and of the bottom toolbar are enabled when a project is open and its group is active in the project panel. **Closure of triangles** only needs the active document to be an observation file.

| Tools menu | Button | Explanation in Topcal21 for Windows |
|---|---|---|
| Orientations... | Orienta | [Orientations](../herramientas/calculo-de-desorientaciones/README.md) |
| Closure of triangles... | Closure | [Closure of triangles](../herramientas/cierre-de-triangulos/README.md) |
| COGO... | COGO | [COGO: Radial survey](../herramientas/radiacion/README.md) |
| Traverses... and Alternate traverses... | Traverse | [Traverses](../herramientas/poligonales/README.md) |
| Intersections... | Intersec | [Intersections](../herramientas/intersecciones-directas/README.md) |
| 3-point resections... | 3-Resect | [3-point resections](../herramientas/intersecciones-inversas/README.md) |
| Hansen's problem... | Hansen | [Hansen's problem](../herramientas/intersecciones-de-hansen/README.md) |
| 2-point resections... | 2-Resect | [2-point resection](../herramientas/biseccion-mixta/README.md) |
| Altimetry computation... | Altimetry | [Altimetry computation](../herramientas/compensacion-de-altimetria/README.md) |
| Stakeout... | Stakeout | [Stakeout](../herramientas/replanteo/README.md) |
| Generate observations... | Observa | [Generate observations](../herramientas/generar-libreta-de-campo/README.md) |
| Observations sketches... | | [Tools menu](../menus-de-la-aplicacion/menu-herramientas.md) |
| Least squares... | Comp3D | [Compensation by least squares](../herramientas/compensacion-por-minimos-cuadrados/README.md) |
| Least squares 3D... | | [Compensation by least squares](../herramientas/compensacion-por-minimos-cuadrados/README.md) |
| Coordinates transformations... | Transfor. | [Transformation](../herramientas/transformacion/README.md) |

### How the wizards work

* Each wizard shows the step title ("Step 1", "Step 2"...) and the buttons **<< Back**, **Next >>** and **Exit**. In the last step, **Next >>** is called **Compute**. The **Help** button opens, in a new tab, the page of this help that describes the visible step of the wizard in Topcal21 for Windows.
* In step 1, the lists of point files and observation files contain the project files that could be opened. When the wizard opens, all the files are selected.
* The input files that a wizard asks for (parameters, grids, templates, height difference files or baseline files) are chosen from the files in [My files](mis-archivos.md) with the button of the wizard.
* If a computation does not finish in 60 seconds, the wizard shows a message and goes back to the previous step. In the stakeout wizard, the wizard closes and the website does not write the listing.
* The adjustment of the 2D and 3D least squares dialog boxes and the adjustment of levelling networks wait in a queue and have a limit of 30 minutes from when they start computing. While the computation waits, the dialog box shows the position in the queue; while the computation runs, it shows the elapsed seconds and the **Cancel** button.
* The wizards remember the last data you used (for example, the name of the listing). The website stores that data in the [preferences](preferencias-instrumentos-y-sistemas-de-referencia.md) when you click **Compute**.
* If a computation depends on the geodetic formulas and the job does not have them chosen yet, the website shows the "Geodetic calculation formulas" dialog box before computing. Only some listings write which formulas were used; the list is in [Geodetic calculation formulas](formulas-de-calculo-geodesico.md).

### Include into sketch

The **Traverses**, **Alternate traverses**, **Hansen's problem** and **2-point resections** wizards have the "Include into sketch" group on their output page. The 2D and 3D **Least squares** dialog boxes have the "Sketch settings" page. When you click **Compute** with the **Include into sketch** check box selected, the website creates a sketch with the name you typed or, if the project already has a sketch with that name, adds the elements of the computation to that sketch. The drop-down list of the name contains the sketches of the project, in the layer list the user chooses the layer of the elements, and the "..." button opens the "Code list".

The sketch stays open in the project with unsaved changes. If the computation returns no points, the website neither creates nor modifies any sketch. Creating the sketch has a limit of 60 seconds. See [Sketches](croquis.md).

The **Observations sketches...** wizard creates a sketch with the observations of the chosen stations; it adds the `.crq` extension to the name if it is missing and rejects an empty name.

### Listing and result files

Each wizard that writes a listing has the "Computation listing" group with the **Create the output file** check box, the name of the listing and the **Show the listing after the computation** check box. The default names include `Radiacion.html`, `Interseccion.html`, `Hansen.html`, `Biseccion.html`, `Poligonal.html`, `Altimetria.html`, `Replanteo.html`, `LibretaNueva.html`, `Cierre de triangulos.html` and `Superficies.html`.

* If the listing name ends in `.html` or `.htm`, the website writes a listing in HTML (Hypertext Markup Language). With any other extension, it writes a text listing. The background color and the font of HTML listings are set in **Setting HTML...** of the [Preferences](preferencias-instrumentos-y-sistemas-de-referencia.md) dialog box.
* A name without a folder is resolved in the project folder. The website writes the listing in the user's file space (visible in [My files](mis-archivos.md)) and replaces any file that has the same name.
* With **Show the listing after the computation** selected, the website opens the listing in a viewer inside the page. The viewer has the buttons **Print**, which opens the listing in a new browser tab so you can print it with **Ctrl** + **P**, **Download** and **Close**. The scripts in the listing do not run in the viewer. The dates in the listings use the Europe/Madrid time zone.

**Orientations** does not write any listing: when you click **Compute** or **Another point**, it saves the computed orientation in the station point, as an **Undo** step of the point file.

The wizards that compute points (COGO, intersections and resections, Hansen, 2-point resection, traverses and altimetry) have the "TopCal output file" group with the name of the result point file. The **Adding new points** group decides whether the website modifies existing points that have the same number. If the project already has a point file with that name, the website adds the computed points to that file in one **Undo** step. If it does not, the website creates a new point file, unsaved, in the project folder; the **Include in the current project** check box adds that file to the project. Save the file with **Save** or **Save all** to keep the results. **Generate observations** creates an observation file in the same way; its **Adding new observations** group offers **Not modify existing observations**, **Modify existing observations** and **Add observations even if they already exist**.

## Computations menu

The computations of the **Computations** menu use the points of the active document. The commands that read or insert points need the active document to be a point file. The **Compute average Face1/Face2...**, **Compute average of series...** and **Compute accidental errors...** commands need the active document to be an observation file. **Computation of distances**, **Triangle solver**, **Transformations › of units...** and **Levelling...** do not need any document.

| Computations menu | Explanation in Topcal21 for Windows |
|---|---|
| Rectangular to polar... | [Rectangular to polar coordinates](../calculos/rectangulares-a-polares.md) |
| Polar to rectangular... | [Polar to rectangular coordinates](../calculos/polares-a-rectangulares.md) |
| Intersection of lines › Four points..., Three points and an azimuth..., Two points and two azimuths... | [Straight line intersection](../calculos/interseccion-de-rectas.md) |
| Intersection of line and circle › Two points and a circle..., A point, an azimuth and a circle... | [Straight line and circle intersection](../calculos/interseccion-de-recta-y-circulo.md) |
| Intersection of circles... | [Circle intersection](../calculos/interseccion-de-circulos.md) |
| Computation of arcs | [Arc defined by three points](../calculos/arco-definido-por-tres-puntos.md) |
| Computation of distances › UTM... | [Distance computation in UTM projection](../calculos/distancia-en-proyeccion-utm.md) |
| Computation of distances › Geographics... | [Computation of geographic distances](../calculos/distancia-en-geograficas.md) |
| Triangle solver... | [Triangle solving](../calculos/resolucion-de-triangulos.md) |
| Maximum and minimum... | [Maxima and minima](../calculos/maximas-y-minimas.md) |
| Area computations... | [Surface computation](../calculos/calculo-de-superficies/README.md) |
| Profiles › Longitudinals... | [Longitudinal profiles](../calculos/perfiles-longitudinales/README.md) |
| Profiles › Cross sections... | [Cross sections](../calculos/perfiles-transversales/README.md) |
| Transformations › Helmert/Affine... | [Helmert/Affine coordinate transformation](../calculos/transformacion-helmert-de-coordenadas/README.md) |
| Transformations › Geographic coordinates... | [Transformation of geographic coordinates](../calculos/transformacion-de-coordenadas-geograficas/README.md) |
| Transformations › Manual geographic coordinates... | [Manual transformation of geographic coordinates](../calculos/transformacion-manual-de-coordenadas-geograficas.md) |
| Transformations › Struve to Hayford... | [Transformation of coordinates from the Struve ellipsoid to Hayford](../calculos/transformacion-de-coordenadas-del-elipsoide-de-struve-al-de-hayford.md) |
| Transformations › Between reference systems... | [Transformation of coordinates between different reference systems](../calculos/transformacion-de-coordenadas-entre-diferentes-sistemas-de-referencia/README.md) |
| Transformations › Between reference systems using NTV2 grid... | [Transformation of coordinates using an NTV2 grid](../calculos/transformacion-de-coordenadas-utilizando-rejilla-ntv2/README.md) |
| Transformations › of units... | [Transformation of units](../calculos/transformacion-de-unidades.md) |
| Transformations › Change height using grid... | [Transformation of heights using a grid](../calculos/cambio-de-altura-segun-rejilla/README.md) |
| Generate data information › Stations... | [Generate vertex data sheets](../calculos/generar-resenas-de-vertices/README.md) |
| Generate data information › Control points... | [Generate control point data sheets](../calculos/generar-resenas-de-puntos-de-apoyo/README.md) |
| Compute average Face1/Face2... | [Compute DC-IC averages](../calculos/calculo-medias-cd-ci/README.md) |
| Compute average of series... | [Compute average of observations](../calculos/calculo-de-medias-de-visuales/README.md) |
| Compute accidental errors... | [Compute random errors](../calculos/calculo-de-errores-accidentales/README.md) |
| Levelling... | [Levelling](../calculos/nivelacion-geometrica/README.md) |
| Compensation levelling network least squares... | [Compensation of levelling networks using least squares](../calculos/compensacion-mmcc-de-red-de-nivelacion/README.md) |

### Simple computations

The one-page dialog boxes (rectangular to polar, polar to rectangular, intersections, arc, distances, triangle solver, Struve to Hayford, manual geographic coordinates and units transformation) recompute as you type in the text boxes; each box accepts up to 100 characters. The **Save** button of the dialog boxes that compute points (polar to rectangular, arc, intersections, Struve to Hayford and manual geographic coordinates) adds the computed points to the active point file. When you close the dialog box, the website applies the added points as a single **Undo** step and leaves the file with unsaved changes. **Rectangular to polar**, **Computation of distances**, **Triangle solver** and **Units transformation** do not modify any file.

With a suspended account, the website disables the Tools wizards and the computations that add points or write files. **Rectangular to polar**, **Computation of distances**, **Triangle solver**, **Units transformation** and **Maximum and minimum** stay enabled.

### Maxima and minima

**Maximum and minimum...** opens a dialog box with the undeleted points of the active point file, all of them selected. For the selected points, the dialog box shows the minimum, the maximum and the increment (maximum minus minimum) of X, Y and Z, formatted with the number of linear decimal places of the file. A click selects a row, **Ctrl** + click toggles the selection of a row and **Shift** + click selects a range; the **All** and **None** buttons select or clear all the rows. The dialog box does not modify the file.

### Area computation

The dialog box and the listing work as in Windows. The website draws the plot in an SVG (Scalable Vector Graphics) image with the vertices of the closed plot and the points of each arc, without zoom or grid. The **Adjust...** button is disabled and the results dialog box does not include the plot in any sketch.

### Profiles

**Profiles › Longitudinals...** and **Profiles › Cross sections...** need an active point file and an account that is not suspended. Each dialog box writes to "My files" a drawing with the profiles and the ASCII files with the points of the profiles.

* The drawing file is written only in DIGI format (`.bin`). The other drawing file types of Windows appear disabled with "Not available on the website". A `.dxf` or `.dgn` extension in the name selects that type and **OK** shows a warning without writing any file.
* The website asks for confirmation when you click OK, once for each file that already exists and is going to be replaced.
* The website rejects the inputs that exceed these limits: 1,000 profiles per command, 10,000 points per profile, 50,000 points across all the profiles, 20 MiB per drawing file and 100,000 horizontal lines. The command is canceled if it takes more than 60 seconds.
* In the cases where Topcal21 for Windows terminates the program, for example with a number of profiles per row equal to 0 in "Graphic presentation...", the website shows a message in the dialog box and does not generate the drawing.
* **From file...** of the cross sections reads files of up to 20 MiB from "My files".
* The data of the dialog boxes is saved in the preferences when you click **OK**; **Exit** does not save anything.

### Transformations and reference system changes

* **Helmert/Affine...** looks for the parameter file in the project folder when its name has no folder.
* **Between reference systems using NTV2 grid...** includes the `spED2ET.gsb` grid. To use another NTV2 grid, upload it to "My files" and choose it with **Browse...**.
* **Change height using grid...** does not include any height grid. Upload your grid file to "My files" (for example `ibngeo96.gri`) and choose it with **Browse...**.
* **Between reference systems...**, **Between reference systems using NTV2 grid...** and **Change height using grid...** write the computed points like the Tools wizards: in a point file of the project or in a new file.

### Data sheets

**Generate data information › Stations...** and **Control points...** write an HTML document from a template. The **Browse...** buttons for the sketch, the photo, the template and the output file open the "My files" selector, which shows only files that already exist: to create an output file, type its name in the field. The document cannot exceed 20 MiB. The data sheets of the processed points are saved in the point file as an **Undo** step. The listing viewer does not load the images that the HTML of the data sheets references; download the file to see them.

### Averages and random errors

**Compute average Face1/Face2...**, **Compute average of series...** and **Compute accidental errors...** work on the active observation file, with or without a project. The two averages wizards create an observation file with the result, like **Generate observations**, and none of the three modifies the active file.

### Levelling

* **Levelling...** reads a Leica GSI file from "My files" with the backsight and foresight staff readings and writes a listing. **Levelling...** does not use the project.
* **Compensation levelling network least squares...** adjusts the elevations of the active point file with the height differences from a file in "My files" in ASCII, Trimble M5 or Leica GSI format, which you choose in the **File format** list.

### Least squares

* **Least squares...** and **Least squares 3D...** share the saved data of the dialog boxes: when you open either dialog box, the website loads the last options saved from either of them.
* The 3D dialog box has the "Baselines file" group.
* The "Sketch settings" page includes in the sketch the observations, the planimetric error ellipses and the altimetric precisions; see [Include into sketch](#include-into-sketch).
