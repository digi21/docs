# Point file properties
<!-- id: propiedades-de-archivo-de-puntos -->
<!-- origen: 5862961c6e93bd6c053ab615ea624b08bb02d7e9 -->

This dialog box shows the properties of the current point file, among them:

![Point file properties](../../../images/topcal21-propiedades-de-archivo-de-puntos-epsg.png)

* **Filename**
* **Number of points** it contains
* **Maxima and minima** of the coordinates it contains.
* **Linear units**: Units in which the coordinates of the points are stored. You can choose between *feet* and *meters*.
* **Angular units**: Units in which the orientations of the points are stored. You can choose between *grads*, *degrees* and *pseudodecimal degrees*.
* [Reference system](../../otros-comandos/sistemas-de-referencia/listado-de-sistemas-de-referencia.md): Shows the reference system to which the coordinates refer. This reference system directly affects the way the program computes. You can change the coordinate system by clicking the **Define** button. The group also shows the **Datum** of the system, for example "ETRS89 (EPSG:4258)", or "Unknown datum" if the system has no datum, and the **EPSG system**, which is the name and the code of the projected coordinate reference system of EPSG that corresponds to the system, for example "ETRS89 / UTM zone 30N (EPSG:25830)". The **EPSG system** label and its value appear only if the system has a valid code of that kind.

Click the **OK** button to save the changes of the point file. Click the **Exit** button to close the dialog box.
