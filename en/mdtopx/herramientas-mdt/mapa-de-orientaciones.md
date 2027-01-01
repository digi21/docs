# Aspect map
<!-- id: mapa-de-orientaciones -->
<!-- origen: ebffe12ff1d174378a29c5daacbf315a98d7cda7 -->

[Aspect map](/mdtopx/como/como-mapa-de-orientaciones.md)

![Aspect map dialog](../../images/image-68.png)

Complete these fields:

* **Pixel size**: pixel size in meters for the raster aspect map. Larger pixels reduce image quality, but excessively small pixels increase memory and disk requirements.
* **Range name**: color range name. Add, delete or duplicate tables under another name for use in different files.
* **Default values**: adds the color ranges supplied with the program to the list. It does not change your own ranges; if you have modified a supplied one, its values are restored. See [Default ranges](#default-ranges).
* **Azimuth interval table**: relationship between colors and azimuth ranges. Add, delete or edit intervals. Azimuths are in grads.
* **Use shading**: combines the aspect map with black oblique shading of the digital model to show relief more realistically. See [Shading](/mdtopx/desde-linea-de-comando/linea-de-comando-sombreado.md).
* **Ray configuration**: with Use shading enabled, configure shading in this [dialog](sombreado/configurar-rayo.md).
* **Use color gradients**: averages colors for each calculated aspect, producing transitions between color intervals. Results are visually acceptable, but colors no longer identify a point's aspect range because they are mixtures rather than pure colors.
* **Save interval boundaries as vectors**: records selected interval boundaries as closed vector surfaces that can be colored in another program. Use the button to the right to specify the file location. Available formats:
  * DIGI: BIN extension.
  * AutoCad: DXF extension.
  * MicroStation: DGN extension.
* **Boundary file**: optional file defining the area for the aspect map. Formats: DIGI BIN, AutoCad DXF, MicroStation DGN or ASCII coordinates defining the boundary. The boundary can comprise one or more closed lines; ASCII files support only one line.

Requires an active triangulated digital model document.

## Default ranges

| Range | Colors |
| --- | --- |
| 8 directions | Red to the north, yellow to the east, light blue to the south and blue to the west, with one more color between each pair |
| 4 directions | Green to the north, yellow to the east, red to the south and light blue to the west |
| Colour wheel | Twelve consecutive hues, starting with red at the north |
| Twilight | Light to the north, blue to the east, almost black to the south and reddish to the west |
| Greys: dark north, light south | From black at the north to white at the south, like shady and sunny slopes in the northern hemisphere |

To show each class in a single color, clear **Use color gradients**.

## The range is saved with the image

When you save the image, the color range used to generate it is written to its [ORT file](../herramientas-para-imagenes/editar-orientacion-de-imagen.md), with the azimuth and color of each interval. You can then find out later which aspect each color represents.

If you change the image colors afterwards (invert, brightness, histogram, segmentation, classification or any other filter), the range is removed because it no longer matches the image. Undoing the change restores it.
