# “Stereo viewing” group
<!-- id: stereosat.group.stereo-viewing -->
<!-- origen: 9f0f746daf1211af3a1984c07d5663a2af75835f -->

The “Stereo viewing” group, on the right of the “Home” tab, contains controls for the central mark, stereo
glasses, and the virtual reality window. Choose the image layout in the main window under
[“Stereoscopy”](../configuracion/estereoscopia.md).

## Floating mark

The “Floating mark” is the mark at the center of each eye's view when a pair is open. It indicates the cursor's
position. The button opens a panel.

1. Under “Shape”, choose “Cross” (the default), “X”, “Small dot”, “Medium dot”, or “Large dot”
   (circles with diameters of 3, 5, and 9 pixels).
2. Choose a color under “Color”. The default color is yellow.
3. Click “Reset” to return to the yellow cross.

StereoSat saves the shape and color.

## SBS Stereo

SBS (side-by-side) is the format used by glasses and 3D monitors that receive the two images
next to each other. Windows must detect the glasses as a second monitor.

1. Connect the glasses.
2. Click “SBS Stereo”. StereoSat opens a full-screen window on the glasses monitor, with the
   left image in the left half and the right image in the right half.
3. Click “SBS Stereo” again to close the window.

The mouse and keyboard control the main window. The button's arrow opens two entries:

| Entry | Effect |
|---|---|
| “Full SBS (no horizontal compression)” | Each eye's image occupies half the window width without horizontal compression |
| “Half SBS (50% horizontal scale)” | Each image is compressed to half its width, and the glasses stretch it |

Choose the option configured on your glasses. With Full SBS, the monitor must be at least twice as wide
as it is tall; otherwise, StereoSat shows a warning. Choose the monitor under
[“Side-by-side glasses”](../configuracion/gafas-lado-a-lado.md).

| Message | Cause |
|---|---|
| “Windows detects only one monitor. …” | The glasses are not connected as a second monitor |
| “The glasses monitor has disconnected …” | The monitor has disconnected or the window has moved to another monitor |

## VR window

With a virtual reality (VR) headset and an OpenXR runtime (the Khronos standard for virtual reality), “VR
window” displays the pair with depth in a flat window fixed in place in the room. For example, you can use a
Meta Quest headset connected to the computer with Link.

1. Connect the VR headset and open its manufacturer's software. With a Meta Quest headset, start Link in the
   headset.
2. Click “VR window”.
3. Control StereoSat using the mouse and keyboard in the main window.
4. Click “VR window” again to end the virtual reality session.

The “Recenter VR window” entry under the button's arrow, available while the session is running, places the
window in front of your head again. Adjust the size, distance, and option to see the room
around you (passthrough) under [“Virtual reality”](../configuracion/realidad-virtual.md). The
VR window and the side-by-side glasses window cannot run at the same time: opening one closes the other.

| Message | What to do |
|---|---|
| “No OpenXR runtime is available. …” | Install the headset's software and activate its OpenXR runtime |
| “The OpenXR runtime does not find a headset. …” | Connect the headset and check that its software detects it |

## Commands without buttons

Run these from the [command box](../cuadro-de-comandos.md) or with a keyboard shortcut.

| Command | Default shortcut | Effect |
|---|---|---|
| “North in upper half” | None | Turns the 180° rotation on or off (see [“Stereoscopy”](../configuracion/estereoscopia.md)) |
| “Raise right image” | Shift + Page Up | Moves the right eye's image up by 1 screen pixel |
| “Lower right image” | Shift + Page Down | Moves the right eye's image down by 1 screen pixel |

The last two correct vertical parallax, the vertical displacement between the two images that prevents
them from fusing into a view with depth. They require an open pair and repeat while you hold down the key. The correction is
not saved.
