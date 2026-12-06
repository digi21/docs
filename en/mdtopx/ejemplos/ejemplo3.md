# Example 3: Earthwork between two maps
<!-- id: ejemplo3 -->
<!-- origen: 901e6afff71174f075f0837a38424d5c618fbc2a -->

[Examples](/mdtopx/ejemplos/)

This example is opened from the help button **?**, option **Examples**. In the examples dialog box, the **Open initial data** button opens the files in the *datos* folder and the **Open expected results** button opens those in the *resultados* folder.

* Category: Civil engineering.
* Level: Intermediate.
* Duration: 15 minutes.

## Objective

Calculate the volume of earth moved in an area by comparing its maps from two dates, with the profiles of the volumes along some lines.

## Initial files

In the *datos* folder:

* *Terreno1.DXF*: the map from the earlier date.
* *Terreno2.DXF*: the map from the later date.
* *Limite.dxf*: the boundary of the area to calculate.
* *Perfiles.dxf*: the lines along which the profiles of the volumes are wanted.

## Process

1. Open the initial data with the **Open initial data** button and activate the *Terreno2.DXF* window.
2. Triangulate the later map: **DTM tools** tab, **TIN** group, **Triangulate** button. In the dialog box you can choose which lines are breaklines and which ones go into the model. See [Triangulation](../como/como-triangulacion.md).

   ![Triangulation dialog box](../../images/pantalla1-ejemplo3.jpg)

3. Save the triangulation in the *datos* folder with the name the program suggests (*Triangulación de Terreno2*).

   ![Triangulation of Terreno2](../../images/pantalla3-ejemplo3.jpg)

4. Activate the *Terreno1.DXF* window and triangulate it like the previous one. See [Triangulation](../como/como-triangulacion.md).

   ![Triangulation of Terreno1](../../images/pantalla2-ejemplo3.jpg)

5. With the *Terreno1* triangulation active, calculate the volumes: **DTM tools** tab, **Civil products** group, **Volumes** button. Enter the *Triangulación de Terreno2* saved in step 3 as the second model and *Limite.dxf* as the boundary. In the settings of the volume profiles, choose *Perfiles.dxf*. See [Volume calculation](../como/como-cubicacion.md).

   ![Volumes dialog box](../../images/pantalla5-ejemplo3.jpg)

   ![Volume profiles dialog box](../../images/pantalla4-ejemplo3.jpg)

6. The volumes, the profiles and their plan are opened, and the report is written. Compare them with the expected results (**Open expected results** button; the *.asc* files, from **Open folder**).

## Expected results

* *Cubicación de Triangulación de Terreno1 y Triangulación de Terreno2*: the cut and fill prisms.

  ![Volumes](../../images/pantalla7-ejemplo3.jpg)

* *Perfiles de Perfiles* and its plan: the profiles of the volumes.

  ![Profiles of the volumes](../../images/pantalla6-ejemplo3.jpg)

  ![Plan of the profiles](../../images/pantalla8-ejemplo3.jpg)

* *Informe.asc*: the volume report. The one included gives about 8,315 m³ of fill and 21,018 m³ of cut; yours may vary depending on the breaklines and the options you choose.
* *Cubicacion Perfiles.asc*: the cut and fill areas of each profile.

The *resultados* folder contains *Triangulación de Terreno1.MDT*, *Triangulación de Terreno2.MDT*, *Informe.asc*, *Cubicacion Perfiles.asc* and *Planta de perfiles de Cubicación.KML*.
