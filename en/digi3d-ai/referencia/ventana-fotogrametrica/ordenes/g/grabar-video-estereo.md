# RECORD\_STEREO\_VIDEO
<!-- id: grabar-video-estereo -->
<!-- origen: 0869cb99dada79112fb6c63654669b90ff1c5023 -->

Records what the photogrammetric window shows as an MP4 video file while you move around the model. The video uses the H.264 compression format and a constant frame rate. Each frame contains both eyes in one of these two stereoscopy types:

* **Full side-by-side** (SBS): the left-eye image takes the left half of the frame and the right-eye image takes the right half.
* **Red-cyan anaglyph**: a single image that combines both eyes with the Dubois method. Digi3D.AI encodes the left eye in the red channel and the right eye in the green and blue (cyan) channels. You see the image in 3D with glasses that have the red filter over the left eye and the cyan filter over the right eye.

The command starts the recording and ends. The photogrammetric window keeps recording while you move around the model, until you stop the recording. The command does not require a specific layout in the [Stereoscopy](/digi3d-ai/referencia/cuadros-de-dialogo/configuracion/ventana-fotogrametrica/estereoscopia.md) option or connected 3D glasses.

## Parameters

| Parameter number | Description | Optional |
| :--- | :--- | :--- |
| 1 | `output_file`: path of the output MP4 file. If the path has no extension, the command adds `.mp4`. If you specify a path, the command starts the recording and shows no dialog box.<br>`stop`: ends the recording and saves the video.<br>`cancel`: ends the recording and discards the video. A relative path named exactly `stop` or `cancel`, without folder or extension and regardless of case, is interpreted as the keyword and not as a path. To save a video with one of those names, type the full path or add the extension (`stop.mp4`) | Yes |
| 2 | `stereo_format`: stereoscopy type. `sbs` records full side-by-side and `anaglyph` records a red-cyan anaglyph. It is not case-sensitive | Yes |
| 3 | `width`: width of the video in pixels. With `sbs`, the width includes both eyes, so each eye takes half of it. It must be an even integer of at least 64 and no greater than 4096 | Yes |
| 4 | `height`: height of the video in pixels. It must be an even integer of at least 64 and no greater than 2304 | Yes |
| 5 | `fps`: frames per second. It must be 24, 25, 30, 50 or 60 | Yes |

With `stop` or `cancel` as parameter 1, the command ignores the other parameters. If you omit an optional parameter among numbers 2 to 5, the command uses the value that the command itself saved in the Windows registry of your user and, if there is none, the default value. If you omit `width` or `height`, the command uses the size saved for the stereoscopy type that `stereo_format` indicates. The command does not save in the registry the values that you specify as parameters.

Parameters are separated by spaces, tabs or the `=` sign. Enclose in double quotation marks a path that contains spaces.



| Command execution | Result |
| :--- | :--- |
| Without parameters and with no recording in progress in the window | Shows the configuration dialog box; if you accept it, shows the save file dialog box, and if you choose the file, starts the recording |
| Without parameters and with a recording in progress in the window | Ends the recording and saves the video |
| With a path as parameter 1 | Starts the recording without showing dialog boxes. If the window is already recording, it shows an error balloon |
| With `stop` | Ends the recording and saves the video. If the window is not recording, it shows the warning "The photogrammetric window is not recording any video." |
| With `cancel` | Ends the recording and discards the video. If the window is not recording, it shows the warning "The photogrammetric window is not recording any video." |

With the unattended interface (for example, the one a Python script uses), Digi3D.AI shows no dialog boxes: if you run the command without parameters and with no recording in progress with that interface, the command does not start any recording. With that interface, specify at least `output_file`.

### Examples:

```
RECORD_STEREO_VIDEO "C:\My videos\tour.mp4" sbs 3840 1080 30
RECORD_STEREO_VIDEO stop
```

## Notes

### Configuration dialog box

The **Record stereoscopic video** dialog box contains these controls:

| Control | Function |
| :--- | :--- |
| **Stereoscopy type** | Chooses between **Full side-by-side (SBS)** and **Red-cyan anaglyph** |
| **Width (pixels)** and **Height (pixels)** | Contain the width and the height of the video. Each arrow adds or subtracts 2 pixels to the value in the box, between 64 pixels and the smaller of these two maximums: the size that OpenGL allows on your graphics card and the video limit of 4096 × 2304 pixels. If the value you typed is odd, the arrow adds or subtracts 2 pixels and rounds the result down to the nearest even number |
| **Each eye: X × Y pixels** | Shows the size of the image of each eye. With full side-by-side, X is half the width; with anaglyph, X is the full width |
| **Frames per second** | List with 24, 25, 30, 50 and 60 |

The command keeps a size for each stereoscopy type: when you change the type, the **Width** and **Height** boxes show the size that corresponds to the new type. Press **F1** in the dialog box to open this page.

When you click **OK**, the command checks the values:

* If the width or the height is not a positive integer, it shows the message "Enter the width and the height as integer numbers of pixels." and moves the focus to the box with the invalid value.
* If the command cannot record the video with the specified configuration (for example, a size that exceeds the video limits), it shows the reason, which appears in the table of error messages, and the dialog box stays open.

