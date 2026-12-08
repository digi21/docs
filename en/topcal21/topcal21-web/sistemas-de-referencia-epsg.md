# EPSG catalog reference systems
<!-- id: topcal21-web-sistemas-de-referencia-epsg -->
<!-- origen: a5798cbeeab0b920979baf65ac5965577c0989bb -->

Topcal21 web lets you create a reference system from the EPSG catalog. EPSG is a public catalog of coordinate reference systems maintained by IOGP (International Association of Oil & Gas Producers). The **From EPSG...** button of the "Reference systems" dialog box opens the "EPSG catalog" dialog box, which lists the projected systems of the catalog. A projected system has a map projection and gives plane coordinates (easting and northing) in a length unit. Topcal21 for Windows has the same button and the same dialog box; see [EPSG catalog](../otros-comandos/sistemas-de-referencia/catalogo-epsg.md).

Topcal21 web reads the catalog with crskit, the coordinate reference system library of Digi21. The names of the systems, datums, ellipsoids and methods and the areas of use are in English, as in the EPSG database.

## Creating a system from the catalog

1. Run **Edit › Reference systems...** (**RefSist** button) to open the "Reference systems" dialog box. See [Preferences, instruments and reference systems](preferencias-instrumentos-y-sistemas-de-referencia.md#reference-systems).
2. Click **From EPSG...** to open the "EPSG catalog" dialog box.
3. Search for the system, select it and click **OK**. When you double-click a row or press **Enter** with the focus on a row, the website accepts the system in that row, as when you click **OK**.
4. Change the name if needed in the "New reference system" dialog box, which opens with the chosen system, and click **OK**. If the list already has a system with the same name, the "New reference system" dialog box closes, an "Error" dialog box appears with the text "There is another reference system with the same name" and, when you close the "Error" dialog box, the "New reference system" dialog box opens again with the name you had typed.
5. Click **OK** in the "Reference systems" dialog box to save the list in `Sistema de Referencia.dat`.

**Exit** in the "EPSG catalog" dialog box or in the "New reference system" dialog box does not add any system to the list.

## The "EPSG catalog" dialog box

The dialog box reads the catalog the first time it opens after the server starts and shows "Loading the EPSG catalog…". If reading fails, it shows "The EPSG catalog could not be read. Try again later."

### Search

The "Search by EPSG code or by words in the name" field filters the list as you type:

* The website splits the text by spaces and looks for each word in the code and in the name of each system. A system appears in the list if each word is in its code or in its name, in any order and as part of the text of the code or of the name.
* The comparison ignores uppercase and lowercase, accents and, in the names, spaces and punctuation marks. For example, "WGS84 30N" finds "WGS 84 / UTM zone 30N" (EPSG:32630).
* The system whose code equals one of the words goes first; the other systems are sorted by code. The website selects that first system only if the system that was selected before you typed is no longer in the list; if it is still in the list, it keeps the previous selection.
* The search compares only the code and the name. "Amersfoort" finds no system, because EPSG calls the EPSG:28992 system "RD" and "Amersfoort" is the name of its datum. "28992" finds EPSG:28992.
* With the field empty, the list contains all the systems of the catalog.

Below the field, the dialog box indicates how many systems meet the search, for example "Systems found: 1 of 5766". If no system matches the search, the list shows "No system matches the search."

### List

The list has three columns: **Code**, **Name** and **Area of use**. A click selects a row. The up and down arrow keys move the selection one row, from the search field or from a row; the **Space bar** selects the row that has the focus.

### "Selected system" panel

With a system selected, the panel shows:

* The code and the name, in the format "EPSG:25830 - ETRS89 / UTM zone 30N".
* **Datum**: the name and the code of the 2D geographic system of the datum of the system, for example "ETRS89 (EPSG:4258)". A datum is the model of the Earth and the coordinate origin that a reference system uses.
* **Ellipsoid**: the name, the semi-major axis in meters and the inverse flattening, for example "GRS 1980 (6378137.000 m, 1 / 298.257222)".
* **Projection method**: the name and the EPSG code of the method, for example "Transverse Mercator (EPSG:9807)".
* **Area of use**: the EPSG text that describes the areas where the system is used.
* The projection parameters: **Latitude origin**, **Longitude origin**, **Scale factor** (or **Parallel 1** and **Parallel 2** with 2-parallel Lambert), **False easting** and **False northing**. Longitudes are measured from the Greenwich meridian. With the method of EPSG:28992 (oblique stereographic), that of EPSG:3857 (Pseudo-Mercator) and other methods for which crskit does not return the parameters, the panel shows no parameters.
* A sentence that indicates the projection type with which Topcal21 saves the system, for example "Topcal21 will save the selected system with the projection type “UTM - 30N”."

The buttons of the dialog box are **OK**, **Help** and **Exit**. **OK** is enabled when a system is selected and Topcal21 supports it.

## Systems that Topcal21 does not support

The catalog includes the projected systems of the crskit 0.10.0 database: 5,766 systems, of which Topcal21 supports 2,946. A system that is not supported appears in the list in italics and with dimmed text, and its row shows the reason as a tooltip. You can select a system that is not supported to see its data: the "Selected system" panel shows "Topcal21 does not support this system." followed by the reason, and **OK** is disabled. A double-click or the **Enter** key on its row does not close the dialog box.

A system can have several reasons. The dialog box shows consecutively the reasons why Topcal21 does not support the system.

| Reason | Text of the dialog box | Systems in the catalog | Example |
|---|---|---|---|
| Deprecated | "EPSG marks this system as deprecated." | 363 | EPSG:3785 (Popular Visualisation CRS / Mercator) |
| Axes in meters | "The coordinate system of the selected CRS does not have two axes in metres; Topcal21 stores X and Y in metres." | 1,026 | EPSG:2227 (NAD83 / California zone 3 (ftUS)), which uses feet |
| Axis order | "The axes of the selected CRS are not east and north, in that order; Topcal21 stores the easting in X and the northing in Y." | 1,661 | EPSG:3068 (DHDN / Soldner Berlin) and EPSG:3034 (ETRS89-extended / LCC Europe) |
| Method without a direct projection | "The projection method is not implemented in the calculation library (crskit)." | 5 with no other reason | EPSG:5514 (S-JTSK / Krovak East North) |
| No datum | "EPSG has no geographic system for the datum of this system, and Topcal21 stores that datum in the reference system." | 0 | |

CRS means coordinate reference system. The count of the catalog changes when crskit is updated.

## Systems with impossible distance reductions

Topcal21 supports 86 systems for which crskit does not compute the point scale factor, because their projection method is not conformal (for example, Albers, Cassini and Lambert azimuthal). A conformal projection preserves angles. For these systems, the "Selected system" panel and the "New reference system" dialog box show "Distance reductions are not possible: the projection method is not conformal." The website converts coordinates between geographic and projected with these 86 systems, but a computation that reduces distances shows an error with the text "The distance reductions of the reference system «…» (EPSG:…) cannot be calculated: they need the scale factor of the projection, and the projection method «…» (EPSG …) does not preserve angles (it is not conformal), so crskit does not calculate the point scale factor of that method. Choose another reference system."

Example: EPSG:3857 (WGS 84 / Pseudo-Mercator) is supported and does not allow distance reductions.

## Projection type

The website saves each system created from the catalog with the projection type that is equivalent to the EPSG method and, if there is no equivalent, with the "EPSG" type.

| EPSG method | Projection type that the website saves |
|---|---|
| Transverse Mercator (9807) with the UTM parameters: scale factor 0.9996, false easting 500,000 m, false northing 0 m or 10,000,000 m, latitude of origin 0°, central meridian equal to 6·zone − 183 degrees with an integer zone number from 1 through 60, inclusive, and datum prime meridian at Greenwich | UTM, with the zone and with the northern hemisphere (false northing 0 m) or southern hemisphere (false northing 10,000,000 m) |
| Lambert Conic Conformal (1SP) (9801) | 1-parallel Lambert |
| Lambert Conic Conformal (2SP) (9802) | 2-parallel Lambert |
| Mercator (variant A) (9804) | Mercator |
| Polar Stereographic (variants A and B) (9810 and 9829) | Polar stereographic |
| Any other method, including Transverse Mercator with other parameters | EPSG |

Examples:

* EPSG:25830 (ETRS89 / UTM zone 30N): UTM - 30N.
* EPSG:2154 (ETRS89-FRA [RGF93 v1] / Lambert-93): 2-parallel Lambert.
* EPSG:2062 (Madrid 1870 (Madrid) / Spain LCC): 1-parallel Lambert. The prime meridian of EPSG:2062 is the Madrid meridian and the website saves the central meridian measured from Greenwich.
* EPSG:3395 (WGS 84 / World Mercator): Mercator.
* EPSG:28992 (RD, oblique stereographic) and EPSG:3857 (Pseudo-Mercator): EPSG.

If the EPSG ellipsoid matches one of the predefined ellipsoids of Topcal21 (difference of the semi-major axis of up to 0.0005 m and of the square of the first eccentricity of up to 5·10⁻¹⁰), the website saves the matching predefined Topcal21 ellipsoid. If the EPSG ellipsoid does not match any predefined ellipsoid of Topcal21, the website saves the EPSG ellipsoid as a user-defined ellipsoid.

### The "EPSG" type

With the "EPSG" type, the record of the system stores 0 in the zone, in the false easting and northing, in the angles and in the scale factor. The parameters are only in the crskit database, and the website obtains them with the EPSG code of the system. Topcal21 web always computes with crskit with the systems of this type and does not ask for the [geodetic calculation formulas](formulas-de-calculo-geodesico.md). Topcal21 for Windows also always computes with crskit with the systems of this type. The "EPSG catalog" dialog box warns that Topcal21 will save the selected system with the projection type "EPSG" and will use crskit to convert between geographic and projected coordinates.

With a UTM or Lambert system created from the catalog, the website computes with the EPSG projection if the job has the EPSG formulas chosen, and with the parameters stored in the record of the system if the job has the Topcal21 formulas chosen, except with 1-parallel Lambert and a scale factor other than 1, which is always computed with the EPSG projection.

## Editing a catalog system

**Edit...**, **Duplicate...** and a double-click in the list open the "New reference system" dialog box. With a system created from the catalog, the dialog box has an "EPSG system" group with the code and the name of the EPSG system, and these controls:

* The name of the system is the only thing you can change. The name that the website proposes is the EPSG name, with a maximum of 223 characters of the Windows-1252 encoding: the website truncates a longer name and replaces with "?" the characters that encoding does not have. The projection type, the parameters, the ellipsoid and the datum appear disabled. With the "EPSG" type, the group also shows the projection method and the parameters that crskit returns.
* **Change EPSG system...** opens the "EPSG catalog" dialog box with the current system selected. If you accept another system, the website replaces the projection type, the parameters, the ellipsoid, the datum and the EPSG code with those of the new system. The name changes to the EPSG name of the new system if it was empty or if it was the EPSG name of the previous system; if you had changed the name of the system, the website keeps the name you typed.
* **Define manually** removes the EPSG code from the system and enables the projection type, the parameters, the ellipsoid and the datum with the values they have. The website saves the system without an EPSG code, as a system created by hand. With the "EPSG" type, **OK** shows "Choose another EPSG system or a Topcal21 projection type." until you choose another projection type, because the "EPSG" projection type can only be saved with an EPSG code.

In the list of the "Reference systems" dialog box, a system of the "EPSG" type shows "EPSG" in the "Projection" column. In "Projection features", a system with an EPSG code shows an "EPSG system" line with the code and, if the system has a datum, a "Datum" line.

## Compatibility with Topcal21 for Windows

The website and Topcal21 for Windows store the EPSG code and the datum code in the record of the reference system, inside `Sistema de Referencia.dat` and each point file (`.pts`) that uses the system. The codes occupy bytes 224 to 255 of the 256-byte name field, after the name. A version of Topcal21 for Windows without the EPSG catalog reads the name up to the first null character, so it opens the files and shows the name without the codes.

* **UTM, 1-parallel Lambert and 2-parallel Lambert types.** Topcal21 for Windows reads the type and the parameters from the record and computes with them as with a system created by hand, with the formulas that the user chooses.
* **Mercator and Polar stereographic types.** The "Projection type" list of the "New reference system" dialog box of the published versions of Topcal21 for Windows does not include these two types. The distance reductions of Topcal21 for Windows apply the scale factor of the projection to the UTM, Lambert and "EPSG" types, but not to the Mercator and Polar stereographic types.
* **"EPSG" type.** Topcal21 for Windows supports this type: the "Projection" column of the "Reference systems" dialog box shows "EPSG", the distance reductions apply the scale factor of the projection and the computations use crskit without asking for the geodetic calculation formulas. A version of Topcal21 for Windows without the EPSG catalog does not know this type: it shows "None" as the name of the projection, and its distance reductions do not apply the scale factor with the "EPSG" type.
* **Saving with Topcal21 for Windows.** Topcal21 for Windows writes the block of each system that has a datum and computes its checksum with the name and the ellipsoid of the record. When it saves the file, a version of Topcal21 for Windows without the EPSG catalog writes uninitialized data in bytes 224 to 255 of the name. The website and Topcal21 for Windows check a checksum (CRC32) that covers bytes 0 to 251 of the record (the name and the block) and bytes 516 to 531 (the semi-major axis and the square of the eccentricity of the ellipsoid). If the saved checksum does not match the computed checksum, the website and Topcal21 for Windows ignore the block. The checksum also does not match if a version of Topcal21 for Windows without the EPSG catalog changes the name or the ellipsoid of the system. When the checksum does not match, the website and Topcal21 for Windows ignore the saved EPSG code and datum and handle the system as follows:
  * A system of the UTM, 1-parallel Lambert or 2-parallel Lambert type is computed with the parameters of the record. The datum of a system of the UTM, 1-parallel Lambert or 2-parallel Lambert type is ED50 if the ellipsoid is International and ETRS89 if the ellipsoid is GRS 1980; with another ellipsoid it has no datum until you choose it in the "Datum" list of the "New reference system" dialog box.
  * A system of the Mercator or Polar stereographic type without a valid EPSG code is not computed with the parameters of the record, because crskit creates those projections only from an EPSG code. The KML export of a sketch with a point cloud with one of these systems shows the error "The reference system «…» has the … projection without a valid EPSG code for a projected coordinate reference system, and Topcal21 cannot convert its coordinates to geographic coordinates. Choose the system in «Reference systems» with «From EPSG...»." In place of the second ellipsis, the error writes "Mercator" or "Polar stereographic". The "Between reference systems..." and "Between reference systems using NTV2 grid..." wizards reject the Mercator and Polar stereographic types in step 1 with the message "The … projection is not supported".
  * A system of the "EPSG" type without a code cannot be computed. The computations show an error that indicates the name of the system: "The reference system «…» is of the EPSG type and has no EPSG code of a projected coordinate reference system, so it cannot be used for calculations. Choose the system again in «Reference systems» with «From EPSG...», or choose another projection type." If the system of the "EPSG" type keeps a saved code that does not identify a projected reference system that Topcal21 supports with the datum and the ellipsoid of the system, the error is: "The reference system «…» is of the EPSG type and its EPSG code … does not identify a projected coordinate reference system that Topcal21 supports with the datum and the ellipsoid of the system, so it cannot be used for calculations. Choose the system again in «Reference systems» with «From EPSG...», or choose another projection type." To assign a valid EPSG code to the system again, run **Edit...** on the system and choose the system again with **Change EPSG system...**.
* **Import from the desktop version…** loads a `Sistema de Referencia.dat`. A file saved with Topcal21 for Windows has the EPSG codes of the systems that have a datum; a file saved with a version without the EPSG catalog has no EPSG codes.
