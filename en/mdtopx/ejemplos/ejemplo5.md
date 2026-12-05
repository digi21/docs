# Example 5: Denser contours from existing contours
<!-- id: ejemplo5 -->
<!-- origen: 77b745ce27c1337e55ec3e109917ff65856cfd0a -->

[Examples](/mdtopx/ejemplos/)

This example is opened from the help button **?**, option **Examples**. In the examples dialog box, the **Open initial data** button opens the file in the *datos* folder. This example has no results to compare with: you obtain them by following the process.

* Category: Contouring.
* Level: Basic.
* Duration: 5 minutes.

## Objective

Obtain the contours of an area with a 5 metre interval from a photogrammetric plot that only has contours every 25 metres.

## Initial file

In the *datos* folder:

* *78.bin*: the photogrammetric plot, in Digi BIN format.

## Process

1. Open the initial data with the **Open initial data** button.
2. Triangulate the plot: **DTM tools** tab, **TIN** group, **Triangulate** button. In the dialog box you can choose which lines are breaklines and which ones go into the model. See [Triangulation](../como/como-triangulacion.md).

   ![Triangulation dialog box](../../images/pantalla1-ejemplo5.jpg)

3. With the triangulation active, calculate the contours: **DTM tools** tab, **Civil products** group, **Contours** button, with a 5 metre interval. See [Contouring](../como/como-curvado.md).

   ![Contouring dialog box](../../images/pantalla3-ejemplo5.jpg)

## Expected results

* *Triangulación de 78*: the digital terrain model.

  ![Triangulation of 78](../../images/pantalla2-ejemplo5.jpg)

* *Curvado de Triangulación de 78*: the contours every 5 metres, which follow the 25 metre contours of the plot. You can save them as BIN, DXF or DGN.

  ![Contours every 5 metres](../../images/pantalla4-ejemplo5.jpg)
