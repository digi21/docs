# Orthophoto
<!-- id: stereosat.orthophoto.compute-orthophoto -->
<!-- origen: 522d22ed0b56b38ea146678069b768273a4195c6 -->

The "Compute orthophoto" extension generates an orthophoto: an image with perspective and relief
displacements removed, so it can be overlaid on a map. It uses one of the two images in the pair and heights from a
digital surface model (DSM) or a constant height. It requires a pair with rational polynomial
coefficients (RPC) and a [license](README.md).

## Compute

![Upper part of the "Compute orthophoto" dialog, with the source image and pixel size](../../images/stereosat-ortofoto.png)

![Lower part of the "Compute orthophoto" dialog, with the area, interpolation, and output options](../../images/stereosat-ortofoto-opciones.png)

1. Open a pair and, if you want to use a DSM, load it in the ["Layers" panel](../panel-capas.md).
2. Click "Compute orthophoto" on the "Orthophoto" tab, in the "Orthorectification" group.
3. Adjust the options and click "Compute".
4. Choose the GeoTIFF name. The suggested name is `<imagen>_orto.tif`.
5. Follow the progress under [Background tasks](../tareas-en-segundo-plano.md).

| Option | Values | Default |
|---|---|---|
| "Source image" | "Left image" or "Right image" | Left |
| "Pixel size (m)" | Greater than 0 | The ground size of one image pixel |
| "Heights" | "DSMs of the Layers panel" or "Constant height" | "DSMs of the Layers panel" |
| "Constant ellipsoidal height (m)" | Only with "Constant height" | The cursor height or, if it has no height, the RPC reference height |
| "Maximum search distance for DSM gap filling (m)" | From 0 to 100, inclusive; 0 disables DSM gap filling | 10 |
| "Area" | "Image footprint" (the area it covers) or "Rectangle" | Footprint |
| "Minimum easting (m)", "Minimum northing (m)", "Maximum easting (m)", "Maximum northing (m)" | Only with "Rectangle" | The rectangle containing the footprint |
| "Interpolation" | "Nearest neighbor", "Bilinear", or "Bicubic" | "Bilinear" |
| "Store an alpha (transparency) channel" | Yes or no | Yes |
| "Also write a TIFF world file (.tfw)" | Yes or no | No |
| "Add the orthophoto to the Layers panel" | Yes or no | Yes |

If there are several DSMs, StereoSat uses, for each output point, the first DSM in the list that provides a height at that point. Gap filling estimates
heights for small areas with no data, such as those next to trees.

The dialog shows the estimated maximum uncompressed size. The disk needs four times that amount of free space
during computation.

## Files written

- A cloud-optimized GeoTIFF (COG, with tiles and reduced-resolution levels) containing all the image bands
  and, if selected, an alpha channel. With the alpha channel, pixels without a height or image data are transparent.
- If selected, a `.tfw` file, a 6-line text file containing the pixel position and size.

## Limitations

StereoSat does not detect occlusions: when using a DSM, the orthophoto may repeat building facades over areas of terrain
that are not visible in the source image. It also does not combine the two images into a mosaic.

## Common messages

| Message | What to do |
|---|---|
| "No DSM of the Layers panel gives heights. Load a DSM or choose a constant height." | Load a DSM that covers the area |
| "The bounding rectangle of the DSMs of the Layers panel that give heights does not overlap the footprint of the … image." | Load a DSM of the area |
| "The pixel size must be a number greater than 0 m." | Enter a number |
| "With a pixel size of … m, the orthophoto would have more than … pixels per side. Choose a larger pixel size or a smaller area." | Increase the value of "Pixel size (m)" |
| "The disk for … has … GB free, and computation requires … GB (four times the uncompressed size of the orthophoto)." | Free up space or choose another disk |
| "The orthophoto cannot replace …. If the destination image is loaded in the Layers panel, remove it and try again." | Remove it from the panel or use another name |
