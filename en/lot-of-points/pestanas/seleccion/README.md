# Selection tab
<!-- id: lop.tab.edit -->
<!-- origen: f9721086625ca032e90cdf25bbd77e89eec42d7f -->

The **Selection** tab selects points of the clouds to delete, classify, restore or isolate them, and copies coordinates.

## Selection tools group

| Button | Volume it selects |
|---|---|
| [**Sphere**](esfera.md) | A sphere around the pointed point. |
| [**Polyline**](polilinea.md) | The points close to a line with several vertices. |
| [**Box**](caja.md) | A box with any orientation. |
| [**Plumbed box**](caja-aplomada.md) | A box with vertical or horizontal sides. |
| [**Cylinder selection**](cilindro.md) | A cylinder in the viewing direction. |

The group also contains these sizes:

| Control | Default | What it adjusts |
|---|---|---|
| **Radius (cloud units)** | 0.5 | Radius of the sphere and the cylinder, and maximum distance from the selected points to the polyline. |
| **Depth (cloud units)** | 5 | Length of the cylinder. |
| **Margin (cloud units)** | 0.05 | Distance that each face of the box moves outwards. |

## Point group

The [**Copy coordinates**](copiar-coordenadas.md) button copies to the clipboard the coordinates of the points you point at.

## How to use a selection tool

1. Click the button of the tool. The measurements of the volume and the number of selected points appear over the cloud.
2. Mark the volume as the page of the tool states.
3. Check the selection. The selection is paused: you can move the camera to look from another angle.
4. Apply an action with the buttons of the viewer or with the keys.

| Button or key | Action |
|---|---|
| **Delete** (`Enter`) | Deletes the selected points. |
| **Classify** (`C`) | Assigns to the points the class chosen in [the Actions tab](../acciones/README.md), 2 by default. |
| **Isolate** (`A`) | Shows only the selected region. The **Polyline** tool does not allow isolating. |
| **Restore** (`R`) | Restores the deleted points inside the volume. |
| **Continue** (`Space`) | Resumes the definition of the volume. |
| **Cancel** (`Esc`) | Discards the selection. |

The other behaviors are common:

* `Space` also pauses a selection that is partly marked. If there is no volume yet, the viewer shows only **Continue** and **Cancel**.
* After **Delete**, **Classify** or **Restore**, the tool stays active for another selection. The status bar states how many points of the detail level and how many clouds the action changed, or "The selection contains no points.".
* **Isolate** ends the tool. Subsequent edits are limited to the isolated region until you remove the isolation in [the Isolated view tab](../vista-aislada/README.md).
* `Esc` without a pause ends the tool.
* `Ctrl` and the wheel change the field of view of the camera.

## Related title bar buttons

| Button | What it does |
|---|---|
| **Undo** and **Redo** | Undo or redo the last change. |
| **History** | Shows the recorded changes, with the date, the operation and the table or the number of clouds. |
| **Export cloud** | Saves a cloud to a LAS, LAZ or E57 file with its committed edits and added points. A remote cloud can be exported only if its owner allows it in the catalog. Without the `lop.exportacion` license, the button offers only the clouds whose committed edits were made by an extension with export permission; if there is none, it shows the license required notice. |
