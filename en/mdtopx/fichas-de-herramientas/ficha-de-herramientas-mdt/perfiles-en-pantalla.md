# On-screen profiles
<!-- id: perfiles-en-pantalla-mdt -->
<!-- origen: 05707b8ba291940ebfb26bc4c6afe67378dc7503 -->

[DTM tools tab](./)

The **Profiles** group contains the commands to show on screen the profile of a digital terrain model along a line, move it to either side of that line and edit the model from the profile. They work like [Edit by profile](../ficha-de-herramientas-puntos-lidar/editar-mediante-perfil.md) in the LiDAR points tab, with the same icons. Unlike point clouds, no cut width is requested: the digital model is a continuous surface and the line is projected directly onto it.

These tools are available when the active document is a TIN digital model.

* **Define profile**: Asks for two points in the model window. The profile line is drawn in red over the model and the window is split: the bottom pane shows the elevation cut of the model, seen from the front with the first point on the left. Besides the terrain, the visible DTM objects are cut too, each with its own colour. The vertical exaggeration is computed so that the cut fills half the height of the pane. When the cursor moves over the profile pane, the status bar shows the terrain coordinates on the vertical plane of the line. Click this button again to close the profile. Defining the line in a top view is recommended.
* **Distance**: Sets the distance, in metres, the profile is moved by the next two commands. The value is kept for later sessions; the default is 10 m.
* **Move left**: Moves the profile line the given distance to the left, looking from the first point to the second, and computes the cut again. This way the area can be inspected profile by profile.
* **Move right**: Same as the previous one, to the right of the line.
* **Select**: Selects TIN vertices from the profile pane. That pane shows in white the vertices closer to the line than half the distance between profiles, and in yellow the selected ones. Draw a line in the profile pane, with as many points as needed using the left button, and finish with the right button; holding SHIFT adds the vertices to the current selection. The selection stays in the model window, so it can be used with the rest of the tools. There are four ways to select:
  * **Select above**: Selects the vertices vertically above the drawn line.
  * **Select below**: Selects the vertices vertically below the drawn line.
  * **Select left**: Selects the vertices horizontally to the left of the drawn line.
  * **Select right**: Selects the vertices horizontally to the right of the drawn line.

## Deleting vertices from the profile

With vertices selected, the Delete key or the Delete command removes them, whether the model window or the profile pane is active. While the profile is open, the program asks whether to fill the holes left by the deleted points:

* **Yes**: The vertices are deleted and the area is triangulated again, as with Delete vertex by fence. The model and the profile are left without a hole.
* **No**: The vertices are deleted together with their triangles and a hole is left in the model; if the profile line crosses it, the cut appears broken.
* **Cancel**: Nothing is deleted.

Any change to the model, made from the profile pane or from the model window, is reflected in the profile without changing the framing of its pane.
