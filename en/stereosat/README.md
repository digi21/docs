# StereoSat
<!-- id: stereosat -->
<!-- origen: 4ab35cd6ef81a965011817356cf86e282bf250a7 -->

StereoSat is a free viewer for stereo pairs of satellite images for Windows. A stereo pair consists of
two images of the same terrain taken from different positions. StereoSat reads the rational polynomial
coefficients (RPCs, the mathematical model that relates each pixel in an image to a point on the ground)
from both images, calculates the pair's geometry, and displays one image for each eye.

![StereoSat window with a pair open in anaglyph, the “Layers” panel on the left, and coordinates over the image](../images/stereosat-ventana.jpg)

## Requirements

- Windows 10 version 2004 (build 19041) or later, 64-bit.
- Graphics card compatible with Direct3D 11.
- Internet connection to open images from a web address, download the geoid grid, open maps, install
  extensions, and activate licenses.

The interface is available in German, Catalan, Spanish, Basque, Finnish, French, Galician, English, Italian, Portuguese, and Swedish.
StereoSat uses the Windows language and defaults to English if that language is not one of these nine.

## Parts of the window

| Part | Contents | Page |
|---|---|---|
| Ribbon | The “Home” tab and tabs for installed extensions | [“Home” tab](pestana-inicio/README.md) |
| Title bar | The “Create support ticket” button, the “Show the tutorial” button with a question mark, and the “Settings” button with a gear icon | [Settings](configuracion/README.md) |
| “Layers” panel | Loaded images and digital surface models | [“Layers” panel](panel-capas.md) |
| Image area, in the center | The image or stereo pair, and the cursor coordinates | [Getting started](primeros-pasos.md) |
| “Background tasks” panel | Progress of conversions, downloads, and calculations | [Background tasks](tareas-en-segundo-plano.md) |
| “Store” panel | Extension installation | [Store](tienda.md) |

StereoSat saves the panel positions when you close the window and restores them on startup.

## Help with the F1 key

The F1 key runs the `help` command, which opens the help page for the active interface item in your default browser,
in the interface language. For example:

- With the “Layers” panel active, F1 opens the help page for the “Layers” panel.
- With the settings window active, F1 opens the help page for the selected section.
- With a command dialog or panel open, F1 opens the help page for that command.
- With the “Home” tab selected and no other item active, F1 opens the help page for the “Home” tab.

If there is no help page for the active interface item, F1 opens this overview page. To use a different key, change
the shortcut for the `help` command in [Keyboard shortcuts](configuracion/atajos.md).

## Technical support

To ask Digi21 a question or report a problem, click the “Create support ticket” button
on the title bar, to the left of the question mark. See the steps in
[Report a problem](configuracion/acerca-de.md#report-a-problem).

## Contents

- [Getting started](primeros-pasos.md)
- [Opening images](abrir-imagenes.md)
- [“Layers” panel](panel-capas.md)
- [Digital surface models](modelos-digitales-de-superficies.md)
- [“Home” tab](pestana-inicio/README.md)
- [Command box](cuadro-de-comandos.md)
- [Background tasks](tareas-en-segundo-plano.md)
- [Store](tienda.md)
- [Settings](configuracion/README.md)
- [Extensions](extensiones/README.md)

## StereoSat files

| File or folder | Contents |
|---|---|
| `%APPDATA%\StereoSat\StereoSat.WinUI.configuracion.json` | Configuration settings |
| `%APPDATA%\StereoSat\StereoSat.WinUI.layout.xml` | Panel positions |
| `%LOCALAPPDATA%\StereoSat\` | The geoid grid, installed extensions and their data, and usage authorization |
| `%TEMP%\StereoSat.WinUI.log` | The error log; send it when reporting a problem |

For the version installed from Microsoft Store, Windows may redirect `%APPDATA%` and `%LOCALAPPDATA%` to
the application's data folder.
