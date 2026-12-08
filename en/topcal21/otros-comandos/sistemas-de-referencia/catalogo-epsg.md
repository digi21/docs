# EPSG catalog
<!-- id: topcal21-otros-comandos-sistemas-de-referencia-catalogo-epsg -->
<!-- origen: 23be6cd132122873d0d41a89b3757b15da95a584 -->

The "EPSG catalog" dialog box shows the projected coordinate reference systems (CRS) of the EPSG database and lets you choose one to create a Topcal21 reference system. EPSG is a public catalog of coordinate reference systems maintained by IOGP (International Association of Oil & Gas Producers). A projected CRS is a system of plane coordinates (easting and northing) obtained from a datum and a map projection.

![EPSG catalog](../../../images/topcal21-catalogo-epsg.png)

Topcal21 opens the dialog box from two buttons:

* **From EPSG...** in the [Reference systems](listado-de-sistemas-de-referencia.md) dialog box. The search starts empty and the list shows all the systems of the catalog.
* **Change EPSG system...** in the [New reference system](sistema-de-referencia-nuevo.md) dialog box. If the system being edited has an EPSG code, the search starts with that code.

The list shows the names and areas of use in English, as they are in the EPSG database.

## Fields of the dialog box

* **Search by EPSG code or by words in the name**: each time the text changes, Topcal21 updates the list with the systems whose name or code contains all the words typed, separated by spaces. The search is not case-sensitive and compares only letters and digits: "WGS 84" and "WGS-84" match. The systems whose code is equal to one of the words come first; within each group, the list is sorted by code. With no text, the list shows all the systems. The up arrow and down arrow keys move the selection in the list without leaving the search field.
* **Systems found**: number of systems in the list and total number of systems in the catalog, in the format "Systems found: 1 of 5766".
* **List of systems**: columns **EPSG code**, **Name** and **Area of use** (description of the area in which EPSG defines the system). The systems that Topcal21 does not accept are written in gray, except the selected system.
* **Selected system**: definition of the system selected in the list. If none is selected, the dialog box indicates: "Select a system in the list to see its definition." The text contains:
  * The code and the name of the system, in the format "EPSG:25830 - ETRS89 / UTM zone 30N".
  * If Topcal21 does not accept the system, the sentence "Topcal21 does not accept this system." and the reason.
  * The **Datum** (with its EPSG code, or "Unknown datum" if EPSG has no geographic CRS for that datum), the **Ellipsoid** and the projection method with its EPSG code.
  * The **Area of use** and the parameters of the projection (latitude and longitude of origin, parallels, scale factor, false easting and false northing, depending on the method).
  * The projection type with which Topcal21 will store the system: "Topcal21 will store the selected system with the projection type *type*." if the parameters of the system match those of a Topcal21 projection type, or "Topcal21 will store the selected system with the projection type EPSG and will calculate the projected coordinates with the projection method of the selected system." otherwise. If the projection method does not preserve angles (it is not conformal), the text adds: "Distance reductions are not possible: crskit does not calculate the point scale factor of this projection method (the method is not conformal)."

## Systems that Topcal21 does not accept

If Topcal21 does not accept the selected system, the **OK** button is disabled. The reasons are:

* "EPSG marks this system as deprecated."
* "The coordinate system of the selected CRS does not have two axes in metres; Topcal21 stores X and Y in metres."
* "The axes of the selected CRS are not east and north, in that order; Topcal21 stores the easting in X and the northing in Y."
* "The projection method is not implemented in the calculation library (crskit)."
* "EPSG has no geographic CRS for the datum of this system. Topcal21 stores the datum as the EPSG code of a geographic CRS, and the selected system does not have that code."

## Buttons

* **OK**: chooses the selected system and closes the dialog box. The button is enabled only if the selected system is accepted. Double-clicking a row of the list is equivalent to clicking **OK**.
* **Help**: opens the help topic of this dialog box.
* **Exit**: closes the dialog box without choosing any system.

If Topcal21 cannot read the EPSG database, the dialog box shows the message "The EPSG database could not be read.", hides the list and disables the search field and the **OK** button.
