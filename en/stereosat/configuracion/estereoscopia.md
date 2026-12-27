# Stereoscopy
<!-- id: stereosat.config.estereoscopia -->
<!-- origen: 374274d236675740a0149e797f861d79cf2936e0 -->

The “Stereoscopy” section controls how the main window displays the two images in a pair (a pair consists of two
images of the same terrain, one for each eye).

## Layout

Choose an option under “Layout”.

| Option | How the images are displayed |
|---|---|
| “Monoscopic” (default) | A single image fills the entire image area |
| “Horizontal split” | The left eye's image is in the left half and the right eye's image is in the right half, each compressed horizontally to half its width |
| “Stereoscope” | The left eye's image is in the left half and the right eye's image is in the right half, without compression |
| “Vertical split” | The left eye's image is in the lower strip and the right eye's image is in the upper strip |
| “Anaglyph” | Both fill the entire image area, each in its own color channels; viewed with red and cyan anaglyph glasses |
| “Quad-buffer” | Both fill the entire image area in full color; the graphics card delivers each image to its eye on a 3D monitor |

The layout applies immediately and is used when StereoSat starts. While the
[“SBS Stereo”](../pestana-inicio/vision-estereoscopica.md) window (side-by-side glasses) is open, the main
window shows a single image.

## Quad-buffer

With “Quad-buffer”, the graphics card sends the 3D monitor one image for each eye, without compressing them or
changing their colors. You need a graphics card, a driver, and a monitor that support the Windows 3D display
mode, and the monitor's glasses.

1. Open Windows Settings and go to “System” > “Display”.
2. Turn on “3D display mode”. If the option does not appear, the graphics card, the driver, or the monitor
   does not support the Windows 3D display mode.
3. In StereoSat, choose “Quad-buffer” under “Layout”.

If you turn off 3D display mode, StereoSat shows a single image and the “Stereoscopy” section explains why.
When you turn on 3D display mode again, StereoSat returns to stereo without restarting.

## North in upper half

When forming a pair, StereoSat rotates the images so that the displacement between the two views of the same
point, which produces depth, is horizontal on the screen. This rotation can leave north pointing into the lower half.

If you enable “North in upper half” and north points downward, StereoSat rotates both images 180° and swaps which image each eye sees, so that
depth remains correct. The option is off by default. The “North in upper
half” command (`north_in_upper_half`) turns it on and off from the [command
box](../cuadro-de-comandos.md).
