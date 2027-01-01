# Slope map
<!-- id: mapa-de-pendientes -->
<!-- origen: 547ca8ee05179bba12201747857eebc154db5c72 -->

[Slope map](/mdtopx/como/como-mapa-de-pendientes.md)

![Slope map dialog](../../images/image-67.png)

Complete these fields:

* **Pixel size**: pixel size in meters for the raster slope map. Larger pixels reduce image quality, but excessively small pixels increase memory and disk requirements.
* **Range name**: color range name. Add, delete or duplicate tables under another name for use in different files.
* **Default values**: adds the color ranges supplied with the program to the list. It does not change your own ranges; if you have modified a supplied one, its values are restored. See [Default ranges](#default-ranges).
* **Slope interval table**: relationship between colors and slope ranges. Add, delete or edit intervals. Slopes are in degrees.
* **Use shading**: combines the slope map with black oblique shading of the digital model to show relief more realistically. See [Shading](../como/como-sombreado.md).
* **Ray configuration**: with Use shading enabled, configure shading in this [dialog](sombreado/configurar-rayo.md).
* **Use color gradients**: averages colors for each calculated slope, producing transitions between color intervals. Results are visually acceptable, but colors no longer identify a point's slope range because they are mixtures rather than pure colors.
* **Save interval boundaries as vectors**: records selected interval boundaries as closed vector surfaces that can be colored in another program. Use the button to the right to specify the file location. Available formats:
  * DIGI: BIN extension.
  * AutoCad: DXF extension.
  * MicroStation: DGN extension.
* **Boundary file**: optional file defining the area for the slope map. Formats: DIGI BIN, AutoCad DXF, MicroStation DGN or ASCII coordinates defining the boundary. The boundary can comprise one or more closed lines; ASCII files support only one line.

Requires an active triangulated digital model document.

## Default ranges

| Range | Limits in degrees | Use |
| --- | --- | --- |
| Slopes | 2, 5, 10, 15, 30 and 50 | Very different colors |
| Green to red, every 5 degrees | Every 5, up to 45 | General slope |
| FAO classes | 0.11, 0.29, 0.57, 1.15, 2.86, 5.71, 8.53, 16.70 and 30.96 | Flat land and agricultural use. These are the FAO limits: 0.2, 0.5, 1, 2, 5, 10, 15, 30 and 60% |
| Geomorphological classes | 2, 5, 15, 35 and 55 | Geomorphological maps |
| Avalanche terrain | 30, 35, 40, 45 and 50 | Slopes where avalanches can occur; white below 30 |
| Greys, white to black | Every 10 | Black and white printing |

To show each class in a single color, clear **Use color gradients**.

## The range is saved with the image

When you save the image, the color range used to generate it is written to its [ORT file](../herramientas-para-imagenes/editar-orientacion-de-imagen.md), with the slope and color of each interval. You can then find out later which slope each color represents.

If you change the image colors afterwards (invert, brightness, histogram, segmentation, classification or any other filter), the range is removed because it no longer matches the image. Undoing the change restores it.
