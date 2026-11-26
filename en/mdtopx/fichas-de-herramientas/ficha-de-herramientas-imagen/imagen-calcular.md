# Compute
<!-- id: imagen-calcular -->
<!-- origen: debf0560358e37b028fa204f12024598226eb792 -->

[Image tab](/mdtopx/fichas-de-herramientas/ficha-de-herramientas-imagen/)

This group contains calculation tools that use images to generate new documents:

* [**Join images**](../../herramientas-para-imagenes/unir-imagenes.md): joins several images into one using their georeferencing values.
* [**Seam Lines**](../../modulo-ortofoto/lineas-de-union.md): calculates seam lines between adjacent orthophotos. Requires the [Orthophoto module](../../modulo-ortofoto/).
* **Edit seam lines**:
* [**Image Mosaic**](../../modulo-ortofoto/mosaico-ortos.md): calculates the sheets covered by different adjacent orthophotos. Requires the [Orthophoto module](../../modulo-ortofoto/).
* [**Limit**](../../herramientas-para-imagenes/generar-limites-de-imagen.md): calculates the vector boundary of pixels with values other than white.
* [**Mipmap**](../../herramientas-para-imagenes/piramidales.md): calculates lower-resolution images derived from the current one.
* [**Differences**](../../herramientas-para-imagenes/diferencias.md): calculates differences between two images covering the same geographical area.
* [**NDVI**](../../herramientas-para-imagenes/ndvi.md): calculates NDVI from false-color images containing infrared values.
* [**Raster to Vector**](../../herramientas-para-imagenes/vectorizar.md): calculates vector boundaries enclosing pixels of a particular color.
* [**Segmentation**](../../herramientas-para-imagenes/segmentar-imagen.md): Tool that divides the image into regions of similar colour and obtains their georeferenced polygons, with the colour statistics of each region.
* [**Classify regions**](../../herramientas-para-imagenes/clasificar-regiones.md): Tool that gives a class to each region of the image (road, sidewalk, building, vegetation...) with its colour, the infrared and the height, and obtains the polygons of each class with its code.
* [**Pick classes**](../../herramientas-para-imagenes/clasificar-regiones.md#pick-classes): On the class image created by Classify regions, gives by hand the class of the regions that are picked, recalculates the rest and obtains the polygons again.
* [**Classes to cloud**](../../herramientas-para-imagenes/clasificar-regiones.md#classes-to-cloud): From the class image created by Classify regions, gives the points of an open point cloud the class of the region where they are seen; for example, splits the ground into road, sidewalk and other asphalt.
