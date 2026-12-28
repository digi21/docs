# Settings
<!-- id: lop.configuration -->
<!-- origen: b8a8afff135b553e28f6019ac8aad7a75a9532ec -->

The **Settings** window gathers the settings of Lot Of Points. Open the window with the **Settings** button in the title bar and choose a section in the menu on the left. `F1` in the window opens this page, except in the sections that have their own help page.

## Mouse

| Setting | Default | What it adjusts |
|---|---|---|
| **Rotating speed** | 0.1 | Degrees the camera turns for each pixel dragged. |
| **Camera advance per notch** | 0.15 | Fraction of the distance to the target that the camera covers with each wheel notch. |

The section has a list for the action of pressing each button (left, middle and right) and for double-clicking with each button, outside a spherical photo and inside a spherical photo. The possible actions are **Do nothing**, **Moving the camera**, **Rotating the camera**, **Orbit**, **Move the camera to the target (localized point or sphere).** and **Snap**.

The default values are:

| Gesture | Outside a spherical photo | Inside a spherical photo |
|---|---|---|
| Left button | Orbit | Rotating the camera |
| Middle button | Rotating the camera | Rotating the camera |
| Right button | Moving the camera | Rotating the camera |
| Double-click with the left button | Move the camera to the target | Move the camera to the target |
| Double-click with the middle or right button | Do nothing | Do nothing |

## Keyboard shortcuts

The section assigns key combinations to commands:

1. Click the **Combination** box and press the keys. For a two-step shortcut, press the second combination next.
2. Type in the **Command** box to search for the command.
3. Click **Assign**. If the combination already belongs to another command, Lot Of Points asks for confirmation before replacing the assignment.

The table shows the **Command**, **Identifier**, **Shortcut** and **Source** columns.

## Camera animations

| Setting | Default | What it adjusts |
|---|---|---|
| **Seconds of animation time** | 0.3 | Minimum duration of the camera animation. With 0, the camera moves to the destination without animation. |
| **Seconds of the longest animation** | 2 | Maximum duration. Lot Of Points calculates the duration from the distance travelled. |
| **Invert axes** (**Move camera**, **Rotating the camera** and **Orbit**) | Off | Reverses the direction of the movement of the corresponding command. |
| **Center the orbiting point on the screen** | Off | Brings the pivot point to the center of the screen when orbiting. |
| **Distance to the selected point at which the camera is to be positioned** | 10 cloud units | Distance left between the camera and the target point by the commands that move the camera closer to a point. |
| **Zoom to fit the geometry or the content represented by the Layers panel item in the view** | Off | When centering a geometry or an item of the **Layers** pane, moves the camera closer or farther until the content fits in the view. When off, keeps the distance to the center of the content. |
| **Motion speed (W-A-S-D)** | 1 cloud unit | Distance the camera advances with each press of `W`, `A`, `S` or `D`. |

## SpaceMouse

Settings of the SpaceMouse, a device for moving the camera in three dimensions.

| Setting | Default | What it adjusts |
|---|---|---|
| **Motion speed** | 0.01 | Cloud units for each unit reported by the device. |
| **Speed based on distance** | Off | Replaces the fixed speed with the relative speed. |
| **Relative motion speed** | 0.0002 | Fraction of the reference distance that the camera moves for each device unit. The reference distance is measured from the camera to the point at the center of the viewer or, if there is no point, to the center of the document. |
| **Rotating speed** | 0.01 | Degrees for each unit reported by the device. |
| **Ignore translation**, **Ignore pitch** and **Ignore yaw** | Off | Lot Of Points does not apply to the camera, respectively, the translation, the up and down rotation or the left and right rotation sent by the device. |

## Viewing a spherical photograph

| Setting | Default | What it adjusts |
|---|---|---|
| **Field of view change with the wheel** | 0.01 | Degrees the field of view changes for each unit reported by the wheel; a notch usually reports 120 units. |
| **When you exit the photo, the previous zoom is restored** | Off | Restores the field of view that the camera had when entering the photo. |
| **Thumbnail height of spherical images** | 200 pixels | Applied when a cloud is opened. |
| **Height of spherical images** | 4096 pixels | Applied when a cloud is opened. |

