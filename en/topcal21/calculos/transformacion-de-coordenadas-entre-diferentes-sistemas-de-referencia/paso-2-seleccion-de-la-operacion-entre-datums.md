# Step 2: Selection of the operation between datums
<!-- id: topcal21-transformacion-de-coordenadas-entre-diferentes-sistemas-de-referencia-paso-2-seleccion-de-la-operacion-entre-datums -->
<!-- origen: 9d10a48104835ab281c5182f644e676f3fc2ab1c -->

This step appears only when the datums of the two reference systems are different (see [Step 1: Reference system selection](paso-1-seleccion-de-los-sistemas-de-referencia.md)). If the datums are not different, the wizard goes from step 1 to the point selection. With different datums, the point selection is step 3 and the output data setup is step 4.

In this step the user chooses the EPSG operation that transforms the coordinates from the datum of the input system to the datum of the output system. EPSG is a public catalog of coordinate reference systems and of the operations between them maintained by IOGP (International Association of Oil & Gas Producers). Each operation has an EPSG code, an accuracy and an area of use (the area in which EPSG defines it) and may need one or more grid files.

![Step 2: Selection of the operation between datums](../../../images/topcal21-cambio-de-sistema-operacion-entre-datums.png)

The dialog box shows this data:

* **Input datum** and **Output datum**: the datum of the input system and that of the output system, for example "ED50 (EPSG:4230)".
* **List of operations**: the operations between the two datums, sorted by the value in the **Accuracy (m)** column, in ascending order (the operations without accuracy go last) and, when the accuracy is equal, by EPSG code. The columns are:
  * **Operation**: name of the operation in EPSG.
  * **EPSG code**: code of the operation.
  * **Accuracy (m)**: accuracy of the operation in metres, with up to three decimals. The column is empty if EPSG does not give the accuracy.
  * **Area of use**: name of the area of use of the operation in EPSG.
  * **Grid**: contains "Grid missing: the operation cannot be selected" if the operation needs a grid file that is not in the grids folder. The grids folder is the **Rejillas** folder that Topcal21 installs next to the TopcalIO.dll library. The column is empty if the operation does not need a grid or if the file is in that folder.

Topcal21 writes in gray the operations that are missing a grid file and does not allow selecting them. If any operation requires a grid file that is not in the grids folder, the text "The operations that need a grid that is not in the grids folder cannot be selected." appears below the list. In red, below that text, Topcal21 can show these notices:

* "No non-deprecated EPSG operations were found between the datums of the two systems."
* "No operation can be selected: all of them are missing a grid."
* "The bounding rectangle of the selected operation's area of use does not contain all the selected points: the points outside it will not be calculated." This notice indicates that some selected point is outside the rectangle (minimum and maximum latitude and longitude) of the area of use of the operation.

When the step is entered, if at least one operation can be chosen, Topcal21 selects one: the one chosen earlier in this wizard or the one saved from a previous run of the tool, if it can be chosen; otherwise, the first selectable operation in the list whose rectangle contains the selected points or, if none contains them, the first selectable operation. The list always shows the chosen operation selected. The **Next** button is enabled only if an operation is chosen.

When the operation has been chosen, you can click the **Next** button to go to the [point selection](paso-2-seleccion-de-puntos.md), which in this case is step 3, or return to [Step 1: Reference system selection](paso-1-seleccion-de-los-sistemas-de-referencia.md) by clicking the **Back** button.

The **Help** button of this step opens the topic of step 1.
