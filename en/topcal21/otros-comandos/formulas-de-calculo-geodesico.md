# Geodetic calculation formulas
<!-- id: topcal21-otros-comandos-formulas-de-calculo-geodesico -->
<!-- origen: 0817f78946f5084c5b3c3863a7799681e7fe628c -->

Topcal21 has two sets of formulas for some calculations, and in those calculations it uses the chosen set. The "Geodetic calculation formulas" dialog box asks the user to choose one of the two sets when a computation depends on the choice and no choice has been saved yet for the project or, if the file does not belong to any project, for the Topcal21 session.

![Geodetic calculation formulas dialog box](../../images/topcal21-formulas-de-calculo-geodesico.png)

## The two options

The dialog box has two options. **Topcal21 formulas** is selected when the dialog box opens.

| Option | Text of the dialog box | Formulas that Topcal21 applies |
|---|---|---|
| **Topcal21 formulas** | "Use the formulas of the Topcal21 desktop application" | The formulas of Topcal21 itself. |
| **EPSG formulas (crskit)** | "These formulas are validated with the IOGP GIGS test data and with the examples in Guidance Note 7-2. The results match those of other programs that use EPSG." | The formulas of crskit, the coordinate reference system library of Digi21, which uses the EPSG database. |

EPSG is a public catalog of coordinate reference systems and their formulas maintained by IOGP (International Association of Oil & Gas Producers). GIGS (Geospatial Integrity of Geoscience Software) is a series of test data from IOGP. Guidance Note 7-2 is an IOGP document that contains the formulas of the EPSG methods.

The dialog box also shows this note: "The difference between the results of the two sets of formulas is less than 1 mm inside the UTM zone, and of centimetres or metres outside the zone, in the Lambert projection and in some datum changes." UTM is the acronym for Universal Transverse Mercator projection. The UTM zone is the 6° longitude band in which each UTM projection is defined.

The buttons of the dialog box are **OK**, **Help** and **Cancel**. **OK** saves the selected option and Topcal21 continues with the computation. **Cancel** closes the dialog box without saving any option and Topcal21 does not run the computation. **Help** (or the F1 key) opens this page in the browser.

## Which computations depend on the choice

The two options give different results in these computations:

* The conversion between projected coordinates (UTM and 1-parallel Lambert) and geographic coordinates (latitude and longitude).
* The reduction of distances and height differences to the projection, with the anamorphosis coefficient (UTM, 2-parallel Lambert and 1-parallel Lambert). Anamorphosis is the factor by which the projection multiplies distances at a point.
* The change of height using a grid (UTM, 2-parallel Lambert and 1-parallel Lambert).
* The conversion of baselines to coordinates of the reference system in **Least squares 3D** (UTM projection).
* The coordinates that are written when a sketch is exported to KML (Keyhole Markup Language).

In addition, **Struve to Hayford**, **Computation of distances** and **Generate data information › Stations** ask for the choice with any reference system.

## When Topcal21 shows the dialog box

Topcal21 shows the dialog box when the computation depends on the choice and no choice has been saved for the project or, if the file does not belong to any project, for the Topcal21 session. If a choice already exists, Topcal21 computes with it and does not show the dialog box.

