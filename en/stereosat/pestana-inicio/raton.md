# “Mouse” group
<!-- id: stereosat.group.mouse -->
<!-- origen: f0f6af13eefda2c44b5df6adbdd51c788dff276b -->

The “Mouse” group on the “Home” tab controls how you move the image and change the cursor height. The cursor is
the point on the ground indicated by the fixed mark at the center of the image area.

## Move image with mouse

This mode captures the mouse: the pointer disappears, and moving the mouse moves the image. Its
keyboard shortcut is the Spacebar.

1. Click “Move image with mouse” or press the Spacebar.
2. Move the mouse. The mark moves across the image in the same direction as the mouse.
3. Press the Spacebar or Esc to disable mouse capture.

| Action with the mouse captured | Result |
|---|---|
| Turn the wheel | Changes the zoom; with a stereo pair and an XYZ mouse, changes the cursor height |
| Shift + wheel, with a stereo pair | Changes the cursor height; with an XYZ mouse, changes the zoom |
| Hold Ctrl | Temporarily releases the mouse |
| Left button, while an extension requests a point | Measures the point at the cursor position |

While this mode is active, StereoSat displays the message “Mouse capture enabled.
Press … or Esc to disable mouse capture. Hold Ctrl to release the mouse
temporarily.” over the image, with the shortcut in place of the ellipsis. You can hide the message in the
[“Mice”](../configuracion/ratones.md) section. In that section, you can also choose to have the wheel change the
height (“XYZ mouse”) or assign this function to a second mouse or trackball.

Without capturing the mouse, you can drag the image with the left or middle button, change the zoom with the
wheel, change the height with Shift + wheel (with a stereo pair), and fit the view to the window with a double-click. With an
XYZ mouse and a stereo pair, the wheel changes the height and Shift + wheel changes the zoom.

## Speed adjustments

The “Speed adjustments” button opens two sliders, each with a factor from 0,1 to 10, inclusive.
A factor of 1 leaves the speed unchanged.

| Control | Multiplies |
|---|---|
| “XY speed” | Image movement with the mouse captured |
| “Z speed” | Cursor height changes using the wheel, Z mice, and Shift + wheel |

1. Move the slider to the factor you want. The panel shows the value, for example ×1,00.
2. Click “Reset” to return both factors to 1.

StereoSat saves both factors. They do not affect dragging with the pointer, zooming, or commands.

## Project Z

“Project Z” is a toggle button. It is enabled when a stereo pair is open and is off each time
StereoSat starts. It has no default shortcut.

1. Click “Project Z”.
2. Move the image. The cursor height updates at each position.

StereoSat takes the height from the first loaded digital surface model (DSM, a grid of heights) that
has a height at that position. If none does, it calculates the height through image matching, which finds the
same features in both images. The height displayed over the image ends with “(DSM)” or “(image matching)”.

- Where a DSM or image matching provides the height, the wheel and Z mice do not change it.
- Where the height cannot be calculated, the cursor keeps its previous height.
- The height from image matching may be approximate until the calculation for the point is complete.
- A DSM with EGM2008 heights (relative to the geoid of the Earth Gravitational Model 2008) requires the
  geoid grid (see [“Geoid”](../configuracion/geoide.md)).
