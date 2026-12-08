# Geodetic calculation formulas
<!-- id: topcal21-web-formulas-de-calculo-geodesico -->
<!-- origen: 683dbb8baa6c02e80d726b7210bad95d30ac1d09 -->

Topcal21 web computes some results with two sets of formulas. The "Geodetic calculation formulas" dialog box asks the user to choose one of the two sets of formulas before the first computation that depends on the choice. Topcal21 for Windows has the same dialog box with the same two options; see [Geodetic calculation formulas](../otros-comandos/formulas-de-calculo-geodesico.md).

## The two options

The dialog box has two options. **Topcal21 formulas** is selected when the dialog box opens.

| Option | Text of the dialog box | Formulas that the website applies |
|---|---|---|
| **Topcal21 formulas** | "Use the formulas of the Topcal21 desktop application" | The same formulas as Topcal21 for Windows. |
| **EPSG formulas (crskit)** | "These formulas are validated with the IOGP GIGS test data and with the examples in Guidance Note 7-2. The results match those of other programs that use EPSG." | The formulas of crskit, the coordinate reference system library of Digi21, which uses the EPSG database. |

EPSG is a public catalog of coordinate reference systems and their formulas maintained by IOGP (International Association of Oil & Gas Producers). GIGS (Geospatial Integrity of Geoscience Software) is a series of test data from IOGP. Guidance Note 7-2 is an IOGP document that contains the formulas of the EPSG methods.

The dialog box also shows this note: "The difference between the results of the two sets of formulas is less than 1 mm inside the UTM zone, and of centimetres or metres outside the zone, in the Lambert projection and in some datum changes." UTM is the acronym for Universal Transverse Mercator projection. The UTM zone is the 6° longitude band in which each UTM projection is defined.

The buttons of the dialog box are **OK**, **Cancel** and **Help**. **OK** saves the selected option and the website continues with the computation. **Cancel** closes the dialog box without saving any option and the website does not run the computation. **Help** opens this page in a new tab.

## Which results depend on the choice

The two options give different results in these computations:

* The conversion between UTM coordinates and geographic coordinates (latitude and longitude).
* The conversion of 1-parallel Lambert coordinates to geographic coordinates.
* The polynomial of the Struve to Hayford transformation.
* The anamorphosis of the data sheets. Anamorphosis is the factor by which the projection multiplies distances at a point.
* The anamorphosis coefficient and the latitude with which distances and height differences are reduced to the projection.
* The distance between two points with geographic coordinates.

## When the website shows the dialog box

The website shows the dialog box when the computation depends on the choice and no formula choice has been saved for the project or, for a file outside the project, for the current work session. If a formula choice already exists, the website computes with it and does not show the dialog box.

