# Drawing tab
<!-- id: lop.tab.draw -->
<!-- origen: 0fdb860c48751a1b4c1c6f0dc8c491daa3d2f4b5 -->

The **Drawing** tab measures on the cloud and draws points and lines in the layers.

## Before measuring or drawing

1. Create a layer group in the **Layers** pane with **New layer from a schema** if there is none.
2. Select in the **Layers** pane the table where you want to save the measurements or the geometries: a measurement table to measure, a point table to draw points, or a line or polygon table to draw lines.

If the selected layer group lacks a measurement table, add the tables with the [Measurement tables tab](../tablas-de-medidas/README.md).

## Measures group

The buttons of this group are enabled if a measurement table (`lop_dimensions`, `lop_angles` or `lop_azimuths`) is selected.

| Button | What it measures |
|---|---|
| [**Draw distance**](dibujar-distancia.md) | The distance between two points. |
| [**Draw height**](dibujar-altura.md) | The height of a point above the ground. |
| [**Draw azimuth**](dibujar-azimuth.md) | The azimuth of the line between two points. |
| [**Draw angle**](dibujar-angulo.md) | The angle formed by three points. |

Each measurement is saved in the table of its type in the group of the selected table: distances and heights in `lop_dimensions`, angles in `lop_angles` and azimuths in `lop_azimuths`. With the `lop.gis` license and a group saved in a GeoPackage (`.gpkg` geographic data file), Lot Of Points writes the measurement to the file; otherwise, the measurement stays only in memory. Without the license, if the GeoPackage does not contain the table for the type of the measurement, Lot Of Points shows an error and does not save the measurement.

The button in the corner of the group shows these controls:

| Control | Default | What it does |
|---|---|---|
| **Text size (px)** | 20 | Minimum height of the measurement text, in pixels. |
| **Labels** | **3D distance** (three-dimensional), **Horizontal distance** and **Height difference** on; **Coordinates** off | Chooses the data shown by the labels of distances and heights. |

## Geometries group

| Button | When it is enabled |
|---|---|
| [**Point**](punto.md) | With a point table selected. |
| [**Line**](linea.md) | With a line or polygon table selected. |

Lot Of Points saves the geometry in the selected table with the values of the **Attributes to digitize** pane. The pane opens when a drawing tool is activated, unless you turn that option off in [Settings](../../configuracion.md).

## Title bar

| Control | What it does |
|---|---|
| **Search radius (px)** | Radius in pixels, 8 by default, with which the commands search for a point next to the cursor. |
| **Undo** | Reverts the last change, including the drawing of a geometry. |
| **Redo** | Reapplies the last undone change. |
| **History** | Shows the recorded changes. |

The **Identify** button of the **Selected geometry** pane starts the [Identify](identificar.md) command.
