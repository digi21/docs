# BAND\_COMBINATION
<!-- id: combinacion-de-bandas -->
<!-- origen: ad5e48a952260dbba4795936c8537d4e7d1e95e1 -->

Changes the band combination drawn for the images of the photogrammetric window. The combinations are those of the [Bands](/digi3d-ai/referencia/paneles/propiedades-de-visualizacion.md#bands) section of the **Display properties** pane.

## Parameters

| Parameter number | Description | Optional |
| :--- | :--- | :--- |
| 1 | Number of the combination: a single digit from 1 to 5, which may have spaces or tabs before and after it | Yes |

| Value | Combination |
| :--- | :--- |
| `1` | Natural color |
| `2` | Infrared false color |
| `3` | Water and coast |
| `4` | Single band in gray |
| `5` | Custom |

With no parameter, the command selects the next available combination, in table order, after the one drawn in the left image and, after the last one, returns to the first. The available combinations are those offered by the **Combination** list of the pane with **Both images**. The command skips the combinations that cannot be drawn in both images and those that draw the same bands as the current one. It also skips **Custom** if you have not previously selected its bands in the pane of the same photogrammetric window, or if those bands cannot be drawn in both images. If no combination changes the bands drawn, the command selects **Single band in gray** with a band that changes the bands drawn in at least one of the two images. For example, if Digi3D.AI draws the first band of a two-band image, the command selects the second band. `BAND_COMBINATION=`, with nothing after it, is equivalent to running the command with no parameter.

The command applies the combination to both images of the photogrammetric window that receives it, regardless of the value of **Images to which changes are to be applied**, and updates the **Bands** section of the pane. It does not need the pane to be open.

Until it is closed, the photogrammetric window remembers the last bands that you selected in the **Band**, **Red**, **Green** and **Blue** lists of the pane for **Single band in gray** and for **Custom**. When it applies one of those two combinations, with or without a parameter, the command uses the bands remembered for that combination if they can be drawn in both images. Otherwise, it selects the bands as follows:

* With `4`, the band that the left image draws in the red channel. If that band cannot be drawn in both images, or if it is already drawn in gray with another combination, the first band of the left image that can be drawn in both and that changes the bands drawn in at least one of them.
* With `5`, the bands that the left image draws in the red, green and blue channels. If those bands cannot be drawn in both images, or if the left image is drawn with **Single band in gray**, the natural color bands of the left image.

If a channel draws the transparency band, the command uses in that channel the first band that is not a transparency band. To choose other bands, use the [pane](/digi3d-ai/referencia/paneles/propiedades-de-visualizacion.md#combinations).

### Example

`BAND_COMBINATION=2`

## Warnings

In these cases, the command does not change the drawing, displays the **Band combination** balloon and plays the error sound:

| Case | Warning |
| :--- | :--- |
| One of the images does not have at least two bands to choose from, or the sensor draws its own data | **The images do not have at least two bands to choose from, or the sensor draws its own data.** |
| The requested combination cannot be drawn in both images | **The "name" combination is not available in these images.** |
| The parameter, without leading and trailing spaces and tabs, is not a single digit from 1 to 5 | **The parameter must be a single digit from 1 to 5: 1 natural color, 2 infrared false color, 3 water and coast, 4 single band in gray, 5 custom.** |

## Command characteristics

| Command type | [Immediate command](/digi3d-ai/referencia/ordenes/ordenes-no-interactivas.md) |
| :--- | :--- |
| Repeats automatically | No |
| Menu option | _This command has no associated menu option_ |
| Toolbar | _This command has no associated toolbar button_ |
| Extension | Digi3D.CommonCommands.dll |
| Implementation | Native |
| Related variables | No related variables |
| Internal name | {6500DF26-742B-431C-80CF-472018984E24} |
