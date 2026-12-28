# DSM and dense point cloud
<!-- id: stereosat.dense-matching.compute-dsm -->
<!-- origen: 1663fc90df11224244adbedba096d9b667bb8be7 -->

The "Compute DSM" extension computes heights for the area covered by both images in the pair. It finds
matching details in the two images (dense matching) and saves the result as a digital surface model (DSM,
a grid containing the heights of the terrain and objects on it), as a LAS point cloud (a point cloud
exchange format), or both. It requires a pair with rational polynomial coefficients (RPC) and
a [license](README.md). Heights are ellipsoidal, as in the RPC.

## Compute

!["Compute DSM" dialog with the cell side length, output files, and estimated number of points](../../images/stereosat-mds.png)

1. Open a pair.
2. Click "Compute DSM" on the "DSM" tab, in the "Dense matching" group.
3. Adjust the options and click "Compute".
4. Choose where to save each file.
5. Follow the progress under [Background tasks](../tareas-en-segundo-plano.md).

| Option | Effect | Default |
|---|---|---|
| "Cell side (m)" | The side length of each DSM cell. A smaller side length gives more detail and takes longer | The ground size of one pixel in the left image |
| "Save the DSM as a GeoTIFF" | Writes a GeoTIFF (a georeferenced TIFF) | Enabled |
| "Load the DSM when computation finishes" | Adds the DSM to the "Layers" panel | Enabled; only with GeoTIFF output |
| "Save a LAS point cloud with the color of the left image" | Writes the point cloud | Disabled |

With LAS point cloud output enabled, the dialog shows the maximum number of points and the estimated size of the LAS file.

## Files written

| File | Suggested name | Contents |
|---|---|---|
| GeoTIFF | `<imagen izquierda>_mds.tif` | Heights in meters stored as 32-bit floating-point values, in the pair's coordinate system; -32767 indicates a cell with no height |
| LAS 1.2 | The GeoTIFF name with `.las`, or `<imagen izquierda>_nube.las` | One point at the center of each cell that has a height, with the color of the left image |

Canceling deletes temporary files and preserves any existing destination files.

## Areas without heights

A cell has no height if matching details cannot be found in the two images: uniform surfaces,
water, shadows, or hidden areas. Pixels with all bands at their maximum value, such as an image's white border,
are treated as no data.

## Common messages

| Message | What to do |
|---|---|
| "The cell side must be a number greater than 0 m." | Enter a number |
| "Choose at least one output: the GeoTIFF or the LAS point cloud." | Select a save option |
| "The GeoTIFF and the LAS file cannot be the same file. Choose a different path for each file." | Choose two paths |
| "With a cell side of … m, the DSM would have more than … cells per side. Choose a larger cell side." | Increase the cell side |
| "With this cell side, the grid has … cells, more than the … points supported by a LAS 1.2 file. Choose a larger cell side." | Increase "Cell side (m)" or clear "Save a LAS point cloud with the color of the left image" |
| "The GeoTIFF cannot be opened for exclusive writing. If the DSM is loaded in the Layers panel, remove it from the panel and compute it again. Detail: …" | Remove the DSM from the panel |
| "The image … could not be read: …" | Check that the image is still accessible |
| "The height ranges of the RPC of the two images (HEIGHT_OFF ± HEIGHT_SCALE) do not overlap or are not valid." | Check that each RPC belongs to its image |
