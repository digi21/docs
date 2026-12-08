# Magic surface vector
<!-- id: vectorial-superficie-magica -->
<!-- origen: 62b7cc5758a4e1991f8c7b856c877db4239c5e73 -->

[Magic Surface](README.md)

This dialog chooses which elements the vector data of a cloud classified with the [Magic Surface](README.md) contains, and with which codes. The vector data is made from the classes of the points, so it can be calculated when the classification finishes or afterwards, on a cloud edited by hand. The dialog is opened by:

* The **Magic surface vector** command, in the **Magic Surface** panel of the [LiDAR classification tab](/mdtopx/fichas-de-herramientas/ficha-de-herramientas-clasificar-lidar.md). It calculates the vector data of the already classified cloud, without changing the classes of its points. With a point cloud file it uses that file; with a project, the files are chosen after clicking **OK**, and the vector data is calculated with all of them together, so a building split between two files comes out whole.
* The **Vector...** button of the [Magic Surface](README.md) dialog, for the vector data calculated when the classification finishes with the **Vector at the end** check box.

Both use the same options. The vector data opens in a new document titled "Vector of" followed by the title of the source document, and the [Results pane](../../../introduccion/paneles-de-la-aplicacion/panel-resultados.md) shows how many buildings, courtyards, carriageways, bridges and vehicles have been found.

![Magic surface vector dialog](../../../../images/vectorial-superficie-magica.png)

* **Building footprints and their courtyards**: the footprint of each building, with straight sides, and those of its courtyards, at ground elevation, from the points of the building and ground classes.
* **In 3D: bodies with their roofs and edges**: besides the footprint, divides each building into bodies, which are the parts of its footprint with the roof at a different height (for example, a tower and a low wing). Each body comes out as a prism: the outline of its roof at its elevation and a vertical line at each vertex, from the ground or from the roof of the body it rests on. The footprint stays at ground elevation. It can only be selected if **Building footprints and their courtyards** is selected.
* **Carriageway: edges and axes**: the edges and the axis of the carriageway, in straight lines and arcs, at its elevation, from the points of the carriageway class. Vehicles and bridge decks count as carriageway, so the carriageway is not broken under a vehicle or on a bridge.
* **Bridge outlines**: the outline of the deck of each bridge, with straight sides.
* **Vehicle outlines**: the smallest rectangle that encloses the points of each vehicle, at the lowest elevation of its points.

By default all the check boxes are selected except **In 3D: bodies with their roofs and edges**. The classes of the points are those of the [LiDAR classes](codigos-lidar.md) dialog of the Magic Surface. Synthetic points are not taken into account.

* [**Codes...**](codigos-vectorial.md): opens the dialog where the code of each element of the vector data is changed.
* **OK**: with the **Magic surface vector** command, saves the options and calculates the vector data; from the Magic Surface dialog, returns to it with the new options. If no check box is selected, it warns and the dialog stays open.
* **Help**: opens this page.
* **Exit**: returns without changing anything.