### Default values and remembered values

| Value | Default |
| :--- | :--- |
| Stereoscopy type | Full side-by-side |
| Size with full side-by-side | 3840 × 1080 pixels (1920 × 1080 pixels per eye) |
| Size with red-cyan anaglyph | 1920 × 1080 pixels |
| Frames per second | 30 |

The command saves in the Windows registry of your user the stereoscopy type, the size of each type, the frames per second and the last folder where you saved a video. The command saves these values only when you choose the file in the save file dialog box. If you click **Cancel** in the configuration dialog box or in the save file dialog box, the command saves nothing. The values of this command are independent of those of [CAPTURE\_STEREO\_SBS](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/c/capturar-estereo-sbs.md).

If a width or a height saved in the registry is not even or falls outside the range from 64 to 16,384 pixels, both included, the command uses the default width or height of the type. If the saved frames per second are not 24, 25, 30, 50 or 60, the command uses 30.

### Save file dialog box and file name

If you run the command without parameters and with no recording in progress, the command opens a save file dialog box for MP4 videos. The dialog box suggests the name `Digi3D_YYYYMMDD_HHMMSS_SBS.mp4` with full side-by-side or `Digi3D_YYYYMMDD_HHMMSS_Anaglyph.mp4` with anaglyph, where YYYYMMDD and HHMMSS are the local date and time at which you ran the command. The dialog box opens in the last folder where you saved a video with this command or, if you have not saved any yet, in the Videos folder of your user. If you choose a file that already exists, the dialog box asks for confirmation before replacing it. If you click **Cancel**, the command does not start the recording.

### What happens when the recording starts

When it starts, the command checks the configuration, creates the H.264 encoder with Media Foundation (the Windows video technology) and a temporary file in the folder of the video, and draws the first frame. Then the command displays a balloon for 8 seconds with the text "Recording started in *path* (*width* × *height* pixels, *n* frames per second). To stop recording and save the video, press Enter (without Ctrl, Shift or Alt) in the main window or run RECORD\_STEREO\_VIDEO again." and ends. The recording continues in the photogrammetric window.

Until you end the recording and save the video, the file that you chose does not change: Digi3D.AI writes the video to the temporary file and replaces the chosen file with it when saving. If a file with that name already existed, it keeps its content until then. Each photogrammetric window records its own video.

If the command cannot start the recording, it displays an error balloon with the text "The recording could not be started in *path*: *reason*" and plays the error sound. The table of error messages shows the reasons.

### How the recording works

The frame rate of the video is the one you chose. Each time the photogrammetric window is drawn and, according to the clock of the recording, a new frame is due, the window also draws the scene off-screen with the size of the video and delivers the result to the encoder. If the scene does not change between two frames, the video repeats the previous frame, so the video keeps a constant frame rate. The duration of the video is the number of frames written divided by the frames per second.

The content and the framing of each frame are those of the image that [CAPTURE\_STEREO\_SBS](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/c/capturar-estereo-sbs.md) saves: the images, the entities, the index and the digital terrain model (DTM) points already projected, without the Windows cursor.

If the computer cannot read or encode the frames as fast as the recording requires, Digi3D.AI discards frames. The final balloon indicates how many it discarded.

### How to stop the recording

These actions end the recording and save the video:

* Press **Enter** without Ctrl, Shift or Alt with the focus in the main window. If several photogrammetric windows are recording, **Enter** ends the recording of each one of them. While any window is recording, **Enter** does not run the command assigned to that key. **Enter** does not stop the recording if the focus is in the command line of the status bar, in the editor of the coordinates bar, in a database editor, in the chat pane, in the editor of the Python pane or in a .NET pane. It does not stop it either if a modal dialog box is open or if the capture of a command name is active.
* Run the command again without parameters.
* Choose the menu item **Photogrammetric window/Record stereoscopic video...**, which appears checked while the window records.
* Run the command with the `stop` parameter.
* Close the photogrammetric window that is recording.

The command with the `cancel` parameter ends the recording and discards the video: Digi3D.AI deletes the temporary file, does not modify the chosen file and displays the balloon "Recording discarded: no file has been saved.".

When you save with **Enter**, with the command or with the menu, Digi3D.AI waits for the pending frames to be written, closes the MP4 file and displays for 8 seconds a balloon with the text "Stereoscopic video saved to *path* (*width* × *height* pixels, *duration* seconds, *n* frames).". If Digi3D.AI discarded frames, the balloon shows a warning icon and adds the text "*n* frames were discarded because no buffer was free to read the framebuffer (the image drawn off-screen) or to deliver the pixels to the recorder.". If it cannot close the file, it displays the error balloon "The recording could not be finished: *reason*".

When you close the photogrammetric window that is recording, Digi3D.AI saves the video and displays for 10 seconds the balloon "The stereoscopic video *path* has been saved (*width* × *height* pixels, *duration* s)." with the title "Stereoscopic video recording". If it cannot save the video, the balloon shows "The stereoscopic video could not be saved: *reason*".

### Encoder failure during the recording

