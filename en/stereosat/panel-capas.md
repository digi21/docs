# “Layers” panel
<!-- id: stereosat.panel.layers -->
<!-- origen: b4073f5bead4800259d3826e6d8d08369fdc2f00 -->

The “Layers” panel contains loaded images and [digital surface
models](modelos-digitales-de-superficies.md) (DSMs, grids of heights). Use it to choose which image
each eye sees.

![“Layers” panel with the left and right images marked, a third unmarked image, and a DSM](../images/stereosat-capas.png)

## Buttons

| Button | Action |
|---|---|
| “Add images…” | Opens files from your computer (see [Opening images](abrir-imagenes.md)) |
| “Add from URL…” (cloud icon) | Opens images from an Azure Blob Storage container |

## Image row

| Item | Action |
|---|---|
| Checkbox (“Show or hide the image”) | Shows or hides the image; the image remains loaded |
| Name and size in pixels | Hover over it to see the path or web address without the access signature |
| “L” (“Left eye image”) | Selects the image for the left eye |
| “R” (“Right eye image”) | Selects the image for the right eye |
| “×” (“Remove image”) | Removes the image from the list of loaded images; does not delete the file |

## Form a stereo pair

1. Click “L” on the left eye image.
2. Click “R” on the right eye image.

StereoSat displays the pair. Each marker can be assigned to at most one image, and each image can have at most one
marker. With only one marker assigned, StereoSat displays only the marked image. If the pair cannot be formed (an
image has no rational polynomial coefficients, or RPCs, or the two images do not overlap), StereoSat explains
why and undoes the last assignment of “L” or “R” to an image. If you remove one image of the pair from the panel, StereoSat displays only the other.

## Image context menu

Right-click the row.

| Entry | Action |
|---|---|
| “Zoom extents” | Fits the view to the window; enabled when the image is displayed |
| “Show alone” | Displays the image on its own, without forming a pair |
| “Band order” | Identifies each band; available for images with 2 or more bands |
| “Properties…” | Shows the path or URL, size, pyramid levels (reduced-resolution copies of the image), bands, bits per sample, and source of the RPCs |

Double-clicking the row runs “Zoom extents” if the image is displayed; otherwise, it displays the image alone.

## Band order

A band is one of the channels in a multispectral image, such as red or near infrared.
StereoSat identifies bands from the metadata. If the image has no metadata, it assumes an order: for an image
with 4 bands, blue, green, red, and infrared. If the colors are incorrect, change the order:

1. Right-click the image.
2. Select “Band order”.
3. Choose an option.

The first option starts with “Automatic” and indicates the detected order and its source. The other options depend on the
number of bands:

| Bands | Options |
|---|---|
| 2 | “Gray, transparency” and “Two bands” |
| 4 | “Red, Green, Blue, Near infrared 1”, “Blue, Green, Red, Near infrared 1”, “Red, Green, Blue, Transparency”, and “Unidentified” |
| 8 | “WorldView” (followed by its bands) and “Unidentified” |
| Any other number, 3 or more | “Unidentified” |

The band names StereoSat uses are “Coastal blue”, “Blue”, “Green”, “Yellow”, “Red”, “Red edge”,
“Near infrared 1”, “Near infrared 2”, “Panchromatic”, and “Transparency”. A band with no known role
is called “Band” followed by its number. StereoSat remembers the option for that image. “Automatic” clears the saved band order for the selected image. Choose the bands displayed
on screen using the [“Bands”](pestana-inicio/imagen.md) button.

## DSM row

DSMs appear below the images, in the order they were loaded. Each row shows the name, size in
cells, cell side length in meters, and the “×” (“Remove DSM”) button. StereoSat does not render DSMs.
