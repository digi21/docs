# Step 1: Enter input data
<!-- id: topcal21-transformacion-de-coordenadas-utilizando-rejilla-ntv2-paso-1-introducir-datos-de-entrada -->
<!-- origen: 750423ab9f9e263c22b700f695049f7624ccc8aa -->

In the first step of the reference system change using an NTV2 grid, the input and output systems and the file that contains the grid are displayed.

![Transformation of coordinates using an NTV2 grid — Step 1](../../../images/transformacion-de-coordenadas-utilizando-rejilla-ntv2-paso1.jpg)

The input reference system is the one defined for the current file that is going to be transformed.

You can choose the output reference system from the list available for this purpose.

Select input and output reference systems that match those defined in the header of the NTV2 grid. To find out which systems are defined in that header, go on to Step 2.

If the reference system you want is not available in the list, you can click the **Define** button to create a new one. The program then displays the [Reference systems](../../otros-comandos/sistemas-de-referencia/listado-de-sistemas-de-referencia.md) dialog box.

Finally, specify the file that contains the NTV2 grid. The field contains the name "spED2ET.gsb" by default. If the name does not include a folder, Topcal21 looks for it first in the project folder or, if the point file does not belong to any project, in the folder of the point file. If Topcal21 does not find "spED2ET.gsb" in that folder, it uses the file "SPED2ETV2.gsb" from the **Rejillas** folder that the TopCal 21 installation creates next to the TopcalIO.dll library. That grid is for transformations between the ED-50 and ETRS-89 systems and is valid for Spain. If the file does not exist or cannot be opened, Topcal21 shows the message "The grid file does not exist or can not be opened" and the wizard stays in step 1.

Once these data are entered, click the **Next** button to go to [Step 2: Calculation mode setup](paso-2-configurar-modo-de-calculo.md).