## Virtual reality headset

| Setting | Default | Range | What it adjusts |
|---|---|---|---|
| **Maximum points per eye** | 2,000,000 | 250,000 to 8,000,000 | Maximum number of points that Lot Of Points draws for each eye. |
| **Automatic number of tiles** | On | | Adjusts the tiles (blocks of points) per eye according to the drawing time. |
| **Samples per pixel** | 4 | 1, 4 or 8 | Smoothing of edges; applied when the next session starts. |
| **Movement mode** | Teleport | **Teleport** or **Free movement** | How you move with the controllers. |
| **Turn mode** | Fixed steps | **Fixed steps** or **Continuous** | How you turn with the joysticks. |
| **Step angle (degrees)** | 30 | 15 to 90 | Angle of each fixed-step turn. |
| **Continuous turn speed (degrees per second)** | 60 | 10 to 180 | Maximum speed of the continuous turn. |
| **Free movement speed (metres per second)** | 1.5 | 0.1 to 20 | Maximum speed; it doubles with the left joystick pressed. |
| **Darken image edges** | On | | Darkens the edges during free movement and continuous turning. |
| **Invert the orbit axes with the joystick** | Off | | Reverses the orbit rotations of the right joystick. |
| **Ray cone half-angle (degrees)** | 1.5 | 0.5 to 5 | Width of the point search of the right controller. |

The ranges in the table include both ends.

## Side-by-side glasses

| Setting | Default | What it adjusts |
|---|---|---|
| **Glasses monitor** | **Automatic** | Monitor on which the window with both eyes opens; applied when glasses mode starts. |
| **Eye layout** | **Full SBS (full width)** | SBS means side by side. **Half SBS** compresses the image for each eye to half its width. |
| **Eye separation (m)** | 0.063 | Distance between the cameras of the two eyes, from 0.001 to 100 metres, both inclusive. |

## Digitizing

| Setting | Default | What it adjusts |
|---|---|---|
| **Open the attributes panel when a drawing tool starts** | On | Opens the attributes pane when a drawing tool is activated. |
| **Colour of the selection volume** | | Color of the sphere, cylinder or box of the [selection tools](pestanas/seleccion/README.md). |

## AI assistant

For each artificial intelligence (AI) provider, the section has the **URL** (base address of the programming interface of the provider) and the **API key**. API means application programming interface. If the URL is empty, Lot Of Points uses the provider's default URL.

| Setting | Default | What it adjusts |
|---|---|---|
| **Show the Python code the assistant runs** | Off | Shows in the chat the code and the output of the code. |
| **Show the token counter** | Off | Shows the number of tokens (units of text) processed by the model. |
| **Confirm dangerous operations** | On | Asks for confirmation before deleting or classifying points, writing or deleting files, running programs or accessing the network. |
| **Allow internet access** | On | Lets the assistant search the web and download pages. |
| **Consult the software development kit (SDK) examples** | On | Lets the assistant read the programming examples. |
| **MCP server**: **Enabled** | Off | Starts the MCP (Model Context Protocol) server for clients on the computer. |
| **Port** | 4458 | Port of the server, which only accepts connections from the computer itself. |
| **Token** | | The **Regenerate** button creates a new token to authenticate clients. |
| **Claude Code** | | The **Copy** button copies the command that registers the server in Claude Code. |

## Extensions and algorithm parameters

The **Extensions** section appears when there are commands from installed extensions, and lets you enable or disable each extension and each command. The algorithms and commands that declare parameters add their own sections.

## Layer schemas

The section edits layer schemas: the tables, the fields, the allowed values, the codes and the point label of each table. The **Add measurement tables** button adds the measurement tables to the schema and the **Save** button saves the changes.

## Licenses

The section shows the license status of the computer and the licensed modules, and lets you register the computer and renew the authorization to use the software on lotofpoints.xyz.

## About

The section shows information about Lot Of Points, the help and support links, the credits and the option **Offer to send error reports when Lot Of Points starts**.
