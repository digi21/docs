# Display properties
<!-- id: propiedades-de-visualizacion -->
<!-- origen: 6c87347fe76c5f110beb32230e63a132cd62b493 -->

![Display properties pane](../../../images/panel-propiedades-de-visualizacion.png)

This pane changes how images and vectors are drawn in the active photogrammetric window.

If the pane contents do not fit its height, the pane shows a vertical scroll bar. While the scroll bar is visible, the mouse wheel over closed drop-down lists, sliders and numeric boxes scrolls the pane and does not change the values of those controls.

## Fields

* **Swap eyes**: shows the left image to the right eye and the right image to the left eye.
* **Show images**: when disabled, only vectors are drawn and radiometric controls are disabled.
* **Images to which changes are to be applied**: images affected by brightness, contrast, gamma, negative, grayscale, bilinear interpolation, color scaling and the controls of the [Bands](#bands) section: **Both images**, **Left image** or **Right image**.
* **Brightness**: −100 to 100. Default: 0.
* **Contrast**: −100 to 100. Default: 0.
* **Gamma**: 0 to 300, in hundredths (100 means gamma 1.0). Default: 100.
* **Default**: resets brightness to 0, contrast to 0 and gamma to 100, enables bilinear interpolation and returns to the **Natural color** band combination. It does not change the [band order](#band-order).
* **Negative**: inverts image colors.
* **Grayscale**: draws grayscale images.
* **Bilinear interpolation**: smooths pixels when zooming in. When disabled, each pixel is drawn as a uniformly colored square.
* **Color scale**: significant bit count for images with 16 bits per band. Digi3D.AI multiplies each pixel value to fill the 16-bit range. For example, **11-bit image** multiplies each value by 32. **No color scale** leaves values unchanged. With **Automatic**, the default value, Digi3D.AI computes the contrast of each image when the model is loaded. It leaves 8-bit-per-band images unchanged. For 16-bit-per-band images, such as satellite or ICEYE images, it reads a central window of up to 1024 × 1024 pixels of the smallest pyramid level, computes the 1st and 99.5th percentiles of each band and draws each band between those two limits: values equal to or below the 1st percentile are drawn black, and values equal to or above the 99.5th percentile are drawn at maximum intensity. Brightness does not recover the detail of those values. The calculation does not count pixels with all bands at 0, all bands at 65535 or the transparency band at 0. If any pyramid level of the image does not have 16 bits per band or does not have all the bands, Digi3D.AI multiplies all bands by the same factor: it computes the bit count of the 99.5th percentile of the nonzero pixel values, limits that count to the range from 9 to 16 bits inclusive, and derives the factor from that count.
* **Background color**: color of photogrammetric window areas not covered by images.
* **Show vectors**: draws drawing file entities over images.
* **Show measured points**: draws points measured in orientations.
* **Show only common measured points**: draws only points measured in both model images. Enabled with **Show measured points**.
* **Measured points color**: color of the circles that the photogrammetric window draws at the measured points. The selected color is applied to all photogrammetric windows without reloading the model and keeps the transparency set in **Configuration**.
  * **Control points**: color of the ground control points and, with the satellite sensor, also of the tie points. While an orientation pane is open, it is also the color of the crosses of the measured points that are not selected. The **Control points** selector changes the same color as the [Control points](../cuadros-de-dialogo/configuracion/puntos-medidos/puntos-de-apoyo.md) option in **Configuration**.
  * **Aerial triangulation**: color of the aerial triangulation points of the conical camera sensor. The **Aerial triangulation** selector changes the same color as the [Aerial triangulation points](../cuadros-de-dialogo/configuracion/puntos-medidos/puntos-de-aerotriangulacion.md) option in **Configuration**.
* **Show calculated points**: draws the marks of the calculated points while an orientation pane is open, such as [RPC Block Adjustment](../ventana-fotogrametrica/sensores/rpc/ajuste-en-bloque-de-rpcs.md), [ABSOLUTE\_ORI](../ventana-fotogrametrica/ordenes/o/ori-absoluta.md) or [CLOUD\_ORI](https://www.digi21.net/Ayuda/p/ori-nube). Clear the check box if the marks cover the area of the image where you have to place the floating mark. Digi3D.AI keeps the **Show calculated points** check boxes of the **Display properties** pane and of the orientation panes checked or cleared together.

Digi3D.AI saves brightness, contrast, gamma, negative, color scale and bilinear interpolation in the user registry and applies them to the next photogrammetric window opened. Digi3D.AI also saves the state of **Show calculated points** and the two measured point colors in the user registry.

## Bands

This section selects which image bands are drawn in the red, green and blue channels of the photogrammetric window. The [BAND\_COMBINATION](../ventana-fotogrametrica/ordenes/c/combinacion-de-bandas.md) command also changes the combination.

The section supports TIFF, ECW (Enhanced Compression Wavelet), JPEG 2000 and NITF (National Imagery Transmission Format) images with two or more bands other than transparency bands. The **Combination**, **Red**, **Green** and **Blue** controls are disabled in these cases:

* **Show images** is disabled.
* One of the images selected in **Images to which changes are to be applied** has a single band other than transparency or is in another format, such as MrSID, JPEG, WMS (Web Map Service) or WMTS (Web Map Tile Service).
* The sensor draws its own data: [PointCloud](../ventana-fotogrametrica/sensores/point-cloud.md), [3D models](../ventana-fotogrametrica/sensores/modelos-3d.md) or [Stereoscopic Orthophoto](../ventana-fotogrametrica/sensores/ortofoto-estereoscopica.md).
* The pyramid level files of a NITF (`image.ntf.2`, `image.ntf.4`, etc.) have a different number of bands from the image. In that case, Digi3D.AI reads at most three bands. To choose among all bands, delete those files.

### Combinations

| Combination | Red channel | Green channel | Blue channel |
| :--- | :--- | :--- | :--- |
| **Natural color** | Red band | Green band | Blue band |
| **Infrared false color** | Infrared 1 | Red | Green |
| **Water and coast** | Green | Blue | Coastal |
| **Single band in gray** | The selected band | The selected band | The selected band |
| **Custom** | The band selected in **Red** | The band selected in **Green** | The band selected in **Blue** |

* **Natural color** is the default combination. A two-band image is drawn in gray with the first band. If Digi3D.AI does not identify the red, green and blue bands, it draws the first three bands; in a NITF without JPEG 2000 compression, bands 3, 2 and 1.
* **Infrared false color** uses the **Infrared 2** band if the image has no **Infrared 1** band.
* **Single band in gray** uses the **Red** list, whose label changes to **Band**.
* **Custom** enables the **Red**, **Green** and **Blue** lists. Each item shows the number and function of the band, for example **5 · Red**, or **Band 3** if the band has no identified function. The transparency band does not appear in the lists.

The **Combination** list only offers the combinations supported by all selected images. **Custom** needs three bands other than transparency bands.

When you select **Single band in gray** or **Custom**, the pane recovers the last bands that you selected in the lists for that combination in the same photogrammetric window. If you have not selected bands for the combination you select, or if any of the remembered bands cannot be drawn in all selected images, the pane selects the bands currently drawn in the selected image or, with **Both images**, in the left image. With **Both images**, if the bands currently drawn in the left image cannot be drawn in both images, the pane selects other bands of the left image: with **Single band in gray**, the first one that can be drawn in both and that changes the bands drawn in at least one of them; with **Custom**, the natural color bands.

The combination stores the function of each selected band. With **Both images**, Digi3D.AI looks in the right image for a band with the same function as the band selected in the left image, even if it occupies a different position. If the right image does not have that function and its band in the same position is unidentified, it draws that band; otherwise, it draws the right image in natural color. A band without an identified function is selected by its number. If an image lacks a band of **Infrared false color** or **Water and coast**, that image is drawn in natural color. With **Both images**, the band lists show the bands of the left image. If the two images have different combinations and one of them is not drawn in natural color, the **Combination** list shows no selected item.

The combination belongs to the photogrammetric window: it is kept when you switch models in that window and is not saved when you close it.

The selected combination only changes what is drawn. Image matching, [automatic Z](../ventana-fotogrametrica/ordenes/z/z-automatica.md), the digital surface model (DSM) of [CREATE\_DSM](../ventana-de-dibujo/ordenes/c/crea-mds.md) and the orthophoto of [CAL\_ORTHO](../ventana-de-dibujo/ordenes/c/cal-orto.md) use the natural color bands. The orthophoto keeps all the bands of the image.

With the anaglyph stereo layout, the pane shows the warning **With the anaglyph, each eye receives different bands. Turn on Grayscale to see the relief.** when one of the selected images is drawn with **Infrared false color**, **Water and coast** or **Custom** and **Grayscale** is disabled.

### Band order

The **Band order** list corrects the function that Digi3D.AI assigns to each band of an image. Use it if Digi3D.AI assigns incorrect functions to the bands of an image, for example if red and blue appear swapped.

The **Automatic** item uses the functions given by the image metadata or, if the metadata does not give them, the functions that Digi3D.AI assumes. The list shows which of the two cases applies, for example **Automatic (BGRN, assumed)** or **Automatic (RGBN, from metadata)**. The letters give the function of each band in file order: R (red), G (green), B (blue), N (near infrared) and A (transparency). In a four-band image without metadata, Digi3D.AI assumes BGRN (blue, green, red, infrared) for NITF files and with RPC (Rational Polynomial Coefficients) satellite sensors, and RGBN (red, green, blue, infrared) in the other cases and for TIFF files declared as RGB.

The options depend on the number of bands of the image:

| Bands | Options besides **Automatic** |
| :--- | :--- |
| 2 | **Gray and transparency**, **Two bands** |
| 4 | **RGBN**, **BGRN**, **RGB and transparency**, **Unidentified** |
| 8 | **WorldView**, **Unidentified** |
| Any other number, from 3 | **Unidentified** |

To correct the band order of an image:

1. Select **Left image** or **Right image** in **Images to which changes are to be applied**.
2. Select the order in the **Band order** list.

The list is enabled when a single image is selected and **Show images** is enabled.

Digi3D.AI saves the order in the user registry for that image and applies it every time it opens the image. The file path identifies the image; for a remote image, the address without the access parameters does. If you move or rename the file, the correction is not applied. Digi3D.AI does not modify the image. To remove the correction, select **Automatic**.

Digi3D.AI applies the corrected order in each open photogrammetric window that displays that image. It is used by natural color and the other combinations, image matching, automatic Z, [CREATE\_DSM](../ventana-de-dibujo/ordenes/c/crea-mds.md) and [CAL\_ORTHO](../ventana-de-dibujo/ordenes/c/cal-orto.md).

## DEM

This section draws digital elevation model (DEM) points over images. With a protection key, the DEM section appears only if the user registry contains an alias for one of these DEM commands: save DEM, project DEM, project line onto DEM, move Z onto DEM, undo DEM changes, detect DEM errors or review DEM. With software licenses, the DEM section appears only if the computer has the DEM editor license. Controls are disabled unless the drawing window has a TIFF DEM loaded.

* **Show DEM points**: draws DEM points in the photogrammetric window.
* **Distance between points**: spacing of drawn points. The drop-down offers 1 to 40 times the DEM cell size. Loading a DEM selects 40 times the cell size.
* **Scale distance based on zoom**: multiplies point spacing by the reduction factor of the rendered image. Zooming out draws points farther apart.
* **DEM color**: point color.
* **Points size**: point size, from 1 to 10.
* **Show triangles**: draws the DEM with triangles.
* **Show DEM errors**: draws a square on DEM nodes whose elevation differs by more than the tolerance from the height of the surface calculated by image matching. The side of the square is 3 pixels longer than that of the DEM points. Errors are drawn even if **Show DEM points** is cleared. Where many errors are close together, Digi3D.AI draws only the one with the largest difference in each group of nodes; when you zoom in, each group contains fewer nodes and more errors are drawn.
* **Error color**: color of the squares that mark errors.
* **Tolerance (m)**: maximum permitted difference, in meters, between the elevation of a DEM node and the height of the surface calculated by image matching. The node is marked as an error if the difference exceeds the tolerance. The new value is applied when you press Enter or leave the text box, without recalculating the surface.
* **Show review grid**: draws, in the photogrammetric window and in the drawing window, the grid used to mark the areas of the DEM that have already been reviewed. Marked cells are filled with the grid color at 30% opacity. In the photogrammetric window, the grid is drawn only with the conic and satellite sensors.
* **Review grid color**: color of the cell sides and of the fill of the marked cells.

**Show DEM errors**, **Error color** and **Tolerance (m)** are disabled until errors are detected in the DEM loaded in the active drawing window. After loading another DEM, you must detect the errors of the new DEM.

**Show review grid** and **Review grid color** are disabled if the DEM loaded in the active drawing window has no review grid. Digi3D.AI saves the grid in the DEM folder, in a file named after the DEM followed by `.revision.json`, and loads it when the DEM is opened. If Digi3D.AI cannot write to the DEM folder, it saves the grid in `%LOCALAPPDATA%\Digi21\Digi3D.NET\RevisionDelMdt`.

Digi3D.AI saves the following in the user registry: the color and size of the points, the error color, the tolerance, the grid color and whether **Scale distance based on zoom**, **Show triangles**, **Show DEM errors** and **Show review grid** are selected.

## Showing the pane

Select **Photogrammetric window/Display properties...**.

## Example

See [Changing image radiometry in the photogrammetric window](../../primeros-pasos/comenzando-a-utilizar-digi3d.ai/comenzando-con-la-ventana-fotogrametrica/cambiando-radiometria-ventana-foto.md).
