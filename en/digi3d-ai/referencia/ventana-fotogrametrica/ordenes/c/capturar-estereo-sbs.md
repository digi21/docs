# CAPTURE\_STEREO\_SBS
<!-- id: capturar-estereo-sbs -->
<!-- origen: ec9df4d07ad9b4bd93491ece3e3ab404be3856c7 -->

Saves what the photogrammetric window shows as a JPEG file, drawn off-screen with the width and height that you choose, in one of these two stereoscopy types:

* **Full side-by-side** (SBS): the JPEG contains the left-eye image in its left half and the right-eye image in its right half.
* **Red-cyan anaglyph**: the JPEG contains a single image that combines both eyes with the Dubois method. Digi3D.AI encodes the left eye in the red channel and the right eye in the green and blue (cyan) channels. You see the image in 3D with glasses that have the red filter over the left eye and the cyan filter over the right eye.

The command does not require a specific layout in the [Stereoscopy](/digi3d-ai/referencia/cuadros-de-dialogo/configuracion/ventana-fotogrametrica/estereoscopia.md) option or connected 3D glasses. The size of the file in pixels is the one you choose, not the size of the window.

## Parameters

| Parameter number | Description | Optional |
| :--- | :--- | :--- |
| 1 | `output_file`: path of the output JPEG file. If the path has no extension, the command adds `.jpg`. If you specify this parameter, the command shows no dialog box | Yes |
| 2 | `stereo_format`: stereoscopy type. `sbs` saves full side-by-side and `anaglyph` saves a red-cyan anaglyph. It is not case-sensitive | Yes |
| 3 | `width`: width of the file in pixels. With `sbs`, the width includes both eyes, so each eye takes half of it. It must be an even integer of at least 64 | Yes |
| 4 | `height`: height of the file in pixels. It must be an even integer of at least 64 | Yes |

Without parameters, the command shows the configuration dialog box and the save file dialog box. If you omit an optional parameter, the command uses the value that the command itself saved in the Windows registry of your user and, if there is none, the default value. If you omit `width` or `height`, the command uses the size saved for the stereoscopy type that `stereo_format` indicates. The command does not save in the registry the values that you specify as parameters.

Parameters are separated by spaces, tabs or the `=` sign. Enclose in double quotation marks a path that contains spaces.

With the unattended interface (for example, the one a Python script uses), Digi3D.AI shows no dialog boxes: if you run the command without parameters with that interface, the command saves no file. With that interface, specify at least `output_file`.

### Example:

```
CAPTURE_STEREO_SBS "C:\My captures\model 1.jpg" anaglyph 1920 1080
```

## Notes

### Configuration dialog box

The **Capture stereoscopic image** dialog box contains these controls:

| Control | Function |
| :--- | :--- |
| **Stereoscopy type** | Chooses between **Full side-by-side (SBS)** and **Red-cyan anaglyph** |
| **Width (pixels)** and **Height (pixels)** | Contain the width and the height of the file. Each arrow adds or subtracts 2 pixels to the value in the box, between 64 pixels and the maximum size that OpenGL allows on your graphics card for the chosen type. If the value you typed is odd, the arrow adds or subtracts 2 pixels and rounds the result down to the nearest even number |
| **Each eye: X × Y pixels** | Shows the size of the image of each eye. With full side-by-side, X is half the width; with anaglyph, X is the full width |

The command keeps a size for each stereoscopy type: when you change the type, the **Width** and **Height** boxes show the size that corresponds to the new type. Press **F1** in the dialog box to open this page.

When you click **OK**, the command checks the values:

* If the width or the height is not a positive integer, it shows the message "Enter the width and the height as integer numbers of pixels." and moves the focus to the box with the invalid value.
* If the command cannot capture the image with the specified configuration (for example, an odd size or a size larger than the OpenGL maximum), it shows the reason, which appears in the table of error messages, and the dialog box stays open.

### Default values and remembered values

| Value | Default |
| :--- | :--- |
| Stereoscopy type | Full side-by-side |
| Size with full side-by-side | 3840 × 1080 pixels (1920 × 1080 pixels per eye) |
| Size with red-cyan anaglyph | 1920 × 1080 pixels |

The command saves in the Windows registry of your user the stereoscopy type, the size of each type and the last folder where you saved a file. The command saves these values only when you choose the file in the save file dialog box. If you click **Cancel** in the configuration dialog box or in the save file dialog box, the command saves nothing. The values of this command are independent of those of [RECORD\_STEREO\_VIDEO](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/g/grabar-video-estereo.md).

If a width or a height saved in the registry is not even or falls outside the range from 64 to 16,384 pixels, both included, the command uses the default width or height of the type.

### Save file dialog box and file name

If you do not specify parameter 1, the command opens a save file dialog box for JPEG images. The dialog box suggests the name `Digi3D_YYYYMMDD_HHMMSS_SBS.jpg` with full side-by-side or `Digi3D_YYYYMMDD_HHMMSS_Anaglyph.jpg` with anaglyph, where YYYYMMDD and HHMMSS are the local date and time at which you ran the command. The dialog box opens in the last folder where you saved a capture with this command or, if you have not saved any yet, in the Pictures folder of your user. If you choose a file that already exists, the dialog box asks for confirmation before replacing it. If you click **Cancel**, the command saves no file.

