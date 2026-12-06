# 3D models
<!-- id: modelos-3d -->
<!-- origen: 29bcca32a9f89df66594592bd41a58c28bd0f788 -->

The 3D models sensor displays OBJ meshes and 3D Tiles tilesets in stereo and supports measurements on their surface. Two virtual cameras separated by the base set in the pane generate the two images of the stereo pair. The model is not formed from real images, and the camera can be placed at any point in space and aimed in any direction.

The sensor draws with OpenGL 3.3. The Digi3D.AI installer installs it with the **3D models sensor** component.

## Models the sensor loads

A project can combine these two types of model:

* **OBJ meshes**: `.obj` files (Wavefront format) on the local disk. An OBJ mesh cannot be loaded from a URL.
* **3D Tiles tilesets**: `.json` files (3D Tiles 1.0 and 1.1) on the local disk, or `http` and `https` URLs of a `.json` file. A tileset is a tree of tiles; each tile points to the file that contains its geometry. Digi3D.AI loads only the tiles needed for the current view.

### OBJ meshes

Digi3D.AI reads from the `.obj` file the vertices (`v`), the texture coordinates (`vt`), and the faces (`f`), and splits each face into triangles. It also reads the materials: `mtllib` names the `.mtl` file and `usemtl` the material of each group of faces. From the `.mtl` file it uses the diffuse color (`Kd`, which is 0.8 gray if the material does not define it) and the diffuse texture (`map_Kd`). It decodes textures with stb_image (among other formats, JPEG and PNG) and with libwebp (WebP).

If Digi3D.AI cannot find or read the `.mtl` file or a texture, it displays no message: it draws the affected group of faces with the diffuse color and without texture. Digi3D.AI discards groups without triangles. If the file has no triangles, the sensor does not open it and displays the message "The OBJ mesh ... contains no triangles.".

Digi3D.AI adds to the vertex coordinates an origin that it takes, in this order, from:

1. The last valid `# origen X Y Z` comment in the `.obj` file.
2. The first uncommented line with three numbers in the `<name>_origen.txt` file, in the folder of the `.obj`, where `<name>` is the name of the `.obj` without its extension.
3. The origin (0, 0, 0), if neither exists.

