# CREATE\_DSM
<!-- id: crea-mds -->
<!-- origen: eea898faed8751f7e7fdb44156d484310117b7f2 -->

Calculate by dense image matching the digital surface model (DSM) of the loaded stereo pair, in the area shared by the two images, in a rectangle or inside the area bounded by a selected closed line, save it in a GeoTIFF, and load it as a reference file. CREATE\_DSM replaces the [MDTPC](/digi3d-ai/referencia/ventana-de-dibujo/ordenes/m/mdtpc.md) command, which no longer exists. If the point cloud is enabled, the command also writes next to the GeoTIFF a LAS point cloud with one point for each cell with a height and the color of the left image.

Dense image matching compares the two images of the pair to obtain the height of each cell of a regular grid. The result is a raster (an image made of cells) of heights in meters, with square cells whose side is the specified cell size.

## Parameters

The command has five forms. Digi3D.AI chooses the form from the parameters you write. Write the parameters after the command name and an equals sign, separated by spaces; put text that contains spaces in quotation marks. Decimal numbers use a period as the decimal separator.

### Form 1: no parameters

```text
CREATE_DSM
```

Opens the **Create DSM by image matching** dialog box with the proposed values, and calculates with the values you accept. When you accept the dialog box, the command parameters are replaced with the chosen values, in form 3 or, if the point cloud is enabled, in form 5. If the **Calculate heights automatically** check box is selected, the command calculates the heights before it calculates the DSM (see [Automatic height calculation](#automatic-height-calculation)) and writes the heights it has calculated in the parameters.

### Form 2: without heights

| Parameter number with `modelo` | Parameter number with `rectangulo` | Name | Description | Optional |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 1 | `zone` | `modelo` for the area shared by the two images, or `rectangulo` for a rectangle | No |
| Not written | 2 | `min_easting` | Minimum easting of the rectangle, in meters of the terrain coordinate reference system (CRS) | No |
| Not written | 3 | `min_northing` | Minimum northing of the rectangle, in meters of the terrain CRS | No |
| Not written | 4 | `max_easting` | Maximum easting of the rectangle, in meters of the terrain CRS | No |
| Not written | 5 | `max_northing` | Maximum northing of the rectangle, in meters of the terrain CRS | No |
| 2 | 6 | `cell_size` | Cell size, in meters | No |
| 3 | 7 | `file` | Path of the GeoTIFF file to create | No |

Without the heights, the command calculates the minimum and maximum terrain heights of the area with the terrain points that it finds in the two images (see [Automatic height calculation](#automatic-height-calculation)). If it finds fewer than 100 points, the command displays an error and ends without calculating the DSM: use form 3 and write `min_height`, `max_height`, and `thread_count`. Without the number of threads, the command uses the number of threads of the computer minus 1, and at least 1.

```text
CREATE_DSM=modelo 10 "c:\mds\par.tif"
CREATE_DSM=rectangulo 450000 4500000 451000 4501000 5 "c:\mds\zona.tif"
```

### Form 3: with heights and threads

The same parameters as form 2, followed by three more:

| Parameter number with `modelo` | Parameter number with `rectangulo` | Name | Description | Optional |
| :--- | :--- | :--- | :--- | :--- |
| 4 | 8 | `min_height` | Minimum terrain height of the area, in meters | No |
| 5 | 9 | `max_height` | Maximum terrain height of the area, in meters | No |
| 6 | 10 | `thread_count` | Number of threads that calculate the DSM in parallel | No |

```text
CREATE_DSM=modelo 10 "c:\mds\par.tif" 600 900 7
CREATE_DSM=rectangulo 450000 4500000 451000 4501000 5 "c:\mds\zona.tif" 600 900 7
```

### Form 4: area bounded by a closed line

| Parameter number | Name | Description | Optional |
| :--- | :--- | :--- | :--- |
| 1 | `zone` | `poligono` | No |

```text
CREATE_DSM=poligono
```

The command asks you to select the closed line that bounds the area and then opens the **Create DSM by image matching** dialog box.

### Form 5: with heights, threads, and point cloud

The same parameters as form 3, followed by one more:

| Parameter number with `modelo` | Parameter number with `rectangulo` | Name | Description | Optional |
| :--- | :--- | :--- | :--- | :--- |
| 7 | 11 | `colored_point_cloud` | `1` to write next to the GeoTIFF the LAS point cloud with the color of the left image (see [LAS point cloud file](#las-point-cloud-file)), or `0` not to write it | No |

```text
CREATE_DSM=modelo 10 "c:\mds\par.tif" 600 900 7 1
CREATE_DSM=rectangulo 450000 4500000 451000 4501000 0.5 "c:\mds\zona.tif" 600 900 7 1
```

Forms 2 and 3 do not write the point cloud and do not change the value of the **Create a LAS file with the color of the left image** check box that the program saves for the next run of CREATE_DSM.

### Valid values

* The cell size is greater than 0.
* With `rectangulo`, the minimum easting is less than the maximum easting and the minimum northing is less than the maximum northing.
* The minimum height is less than the maximum height.
* The number of threads is between 1 and the number of threads of the computer, inclusive.
* The `colored_point_cloud` parameter is `0` or `1`.

## Requirements

The command ends with an error message if any of these requirements is not met:

* The license includes the photogrammetry module.
* A stereo pair is loaded in the photogrammetric window, with a sensor that supports the calculation: perspective camera or stereo satellite with rational polynomial coefficients (RPC).
* The pair is oriented:
  * For a perspective camera, the model has both cameras, both images, and the relative and absolute orientations. The relative orientation is calculated. The absolute orientation is calculated, unless the relative orientation comes from an aerial triangulation (Inpho, Espa, Summit, ContextCapture, or PhotoScan). If a camera is analog, its interior orientation is calculated.
  * For a stereo satellite, both RPCs and the absolute orientation are loaded.
* The model is not being modified: with a perspective camera, no orientation is in progress and the **Modify model parameters** pane is closed; with a stereo satellite, the **RPC Block Adjustment** pane is closed.
* The terrain CRS of the model is a projected CRS whose linear unit is 1 meter and that has an EPSG code (the code of the EPSG authority registry of coordinate reference systems) between 1 and 65535, inclusive. It is the CRS of the absolute orientation; if that orientation has no CRS or its horizontal CRS is local, it is the horizontal CRS of the drawing.

The [errors](#errors) table lists the messages the command displays and what to do in each case.

## Create DSM by image matching dialog box

Form 1 and form 4 display this dialog box.

* **Area**: **Area shared by the two images** or **Rectangle**. With form 4 it contains only **Selected closed line** and is disabled.
* **Minimum easting**, **Minimum northing**, **Maximum easting**, and **Maximum northing**: limits of the rectangle, in meters of the terrain CRS. They are enabled only if **Area** is **Rectangle**.
* **Cell size (m)**: side of each DSM cell, in meters, entered with a decimal point. If the name in **GeoTIFF file** ends in `_mds_<number>m`, with or without an extension, the dialog box replaces that number with the cell size you enter when you change the cell size: with a cell size of 0.2, `par01_mds_0.5m.tif` becomes `par01_mds_0.2m.tif`. If the file name, without its extension, does not end in `_mds_<number>m`, the dialog box does not change it.
* **Calculate**: writes the calculated cell size in **Cell size (m)**, even if a value is saved for the loaded model; it does not change the other boxes. It is disabled if the ground size of a pixel cannot be calculated.
* Text below **Cell size (m)**: "Ground size of a left image pixel: *size* m. Calculated cell size: *side* m." *size* is the square root of the area that the central pixel of the left image covers on the terrain, at the mean height of the saved height range or of the range proposed by the sensor (at a height of 0 m if neither range is available), with three significant digits. *side* is the result of multiplying the pixel size by four and rounding it to the nearest value, on a logarithmic scale, of the series 1, 2, 2.5, 5, and 10 multiplied by a power of 10. If the ground size of a pixel cannot be calculated, the text is "The ground size of a left image pixel cannot be calculated."
* **Calculate heights automatically**: if the check box is selected, the **Minimum height (m)** and **Maximum height (m)** boxes are disabled, the text below them is "Calculated when the command runs", the **OK** button does not check the heights, and the command calculates the height range when you accept the dialog box (see [Automatic height calculation](#automatic-height-calculation)). If the check box is cleared, the command uses the heights you enter.
* **Minimum height (m)** and **Maximum height (m)**: terrain height range of the area, in meters. The matching searches for heights within this range: the calculation divides the grid into tiles (parts that are calculated separately), can narrow and extend the range of each tile, but the height range of each tile remains within the range you specify. Below these boxes, a text indicates where the proposed values come from.
* **Number of threads**: number of threads that calculate the DSM in parallel.
* **GeoTIFF file**: path of the file to create. The **...** button opens a dialog box to choose the path of a TIFF file. If the file already exists, the **OK** button asks "The file *path* already exists. Do you want to replace it?": with **Yes**, the command replaces the GeoTIFF when the calculation completes successfully; with **No**, the CREATE_DSM dialog box stays open.
* **Create a LAS file with the color of the left image** (check box in the **Point cloud** row): if the check box is selected, the command also writes the LAS point cloud (see [LAS point cloud file](#las-point-cloud-file)). If the LAS file already exists, the **OK** button asks "The file *LAS path* already exists. Do you want to replace it?"; if the GeoTIFF also exists, it asks about the GeoTIFF first. With **Yes**, the command replaces the LAS file when the calculation completes successfully; with **No**, the CREATE_DSM dialog box stays open.
* **LAS file**: read-only box with the path of the LAS file that is created: the path in **GeoTIFF file** without leading and trailing spaces, with its extension replaced by `.las`, or with `.las` appended if it has no extension. If the path in **GeoTIFF file** already ends in `.las`, another `.las` is appended. The box is updated when **GeoTIFF file** changes, is empty if **GeoTIFF file** is empty and, together with its label, is disabled while the **Create a LAS file with the color of the left image** check box is cleared.
* **OK**: checks the values and starts the calculation. **Cancel**: closes the dialog box without calculating.

### Proposed values

* **Area**: the area of the last run of the command with an area other than the closed line; if there is none, **Area shared by the two images**.
* **Rectangle**: the rectangle saved for the loaded model, if it is valid; otherwise, the bounding rectangle of the area shared by the two images, calculated over the saved height range or the range proposed by the sensor, between its minimum height and its maximum height (at a height of 0 m if neither range is available). With form 4, the bounding rectangle of the selected line.
* **Cell size**: the last one saved for the loaded model. If there is none, the calculated cell size that the text below the box shows (four times the square root of the area that the central pixel of the left image covers on the terrain, rounded to the nearest value, on a logarithmic scale, of the series 1, 2, 2.5, 5, and 10 multiplied by a power of 10). If the cell size cannot be calculated, the proposed value is 1 m.
* **Calculate heights automatically**: the last value saved; if there is none, selected.
* **Heights** (visible when you clear the **Calculate heights automatically** check box), in order of priority: the last ones saved for the loaded model; the height range of the DTMs loaded as reference files in the rectangle of the proposed area, extended by 50 m below and above; the range proposed by the sensor. If there is none, the boxes are empty and the text asks you to enter the heights.
* **GeoTIFF file**: the last file path saved for the loaded model. If there is none, the path made of the working directory of the model, the model name, `_mds_`, the proposed cell size, and `m.tif`; for example, `par01_mds_10m.tif` for the model `par01` and a cell size of 10 m. If the file name in the saved path, without its extension, ends in `_mds_<number>m`, the number is replaced with the proposed cell size.
* **Number of threads**: the last one saved, if it is between 1 and the number of threads of the computer; otherwise, the number of threads of the computer minus 1, and at least 1.
* **Create a LAS file with the color of the left image**: the last value saved; if there is none, cleared.

The range proposed by the sensor is as follows:

* With a perspective camera, the range of the Z coordinates of the points of the absolute orientation that use the Z coordinate, extended by 50 m below and above. Without such points, the sensor proposes no range.
* With a stereo satellite, the height range shared by the two RPCs, converted to terrain Z coordinate with the absolute orientation.

After validating the parameters and calculating the heights, if required, and before calculating the area and the grid, the command saves for the next run of CREATE_DSM the area (if it is not the closed line), the number of threads, whether the point cloud is written and, for the loaded model, the cell size, the heights, the GeoTIFF file path, and, with the **Rectangle** area, the rectangle. The command saves the heights you entered or the heights that the command calculated. The command saves these values with the five forms, except for two: the value that determines whether the point cloud is written and the value of the **Calculate heights automatically** check box. With forms 1 and 4 it saves the value of the **Create a LAS file with the color of the left image** check box and the value of the **Calculate heights automatically** check box. With form 5 it saves the value of the `colored_point_cloud` parameter. With forms 2 and 3, which do not have the point cloud value, it keeps the saved value; with forms 2, 3, and 5, which do not have the value of the **Calculate heights automatically** check box, it keeps the saved value. Forms 2, 3, and 5 do not use the saved values: they use the parameters you write.

## Automatic height calculation

The command calculates the height range of the area, before determining the area and the grid of the DSM, in these cases:

* With forms 1 and 4, if the **Calculate heights automatically** check box is selected when you accept the dialog box.
* With form 2, which has no `min_height` or `max_height`.

Forms 3 and 5, and forms 1 and 4 with the check box cleared, use the heights you enter and do not run this calculation.

The calculation has three stages and runs in a progress dialog box that you can cancel:

1. **Search range.** This is the height range in which the command searches for terrain points:
   * With a perspective camera, it goes from −500 m to the greatest height at which the common area of the footprints of the two images on the terrain is at least 20 % of the area of the smaller of the two footprints. The command explores the heights from 9000 m downward in steps of 100 m and refines the result in steps of 10 m. If no height greater than −500 m meets that condition, the command finds no points.
   * With a stereo satellite, it is the height range shared by the two RPCs, converted to terrain Z coordinate with the absolute orientation (see [Proposed values](#proposed-values)).
2. **Terrain points.** The command searches for matching points (points that it identifies in both images), with search cells whose sides measure 64 m, in the bounding rectangle of the DSM area within the area shared by the two images at the heights of the search range. With **Rectangle**, the area is the rectangle you entered; with the closed line, the inside of the line. The command splits the search into north-to-south bands, which the threads process in parallel without exceeding the chosen number of threads.
3. **Height range.** With at least 100 points, the range goes from the 0.5th percentile of the heights of the points minus 20 m to the 99.5th percentile plus 30 m. The percentiles are interpolated linearly between the sorted heights. With fewer than 100 points, the command obtains no range.

The calculated range replaces the heights in the rest of the command: the command calculates the footprints, the area, and the DSM with it, saves it for the next run as if you had entered it, and writes it in the command parameters when you use form 1 (which replaces them with those of form 3 or 5).

The calculation takes a few seconds: with a large-format aerial pair and 8 threads, about 3 s to read the overview levels of the images and about 7 s to search for the terrain points. If the height calculation has read the overview levels, the DSM calculation does not read them again. If you cancel the height calculation, the command displays "The DSM calculation has been canceled." and ends without calculating the DSM.

If the search finds fewer than 100 points:

* With forms 1 and 4, the command displays the message "Fewer than 100 terrain points were found, and at least 100 are needed to calculate the height range. Enter the minimum and maximum heights." and opens the dialog box again with the **Calculate heights automatically** check box cleared and the other values you chose.
* With form 2, the command displays the message "Fewer than 100 terrain points were found, and at least 100 are needed to calculate the height range. Add min_height, max_height and thread_count to the parameters." and ends.

## Calculation

1. If the command does not have the heights, it calculates them (see [Automatic height calculation](#automatic-height-calculation)).
2. The command determines the area. The area shared by the two images is the convex hull of the union of two intersections of the footprints of the two images on the terrain: the intersection at the minimum height of the height range and the intersection at the maximum height. If the footprints overlap at only one of the two heights, the shared area is the intersection at that height. With **Area shared by the two images**, the area is the shared area. With **Rectangle**, the area is the intersection of the rectangle you entered with the shared area. With the closed line, the area is the inside of the line.
3. The command creates a grid that covers the bounding rectangle of the area (with **Rectangle**, the rectangle you entered) and is aligned with multiples of the cell size: the west edge is the largest multiple of the cell size less than or equal to the minimum easting, and the north edge is the smallest multiple greater than or equal to the maximum northing. The width is the smallest whole number of cells that reaches the maximum easting, and the height is the smallest whole number of cells that reaches the minimum northing.
4. A progress dialog box shows the stages of the calculation.
5. When the calculation completes successfully, the command attempts to load the GeoTIFF file as a reference file and displays the calculation report. The command does not load the point cloud.

When the GeoTIFF file is loaded, with forms 1 and 4 the program can display the import parameters dialog box of the format if the importer requests it. This dialog box does not appear in unattended mode or if default parameters are already saved for the format. If you cancel the dialog box, the file is not loaded and the command displays the report anyway. With forms 2, 3, and 5, no import parameters dialog box appears. If the program already has a file with the same path and the same importer loaded as a reference file, it displays an error notice and does not load it again.

While the command has the parameters dialog box or the progress dialog box open, Digi3D.AI does not run other commands, does not change the model, does not run tools of the AI agents, and postpones closing the program until the command ends.

The pixel origin of the images is taken from the [Pixel origin](/digi3d-ai/referencia/cuadros-de-dialogo/configuracion/ventana-fotogrametrica/origen-del-pixel.md) option.

### Calculating the DSM dialog box

The command displays one progress dialog box during the height calculation and another during the subsequent DSM calculation.

* **Stage text**: current stage. The stages of the height calculation are **Reading the overview levels of the images** and **Calculating the height range of the area**. The stages of the DSM calculation are **Reading the overview levels of the images** (which ends immediately if the height calculation has already read them), **Detecting the fill of the images** (see [Fill of the images](#fill-of-the-images)), **Calculating the terrain points**, **Calculating the DSM tiles**, and **Writing the DSM GeoTIFF**.
* **Stage bar** and **Total progress**: progress of the current stage and of the whole calculation.
* **Cancel** or **Esc**: requests cancellation, disables the button, and changes the dialog box title to "Canceling the DSM calculation...". The dialog box closes when the calculation stops. **Enter** does not close the dialog box.

The command writes the result to `<file>.tmp`, next to the specified GeoTIFF file. When the calculation completes successfully, the command renames `<file>.tmp` to the specified GeoTIFF path, replacing the destination GeoTIFF if it already exists. If you cancel or the calculation fails, the GeoTIFF file does not change and `<file>.tmp` is deleted.

If point cloud output is enabled, after creating the grid and before calculating the heights, the command checks the following two conditions. If either condition fails, the command displays the corresponding error and does not start calculating the heights.

* The number of cells of the grid (width times height) does not exceed 4,294,967,295, the maximum number of points of a LAS 1.2 file. The number of grid cells is an upper bound on the number of points, because the command does not generate points for cells without a height or for cells outside the area.
* If the LAS file already exists, it can be opened for writing. If it cannot, for example because it is open in Digi3D.AI, the command displays the point cloud write error with the system reason.

With form 5 and `colored_point_cloud` set to `1`, the command replaces the existing LAS file without asking for confirmation, as it does with the GeoTIFF.

With the point cloud, the command calculates the color of the points and writes them to `<cloud>.tmp` during the **Calculating the DSM tiles** stage, each time a row of tiles is finished. When the calculation completes successfully, the command first renames `<file>.tmp` to the specified GeoTIFF path and then renames `<cloud>.tmp` to the point cloud path, replacing the destination point cloud if it already exists. If you cancel or the calculation fails, the destination point cloud does not change and `<cloud>.tmp` is deleted. If renaming the point cloud fails after the GeoTIFF has been renamed, the GeoTIFF remains written, the command displays the point cloud error, and it does not load the GeoTIFF.

### Fill of the images

Some images have the area with data surrounded by pixels of a constant color, the fill; for example, an image rotated when it was georeferenced has white or black fill around the quadrilateral with data. The correlation finds false heights over the fill, so the command leaves without a height the cells whose projection, or one of the four points located 16 pixels from that projection in the same row or column, falls on the fill.

In the **Detecting the fill of the images** stage, the command reads the pixel at each of the four corners of each image at full resolution. If each channel has the same value across the four pixels, those values make up the fill color of the image; otherwise, the image has no fill. In each row of an image with fill, the fill consists of the pixels of the fill color that are contiguous to the left end of the row and those contiguous to the right end. A pixel of the fill color surrounded by pixels with data, such as a white roof, is not fill. A row in which every pixel has the fill color is entirely fill. The command reads the image only from each end of the row up to the first pixel with data.

During the **Calculating the DSM tiles** stage, before writing each row of tiles to the GeoTIFF and to the point cloud, the command projects the center of each cell with a height onto the two images, at the height of the cell, using the geometry of the pair. The cell is left without a height if, in either image, one of these conditions is met:

* The geometry cannot project the center of the cell.
* The projection falls outside the image.
* The image has fill and the projection falls on the fill, or one of the four points located 16 pixels from the projection, in the same row or in the same column of the image, falls on the fill. A point outside the image does not count as fill.

With an image without fill, the command only checks that the projection exists and falls inside the image.

### Isolated cells and small raised groups

The correlation can assign a false height to a cell that is visible in only one of the two images; for example, to a terrain cell that a tall building hides in the other image. In the point cloud, those cells appear as scattered points above the buildings. After checking the projection of the cells and before writing them to the GeoTIFF and to the point cloud, the command applies two filters, in this order:

1. **Isolated cells**. A cell is left without a height if it has fewer than 60 cells with a height at a distance less than or equal to 10 times the cell size. The distance is measured in three dimensions between the cell centers. The command applies this filter twice, and the second time starts from the result of the first.
2. **Small raised groups**. A group consists of contiguous cells whose heights differ by at most 1 m. The command compares each group smaller than 40 m² with its surroundings: the cells of groups of 40 m² or more located within 10 m, in easting and in northing, of any cell of the group. The cells of the group are left without a height if the minimum height of the group exceeds the maximum height of the surroundings by more than 10 m. The cells of the group are also left without a height if the minimum height of the group exceeds the maximum height of the surroundings by more than 4 m and the surroundings have a height difference of more than 15 m, as happens next to a tall building. A group without surroundings keeps its heights.

The filters can also remove correct heights from the cells of small, tall objects, such as a lamppost, a crane, or the tip of a tree. The filter values cannot be changed.

The command does not calculate the height of the terrain that a building hides in one of the two images: those cells have no height in the DSM.

### GeoTIFF file

* 32-bit floating-point raster, with the heights in meters, in tiles of 512 × 512 cells (these file tiles are not the calculation tiles of the report), compressed with Deflate. If the DSM takes more than 2 GiB uncompressed, the file uses the BigTIFF format.
* Georeferencing: the northwest corner of the grid and square cells whose side equals the cell size, with the EPSG code of the terrain CRS. If the vertical CRS has an EPSG code, the file contains that code and the meter as the vertical unit. The vertical CRS is the one of the absolute orientation, if that orientation has a compound CRS with a vertical part, or, otherwise, the vertical CRS of the drawing.
* No-data value: -32767 (`GDAL_NODATA` tag). Cells for which the calculation obtains no height contain that value, as do the cells that the command leaves without a height because of the fill of the images (see [Fill of the images](#fill-of-the-images)) and those it leaves without a height because they are isolated or in small raised groups (see [Isolated cells and small raised groups](#isolated-cells-and-small-raised-groups)). With the shared area, with **Rectangle**, and with the closed line, the cells whose center is outside the area also contain the no-data value. With **Rectangle**, the grid covers the rectangle you entered and the area is the intersection of the rectangle with the area shared by the two images, so the cells of the rectangle that are outside the shared area contain the no-data value.
* If the file can be imported, it is loaded as a reference file when the command finishes.

### LAS point cloud file

The command writes the point cloud if the **Create a LAS file with the color of the left image** check box is selected or if the `colored_point_cloud` parameter of form 5 is `1`. In photogrammetry mode, Magic Surface in MDTopX and in Lot Of Points uses the point cloud and its color to separate buildings from vegetation.

* Path: the GeoTIFF path with the `.las` extension; for example, `c:\mds\par.las` for `c:\mds\par.tif`. If the GeoTIFF path already ends in `.las`, the command appends `.las`.
* Format: LAS 1.2 with point records of format 2 (coordinates, class, and red, green, and blue (RGB) color with 16 bits per channel). Digi3D.AI, MDTopX, and Lot Of Points read this format.
* Points: one point for each DSM cell with a height, at the center of the cell and at the height of the cell. Cells without a height produce no point; with the shared area, with **Rectangle**, and with the closed line, the cells whose center is outside the area produce no point either. The points are ordered by grid rows, from north to south and, in each row, from west to east.
* Coordinates: easting, northing, and height in meters, stored as integers with a scale of 0.001 m. The offset of the easting and northing is the northwest corner of the grid rounded down to the meter, and the offset of the height is 0.
* Attributes: class 1 (unclassified), return 1 of 1, intensity 0.
* Color: the command projects each point onto the left image with the geometry of the pair and calculates the color by bilinear interpolation of the four nearest pixels of the full-resolution image. At the edge of the image, the neighboring pixels that are outside the image are replaced with the edge pixel. The color is stored from 0 to 65535 per channel: with 8-bit images, the pixel value multiplied by 257; with images of more than 8 bits, the pixel value clipped to the maximum value of the image and scaled so that this maximum is 65535. With single-channel images, red, green, and blue are equal. If the point is projected outside the image, or the geometry cannot project it, the point is written with color 0.
* CRS: a GeoKeyDirectory record with the EPSG code of the terrain CRS and, if the vertical CRS has an EPSG code, that code, with the meter as the horizontal and vertical unit, as in the GeoTIFF; and a record with the CRS expressed as Well-Known Text (WKT) (the compound CRS if the vertical CRS has an EPSG code).
* Size: 26 bytes per point. A LAS 1.2 file holds at most 4,294,967,295 points.

### Final report

When the calculation completes successfully, the message bar shows "DSM calculated" and a message box shows:

* Path of the GeoTIFF file.
* Calculation time, in seconds, from reading the overview levels to writing the file, including the detection of the fill of the images.
* Percentage of grid cells with a height in the GeoTIFF. The cells that the command leaves without a height after checking their projection or applying the filters are part of the total number of grid cells but not of the number of cells with a height.
* Number of tiles calculated, divided, discarded, and recalculated. The calculation divides the grid into tiles of 256 × 256 cells.
  * Calculated: tiles and subtiles calculated. A recalculated tile counts once.
  * Divided: tiles that the calculation divides into four subtiles because the maximum rectification residual of the tile exceeds the allowed value or because the memory estimate of the tile exceeds the memory budget.
  * Discarded: tiles whose maximum rectification residual exceeds the allowed value and that cannot be divided. Their cells have no height.
  * Recalculated: tiles and subtiles that the calculation calculates again with the extended height range. The calculation extends one end of the range by 30 m, without going outside the height range of the area, if at least 3 % of the cells with a height of the tile are within 1 m of that end. Each tile is recalculated at most 3 times.
* Number of terrain points that the command calculates before the tiles to narrow the height range of each tile.
* Height range of the area, with its origin: if the command calculated it, the number of terrain points used to calculate it, the 0.5th and 99.5th percentiles of their heights, and the calculation time, in seconds; if you entered it, "entered in the dialog box" (forms 1 and 4 with the **Calculate heights automatically** check box cleared) or "entered in the command parameters" (forms 3 and 5). The height calculation time is not included in the DSM calculation time.
* Number of cells without a height because, in either image, their projection does not exist, falls outside the image, or falls on the fill, or because one of the four points located 16 pixels from the projection in the same row or column falls on the fill (see [Fill of the images](#fill-of-the-images)). These cells had a calculated height before the check.
* Number of cells that the filters have left without a height because they are isolated or in small raised groups (see [Isolated cells and small raised groups](#isolated-cells-and-small-raised-groups)). These cells had a calculated height before the filters were applied.
* With the point cloud: path of the point cloud, number of points, number of points without color (written with color 0) because their projection does not exist or falls outside the left image, and time spent calculating the colors and writing the points, in seconds, included in the calculation time.

If you cancel the calculation, the command displays "The DSM calculation has been canceled." in the message bar and in a message box.

## Errors

The command displays each error in the message bar and in a message box, except for the exceptions listed after the table. Messages about an image add the error detail, on a new line, if there is one.

| Message | What to do |
| :--- | :--- |
| Calculating a DSM requires the photogrammetry module in the licence. | Use a dongle that includes the photogrammetry module. |
| The command parameters do not match any of its forms. | Write the parameters of one of the five forms. |
| There is no stereo pair loaded in the photogrammetric window. | Load a model in the photogrammetric window. |
| The sensor of the loaded pair does not support calculating a DSM by image matching. | Use a perspective camera or stereo satellite model. |
| The selected geometry is not a closed line with at least three vertices. | Select a closed line with at least three vertices and a nonzero area; the command keeps asking for the line. |
| The cell size must be greater than 0. | Enter a cell size greater than 0. |
| Enter only the cell size number, with a decimal point; for example, 0.25. | Enter the cell size with a decimal point, not a comma, and without the unit or any other text. |
| The minimum easting and northing of the rectangle must be less than the maximum ones. | Correct the limits of the rectangle. |
| The minimum height must be less than the maximum height. | Correct the heights. |
| Fewer than 100 terrain points were found, and at least 100 are needed to calculate the height range. Enter the minimum and maximum heights. | Clear the **Calculate heights automatically** check box and enter the terrain heights of the area. The command opens the dialog box again with the check box cleared. |
| Fewer than 100 terrain points were found, and at least 100 are needed to calculate the height range. Add min_height, max_height and thread_count to the parameters. | Use form 3 and write `min_height`, `max_height`, and `thread_count`. |
| Enter the path of the DSM GeoTIFF file. | Enter the path in the dialog box. |
| The number of threads must be between 1 and N, inclusive. | Enter a number of threads between 1 and the number of threads of the computer (N). |
| The footprints of the two images overlap at neither the minimum height nor the maximum height of the area. | Check the minimum and maximum heights: the command calculates the image footprints at those two heights. |
| The rectangle does not overlap the area shared by the two images. | Correct the limits of the rectangle so that it overlaps the area shared by the two images. |
| The DSM grid is not valid: the area has no surface, or it is wider or taller than 2,147,483,647 cells. | If the area is very large, increase the cell size or reduce the area. |
| Cannot open the image *name*: it does not exist, its format is not supported or it is damaged. | Check that the image exists and has a supported format. |
| The image *name* is a TIFF organized in strips, which the DSM calculation cannot read. Convert it to a tiled TIFF. | Convert the image to a tiled TIFF. |
| Cannot read the remote image *name*. | Check the address of the image and the connection to the server; the error detail appears on the next line. |
| Reading the data of the image *name* failed. | Read the error detail on the next line, if there is one, and check that the image is not damaged. |
| The DSM GeoTIFF could not be written: *reason* | Check that the folder exists, that you can write to it, and that there is free space. |
| Error calculating the DSM: *reason* | Report the reason to Digi21 support. |
| There is not enough memory to calculate the DSM. | Close other programs, reduce the area, or increase the cell size. |
| The DSM calculation stopped because reading an image failed: *reason* | Check that the images are accessible and not damaged. |
| The LAS point cloud could not be written: *path*: *reason* | Check that the folder exists, that you can write to it, and that there is free space. Before calculating the heights, the command displays this error if another program (for example, Digi3D.AI) prevents the existing LAS file from being opened for writing: close the file in that program and run the command again. |
| The point cloud has more than 4,294,967,295 points, the maximum of a LAS 1.2 file. Increase the cell size or reduce the area. | Increase the cell size or reduce the area. Before calculating the heights, the command displays this error if the number of grid cells exceeds 4,294,967,295. |
| The DSM calculation stopped because reading the left image to color the point cloud failed: *reason* | Check that the left image is accessible and not damaged. The reason is one of the messages about an image in this table. |
| Dense image matching cannot be performed because an orientation of the model is in progress. Finish or cancel the orientation. | Finish or cancel the orientation and run the command again. |
| Dense image matching cannot be performed because the Modify model parameters panel is open. Accept or cancel the changes. | Accept or cancel the changes in the pane and run the command again. |
| Dense image matching cannot be performed because the RPC Block Adjustment panel is open. Accept or cancel the adjustment. | Accept or cancel the adjustment in the pane and run the command again. |
| Dense image matching cannot be performed because the model does not have both cameras, the relative orientation, the absolute orientation and both images loaded. | Open a model that has both cameras, both orientations and both images loaded. |
| Dense image matching cannot be performed because the RPC of at least one of the two images or the absolute orientation is not loaded. | Load the missing RPC or absolute orientation. |
| Dense image matching cannot be performed because the interior orientation of an analog camera of the model has not been calculated. Measure the fiducial marks of both images. | Measure the fiducial marks. |
| Dense image matching cannot be performed because the relative orientation of the model has not been calculated. | Calculate the relative orientation. |
| Dense image matching cannot be performed because the absolute orientation of the model has not been calculated, so the model is not in ground coordinates. | Calculate the absolute orientation. |
| Dense image matching cannot be performed because the Z coordinate of the model origin in a camera is not finite or is zero. Check the orientations of the model. | Check the orientations. |
| Dense image matching cannot be performed because the ground coordinates of the projection center of a camera are not valid. Check the orientations of the model. | Check the orientations. |
| Dense image matching cannot be performed because the ground coordinate reference system of the model is not a projected system in meters with an EPSG code. | With a stereo satellite, assign to the absolute orientation a CRS that is projected, in meters, and has an EPSG code or, if the absolute orientation uses a local CRS or has no CRS, assign a projected CRS in meters with an EPSG code to the drawing. |
| Dense image matching cannot be performed because the ground coordinate reference system of the model is not a projected system in meters with an EPSG code. The system is the one of the absolute orientation or, if the absolute orientation does not define one, the one of the drawing or the project. | With a perspective camera, assign to the absolute orientation a CRS that is projected, in meters, and has an EPSG code or, if the absolute orientation uses a local CRS or has no CRS, assign a projected CRS in meters with an EPSG code to the drawing. |
| Dense image matching cannot be performed because an unexpected error occurred while creating the stereo-pair geometry. | Report the error to Digi21 support. |
| Dense image matching cannot be performed because an unexpected error occurred while creating the stereo-pair geometry: *reason* | Report the reason to Digi21 support. |

Exceptions to the rule that the command displays each error in the message bar and in a message box:

* The message "The selected geometry is not a closed line with at least three vertices." appears only in the message bar, and the command keeps waiting for you to select the line.
* If the **Create DSM by image matching** dialog box does not accept the values, it displays a message box with the error and stays open. This happens with the messages "Enter the path of the DSM GeoTIFF file.", "The cell size must be greater than 0.", "The minimum easting and northing of the rectangle must be less than the maximum ones." and "The minimum height must be less than the maximum height.". When the dialog box causes them, these messages do not appear in the message bar. If the number of threads is not between 1 and the number of threads of the computer, the dialog box displays the standard message that asks for a whole number between those two values. With the **Calculate heights automatically** check box selected, the dialog box does not check the heights.
* After the message "Fewer than 100 terrain points were found, and at least 100 are needed to calculate the height range. Enter the minimum and maximum heights.", the command does not end: it opens the **Create DSM by image matching** dialog box again.

## Command characteristics

| Command type | [Interactive command](/digi3d-ai/referencia/ordenes/ordenes-interactivas.md) |
| :--- | :--- |
| Repeats automatically | No |
| Menu option | DTM/Create DSM by image matching... |
| Toolbar | Triangulation |
| Extension | DigiNG.OrdenesMDT.dll |
| Implementation | Native |
| Related variables | No related variables |
| Related commands | [CREATE\_DEM](/digi3d-ai/referencia/ventana-de-dibujo/ordenes/c/crea-dem.md) |
| Internal name | {082166F9-DF72-44F5-A637-EE0E41BD4972} |