With parameter 1, the command replaces without asking for confirmation any file that already exists at that path.

### Waiting for data to load

Before saving the file, the command draws the scene off-screen and waits for the visible data to load, for a maximum of 4 seconds from the first drawing:

* **With images**: after each drawing, the command checks whether any visible tile is still not loaded. A tile is a fragment of the image that Digi3D.AI loads separately. The command checks the tiles of the pyramid level of the capture, which is the version of the image whose resolution suits the size of the capture. If any is missing, it waits 100 milliseconds and draws again.
* **With sensors that draw by themselves** ([PointCloud](/digi3d-ai/referencia/ventana-fotogrametrica/sensores/point-cloud.md), [3D models](/digi3d-ai/referencia/ventana-fotogrametrica/sensores/modelos-3d.md) and [Stereoscopic Orthophoto](/digi3d-ai/referencia/ventana-fotogrametrica/sensores/ortofoto-estereoscopica.md)): after each drawing, the command waits 150 milliseconds and asks the sensor whether it has data pending to load. With the PointCloud sensor, the command draws again only if the previous drawing added newly loaded nodes: if reading a node takes longer than one drawing, for example with a remote cloud, the image may be saved with less detail and without a warning.

The command saves the image of the last drawing when no data is missing or when 4 seconds have elapsed. If data is still missing after 4 seconds, the final balloon shows a warning icon and adds the text "When the wait of 4 seconds ended, some visible tiles were still not loaded, so parts of the image may be missing. Capture the image again once the tiles are loaded.". In that case, repeat the capture when loading finishes.

### Image content

The image contains what the window draws for each eye: the images, the entities, the index and the digital terrain model (DTM) points that the window shows. It does not contain the Windows cursor. The capture does not start the background projection of DTM points: it contains only the points that were already projected.

With the images of the window, the framing of each eye keeps the center and the vertical extent that the window shows when you run the command. The horizontal extent depends on the ratio between the width and the height of each eye in the file.

### Saved file and messages

The file is saved with JPEG quality 95. It contains the Exchangeable Image File Format (EXIF) metadata `DateTime`, with the local date and time at which you ran the command, and `Orientation`, with the value 1.

When it finishes, the command prints a message and displays a balloon with the text "Stereoscopic image saved to *path* (*width* × *height* pixels).". If it cannot save the file, it displays an error balloon with the text "The stereoscopic image could not be saved to *path*: *reason*" and plays the error sound. For failures that have no reason in the following table (for example, a destination folder that does not exist), the reason is the text of the error in English.

### Error messages

| Message | Cause and solution |
| :--- | :--- |
| The sensor of the photogrammetric window does not support stereoscopy. | The sensor of the window does not support stereoscopy or the window shows a single image (monoscopic display). Run the command in a window that shows a stereo pair |
| The width and the height must be even numbers of at least 64 pixels. | The width or the height is odd or smaller than 64. Specify even values of 64 or more |
| The graphics card or its driver does not support the off-screen drawing that the capture needs (framebuffer objects and pixel buffer objects). | The graphics card or its driver cannot create the off-screen drawing. Update the graphics card driver |
| The requested size exceeds the OpenGL limits or the available graphics memory. The maximum allowed by the OpenGL limits is X × Y pixels; with little free graphics memory, the real maximum can be smaller. | The size of the file is larger than the maximum that OpenGL allows on your graphics card or than what fits in the free graphics memory. Reduce the width or the height |
| The stereo\_format parameter must be sbs or anaglyph, and "*value*" was received. | Parameter 2 is neither `sbs` nor `anaglyph` |
| The *width* or *height* parameter must be an integer, and "*value*" was received. | Parameter 3 or 4 is not an integer |
| This version of the photogrammetric window cannot capture stereoscopic images or video. | The window in which you run the command does not offer stereoscopic capture |

With the configuration dialog box, the command shows the messages of the first four rows in an alert box when you click **OK**. With parameters, the command shows all the messages in an error balloon.

### XREAL glasses and XREAL Beam Pro

You can copy the full side-by-side JPEG to an XREAL Beam Pro to view the captured image in 3D with XREAL glasses, without a computer. The Beam Pro gallery displays in 3D the JPEG files whose name contains `SBS`, without requiring you to press the gallery's **3D** button. If you change the suggested name, keep `SBS` in it; otherwise, press the gallery's **3D** button to view the image in 3D. To choose the layout for 3D glasses, see the [Full screen](/digi3d-ai/referencia/ventana-fotogrametrica/pantalla-completa.md) page.

## Command characteristics

| Command type | [Immediate command](/digi3d-ai/referencia/ordenes/ordenes-no-interactivas.md) |
| :--- | :--- |
| Repeats automatically | No |
| Menu option | Photogrammetric window/Capture stereoscopic image... |
| Toolbar | _This command has no associated toolbar button_ |
| Extension | Digi3D.CommonCommands.dll |
| Implementation | Native |
| Related variables | No related variables |
| Related commands | [RECORD\_STEREO\_VIDEO](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/g/grabar-video-estereo.md) |
| Internal name | {98A4F191-66AD-4847-B108-7B1AD6553A9C} |
