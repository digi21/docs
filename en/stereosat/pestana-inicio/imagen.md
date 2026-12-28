# “Image” group
<!-- id: stereosat.group.image -->
<!-- origen: 6eb8edbc80142877e184b1f6cd355cedf52a0fd4 -->

The “Image” group on the “Home” tab changes how the images look. It does not modify the files. Both
buttons open a panel of controls when clicked.

## Image adjustments

![“Image adjustments” drop-down panel with brightness, contrast, and gamma](../../images/stereosat-ajustes-de-imagen.png)

| Control | Effect |
|---|---|
| “Brightness (%)” | Lightens or darkens; from -100 to 100, inclusive |
| “Contrast (%)” | Increases or reduces the difference between light and dark areas; from -100 to 100 |
| “Gamma” | Lightens or darkens midtones; from 0,1 to 10 |
| “Negative” | Inverts the colors |
| “Grayscale” | Displays the image in black and white |
| “Reset” | Removes all adjustments |

The adjustments apply to both images and are not saved: StereoSat starts with no adjustments.

## Bands

A band is one of the channels in a multispectral image. “Bands” selects which bands appear as
red, green, and blue on the screen.

![“Bands” drop-down panel with “Infrared false color” selected](../../images/stereosat-bandas.png)

| Option | Displays | Requirement |
|---|---|---|
| “Natural color” | The colors the eye sees (initial option) | None |
| “Infrared false color” | Vegetation in shades of red | 3 or more bands, including near infrared, red, and green |
| “Water and coast” | Water and coastal details | 3 or more bands, including green, blue, and coastal blue |
| “Single band in gray” | The band you choose from the list | 2 or more bands |
| “Custom” | The three bands you choose for red, green, and blue | 3 or more bands |
| “Reset” | Returns to “Natural color” | |

Transparency bands do not count. Options the image does not support are disabled. With a
pair, both images must have the selected bands. The panel indicates where the band order comes
from:

- “Band order read from the image metadata.”
- “Band order set in the Layers panel.”
- “Assumed band order. Right-click the image in Layers to change it.” See
  [Band order](../panel-capas.md).

A red, green, and blue image has no infrared or coastal blue bands, so “Infrared false color” and
“Water and coast” are disabled. The sample model in [Getting started](../primeros-pasos.md) has 8
bands and supports all options.

To view other bands:

1. Click “Bands”.
2. Select an option.
3. Under “Single band in gray” or “Custom”, choose the bands from the lists.

With the “Anaglyph” layout, if the three channels do not show the same band, the anaglyph sends a different
band to each eye, making depth difficult to perceive. The panel warns you; click “Show in gray” to
enable “Grayscale”.

Your selection is kept until you close StereoSat. With 16-bit images, StereoSat adjusts each band's
contrast automatically.
