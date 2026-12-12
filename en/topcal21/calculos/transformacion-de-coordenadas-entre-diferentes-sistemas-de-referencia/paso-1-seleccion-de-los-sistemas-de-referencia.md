# Step 1: Reference system selection
<!-- id: topcal21-transformacion-de-coordenadas-entre-diferentes-sistemas-de-referencia-paso-1-seleccion-de-los-sistemas-de-referencia -->
<!-- origen: dbf2b094279fb28036dd06f0a71d28f8f39c95d6 -->

In the first step of the reference system change, the input and output systems are displayed. The input reference system is the one defined for the current file that is going to be transformed.

![Transformation of coordinates between different reference systems — Step 1](../../../images/topcal21-cambio-de-sistema-paso-1-datums.png)

You can choose the output reference system from the list available for this purpose.

If the reference system you want is not available in the list, you can click the **Define** button to create a new one. The program then displays the [Reference systems](../../otros-comandos/sistemas-de-referencia/listado-de-sistemas-de-referencia.md) dialog box.

Below the output system, the program compares the datum of the two systems and shows one of these texts:

* "Both systems have the datum *datum*: the calculation only changes the projection."
* "Both systems have the same ellipsoid and the datum of at least one system is unknown: the calculation only changes the projection."
* "The datums are different (*input datum* and *output datum*): in the next step, you choose the EPSG operation that transforms the coordinates between them."
* "Datum cannot be changed with geocentric coordinates: the EPSG operations between 2D geographic coordinate reference systems do not transform the ellipsoidal height." The program writes this text in red when the datums are different and the input system or the output system has the projection type "None". The **Next** button is disabled.
* "Define the datum of the system "*name*" in Reference systems". The program writes this text in red when the ellipsoids are different and the datum of one of the systems is unknown; *name* is the name of the system without a datum. The **Next** button is disabled.

The **Next** button is also disabled if the output system is the same as the input system.

If the input system has the UTM projection or 1-parallel Lambert with a scale factor of 1, or the output system has the UTM projection, the program shows the [Geodetic calculation formulas](../../otros-comandos/formulas-de-calculo-geodesico.md) dialog box when you click **Next** if no choice has been saved yet. If the user clicks **Cancel** in the **Geodetic calculation formulas** dialog box, Topcal21 shows a message and keeps the wizard in step 1.

Once these data are entered, click the **Next** button to go to [Step 2: Selection of the operation between datums](paso-2-seleccion-de-la-operacion-entre-datums.md), if the datums are different, or to [Step 2: Point selection](paso-2-seleccion-de-puntos.md), otherwise.
