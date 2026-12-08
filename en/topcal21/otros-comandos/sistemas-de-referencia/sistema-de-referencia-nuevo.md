# New reference system
<!-- id: sistema-de-referencia-nuevo -->
<!-- origen: 742d61d9ab494df442bdb0a28a5e577e32951cb5 -->

The reference system tells the program which type of coordinates is used in each file. Select the reference system used by the coordinates in the point files. The program cannot mix coordinates from different reference systems in its computations.

![New reference system](../../../images/topcal21-sistema-de-referencia-nuevo-manual.png)

When you create or edit a reference system, the application displays a dialog box showing the following parameters, which let the user edit the reference system suitable for the coordinates of the point files:

* **Reference system name**: Enter a unique name for the system you create that helps you select it in later lists. Therefore, it should refer to the projection that its definition contains. The name can take at most 223 bytes in the Windows-1252 encoding if the system has a datum, and 255 bytes if it does not. If the name exceeds that maximum, Topcal21 shows a message with the number of bytes of the name and the maximum.
* **EPSG system**: This group appears only if the system has the code of a projected coordinate reference system of EPSG or the EPSG projection type, that is, when the system is created with **From EPSG...** in the [Reference systems](listado-de-sistemas-de-referencia.md) dialog box, or when a system of that kind is edited or duplicated.

  ![New reference system with an EPSG system](../../../images/topcal21-sistema-de-referencia-nuevo-epsg.png)

  While the system has an EPSG code, the group shows the EPSG code and name, for example "EPSG:25830 - ETRS89 / UTM zone 30N", and the text "The projection type, parameters, ellipsoid and datum are read-only. Only the name can be changed." In that case, only the name can be edited. The group has two buttons:
  * **Change EPSG system...**: Opens the [EPSG catalog](catalogo-epsg.md). If the user chooses another system, Topcal21 replaces the projection type, the parameters, the ellipsoid and the datum with those of the chosen system. Topcal21 keeps the name that was typed, unless it is empty or it is the EPSG name of the previous system; in those cases, it uses the EPSG name of the chosen system.
  * **Define manually**: Removes the EPSG code from the system. The projection type, the parameters, the ellipsoid and the datum can be edited again with the values they have, and Topcal21 stores the system without an EPSG code.

  If the system has no EPSG code and the projection type is EPSG, the group indicates: "Choose a projected coordinate reference system (CRS) from the EPSG catalog. The parameters, ellipsoid and datum of the selected CRS are stored in the reference system." If the user clicks **OK** in that situation, Topcal21 shows the message "Choose an EPSG system with "Change EPSG system..." or choose another projection type."
* **Projection**
  * *Type of projection*: Select the type of projection. If the selected projection type is **None**, the remaining fields are disabled, because the coordinates are understood not to correspond to any map projection. This is the case of local coordinates. You can also indicate whether you want the program not to *reduce distances to the chord of the ellipsoid*. The available projections are UTM, Lambert conformal conic with two parallels, or Lambert conformal conic with one parallel. If the system has the **EPSG** projection type, the list also contains that type, and the dialog box shows, instead of the parameters, the projection method of the EPSG system and its read-only parameters.
  * *Projection parameters*: Depending on the type of projection selected, some parameters or others are enabled to define the projection.
    * For the UTM projection:
      * Zone
      * Hemisphere
    * For the Lambert conformal conic projection with two parallels:
      * Longitude origin
      * Latitude origin
      * False East
      * False North
      * Parallel 1
      * Parallel 2
    * For the Lambert conformal conic projection with one parallel:
      * Longitude origin
      * Latitude origin
      * False East
      * False North
      * Scale
* **Ellipsoid**
  * *Ellipsoid name*: Enter the name of the ellipsoid. A list of ellipsoids stored by default in the application appears, or the user can define one. If an ellipsoid from the list is chosen, the values of the ellipsoid definition cannot be edited.
  * *Semi-major axis*: Value of the semi-major axis of the ellipsoid, in meters.
  * *Flattening*: Inverse flattening, 1/f, where f is the ellipsoid's flattening. This value is dimensionless.
  * *Datum*: List of the 2D geographic coordinate reference systems of EPSG whose ellipsoid is the one shown by the **Semi-major axis** and **Flattening** fields. The datum is the model that fixes the position of the ellipsoid relative to the Earth. When the user chooses another ellipsoid, Topcal21 recalculates the list and keeps the previous datum if the ellipsoid of that datum matches the chosen ellipsoid; if it does not match, it chooses the default datum of that ellipsoid, if there is one, and if there is none, it leaves the option blank until the user chooses one. With the "Definido por el usuario" option in the ellipsoid name (the program shows this text in Spanish), Topcal21 recalculates the list each time the user edits the semi-major axis or the flattening and both fields contain numbers. If no EPSG system has that ellipsoid, the list contains only the text "(no datum: no EPSG geographic CRS has this ellipsoid)" and Topcal21 stores the system without a datum. If the list has datums and none is chosen, **OK** shows the message "Choose a datum for the ellipsoid."
