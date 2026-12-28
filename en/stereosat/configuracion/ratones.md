# Mice
<!-- id: stereosat.config.ratones -->
<!-- origen: 06e963511c64ffbb2cdd23fe09c2abbc2bf5697a -->

The "Mice" section assigns a function to each connected mouse or trackball (a mouse with a ball). A second
device can control the cursor height—the ground point at the center mark—while the
main device moves the image. With a single mouse, the "XYZ mouse" function changes the height with the wheel. The
function applies while ["Move image with mouse"](../pestana-inicio/raton.md) is enabled; an
XYZ mouse's wheel also changes the height when that mode is off.

## Assign a function

1. Choose the device under "Mouse".
2. Choose its function under "Function".

| Function | What the device does |
|---|---|
| "XY mouse: moves the cursor" (default) | Pans the image; the wheel changes the zoom |
| "XYZ mouse: moves the cursor and the wheel changes its height" | Pans the image; the wheel raises and lowers the cursor |
| "Z mouse: horizontal movement changes the cursor height" | Its horizontal movement raises and lowers the cursor |
| "Z mouse: vertical movement changes the cursor height" | Its vertical movement raises and lowers the cursor |

A Z mouse does not pan the image. A device that is not connected appears as "(not connected)".

## Change the zoom with an XYZ mouse

When you choose "XYZ mouse", a notice below "Function" reminds you that the wheel no longer changes the zoom. To
change it:

- Click "Zoom in" or "Zoom out" in the ["Zoom"](../pestana-inicio/zoom.md) group.
- Press Page Down to zoom in or Page Up to zoom out. You can change these keys under
  ["Keyboard shortcuts"](atajos.md); the notice shows the assigned keys.
- Hold Shift and turn the wheel.

## Height steps per count

"Height steps per count" is enabled for a Z mouse. It specifies how much the height changes with each
mouse sensor count (the unit of movement sent by the device), in steps. One step is the
height change produced by one notch of the wheel. It accepts values from -100 to 100, inclusive; the default is 1.
A negative value reverses the direction.

## Wheel

| Situation | Wheel | Shift + wheel |
|---|---|---|
| XY mouse, with a pair | Zoom | Cursor height |
| XYZ mouse or Z mouse, with a pair | Cursor height | Zoom |
| No pair | Zoom | Zoom |

When the mouse is not captured, StereoSat cannot distinguish which mouse is sending wheel input: if one of the connected mice is
an XYZ mouse, the wheel on any of them changes the height.

The "Z speed" factor under ["Speed adjustments"](../pestana-inicio/raton.md) multiplies the height
change.

## Show the mouse capture message

"Show the mouse capture message", enabled by default, displays instructions over the image for ending
capture and temporarily releasing the mouse with Ctrl.
