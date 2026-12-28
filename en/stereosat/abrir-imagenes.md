# Opening images
<!-- id: stereosat.open-images -->
<!-- origen: 588834dd841266fad0d1f1a67d3e2bb53241b9a6 -->

StereoSat opens images from your computer and from an Azure Blob Storage container (file storage in
Microsoft's cloud). Each image you open appears in the [“Layers” panel](panel-capas.md).

## Formats

| Format | From your computer | From a web address (URL) |
|---|---|---|
| Tiled TIFF (divided into square blocks) | Yes | Yes |
| COG (Cloud Optimized GeoTIFF, a tiled TIFF with reduced-resolution levels) | Yes | Yes |
| Striped TIFF (divided into rows) | Yes, after conversion to COG | No |
| JPEG 2000 (`.jp2`, `.j2k`) | Yes, after conversion to COG | No |
| DIMAP product (a delivery format for images such as Pléiades; open its `DIM_*.XML` file) with JPEG 2000 images | Yes, after conversion to COG | No |

Samples must be 8-bit or 16-bit unsigned integers (12-bit with JPEG compression).

## RPC coefficients

To form a stereo pair, both images need rational polynomial coefficients (RPCs), the model
that relates each pixel to a point on the ground. StereoSat looks for them in:

- the image itself (TIFF tag 50844);
- the files `<nombre de la imagen>.rpb`, `<nombre de la imagen>_rpc.txt`,
  `<nombre de la imagen>.json`, and `DIM_*.xml` in the same folder.

If StereoSat cannot find the RPCs for an image in a stereo pair, it asks you to choose the file. If there is a
`<nombre de la imagen>.digi3d_rpcba` file alongside the image, StereoSat applies that correction to the RPCs.
This file is written by [RPC block adjustment](extensiones/ajuste-en-bloque-de-rpc.md).

## Open files from your computer

1. Click “Add images…” in the “Layers” panel.
2. Select one or more files.
3. Click “Open” in the file picker.

If no image is currently displayed in the center of the window:

- With one file, StereoSat displays that image.
- With two files, StereoSat displays them as a stereo pair: the first is the left eye image
  and the second is the right eye image.
- With three or more, StereoSat displays the first image and adds the rest to the list in the “Layers” panel.

If an image or stereo pair is already displayed, StereoSat keeps the current view and adds the new images to the
list in the “Layers” panel. To view them, use the buttons in their rows (see [“Layers” panel](panel-capas.md)).

The “Open image…” command in the [command box](cuadro-de-comandos.md) opens the same file picker as “Add images…”.
The “Open stereo pair…” command asks for two files, one after the other: first the left image and
then the right image.

A local TIFF file with a single 32-bit floating-point band is loaded as a
[digital surface model](modelos-digitales-de-superficies.md), rather than an image.

## Convert a striped TIFF

StereoSat displays the “Convert the TIFF to a COG?” dialog. The original file is not modified.

1. Click “Convert” to create `<nombre>_cog.tif` in the image's folder, or “Choose location…” to
   save it in another folder.
2. Wait for the conversion to finish. StereoSat loads the copy.

## Convert a JPEG 2000 image or DIMAP product

When you reopen a JPEG 2000 image or DIMAP product, StereoSat reuses the existing COG unless the
source files have changed.

1. In the “Convert the JPEG 2000 image to a COG?” dialog, review the COG path, its estimated size, and the
   free space required.
2. Click “Convert” or “Choose location…”.
3. Follow the progress in [Background tasks](tareas-en-segundo-plano.md).

Conversions run one at a time. The parts of a DIMAP product form a single image. For a stereo pair,
StereoSat loads both images when both conversions finish. “Convert” is disabled if the destination
is invalid, and the dialog explains why (for example, there is not enough disk space).

## Open from a web address

The link must point to a public container or include a shared access signature (SAS, temporary permission
included in the link) that allows reading and listing. The link can point to a folder within the
container.

1. Click “Add from URL…” in the “Layers” panel.
2. Paste the link into “Container link”.
3. Click “Show images”. The lists show the `.tif` and `.tiff` files.
4. Select the left and right images. To load a single image, choose “(none)” under
   “Right image”.
5. Click “Open”.

The “Open image from URL…” command displays the dialog with one image list.
The “Open stereo pair from URL…” command displays the dialog with separate lists for the left and right images. StereoSat does not save the SAS in the log or settings.

## Error messages

| Message | What to do |
|---|---|
| “The link's access signature expired on … Request a new link.” | Ask the container owner for a new link |
| “The access signature must allow reading and listing (sp=rl).” | Request a link with read and list permissions |
| “The container has no .tif or .tiff images.” | Check the folder in the link |
| “The image is not tiled” | For a remote image, convert it to COG and upload it to the container |
| “RPC coefficients not found” | Copy the RPC file to the image's folder or select it when StereoSat asks |
| “The images do not overlap” | Choose two images that cover the same terrain |
| “The two images are the same file” | Choose two different images |
| “Unsupported compression”, “Unsupported color model”, or “Unsupported sample format” | Convert the image to a supported format |

If the SAS expires while the image is open, StereoSat asks for a new link to the same container.
