# Example 1: Contouring from a tacheometric survey
<!-- id: ejemplo1 -->
<!-- origen: f00a7e2d69d22df919f2ef16b3578810152290ca -->

[Examples](/mdtopx/ejemplos/)

This example is opened from the help button **?**, option **Examples**. In the examples dialog box, the **Open initial data** button opens the files in the *datos* folder and the **Open expected results** button opens those in the *resultados* folder.

* Category: Contouring.
* Level: Basic.
* Duration: 5 minutes.

## Objective

Obtain the contour lines of an area from the points of a tacheometric survey, clipped by the boundary of the area.

## Initial files

In the *datos* folder:

* *Radia.pts*: the survey points in TopCal format.
* *limite.DXF*: the boundary of the area to contour. It is a closed line.

## Process

1. Open the initial data with the **Open initial data** button. Two windows open: the points (*Radia.pts*) and the boundary (*limite.DXF*). Activate the *Radia.pts* window.
2. Triangulate the points: **DTM tools** tab, **TIN** group, **Triangulate** button. The points have no breaklines, so just accept the dialog box. A digital terrain model with many triangles is created. See [Triangulation](../como/como-triangulacion.md).

   ![Triangulation dialog box](../../images/pantalla1-ejemplo1.jpg)

3. With the triangulation window active, calculate the contours: **DTM tools** tab, **Civil products** group, **Contours** button. Enter the contour interval and, as the boundary, the *limite.DXF* file in the *datos* folder. See [Contouring](../como/como-curvado.md).

   ![Contouring dialog box](../../images/pantalla4-ejemplo1.jpg)

4. Compare your contours with the expected result (**Open expected results** button). You can save them as BIN, DXF or DGN.

## Expected results

* *Triangulación de Radia*: the digital terrain model, in the native MDTopX format.

  ![Triangulation of Radia](../../images/pantalla3-ejemplo1.jpg)

* *Curvado de Triangulación de Radia*: the contour lines inside the boundary.

  ![Contours of the triangulation of Radia](../../images/pantalla5-ejemplo1.jpg)

The *resultados* folder contains the expected contours: *Curvado de Triangulación de Radia.BIN*.
