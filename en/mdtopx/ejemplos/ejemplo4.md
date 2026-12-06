# Example 4: Hypsometric tint map
<!-- id: ejemplo4 -->
<!-- origen: 7513a160486cd2f5bf3370f20893f0dec51c999d -->

[Examples](/mdtopx/ejemplos/)

This example is opened from the help button **?**, option **Examples**. In the examples dialog box, the **Open initial data** button opens the files in the *datos* folder and the **Open expected results** button opens those in the *resultados* folder.

* Category: Maps and 3D visualization.
* Level: Basic.
* Duration: 10 minutes.

## Objective

Obtain the hypsometric tint map (colours by elevation, with hillshading) of a map, clipped by a boundary.

## Initial files

In the *datos* folder:

* *hoja1.DXF*: the map.
* *limite.DXF*: the boundary of the area to map.

## Process

1. Open the initial data with the **Open initial data** button and activate the *hoja1.DXF* window.
2. Triangulate the map: **DTM tools** tab, **TIN** group, **Triangulate** button. In the dialog box you can choose which lines are breaklines and which ones go into the model. See [Triangulation](../como/como-triangulacion.md).

   ![Triangulation dialog box](../../images/pantalla1-ejemplo4.jpg)

3. With the triangulation active, generate the map: **DTM tools** tab, **Raster products** group, **Hypsometric** button. Set the colour range, the hillshading and, as the boundary, *limite.DXF*. See [Hypsometric tint map](../como/como-mapa-de-tintas-hipsometricas.md).

   ![Hypsometric tints dialog box](../../images/pantalla2-ejemplo4.jpg)

4. An image with the map is opened. You can save it as TIFF, BMP or JPEG; the *.ORT* and *.TFW* files georeference it. Compare it with the expected result (**Open expected results** button).

## Expected results

* *Triangulación de hoja1*: the digital terrain model.

  ![Triangulation of hoja1](../../images/pantalla4-ejemplo4.jpg)

* *Tintas hipsométricas de Triangulación de hoja1*: the image of the map, with its *.ORT* and *.TFW* files.

  ![Hypsometric tint map](../../images/pantalla3-ejemplo4.jpg)

The *resultados* folder contains *Triangulación de hoja1.MDT* and the image *Tintas hipsométricas de Triangulación de hoja1.TIF*, with its *.ORT* and *.TFW* files.
