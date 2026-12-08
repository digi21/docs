# CAPTURE\_STEREO\_SBS
<!-- id: capturar-estereo-sbs -->
<!-- origen: c3d4d774380789ffaca5b2f97e735669b4214e3f -->

Saves what the photogrammetric window shows as a full side-by-side (Full SBS) JPEG file: the left-eye view in the left half of the JPEG and the right-eye view in the right half.

## Parameters

| Parameter number | Description | Optional |
| :--- | :--- | :--- |
| 1 | Path of the output JPEG file. If omitted, the command opens a dialog box to choose the file | Yes |

## Notes

The command captures what the photogrammetric window shows when you run it. The [Stereoscopy](/digi3d-ai/referencia/cuadros-de-dialogo/configuracion/ventana-fotogrametrica/estereoscopia.md) option must have one of these values:

* **Stereoscope or full 3D side-by-side (Full SBS)**: the JPEG has the size of the photogrammetric window's client area.
* **Half-width 3D side-by-side (Half SBS)**: Digi3D.AI repeats each pixel column twice, so the JPEG is twice as wide as the client area and has the same height as the client area.

With any other value of the Stereoscopy option, the command displays a balloon stating that you must select **Stereoscope or full 3D side-by-side (Full SBS)** or **Half-width 3D side-by-side (Half SBS)**, and saves no file. If the photogrammetric window shows a single image (monoscopic display), the command displays a balloon stating that there is no stereo image to capture, and saves no file.

The file is saved with JPEG quality 95. It contains the Exchangeable Image File Format (EXIF) metadata `DateTime`, with the local date and time of the capture, and `Orientation`, with the value 1. When it finishes, the command displays a balloon and prints a message with the file path and its size in pixels. If it cannot save the file, it displays a balloon with the path and the reason.

### File name

If you omit parameter 1, the command opens a dialog box to save the file. The dialog box suggests the name `Digi3D_YYYYMMDD_HHMMSS_SBS.jpg`, where YYYYMMDD and HHMMSS are the local date and time of the capture. The dialog box opens in the last folder where you saved a capture with this command or, if you have not saved any captures with this command, in your user's Pictures folder. If you click **Cancel**, the command saves no file.

### XREAL glasses and XREAL Beam Pro

You can copy the JPEG to an XREAL Beam Pro to view the captured image in 3D with XREAL glasses, without a computer. The Beam Pro gallery displays in 3D the JPEG files whose name contains `SBS`, without requiring you to press the gallery's **3D** button. If you change the suggested name, keep `SBS` in it; otherwise, press the gallery's **3D** button to view the image in 3D. To choose the layout for 3D glasses, see the [Full screen](/digi3d-ai/referencia/ventana-fotogrametrica/pantalla-completa.md) page.

### Image content

The image contains what Digi3D.AI draws in the photogrammetric window before displaying that content on screen: the images, the index and the entities. It does not contain the Windows cursor. It also does not contain the digital elevation model (DEM) points that background projection calculates after drawing the captured image; it does contain the DEM points that were already projected.

## Command characteristics

| Command type | [Immediate command](/digi3d-ai/referencia/ordenes/ordenes-no-interactivas.md) |
| :--- | :--- |
| Repeats automatically | No |
| Menu option | Photogrammetric window/Capture side-by-side stereo image... |
| Toolbar | _This command has no associated toolbar button_ |
| Extension | Digi3D.CommonCommands.dll |
| Implementation | Native |
| Related variables | No related variables |
| Related commands | No related commands |
| Internal name | {98A4F191-66AD-4847-B108-7B1AD6553A9C} |