| Command | When it asks for the formulas |
|---|---|
| **Tools › COGO...**, **Traverses...**, **Alternate traverses...**, **2-point resections...**, **Altimetry computation...**, **Stakeout...** and **Generate observations...** | When you click **Next** in step 1, if the reference system with which the wizard computes has the UTM, 2-parallel Lambert or 1-parallel Lambert projection. |
| **Tools › Least squares...** and **Least squares 3D...** | When you move to step 4, "Observation selection", if the reference system has the UTM, 2-parallel Lambert or 1-parallel Lambert projection and the wizard adjusts distances or altimetry. **Least squares 3D...** also asks for the formulas in that step if the baselines have to be converted and the reference system has the UTM projection. |
| **Computations › Transformations › Between reference systems...** and **Between reference systems using NTV2 grid...** | When you click **Next** in step 1, if the input system has the UTM or 1-parallel Lambert projection, or if the output system has the UTM projection. |
| **Computations › Transformations › Change height using grid...** | When you run the command, if the reference system of the active point file has the UTM, 2-parallel Lambert or 1-parallel Lambert projection. |
| **Computations › Transformations › Geographic coordinates...** and **Manual geographic coordinates...** | When you run the command, if the reference system of the active point file has the UTM or 1-parallel Lambert projection. |
| **Computations › Transformations › Struve to Hayford...**, **Computations › Computation of distances › UTM...** and **Geographics...**, and **Computations › Generate data information › Stations...** | When you run the command, with any reference system. |
| **File › Export...** of a sketch with the KML type | When you accept the export dialog box, if the sketch has any point cloud with undeleted points and with a reference system without a projection, with the UTM projection or with 1-parallel Lambert. |

If the user clicks **Cancel** when a wizard of the first three rows asks for the formulas, Topcal21 shows a message with the title "Geodetic calculation formulas" and the wizard does not advance: it stays in the step in which **Next** was clicked. In the first two rows, the message is "The wizard cannot continue because the geodetic calculation formulas that reduce the distances and height differences have not been chosen." In the third row, the message is "The wizard cannot continue because the geodetic calculation formulas used to convert coordinates between the projection and geographic coordinates have not been chosen." In **Least squares 3D...**, if the user clicks **Cancel** when the formulas are requested to convert the baselines, the message is "The baselines are not converted to the system of the point file because the geodetic calculation formulas have not been chosen." If the user clicks **Cancel** when a command of the other rows asks for the formulas, Topcal21 does not run the command and shows no message.

## When Topcal21 does not ask for the choice

* **"EPSG" type systems.** Topcal21 always uses crskit to calculate coordinates in reference systems with the "EPSG" projection type. The user chooses these systems in the [EPSG catalog](sistemas-de-referencia/catalogo-epsg.md), and they are not equivalent to a Topcal21 projection type. Topcal21 has no formulas of its own for them.
* **1-parallel Lambert with a scale factor other than 1.** The Topcal21 formulas that convert 1-parallel Lambert coordinates to geographic coordinates do not apply the scale factor. With a scale factor other than 1, Topcal21 always computes with the EPSG formulas and does not show the dialog box.

Each exception applies to the computations whose reference system meets its condition. A reference system change whose output system is UTM still asks for the formulas, even if the input system is of the "EPSG" type or 1-parallel Lambert with a scale factor other than 1.

## Where the choice is saved

* **Project file.** If the file belongs to a project, Topcal21 saves the choice in the project and the dialog box indicates: "The choice is saved in the project and can be changed in «Project properties». Each listing states which formulas were used." With **OK**, the project keeps unsaved changes. Topcal21 writes the choice to the `.prt` file when the project is saved, in a 16-byte block that starts with the `TFGE` mark and goes after the paths of the files. If the project has no formulas chosen, the `.prt` does not contain that block.
* **Files outside a project.** If the file does not belong to any project, Topcal21 keeps the choice until Topcal21 is closed and applies it to all the files that do not belong to a project. Topcal21 has no dialog box to change that choice: the next time Topcal21 runs, the computation asks for the formulas again. In this case, the dialog box indicates: "The file does not belong to any project: the choice is kept until Topcal21 is closed. Each listing states which formulas were used."

## Changing the formulas of a project

1. Run **View › Project properties...** to open the [Project properties](../opciones-de-visualizacion/propiedades-de-los-objetos/propiedades-del-proyecto.md) dialog box.
2. Choose **Topcal21 formulas** or **EPSG formulas (crskit)** in the drop-down list of the "Geodetic calculation formulas" group. If you choose **Not chosen**, Topcal21 deletes the choice from the project and the first computation that depends on it shows the "Geodetic calculation formulas" dialog box again.
3. Click **OK**.
