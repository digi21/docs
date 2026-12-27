# Point
<!-- id: lop.draw.point -->
<!-- origen: ed76364cba5489e20dd5bd2289b3aaff611f5607 -->

**Point** draws a point in the selected point table. The button is in the **Geometries** group of the [Drawing tab](README.md) and is enabled if the table selected in the **Layers** pane is a point table.

## Usage

1. Select a point table in the **Layers** pane.
2. Click **Point**. The status bar shows "Click on the point cloud to add the point. Esc cancels."
3. Click a point of the cloud.

Lot Of Points adds the point with the values of the **Attributes to digitize** pane and the command ends. The `Esc` key cancels the command.

With the `lop.gis` license and a layer group saved in a file, Lot Of Points writes the point to the file; otherwise, the point stays only in memory.