If `<file.obj>.transform.json` exists in the same folder as the `.obj` file, Digi3D.AI reads that JSON file and applies to each "origin + vertex" position the 4x4 matrix in the `matrix` field. The field contains 16 numbers, in row order, and the matrix must describe a rotation, a uniform scale and a translation. With the transformation, the file origin is incorporated into the coordinates that result from the matrix. Digi3D.AI does not reproject OBJ meshes: it considers their coordinates, with or without a matrix, to be expressed in the project coordinate reference system (CRS). The `crs_wkt` field of the file, if present, is ignored. If the `.transform.json` file cannot be read or the matrix is not valid, the sensor does not open the mesh and displays the message in the [Errors when opening the model](#errors-when-opening-the-model) table.

### 3D Tiles tilesets

Digi3D.AI supports these elements of a tileset:

* **Tile content**: the `content` property (also `content.url` in 3D Tiles 1.0) or the `contents` list. The content can be a `.glb` file (binary glTF 2.0), a `.b3dm` file (*Batched 3D Model* of 3D Tiles 1.0, which contains a `.glb`), or an external `.json` tileset. Digi3D.AI recognizes a `.b3dm` by the first four bytes of the content (`b3dm`).
* **Bounding volumes**: `box`, `region`, and `sphere`.
* **Refinement**: `REPLACE` (the child tiles replace the tile) and `ADD` (the child tiles are drawn together with the tile). A tile without `refine` uses the one of its parent tile; the root must declare `refine`.
* **Transformations**: the `transform` property of each tile, accumulated with those of its parent tiles.
* **glTF up axis**: in 3D Tiles 1.0, `asset.gltfUpAxis` (`Y` if missing); in 3D Tiles 1.1, always `Y`.

Digi3D.AI ignores `viewerRequestVolume`, `metadata`, `extras`, and the extensions that the tileset does not declare as required. It does not support these cases:

* A tileset with a non-empty `extensionsRequired` or with implicit tiling (`implicitTiling`).
* Content in `.i3dm`, `.pnts`, `.cmpt`, or `.gltf` format.
* A `.glb` whose `extensionsRequired` contains an extension other than `KHR_materials_unlit`, `KHR_mesh_quantization`, `EXT_texture_webp`, and `CESIUM_RTC`.

From a `.glb`, Digi3D.AI draws only triangle primitives. From the materials it uses the base color (`baseColorFactor` and `baseColorTexture` with `texCoord` 0). With `alphaMode` `MASK`, it discards the fragments whose alpha is less than `alphaCutoff`; with the other alpha modes, it draws the material as opaque. The models are drawn without lighting: the color of each pixel is the texture color multiplied by the diffuse color of the material.

When the content of a tileset cannot be loaded, Digi3D.AI counts the failure in **Load errors** in the pane and keeps drawing the other tiles. Digi3D.AI does not request a content again if the error is "not found" (HTTP 404 or 410), "access denied", or "maximum size exceeded". With other read errors, it requests the content again after a wait, up to 5 consecutive failures.

## Creating the model

In the [Photogrammetric sensors](../../cuadros-de-dialogo/nuevo-proyecto/sensores-fotogrametricos.md) tab of the **New project** dialog box, when you select **Create a new photogrammetric model file** and choose **3D models** in **Sensor type**, the **Sensor properties** section shows these properties. The [Create model](../../cuadros-de-dialogo/crear-modelo.md) dialog box shows the same properties.

| Property | Description |
|---|---|
| **3D model files** | OBJ meshes (`.obj`) and 3D Tiles tilesets (`tileset.json`) to load. The property button opens a multiple-file selection dialog box with the filter **3D models (\*.obj; \*.json)**. You can also type the paths separated by semicolons. When you confirm the file selection, Digi3D.AI replaces all the text of the property with the paths of the selected files, separated by semicolons. |
| **3D Tiles tileset URLs** | Addresses (`https://...`) of the 3D Tiles tilesets to load, separated by semicolons. Digi3D.AI saves the address in the project with its query, including the shared access signature (SAS) if it has one. |

Each of the two properties accepts local file paths and URLs. Digi3D.AI deduces the type of each model from the extension of its path, ignoring case: `.json` is a tileset and `.obj` is an OBJ mesh. In a URL, the extension is that of the last path segment, without the query.

To create a model:

1. Select the local files in **3D model files**. Type the addresses of the remote tilesets in **3D Tiles tileset URLs**, for example:

   ```
   https://servidor.example/tilesets/ciudad/tileset.json?sv=2024-01-01&sig=...
   ```

2. Click **OK** (in the Create model dialog box, **Create**). Digi3D.AI checks the models, displays the dialog box for selecting the coordinate reference system (see [Coordinate reference system](#coordinate-reference-system)), and creates the model file. With **OK**, it also opens the photogrammetric window.

When you click **OK** in **New project** or **Create** in **Create model**, Digi3D.AI connects to the server of each URL to read its `tileset.json` and reads the root tile of each tileset. If a check fails, it displays a message, the dialog box remains open, and the model file is not created. Digi3D.AI stops at the first check that fails and goes through the models in this order: first those in **3D model files** and then those in **3D Tiles tileset URLs**. The following table shows the messages.

| Condition | Message |
|---|---|
| There is no file or URL. | "Specify at least one local 3D model file or 3D Tiles tileset URL." |
| Windows does not create or configure the HTTP session needed to read a URL. | "Windows cannot create or configure the HTTP session needed to read tilesets from a URL." |
| A URL is not valid. | "The URL ... is not valid." |
| The path of a URL does not end in `.json`. | "The remote model ... must be configured as a 3D Tiles tileset, and its URL path must have the .json extension. OBJ meshes must be local files." |
| The server denies access (HTTP 401 or 403). | "The server has denied access to .... Check the shared access signature (SAS) of the URL and whether it has expired." |
| The server cannot find the file (HTTP 404 or 410). | "The server cannot find ... (HTTP 404 or 410)." |
| The connection fails, is interrupted, or times out. | "The connection to the server failed, was interrupted or timed out while reading .... Check the network connection and the proxy configuration." |
| The server returns an unexpected or incomplete response. | "The server returned an unexpected or incomplete response for ...." |
| The file exceeds the maximum size (8 MiB for a tileset). | "... is larger than the maximum size that can be read: 8 MiB for a tileset and 64 MiB for a .glb file or one of its resources." |
| Another failure when reading the `tileset.json` of a URL. | "The tileset file ... cannot be read." |
| A local file does not exist. | "The file ... does not exist." |
| The extension of a local file is neither `.obj` nor `.json`. | "The file ... is neither an OBJ mesh (.obj) nor a 3D Tiles tileset (.json)." |
| A tileset cannot be read as a 3D Tiles tileset. | "The file ... could not be read as a 3D Tiles tileset. Check that it is accessible, contains a valid tileset and does not exceed 8 MiB." |
| The project combines tilesets in geocentric coordinates with tilesets in other coordinates. | "A project cannot combine tilesets in geocentric coordinates with tilesets in other coordinates. Create a separate project for each coordinate type." |
| The selected reference system does not use meters on one of its three axes. | "The coordinate reference system must use metres on each of its three axes." |
| Digi3D.AI cannot create the transformation from geocentric coordinates (EPSG:4978) to the selected system. | "The transformation from geocentric coordinates (EPSG:4978) to the selected coordinate reference system cannot be created: ..." |

If you close the reference system selection dialog box without choosing a system, Digi3D.AI does not create the model and displays no message. The messages show URLs without the query, so that the shared access signature is not displayed.

## Coordinate reference system

The model saves a coordinate reference system (CRS) that Digi3D.AI uses for the cursor and camera coordinates. When the model is created, Digi3D.AI displays the **Coordinate reference system of the 3D models** dialog box, with a proposed system, and the CRS that you confirm is saved in the model file. The CRS must have three axes, and all three must use the meter as their unit.

Digi3D.AI classifies each tileset by the center of the bounding volume of its root tile:

* **In geocentric coordinates** (EPSG:4978, WGS84): the center is at a distance from the center of the Earth between 6,350,000 and 6,400,000 meters, both included. Digi3D.AI transforms the tileset coordinates to the model CRS through the chain EPSG:4978, EPSG:4979 (3D geographic), and the selected CRS, which can be a compound CRS (horizontal plus vertical).
* **In other coordinates**: Digi3D.AI considers that the tileset coordinates are already in the CRS you select and does not transform them. OBJ meshes follow the same rule.

A project cannot combine tilesets of the two classes. OBJ meshes do not count for this rule.

### Proposed system

With tilesets in geocentric coordinates, Digi3D.AI proposes a compound CRS from the position of the center of the first geocentric tileset:

| Zone of the tileset center | Proposed horizontal CRS | Proposed vertical CRS |
|---|---|---|
| Canary Islands | REGCAN95 / UTM 28N (EPSG:4083) | The one associated with the nearest island rectangle (EPSG:9395 to 9401) |
| Balearic Islands | ETRS89 / UTM 31N (EPSG:25831) | The one associated with the nearest island rectangle (EPSG:9392 to 9394 and 10352) |
| Peninsular Spain | ETRS89 / UTM of the zone (EPSG:25829 to 25831) | Alicante height (EPSG:5782) |
| ETRS89 zone | ETRS89 / UTM of the zone (EPSG:25828 to 25837) | EGM2008 (EPSG:3855) |
| Rest of the world | WGS84 / UTM north (EPSG:326zz) or south (EPSG:327zz) | EGM2008 (EPSG:3855) |

The zones are defined with approximate polygons and rectangles; always confirm or change the proposed system.

Without tilesets in geocentric coordinates, Digi3D.AI proposes the system of the first `.prj` file that has content. The `.prj` file of a local model is in the same folder as the model file and has the same name without its extension, with the `.prj` extension. Digi3D.AI obtains the URL of the `.prj` file of a remote model by replacing with `.prj` the extension of the last segment of the model URL path and keeping the query; Digi3D.AI reads that file only if it is at most 1 MiB. If no model has a `.prj`, or if Digi3D.AI cannot create the proposal for geocentric coordinates, it proposes a local system (Local horizontal + Local vertical). The label of the unknown system in the dialog box is **Unknown**.

### Coordinate transformation

When the model is created, Digi3D.AI checks that a transformation exists from EPSG:4978 to the selected CRS, without displaying the operation selection dialog box. If it cannot create the transformation with the first operation in the list, it tries the next one, until the list is exhausted.

When the model is opened, if several operations are possible and none is stored, Digi3D.AI displays the transformation selection dialog box. If you select **Always use this transformation**, Digi3D.AI saves the choice in the `Código2` value of the `HKEY_CURRENT_USER\Software\Digi21\Digi3D.NET\App\TransformacionesMemorizadas\<origin>\<destination>` key and does not show the transformation selection dialog box again for that source and destination CRS pair. See [Stored transformations](../../cuadros-de-dialogo/transformaciones-memorizadas.md). If Digi3D.AI runs with an unattended interface (without displaying dialog boxes), it uses the stored operation; if there is none, it does not open the model and displays the message "The 3D models cannot be opened without choosing the coordinate transformation. Open the 3D models in Digi3D in interactive mode and select the coordinate transformation.".

## Model file name

The sensor proposes `SensorModelos3D.d3d` as the model file name. You can type another name in the **.d3d file name** field of the [Create model](../../cuadros-de-dialogo/crear-modelo.md) dialog box or of the [Photogrammetric sensors](../../cuadros-de-dialogo/nuevo-proyecto/sensores-fotogrametricos.md) tab. If Digi3D.AI opens the model from a `.d3d` file, the model name is the name of that file without the extension.

## Opening the model

When the model is opened, Digi3D.AI loads the models in the `.d3d` file and displays the **3D models** pane. If any of the local files is missing, Digi3D.AI opens the others without displaying any message. URLs are not checked before the model is opened: a read failure of a URL produces the message in the [Errors when opening the model](#errors-when-opening-the-model) table.

Digi3D.AI first opens the tilesets: it reads the `tileset.json` of each one and creates its tile tree. The tiles are loaded afterward, in the background, according to what the view shows. Then it opens the OBJ meshes.

### Loading the OBJ meshes

If the model has OBJ meshes, Digi3D.AI reads them in a worker thread and displays the **Loading the OBJ meshes** dialog box, with two progress bars: **Partial progress in the current phase** and **Total progress**. The dialog box title indicates the phase: "Reading" followed by the mesh file name, or "Creating the octree of" followed by the mesh file name. An octree is a tree that divides space into eight regions per node; Digi3D.AI creates it with the triangles of the mesh to compute intersections. Each mesh takes the same part of the total progress bar: reading takes 90% of that part and creating the octree takes 10%.

The **Cancel** button and the Esc key request cancellation: the button is disabled and the title changes to **Cancelling...**. Then Digi3D.AI displays the message "Loading the OBJ mesh ... has been cancelled." and the model is not opened. The Enter key does not close the dialog box while the worker thread reads the meshes.

### Errors when opening the model

When opening fails, Digi3D.AI displays one of these messages and does not open the model. For a URL, the read messages (access denied, not found, connection failure, unexpected response, and maximum size) are those in the table in [Creating the model](#creating-the-model).

| Condition | Message |
|---|---|
| The model file contains no model. | "No 3D model file has been specified." |
| None of the local files exists and the model has no URL. | "None of the 3D model files exists." |
| The model file does not contain the CRS. | "The project has no coordinate reference system for the 3D models." |
| The coordinate transformation cannot be created. | "The transformation from geocentric coordinates (EPSG:4978) to the selected coordinate reference system cannot be created: ..." |
| A tileset cannot be read. | "The tileset file ... cannot be read." |
| A tileset is neither 3D Tiles 1.0 nor 1.1. | "The file ... is not a valid 3D Tiles 1.0 or 1.1 tileset." |
| The bounding volumes of a tileset cannot be transformed to the CRS. | "The bounding volumes of the tileset ... cannot be transformed to the coordinate reference system of the 3D models." |
| The tile tree cannot be created. | "The tile tree of the tileset ... cannot be created." |
| A load parameter is not valid. | "The tileset ... cannot be opened because a load parameter is not valid." |
| Another failure when opening a tileset. | "The tileset ... cannot be opened." |
| An unexpected error occurs when opening a tileset. | "An unexpected error occurred while opening the tileset ...." |
| There is not enough memory. | "There is not enough memory to open the 3D model ...." |
| An OBJ mesh cannot be read. | "The OBJ mesh ... cannot be read." |
| An OBJ mesh has no triangles. | "The OBJ mesh ... contains no triangles." |
| The `.transform.json` file of an OBJ mesh cannot be read, or the `matrix` field does not contain 16 numbers that describe a rotation, a uniform scale, and a translation. | "The transformation file of the OBJ mesh ... cannot be read, or the "matrix" field of the transformation file is not 16 numbers that describe a rotation, a uniform scale and a translation." |
| A URL in the `.d3d` file is saved with `type="obj"`, or the URL path does not end in `.json`. | "The remote model ... must be configured as a 3D Tiles tileset, and its URL path must have the .json extension. OBJ meshes must be local files." |
| Windows does not create the window that receives the tile load notifications. | "The 3D models cannot be opened because Windows could not create the window that receives the tile load notifications." |
| The model shader does not compile. | "The 3D model shader could not be compiled, so no 3D model will be drawn." followed by "Details:" and the compiler text. |
| The geometry shader does not compile. | "The geometry shader could not be compiled, so no vector geometry will be drawn." followed by "Details:" and the compiler text. |

### Initial camera

If the `.d3d` file contains the camera (see [Values that are saved](#values-that-are-saved)), Digi3D.AI restores it and places the cursor in front of it, at the saved distance. If it does not contain it, Digi3D.AI places the camera in a top view over the center of the box that encloses the root tiles of the tilesets and the OBJ meshes. The cursor is at the center of the top face of the box, and the camera is at the distance at which the longest horizontal side of the box, with a 10% margin, fits in the vertical field of view. If that distance is less than 10 times the near distance (**Near**), it uses 10 times the near distance.

## 3D models pane

When the sensor is loaded, Digi3D.AI adds the **3D models** pane on the right of the window; it cannot be closed. The lower area of the pane shows the description of the selected property. Changes apply immediately.

### Models

The category has a check box for each model in the `.d3d` file. The check box shows the file name of a local path or, for a URL, the address without the query. **Yes** draws the model and **No** hides it. A hidden model also does not take part in locating the point under the mouse, in automatic Z, or in the [AUTOMATIC\_HEIGHT\_LABEL](../../ventana-de-dibujo/ordenes/a/acota-h-automatica.md) command. If the hidden model is a tileset, Digi3D.AI releases the graphics memory of its tiles.

### Camera

| Property | Description |
|---|---|
| **Stereoscopic base** | Separation between the two virtual cameras, in thousandths of the distance from the camera plane to the cursor. The separation is the distance multiplied by the property value divided by 1000. It must be a finite number greater than or equal to 0; with another value, the property recovers the previous value. Default value: 100. The larger the base, the greater the perceived relief. |
| **Field of view** | Vertical field of view of the camera, in sexagesimal degrees. It must be greater than 0 and less than 180; with another value, the property recovers the previous value. Default value: 45. |

### SpaceMouse

These properties affect camera control with a 3Dconnexion SpaceMouse.

| Property | Description |
|---|---|
| **Translation speed** | Distance, in coordinate reference system units, that the camera moves per unit sent by the SpaceMouse. Default value: 0.001. |
| **Angular speed** | Angle, in degrees, that the camera turns per unit sent by the SpaceMouse. Default value: 0.001. |
| **Lock pitch** | If enabled, the camera ignores the SpaceMouse rotations around the pitch axis. |
| **Lock yaw** | If enabled, the camera ignores the SpaceMouse rotations around the yaw axis. |
| **Lock translation** | If enabled, the camera ignores the SpaceMouse translations along the three axes. |

The two speeds must be finite numbers; with another value, the property recovers the previous value. Rotations around the roll axis are always ignored: the camera horizon stays fixed.

### Statistics

The four properties are read-only. They show **—** until Digi3D.AI computes the values, and update them every 500 milliseconds, only if they have changed.

| Property | Description |
|---|---|
| **Tiles in graphics memory** | Number of tile contents (`.glb` or `.b3dm` files) of all the tilesets that are in the memory of the graphics processing unit (GPU). It does not include OBJ meshes. |
| **Graphics memory (MB)** | GPU memory used by the tiles and the OBJ meshes, in millions of bytes, with one decimal. |
| **Requests in progress** | Number of reads of `.glb` files and external tilesets in progress. |
| **Load errors** | Number of load failures of tileset contents, plus the number of OBJ meshes whose GPU resources could not be created. The property description shows, for each remote tileset with a failure, its last failure, one line per tileset. |

### Values that are saved

Digi3D.AI saves in the Windows registry, when they change, the values of **Stereoscopic base**, **Field of view**, **Translation speed**, and **Angular speed**. **Lock pitch**, **Lock yaw**, and **Lock translation** return to their initial value each time the sensor is loaded. The **Models** check boxes are not saved in the registry: their value is that of the `visible` attribute in the `.d3d` file. The values in the `.d3d` file take priority over those in the registry.

When the model is created and when it is closed, Digi3D.AI writes this data in the `.d3d` file, inside the `<models3D>` node:

| Element | Attributes | Content |
|---|---|---|
| `<model>` (one per model) | `type`, `path`, `visible` | `type` is `tileset` or `obj`. `path` is the local path or the URL, including its query. `visible` is `1` or `0`. |
| `<crs>` | `wkt` | The model CRS, in Well-Known Text (WKT) format. |
| `<lod>` | `screenSpaceErrorPixels` | Screen-space error threshold, in pixels, that decides whether a tile is replaced by its children. Default value: 16. |
| `<camera>` | `x`, `y`, `z`, `yaw`, `pitch`, `fov`, `near`, `far`, `base`, `indexDistance` | Present only if the camera has been initialized. `x`, `y`, `z`, `near`, `far`, and `indexDistance` are in CRS units; `yaw`, `pitch`, and `fov`, in degrees; `base`, in thousandths of the distance from the camera plane to the cursor. `indexDistance` is the signed distance from the cursor to the camera plane; it is negative if the cursor is in front of the camera. |

The `screenSpaceErrorPixels` threshold has no property in the pane; to change it, edit the `.d3d` file. When the model is opened, Digi3D.AI uses the threshold if it is a finite number greater than 0. Of the `<camera>` attributes, `x`, `y`, `z`, `yaw`, and `pitch` are required: if any is missing or is not a finite number, Digi3D.AI does not restore the camera. The other attributes that are missing or not valid keep their default value (`fov` must be greater than 0 and less than 180, `near` greater than 0, `far` greater than `near`, `base` greater than or equal to 0, and `indexDistance` not equal to 0).

## Toolbar

The sensor adds seven buttons to the sensor toolbar. In [full screen](../pantalla-completa.md), Digi3D.AI copies these buttons to a bar at the top of the main window.

| Button | Description |
|---|---|
| **Automatic Z** | Toggles automatic Z. The button appears checked while it is enabled. Description: "When automatic Z is enabled, the cursor Z is the Z of the highest visible surface of the 3D models above or below the cursor, if such a surface exists." Automatic Z is disabled each time the sensor is loaded. |
| **Top** | View from the top. |
| **Bottom** | View from the bottom. |
| **Left** | View from the left. |
| **Right** | View from the right. |
| **Front** | View from the front. |
| **Back** | View from the back. |

Each view button turns the camera around the cursor to the chosen direction. The camera keeps its distance to the cursor and stays in front of it. If the signed distance from the cursor to the camera plane (`indexDistance`) is positive, Digi3D.AI changes its sign; if it is 0, the camera is at a distance equal to 10 times the near distance (**Near**).

## Navigation

The cursor is always on the camera viewing axis, at a distance from the camera plane that Digi3D.AI keeps when the camera turns.

* **Drag with the left button**: turns the camera around the cursor. Each pixel you move the mouse turns the camera 0.1 degrees: horizontal movement changes the yaw and vertical movement changes the pitch. During the drag, Digi3D.AI hides the pointer and returns it to its initial position after each movement.
* **Drag with the right button**: moves the camera and the cursor so that the point that was under the mouse when you pressed the button stays under the mouse. Digi3D.AI looks for that point at the intersection of the ray through the clicked pixel with the visible models. If the ray does not cut any model, it uses the point where the ray cuts the plane perpendicular to the viewing direction that contains the cursor.
* **Double-click with the left button**: moves the cursor and the camera to the point under the mouse, which is located as in the drag with the right button. The movement is done in 18 steps, with a requested interval of 16 milliseconds.
* **Commands [REST\_ZOOM\_IN](../ordenes/r/rest-zoomin.md) and [REST\_ZOOM\_OUT](../ordenes/r/rest-zoomout.md)**: move the camera closer to and farther from the cursor. REST\_ZOOM\_IN divides the distance between the camera and the cursor by the zoom factor, and REST\_ZOOM\_OUT multiplies it by the zoom factor. The zoom factor is 1.2 by default and at least 1.0 (see [Values without an interface](#values-without-an-interface)).
* **SpaceMouse**: the translation movement moves the camera right, up, and forward or backward, and the rotations around the pitch and yaw axes turn the camera. After each movement, Digi3D.AI recomputes the cursor so that it keeps its distance to the camera. The movement distance and the turn angle per unit sent by the SpaceMouse are set in the properties of the **SpaceMouse** category.
* **Command [GO\_TO\_ORIGIN\_POINT](../ordenes/i/ir-a-punto-origen.md)**: moves the cursor to the center of the box that encloses the models and places the camera at the distance and in the direction indicated in [Values without an interface](#values-without-an-interface).

The lines and texts of the open drawing files are drawn without a depth test, over the models. With the "Half-width 3D side-by-side (Half SBS)" layout (see [Stereoscopy](../../cuadros-de-dialogo/configuracion/ventana-fotogrametrica/estereoscopia.md)), the sensor draws the models with the correct proportions. The sensor applies to the models the brightness, contrast, gamma, negative, and gray tones of the photogrammetric window.

## Measuring on the models

The sensor computes Z through intersections with the triangles of the visible models. For tilesets it uses the triangles of the tiles that are loaded at that moment, so Z can change when tiles with more detail are loaded. For OBJ meshes it uses all the triangles of the mesh.

* **Automatic Z**: with the **Automatic Z** button enabled, when the cursor moves to X and Y coordinates, Digi3D.AI replaces its Z with that of the first surface cut by a vertical ray that goes down from 1 CRS unit above the box that encloses the models, at that X and Y. It is the Z of the highest visible surface. If the ray cuts no surface, the cursor keeps its Z.
* **Command [AUTOMATIC\_HEIGHT\_LABEL](../../ventana-de-dibujo/ordenes/a/acota-h-automatica.md)**: dimensions the vertical distance between the nearest surface below and the nearest surface above the indicated point, among all the visible models. If one of the two surfaces is missing, the command does not dimension.

## Tiles, graphics memory, and cache

### Tile selection and graphics memory

In each frame, Digi3D.AI chooses the tiles of each tileset according to the visible volume of the two virtual cameras and the screen-space error. Digi3D.AI uses the child tiles of a tile while the geometric error of the tile, projected on the screen, exceeds the `screenSpaceErrorPixels` threshold (16 pixels by default). If the bytes of the tiles it is using exceed 90% of the graphics memory budget of the tileset, Digi3D.AI multiplies the threshold by a factor, up to a maximum of 64 times the base threshold; when those bytes stay below 50% of the budget for 30 consecutive frames, it reduces the factor. Digi3D.AI loads the contents and uploads them to GPU memory in the background: it uploads at most 32 MiB and spends at most 6 milliseconds per frame. The textures of the OBJ meshes are uploaded in strips of up to 4 MiB; until a texture is complete, Digi3D.AI draws the groups of faces with the diffuse color.

The graphics memory budget of the models is 70% of the memory that Windows allows the process to use, with a minimum of 512 MiB and a maximum of 8 GiB. Digi3D.AI subtracts the memory of the OBJ meshes from the budget and divides the rest equally among the visible tilesets, with a minimum of 64 MiB per tileset. When a tileset exceeds its share, Digi3D.AI releases the tiles that it is not using.

For each local tileset, Digi3D.AI loads the `.glb` files with a number of threads equal to half the logical processors, limited to the range of 2 to 8 threads. For each remote tileset, Digi3D.AI uses 32 threads, because each thread waits for the server response.

### Remote tilesets

Digi3D.AI reads URLs with WinHTTP, with the proxy configured in Windows, HTTP/2 if the server supports it, and gzip and deflate decompression. Each read has these maximum times: 10 seconds to resolve the server name, 10 seconds to connect, 15 seconds to send the request, 15 seconds to receive each block of the response, and 60 seconds for the whole request. If the connection fails, Digi3D.AI repeats the request once. Each `.glb` file or resource is at most 64 MiB and each tileset file is at most 8 MiB.

The references of a tileset to other files are followed only if they point to the same scheme, server, and port as the tileset URL. If a reference has no query, Digi3D.AI appends the query of the tileset URL to the referenced URL, including the shared access signature (SAS) of Azure Blob Storage if the query contains one.

If the response includes the `Content-MD5` header and the read can check it, Digi3D.AI compares the MD5 digest of the received body with that value and rejects the response if they do not match.

### Remote tileset cache

Digi3D.AI saves on disk the HTTP 200 responses of remote reads, except those with `Cache-Control: no-store`, in the Windows temporary folder, in `Digi3D.NET\Caché 3D Tiles`. The key of each entry is the SHA-256 digest of the URL without the query, so the cache does not contain the shared access signature and a renewed signature keeps using the same entries.

* **Maximum size**: 4 GiB by default. If the entries add up to more, Digi3D.AI first deletes the entries whose last use is oldest, until they add up to 90% of the maximum.
* **Freshness of an entry**: `max-age` from `Cache-Control`. Without `max-age`, 10% of the time between `Last-Modified` and `Date`, up to a maximum of 24 hours; without `Last-Modified`, 0 seconds. While an entry is fresh, Digi3D.AI serves it without querying the server, unless it has `Cache-Control: no-cache`.
* **Revalidation**: when an entry is no longer fresh, Digi3D.AI requests the file with `If-None-Match` (if the entry stores `ETag`) and `If-Modified-Since` (if it stores `Last-Modified`). With a 304 response, it serves the entry. If revalidation fails because of a network error and the entry does not require revalidation on every use, it serves the stored entry. With a 404 or 410 response, it deletes the entry.

## Values without an interface

These values have no property in the pane and no option in the **Configuration** dialog box. Each value is in one of these two places:

* **Windows registry**: value of the `HKEY_CURRENT_USER\Software\Digi21\Digi3D.NET\Digi3D\Extensiones\Digi3D.Models3D` key. Digi3D.AI reads it when the sensor is loaded, except `TamanoMaximoCacheTilesetsRemotosMiB`, which it reads when the first remote tileset is opened.
* **[Digi3DNET.db configuration file](../../archivos/archivo-de-configuracion-digi3dnet.db.md)**: value of the `Digi3D\Extensiones\Digi3D.Models3D` folder, in the indicated table. Digi3D.AI reads it each time it runs the corresponding command.

| Value | Location | Default | What it does |
|---|---|---|---|
| `Near` | Windows registry | 0.3 | Near distance of the camera, in CRS units. Digi3D.AI does not draw anything closer to the camera than this value. |
| `Far` | Windows registry | 200000 | Far distance of the camera, in CRS units. Digi3D.AI does not select the tiles of the tilesets that are farther from the camera than this value. |
| `TamanoMaximoCacheTilesetsRemotosMiB` | Windows registry | 4096 | Maximum size of the remote tileset cache, in MiB. It must be a finite number greater than 0. |
| `FactorZoom` | `Digi3DNET.db`, `Doubles` table | 1.2 | Factor by which the REST\_ZOOM\_IN and REST\_ZOOM\_OUT commands divide or multiply the distance from the camera to the cursor. If the value is less than 1, Digi3D.AI uses 1. |
| `DistanciaCamaraIrPuntoOrigen` | `Digi3DNET.db`, `Doubles` table | 10 | Distance, in CRS units, at which the GO\_TO\_ORIGIN\_POINT command places the camera. If the value is not finite or its absolute value is less than `Near`, Digi3D.AI uses 10. |
| `AnguloCamaraIrPuntoOrigen` | `Digi3DNET.db`, `Ints` table | 0 | Direction from which the camera looks after GO\_TO\_ORIGIN\_POINT: 0 Top, 1 Bottom, 2 Left, 3 Right, 4 Front, and 5 Back. |

`Base`, `Fov`, `Velocidad`, and `VelocidadAngular` are the values that the pane saves (see [Values that are saved](#values-that-are-saved)); they are in the same Windows registry key as `Near` and `Far`.
