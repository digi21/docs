# Example 2: Longitudinal and cross profiles of an alignment
<!-- id: ejemplo2 -->
<!-- origen: 51e4c21d9c25d95e2c3c503c974d88ada3c219e2 -->

[Examples](/mdtopx/ejemplos/)

This example is opened from the help button **?**, option **Examples**. In the examples dialog box, the **Open initial data** button opens the files in the *datos* folder and the **Open expected results** button opens those in the *resultados* folder.

* Category: Civil engineering.
* Level: Intermediate.
* Duration: 10 minutes.

## Objective

Obtain the longitudinal and cross profiles of an alignment over the digital terrain model of a tacheometric survey, with the earthwork volumes of the alignment.

## Initial files

In the *datos* folder:

* *Radia.pts*: the survey points in TopCal format.
* *Linea.DXF*: the alignment, designed in the office, with its design X, Y, Z coordinates.

## Process

1. Open the initial data with the **Open initial data** button and activate the *Radia.pts* window.
2. Triangulate the points: **DTM tools** tab, **TIN** group, **Triangulate** button. The points have no breaklines, so just accept the dialog box. See [Triangulation](../como/como-triangulacion.md).
3. With the triangulation window active, calculate the profiles: **DTM tools** tab, **Civil products** group, **Profiles** button. Choose the *Linea.DXF* file in the *datos* folder as the alignment and turn on the options you want to see: profile bands, **Include alignment** (the design elevation of the alignment; without it there is no earthwork and no report), cross profiles and volumes of the alignment. The alignment runs slightly outside the surveyed ground: if MDTopX warns that not all the profiles fall within the limits of the DTM, answer **Yes**. See [Profiles](../como/como-perfiles.md).

   ![Profiles dialog box](../../images/pantalla1-ejemplo2.jpg)

   ![Cross profiles dialog box](../../images/pantalla2-ejemplo2.jpg)

   ![Profile band settings dialog box](../../images/pantalla3-ejemplo2.jpg)

4. When it finishes, the earthwork (cut and fill) is shown and the documents you asked for are opened: longitudinal profile, cross profiles, the projected alignment, the terrain with the alignment and the volumes. The report and the cross profiles are also written to disk in ASCII format.
5. Compare your results with the expected ones (**Open expected results** button). The *.asc* files can be opened with any text editor from **Open folder**.

## Expected results

* *Perfiles de Linea*: the longitudinal profile, with its profile band.

  ![Longitudinal profile](../../images/pantalla4-ejemplo2.jpg)

* *Transversales de Linea*: the cross profiles.

  ![Cross profiles](../../images/pantalla5-ejemplo2.jpg)

* *Proyección de Linea*: the plan of the alignment projected onto the terrain.

  ![Projected alignment](../../images/pantalla6-ejemplo2.jpg)

* *Traza de Linea* and *Cubicación de Linea*: the terrain with the alignment and the volumes between both.

  ![Terrain with the alignment](../../images/pantalla7-ejemplo2.jpg)

  ![Volumes of the alignment](../../images/pantalla8-ejemplo2.jpg)

* *Informe.asc*: for each cross profile, its chainage and the cut and fill areas and volumes.
* *Transver.asc*: the cross profiles in TopCal format (distance to the axis and elevation).

The *resultados* folder contains *Proyección de Linea.BIN*, *Informe.asc* and *Transver.asc*.
