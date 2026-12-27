# Getting started
<!-- id: stereosat.getting-started -->
<!-- origen: db3826447bd880e3247c2f125203eb395f09aa57 -->

This page walks you through the basics: opening a sample model, viewing it in stereo, navigating it, and
reading the terrain height. A stereo pair, also called a model, consists of two images of the same
terrain taken from different positions.

## Open the sample model

The sample model is online, so you need an Internet connection.

1. Start StereoSat.
2. Click the “Add from URL…” button, with a cloud icon, in the “Layers” panel. If the panel is
   hidden along the left edge, click its “Layers” tab first.
3. Check that the “Open from URL” dialog contains the sample link and that the
   “Left image” and “Right image” lists show the images. If no image is currently displayed, StereoSat selects
   `WV3_2015-12-18_A.tif` on the left and `WV3_2015-12-18_B.tif` on the right.
4. Click “Open”.

The model shows San Fernando (Argentina) in WorldView-3 images, courtesy of DigitalGlobe, from the
IARPA MVS3DM dataset. Each image has 8 bands, including two near infrared bands. StereoSat
downloads only the parts of the images it displays.

![“Open from URL” dialog with the sample model link and the two selected images](../images/stereosat-primeros-pasos-url.png)

To open your own images, see [Opening images](abrir-imagenes.md).

## Choose the stereo layout

When you first install StereoSat, the layout is “Monoscopic”, which displays a single image.

1. Click the “Settings” button (the gear in the title bar).
2. Select the [“Stereoscopy”](configuracion/estereoscopia.md) section.
3. Under “Layout”, choose the option for your equipment. For red and cyan anaglyph glasses,
   choose “Anaglyph”. For a 3D monitor that supports the Windows 3D display mode, choose
   [“Quad-buffer”](configuracion/estereoscopia.md#quad-buffer).

StereoSat applies the change immediately. An anaglyph is an image that contains both views in different
colors, and the glasses deliver the appropriate view to each eye.

## Move the image with the mouse

1. Press the Spacebar, or click the “Move image with mouse” button in the “Mouse” group.
2. Move the mouse. The center mark moves across the image in the same direction as the mouse.
3. Turn the wheel to change the zoom. With a stereo pair, hold Shift and turn the wheel to raise or lower
   the cursor height. If you prefer to change the height with the wheel alone, choose “XYZ mouse” in the
   [“Mice”](configuracion/ratones.md) section of settings.
4. Press the Spacebar or Esc to disable mouse capture.

Holding Ctrl temporarily releases the mouse.

Without activating this mode, you can also drag the image with the left or middle mouse button, turn the wheel
to change the zoom, and double-click to fit the image to the window.

## Project Z

With a stereo pair, the cursor represents a point on the ground: it has a horizontal position and a height.
The height is correct when the mark appears to rest on the terrain in the stereo view.

1. Click the “Project Z” button in the “Mouse” group.
2. Move the image. StereoSat automatically places the cursor on the terrain using the height from a digital
   surface model (DSM, a grid of heights) or, if no loaded DSM provides a height at that point, the height it calculates through
   image matching, which finds the same features in both images.
3. Read the height in the text at the lower-left corner of the image.

## Change the zoom

Use the “Zoom in”, “Zoom out”, “Zoom extents”, and “Zoom 1x1” buttons in the “Zoom” group, described in
[“Zoom” group](pestana-inicio/zoom.md).

## Show the tutorial again

StereoSat shows a tutorial the first time it starts. Each step asks you to perform an action, such as clicking a button,
and advances when you do it. “Skip this step” moves to the next step, and “Exit the tutorial” closes it. Once you finish
or exit the tutorial, StereoSat no longer shows it automatically. To see it again, click the question mark button, “Show the
tutorial”, in the title bar. You can also run the “Show the tutorial” command from the [command box](cuadro-de-comandos.md).