| Command | When it asks for the formulas |
|---|---|
| **Tools › COGO...**, **Traverses...**, **Alternate traverses...**, **2-point resections...**, **Altimetry computation...**, **Stakeout...** and **Generate observations...** | When you click **Next >>** in step 1, if the reference system with which the wizard computes has the UTM, 2-parallel Lambert or 1-parallel Lambert projection. |
| **Tools › Least squares...** and **Least squares 3D...** | When you enter step 4, "Observation selection", if the reference system has the UTM, 2-parallel Lambert or 1-parallel Lambert projection and the dialog box adjusts distances or height differences. The **Least squares 3D...** dialog box also asks for the geodetic formulas when it converts the baselines of a system with the UTM projection. |
| **Computations › Transformations › Between reference systems...** and **Between reference systems using NTV2 grid...** | When you click **Next >>** in step 1, if the input system has the UTM or 1-parallel Lambert projection, or if the output system has the UTM projection. |
| **Computations › Transformations › Change height using grid...** | When you run the command, if the reference system of the active point file has the UTM, 2-parallel Lambert or 1-parallel Lambert projection. |
| **Computations › Transformations › Geographic coordinates...** and **Manual geographic coordinates...** | When you run the command, if the reference system of the active point file has the UTM or 1-parallel Lambert projection. |
| **Computations › Transformations › Struve to Hayford...**, **Computations › Computation of distances › UTM...** and **Geographics...**, and **Computations › Generate data information › Stations...** | When you run the command, with any reference system. |
| **File › Export...** with the KML type | When you accept the "Export file" dialog box, if the sketch has any point cloud with undeleted points and with a reference system without a projection, with the UTM projection or with 1-parallel Lambert. See [Exporting a sketch](croquis.md#exporting-a-sketch). |

If the user clicks **Cancel** in the dialog box when a wizard asks for it, the wizard shows a message with the title "Geodetic calculation formulas" and does not advance to the next step. In the first two rows, the message is "The wizard cannot continue because the geodetic calculation formulas that reduce the distances and height differences have not been chosen." In the third row, the message is "Cannot continue because the geodetic calculation formulas used to convert coordinates between the projection and geographic coordinates have not been chosen." If the user clicks **Cancel** when a command of the other rows asks for it, the website does not run the command.

## Where the choice is saved

* **Project file.** If a project is open and the computation uses the project or a file that belongs to it, the website saves the choice in the project and the dialog box indicates: "The choice is saved in the project and can be changed in «Project properties». Each listing states which formulas were used." Formula information appears only in the computation listings identified in the "Formula information in computation listings" section, and only when the computation depends on the formula choice. With **OK**, the website writes the choice to the `.prt` file, except in these cases, in which the project keeps unsaved changes: the account is suspended, the project has new unsaved files or the `.prt` is in the `.topcal21` folder. If another process modified or deleted the `.prt` after it was opened, the website does not write it and shows the save conflict dialog box, in which you choose how to resolve it.
* **Files outside the project.** If the file does not belong to the open project or no project is open, the website keeps the choice until the work session closes. The website has no dialog box to change that choice: in the next work session, the computation asks for the formulas again. In this case, the dialog box indicates: "The file does not belong to the open project: the choice is kept until the work session closes. Each listing states which formulas were used." Formula information appears only in the computation listings identified in the "Formula information in computation listings" section, and only when the computation depends on the formula choice.

The website saves the choice in the `.prt` in a 16-byte block that it writes after the paths of the project files. Topcal21 for Windows reads and writes that same block in the same place of the `.prt`, so Topcal21 for Windows applies the choice saved with the website when it opens the project, and the website applies the choice saved with Topcal21 for Windows when it opens the project. A version of Topcal21 for Windows without the "Geodetic calculation formulas" dialog box opens the `.prt` without reading that block and discards it when it saves the project; after you save the project with that version, the website asks for the formulas again in the first computation that depends on the choice.

## Changing the formulas of a project

1. Run **View › Project properties...** to open the "Project properties" dialog box. See [Projects](proyectos.md).
2. Select **Topcal21 formulas** or **EPSG formulas (crskit)** in the "Geodetic calculation formulas" group. If the project has no formulas chosen, no option is selected and the dialog box indicates: "No geodetic calculation formulas have been chosen: Topcal21 asks you to choose the formulas when you start the first calculation that depends on them."
3. Click **OK**.

With a suspended account, the "Project properties" dialog box shows the options disabled.

## Formula information in computation listings

The listings listed below include, when the computation depends on the choice, the line "Geodetic calculation formulas : Topcal21 formulas" or "Geodetic calculation formulas : EPSG formulas (crskit)". The line is in the listings of COGO, Traverses, 2-point resections, Altimetry computation, Stakeout, Generate observations, 2D and 3D Least squares, and Geographic coordinates transformation. A listing of a computation that does not depend on the choice, for example a listing with a reference system without a projection, does not have the line.

## When the website does not ask for the choice

The website computes with the EPSG formulas and does not show the dialog box in these cases:

* **"EPSG" type system.** The reference systems that the user chooses from the EPSG catalog and that are not equivalent to a Topcal21 projection type are always computed with crskit. Topcal21 has no formulas of its own for "EPSG" type systems. See [EPSG catalog reference systems](sistemas-de-referencia-epsg.md).
* **1-parallel Lambert with a scale factor other than 1.** The conversion of 1-parallel Lambert coordinates to geographic coordinates of the Topcal21 formulas does not apply the scale factor. With a scale factor other than 1, the website computes with the EPSG formulas even if the job has the Topcal21 formulas chosen, and does not show the dialog box. The difference between the two sets of formulas grows with the distance to the origin of the projection. In the EPSG:3200 system (FD58 / Iraq zone, scale factor 0.9987864078), measured with the crskit 0.10.0 database, the difference is about 1.2 m per kilometer of distance to the origin: 122 m at 100 km, 243 m at 200 km and 607 m at 500 km. At 50 km from the origin, 114 systems of the EPSG catalog with 1-parallel Lambert and a scale factor other than 1 differ by more than 1 mm between the two sets of formulas; at the origin they differ by 13 µm. The listing of these computations writes the line "Geodetic calculation formulas : EPSG formulas (crskit)".

With 1-parallel Lambert and a scale factor equal to 1, the website does ask for the choice, because the two sets of formulas do not match in the distance reductions. The conversion from 1-parallel Lambert to geographic coordinates differs by less than 0.1 mm between the two sets of formulas: up to 500 km from the origin, at most 2.3·10⁻⁵ m in the systems EPSG:2102, EPSG:24200, EPSG:3448 and EPSG:8327. The exception is EPSG:3337 (Le Pouce 1934 / Mauritius Grid), whose latitude of origin is negative: with the Topcal21 formulas, the conversion returns an invalid latitude (NaN, "not a number"). With the Topcal21 formulas, the anamorphosis coefficient of the distance reductions is the approximate UTM coefficient of Topcal21 for Windows, 0.9996·(1 + 0.012325·q²), with q = (X − 500,000 m) / 1,000,000 m, and it depends only on the X coordinate of the station. With the EPSG formulas, the anamorphosis coefficient of the distance reductions is the point scale factor of the projection, which is 1 at the origin. With the International ellipsoid, latitude of origin 40° and false easting 500,000 m, the difference between the two coefficients (Topcal21 minus EPSG) is −4.0·10⁻⁴ at the origin (0.4 m per kilometer), −2.8·10⁻⁴ at 100 km east or west, +2.7·10⁻³ at 500 km east or west and −3.5·10⁻³ at 500 km north. Changing the false easting changes the difference between the Topcal21 coefficient and the EPSG point scale factor.

Each exception applies to the computations whose reference system meets its condition. A reference system change whose output system is UTM still asks for the formulas, even if the input system is of the "EPSG" type or 1-parallel Lambert with a scale factor other than 1. **Struve to Hayford**, **Computation of distances** and **Generate data information › Stations...** ask for the formulas with any reference system.

## Differences from Topcal21 for Windows

Topcal21 for Windows has the two sets of formulas and the same exceptions as the previous section: with a system of the "EPSG" type, or with 1-parallel Lambert and a scale factor other than 1, it computes with crskit and does not show the dialog box. With the **Topcal21 formulas** option, the computations on this page use the same formulas in the website and in Topcal21 for Windows; with the **EPSG formulas (crskit)** option, both programs use the crskit formulas. See [Geodetic calculation formulas](../otros-comandos/formulas-de-calculo-geodesico.md) and [Differences from Topcal21 for Windows](diferencias-con-el-escritorio.md).