If the encoder or the writing of the file fails while you record (for example, because the disk is full), Digi3D.AI stops the recording without waiting for a command from you and tries to save the video. Then it displays for 10 seconds an error balloon with the title "Stereoscopic video recording". The balloon contains the text "The stereoscopic video recording stopped because of an error: *reason*" and, on another line, the result of saving: "The stereoscopic video *path* has been saved (*width* × *height* pixels, *duration* s)." or "The stereoscopic video could not be saved: *reason*". If writing the frames failed, Digi3D.AI does not save the video and deletes the temporary file.

### Video limits

The video meets these limits, which correspond to level 5.2 of the H.264 encoder:

* The width and the height are even numbers of at least 64 pixels.
* The width does not exceed 4096 pixels and the height does not exceed 2304 pixels. With full side-by-side, the width includes both eyes, so each eye is at most 2048 pixels wide.
* The frames per second are 24, 25, 30, 50 or 60.
* The number of macroblocks per second does not exceed 2,073,600. A macroblock is a square of 16 × 16 pixels into which the encoder divides each frame. The number of macroblocks per second is ⌈width / 16⌉ × ⌈height / 16⌉ × frames per second, where ⌈x⌉ is the result of taking the smallest integer greater than or equal to x.

In addition, the size of the video cannot exceed the maximum that OpenGL allows on your graphics card, and it must fit in the free graphics memory. The framebuffer (the off-screen image in which each frame is drawn) contains both eyes side by side.

Examples of combinations of size and frames per second:

| Video size | Macroblocks per frame | Frames per second it supports |
| :--- | :--- | :--- |
| 1920 × 1080 (default anaglyph) | 8160 | 24, 25, 30, 50 and 60 |
| 3840 × 1080 (default side-by-side) | 16,320 | 24, 25, 30, 50 and 60 |
| 3840 × 2160 | 32,400 | 24, 25, 30, 50 and 60 |
| 4096 × 2304 | 36,864 | 24, 25, 30 and 50 |

### Error messages

| Message | Cause and solution |
| :--- | :--- |
| The sensor of the photogrammetric window does not support stereoscopy. | The sensor of the window does not support stereoscopy or the window shows a single image (monoscopic display). Run the command in a window that shows a stereo pair |
| The width and the height must be even numbers of at least 64 pixels. | The width or the height is odd or smaller than 64. Specify even values of 64 or more |
| The frames per second must be 24, 25, 30, 50 or 60. | Parameter 5 has another value. Specify one of the five values |
| The video exceeds the limits of the H.264 encoder: at most 4096 × 2304 pixels and 2,073,600 macroblocks (16 × 16 pixels each) per second. Reduce the size or the frames per second. | The width, the height or the frames per second exceed the limits of the previous section |
| The graphics card or its driver does not support the off-screen drawing that the capture needs (framebuffer objects and pixel buffer objects). | The graphics card or its driver cannot create the off-screen drawing. Update the graphics card driver |
| The requested size exceeds the OpenGL limits or the available graphics memory. The maximum allowed by the OpenGL limits is X × Y pixels; with little free graphics memory, the real maximum can be smaller. | The size of the video is larger than the maximum that OpenGL allows on your graphics card or than what fits in the free graphics memory. Reduce the width or the height |
| Windows cannot create an H.264 video encoder with this configuration. | Media Foundation cannot create the encoder with the chosen size and frames per second. Try a smaller size |
| The destination file cannot be created or written. | The folder does not exist, you have no permission to write in it or another program has locked the chosen file. Choose another path |
| The photogrammetric window is already recording a video. To stop recording and save the video, press Enter (without Ctrl, Shift or Alt) in the main window or run RECORD\_STEREO\_VIDEO again. | You ran the command with a path while the window was recording. Stop the recording before starting another one |
| The photogrammetric window is not recording any video. | You ran the command with `stop` or `cancel` and the window was not recording |
| The stereo\_format parameter must be sbs or anaglyph, and "*value*" was received. | Parameter 2 is neither `sbs` nor `anaglyph` |
| The *width*, *height* or *fps* parameter must be an integer, and "*value*" was received. | Parameter 3, 4 or 5 is not an integer |
| This version of the photogrammetric window cannot capture stereoscopic images or video. | The window in which you run the command does not offer stereoscopic recording |

With the configuration dialog box, the command shows the messages of the first six rows in an alert box when you click **OK**. With parameters, the command shows all the messages in a balloon. For the errors in the rows about the encoder, the destination file, the graphics card and the OpenGL limits, the balloon adds on another line the detail of the error in English, if there is one.

## Command characteristics

| Command type | [Immediate command](/digi3d-ai/referencia/ordenes/ordenes-no-interactivas.md) |
| :--- | :--- |
| Repeats automatically | No |
| Menu option | Photogrammetric window/Record stereoscopic video... |
| Toolbar | _This command has no associated toolbar button_ |
| Extension | Digi3D.CommonCommands.dll |
| Implementation | Native |
| Related variables | No related variables |
| Related commands | [CAPTURE\_STEREO\_SBS](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/c/capturar-estereo-sbs.md) |
| Internal name | {2177CD46-C6F7-4647-A65D-6A136F1D3912} |
