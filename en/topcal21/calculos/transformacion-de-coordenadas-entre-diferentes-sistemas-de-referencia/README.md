# Transformation of coordinates between different reference systems
<!-- id: transformacion-de-coordenadas-entre-diferentes-sistemas-de-referencia -->
<!-- origen: b77d64aeb03df8cbafd4fd705e2d748b761afc03 -->

This tool transforms a set of points defined in one coordinate system to another coordinate system. To do so, the program computes the geographic coordinates of the points and performs the change of system.

The program compares the datum of the two reference systems. The datum is the model that fixes the position of the ellipsoid relative to the Earth. There are three cases:

* If the two systems have the same datum, or the same ellipsoid and the datum of at least one of them is unknown, the computation only changes the projection, for example, to go from UTM coordinates on the Hayford ellipsoid to Cartesian geocentric coordinates referred to the same ellipsoid.
* If the datums are different, the program applies an EPSG operation between the two datums, which the user chooses in step 2. EPSG is a public catalog of coordinate reference systems and of the operations between them maintained by IOGP (International Association of Oil & Gas Producers). If the input system or the output system has no projection (projection type "None", geocentric coordinates), the program does not allow changing the datum.
* If the ellipsoids are different and the datum of one of the systems is unknown, the program does not allow advancing. You must define the datum of that system in [Reference systems](../../otros-comandos/sistemas-de-referencia/listado-de-sistemas-de-referencia.md).

The tool is structured in three steps, or in four if the datums of the two systems are different:

* [Step 1: Reference system selection](paso-1-seleccion-de-los-sistemas-de-referencia.md)
* [Step 2: Selection of the operation between datums](paso-2-seleccion-de-la-operacion-entre-datums.md) (only if the datums are different)
* [Step 2: Point selection](paso-2-seleccion-de-puntos.md) (step 3 if the datums are different)
* [Step 3: Output data setup](paso-3-configurar-salida-de-datos.md) (step 4 if the datums are different)

Use the **Next** and **Back** buttons to move between steps and modify the data or the selections.
