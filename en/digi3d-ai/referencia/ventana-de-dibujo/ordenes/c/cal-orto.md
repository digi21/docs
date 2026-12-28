# CAL\_ORTHO
<!-- id: cal-orto -->
<!-- origen: 6f93d69d98e50ddfbd12854e53b55ba689397c8f -->

Compute orthophotographs.

## Parameters

The command has four forms. Type the parameters after the command name and an equals sign, separated by spaces; enclose text that contains spaces in quotation marks.

| Form | Area covered by the orthophoto | Opens the dialog |
| :--- | :--- | :--- |
| `CAL_ORTHO` | The inside of the line you select | Yes |
| `CAL_ORTHO=modelo` | The terrain visible in both images of the model | Yes |
| `CAL_ORTHO=imagen` | The terrain visible in the image chosen in the dialog | Yes |
| `CAL_ORTHO=type file code [transparency]` | The inside of the first line with the specified code | No |

### Without a boundary line: modelo and imagen

The `modelo` and `imagen` forms do not ask for a line. The command computes the area with the loaded digital terrain models and opens the dialog. The orthophoto is the bounding rectangle of:

* with `modelo`, the terrain with elevation data in the digital terrain models that is visible in both images of the model;
* with `imagen`, the terrain with elevation data in the digital terrain models that is visible in the image chosen in the **Image to extract the orthophoto from** field.

To compute the area, the command includes only the terrain connected to the area around the origin of the photogrammetric model. The distortion of a camera can project distant points that are not visible in the photograph inside the image; the command discards those points.

The pixels of the rectangle that correspond to terrain without elevation data in the digital terrain models, or to terrain not visible in the required images, have no data: they are 0, and transparent if the alpha channel is saved.

The command starts searching for terrain at the origin of the photogrammetric model and continues while the terrain is visible in the required images. If the origin is not visible in those images, the command starts the search at the visible point nearest to the origin within a square centered on the origin, whose side is six times the length that the larger dimension of the images covers on the ground.

The `modelo` form needs a model with two images. If the loaded digital terrain models have no elevation data in the area of the photogrammetric model, the command shows an error message and ends. In the `imagen` form, if terrain with elevation data is visible only in the right image, the dialog opens with that image chosen. If you choose an image with no visible terrain with elevation data, the width, height and estimated image size fields show 0. When you click **Start**, the command shows the error message without closing the dialog.

```text
CAL_ORTHO=modelo
CAL_ORTHO=imagen
```

### With a boundary line and computation parameters

| Parameter number | Description | Optional |
| :--- | :--- | :--- |
| 1 | Interpolation type: 0 nearest neighbor, 1 bilinear, 2 bicubic | Yes |
| 2 | Output TIFF (Tag Image File Format) filename | Yes |
| 3 | Code of the line delimiting the orthophoto | Yes |
| 4 | Store transparency: 0 to omit it, 1 to store it. Defaults to 1 | Yes |

Supply the first three parameters together. Without any parameter, the command asks you to select the orthophoto boundary line and opens a dialog with computation options.

```text
CAL_ORTHO
CAL_ORTHO=2 "c:\orthophotos\sheet.tif" BOUNDARY 1
```

## Orthophoto creation dialog

![Orthophoto creation dialog](../../../../../images/cal-orto.png)

**Orthophoto parameters**

* **Image to extract the orthophoto from**: stereo model image to project.
* **Pixel size**: in drawing reference system units, shown to the right.
* **Interpolation type**: nearest neighbor, bilinear, or bicubic.
* **Execution threads**: number of threads computing the orthophoto in parallel.
* **Resulting image size** and **Estimated image size**: the dimensions in pixels and the estimated storage size. Both are calculated from the rectangle covered by the orthophoto and the pixel size.

**GeoTIFF parameters**

* **Path of the GeoTIFF file to create**: click **...** to choose the path.
* **Save alpha (transparency) channel**: add a transparency channel to the TIFF.
* **Tile size**: size of TIFF tiles in pixels.
* **Maximum pyramid level to create** and **Self-contained pyramid levels**: reduced-resolution levels of the orthophoto. With **Self-contained pyramid levels** enabled, the reduced-resolution levels are stored inside the TIFF; disabled, in separate files named after the TIFF followed by `_` and the level (`foto.tif_2`, `foto.tif_4`…). **Self-contained pyramid levels** is available when the maximum level is not 0.

**Additional georeferencing files**

* **Also save a TIFF world file**: generate a `.tfw` file.
* **Also save a KML overlay**: generate a KML file. Selecting **Also save a KML overlay** enables the **Layer name** and **Description** fields.

## Notes

The command requires a loaded stereo model and at least one drawing file supporting projection (such as a digital terrain model) to obtain Z for each pixel.

With the `type file code` parameters, the command finds the first line with the specified code and computes the orthophoto without requesting data. Pixel size is [AD](/digi3d-ai/referencia/ventana-de-dibujo/variables/d/da.md), in drawing reference system units. The left image is the source. A `.tfw` georeferencing file is generated alongside the TIFF. An error message appears if the interpolation type exceeds 2 or no line has the specified code (including when the drawing is empty).

If pixel size is not greater than 0, an error message appears and no orthophoto is computed.

## Command characteristics

| Command type | [Interactive command](/digi3d-ai/referencia/ordenes/ordenes-interactivas.md) without parameters; [Immediate command](/digi3d-ai/referencia/ordenes/ordenes-no-interactivas.md) with parameters |
| :--- | :--- |
| Repeats automatically | No |
| Menu option | Orthophoto/Create orthophoto...<br>Orthophoto/Create orthophoto of the model overlap...<br>Orthophoto/Create orthophoto of a whole image... |
| Toolbar | _This command has no associated toolbar button_ |
| Extension | DigiNG.OrdenesRaster.dll |
| Implementation | Native |
| Related variables | [AD](/digi3d-ai/referencia/ventana-de-dibujo/variables/d/da.md) — active distance |
| Related commands | No related commands |
| Internal name | {47972709-ACC5-4F6E-8B04-DEB6F73554B0} |
