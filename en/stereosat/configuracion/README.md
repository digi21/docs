# Settings
<!-- id: stereosat.config -->
<!-- origen: cabf59ab4fde6b7d166c65ea5c829da176cd7736 -->

The “Settings” window brings together StereoSat's options. Changes apply immediately and are
saved; there is no need to click a button to confirm them.

## Open the window

1. Click the gear-shaped “Settings” button on the title bar.

You can also run the “Settings…” command (`settings`) from the [command
box](../cuadro-de-comandos.md). The window opens at the first section.

![Settings window with the section menu and the “Stereoscopy” section](../../images/stereosat-configuracion.png)

## Sections

| Section | Contents |
|---|---|
| [“Stereoscopy”](estereoscopia.md) | The layout of the two images and north in the upper half |
| [“Coordinates”](coordenadas.md) | The coordinates displayed over the image |
| [“Virtual reality”](realidad-virtual.md) | The size and distance of the VR window |
| [“Side-by-side glasses”](gafas-lado-a-lado.md) | The monitor and layout for stereo glasses |
| [“Mice”](ratones.md) | Each mouse's role and the mouse capture message |
| [“Keyboard shortcuts”](atajos.md) | The shortcut for each command |
| [“Geoid”](geoide.md) | Downloading the EGM2008 geoid grid (the difference between ellipsoidal heights and heights above the geoid) |
| [“Licenses”](licencias.md) | Computer registration and extension licenses |
| [“About”](acerca-de.md) | The version, support, and third-party licenses |

Settings are saved in `%APPDATA%\StereoSat\StereoSat.WinUI.configuracion.json`. If you delete this
file while StereoSat is closed, the program starts with the default options.
