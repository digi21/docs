# Visualization tab
<!-- id: lop.tab.view -->
<!-- origen: 0e1331cf6e1daaffe71d7805c7c69ce23e8db03a -->

The **Visualization** tab moves the camera, controls how the viewer draws the points, the background and the spherical photos, opens web maps and starts virtual reality.

## Camera group

| Button | What it does |
|---|---|
| **Front**, **Back**, **Left** and **Right** | Point the camera horizontally towards each of the four sides. The camera position does not change. |
| **Top** | Points the camera to look down. The camera position does not change. |
| **Bottom** | Points the camera to look up. The camera position does not change. |
| **Zoom extents** | Moves the camera to frame the clouds, or the isolated region, without changing the orientation. |
| **Save view** | Saves to a `.lopview` file the open layers, the camera and the display settings. |
| **Open view** | Replaces the current layers with the layers of a `.lopview` file. It does not need an open document. |
| **Go to origin** | Moves the camera close to a reference point of the first cloud of the document. |
| [**Go to coordinates**](ir-a-coordenadas.md) | Moves the camera to look at the point at the given coordinates. |
| [**Orbit**](orbitar.md) | Turns the camera around a point. |
| [**Move camera**](desplazar-la-camara.md) | Moves the camera by dragging a point of the cloud. |
| [**Rotate camera**](rotar-la-camara.md) | Turns the camera without moving it. |

The button in the corner of the **Camera** group shows these controls:

| Control | Default | What it does |
|---|---|---|
| **Field of view (°)** | 45 | Field of view of the camera in degrees. `Ctrl` and the wheel change the angle between 10 and 90 degrees, both inclusive. |
| **Distance from the camera to the near clipping plane (cloud units)** | 0.3 | The viewer does not draw the points closer to the camera than this distance. |
| **Distance from the camera to the far clipping plane (cloud units)** | 2000 | The viewer does not draw the points farther than this distance. |

## Point visualization group

| Control | Default | What it does |
|---|---|---|
| **View points** | On | Shows or hides the points. |
| **Points color** | **Elevation** | Chooses the data that colors each point: **RGB** (red, green and blue components), **Classification**, **Intensity**, **Elevation**, **RGB × Intensity**, **By cloud** or **Return number**. If no cloud has color, the options that need color are disabled. |
| **Colour scale** | **Rainbow** | **Grayscale**, **Rainbow**, **Viridis**, **Turbo** or **Blue-red**. Enabled if the chosen color uses a scale. |
| **Value range for colour** | **Automatic** | **Automatic** or **Manual**, with the **Minimum** and **Maximum** values in manual mode. The **Reset** button copies the range of the data to **Minimum** and **Maximum**. |

The button in the corner of the group shows these controls:

| Control | Default | What it does |
|---|---|---|
| **Point size** | 1 (minimum 0.1) | Multiplies the size at which the points are drawn. |
| **Level of detail** | 2 pixels | Maximum on-screen spacing between points: a smaller value draws more points. |
| **Point shape** | **Square** | **Square**, **Round** or **Paraboloid**. |
| **Depth shading (EDL)** | Off | Shades edges according to depth (EDL, eye-dome lighting). |
| **Shading intensity** | 300 | Intensity of the shading above. Enabled if the shading is on. |

## Background group

| Control | What it does |
|---|---|
| **Sky** | Chooses a sky image or **None**. |
| **Color** | Background color, black by default. Enabled if **Sky** is **None**. |

## Spherical images group

| Control | What it does |
|---|---|
| **View spheres** | Shows or hides the spheres of the spherical photos (off by default). Hiding the spheres takes the camera out of the photo. |
| [**Go to the nearest photo on this side**](ir-a-la-foto-mas-cercana.md) | Opens the photo from which a point is seen. Enabled if there are spherical photos. |

The button in the corner of the group shows **Sphere radius** (1 cloud unit by default; it is also the distance at which the camera enters a photo) and **Color** (blue by default).

## Map group

The **Google Maps** split button opens [Google Maps](google-maps.md). The menu of the button contains [Google Street View](google-street-view.md), [Google Earth](google-earth.md), [Bing Maps](bing-maps.md), [OpenStreetMap](openstreetmap.md) and [SIGPAC](sigpac.md). The map commands are disabled if the document has no known coordinate reference system.

## Virtual reality group

The **Virtual reality** split button starts virtual reality on the device chosen in the menu: **Virtual reality headset (OpenXR)** or **Side-by-side stereoscopic glasses**. OpenXR is the standard interface of virtual reality headsets. Click the button again to stop virtual reality. The button does not need an open document.

For example, you can use a Meta Quest headset connected to the computer with Link. Before you click **Virtual reality**, start Link on the headset. If Lot Of Points reports that Windows has no active OpenXR runtime (execution environment), open Meta Horizon Link on the computer and set it as the active OpenXR runtime in its general settings.

## Commands without a button

Run these commands from the command box (`Enter` key) or with a keyboard shortcut:

* [Move the camera to the target](desplazar-la-camara-al-objetivo.md)
* [Snap](tentativo.md)
* [Field of view](angulo-de-vision.md)
* **Deselect point**: removes the mark of the pointed point.
* **Increase the eye separation of the side-by-side glasses** and **Decrease the eye separation of the side-by-side glasses**.
