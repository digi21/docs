# Step 3: Output data setup
<!-- id: topcal21-transformacion-de-coordenadas-entre-diferentes-sistemas-de-referencia-paso-3-configurar-salida-de-datos -->
<!-- origen: 1c7bc282f8f12c4ce2df6d1fbfcc0287631b4f08 -->

This is the last step in the reference system change (the third, or the fourth if the datums of the two systems are different) where, in addition to a list with the coordinates of the transformed points, the following fields are displayed:

![Transformation of coordinates between different reference systems — Step 3](../../../images/cambio-de-sistema-de-referencia-paso3.jpg)

* **TopCal output file**: You can select the name of the TopCal file where the points will be stored. You can choose one of the existing files or generate a new file. If you want to generate a new file, you can choose whether or not to add the file to the current project.
* **Adding new points**: If the point file already exists, you can choose **Modify existing points** or **Not modify existing points** for the points of the output file whose number matches that of the computed points.

Once the output data have been configured, you can finish the process by clicking the **Compute** button, or return to the previous step, [Step 2: Point selection](paso-2-seleccion-de-puntos.md), by clicking the **Back** button.

Each time this step is entered, Topcal21 computes the transformed points. If some point cannot be computed or if two points selected for the transformation have the same point number, Topcal21 shows a dialog box with the title "Warning". The dialog box indicates, with the following texts, how many points there are in each case and their numbers (at most 20 numbers, followed by ", ..." if there are more):

* If the datums of the two systems are different: "Points not calculated because they are outside the bounding rectangle of the operation's area of use, because the operation cannot transform them or because they cannot be projected in the output system".
* If the datums are not different: "Points not calculated because they cannot be projected in the output system".
* "Points not calculated because a previously selected point has the same number".
