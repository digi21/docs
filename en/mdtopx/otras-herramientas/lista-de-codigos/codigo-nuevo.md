# New code
<!-- id: codigo-nuevo -->
<!-- origen: d78766f7f50b299d1037be8d12b68eb083ebe629 -->

[Code list](/mdtopx/otras-herramientas/lista-de-codigos/)

This dialog creates or edits an entity code. Codes distinguish geographic entities, each with its own symbology. Complete these fields:

* **Code name**: new code name or existing code to edit, identifying the cartographic entity type.
* **Entity Type**: line \(C) or text \(T). Line also includes point entities. Hidden when entering a new LiDAR type or return.
* **Width**: line thickness from 0 to 10.
* **Line style**: _Solid_, _Dash_, _Dot_, _Dash-Dot_ or _Dash-Dot-Dot_. Hidden when entering a new LiDAR type or return.
* **Colour...**: color from the Windows palette.
* **Description**: optional explanatory text or description for the new code.
* **Fill**: whether closed entities with this code are filled, and with which color. Enabled only for the line type. Hidden when entering a new LiDAR type or return.
  * **Fill if closed**: when checked, closed entities are filled. Unchecked by default.
  * **Outline colour**: when checked, the fill uses the line color and follows it if it changes. This is the default.
  * **Fill colour...**: with the previous box unchecked, chooses another color from the Windows palette.
* **Total echoes**: total recorded returns when entering a new LiDAR return.

## Filling closed entities

To display the fills, turn on **Filled surfaces** in the [View](/mdtopx/fichas-de-herramientas/ficha-de-herramientas-inicio/vista.md) group of the Home tab; it is off when a file is opened. **Opacity** controls how much they let you see what is behind them.

An entity is closed if its last vertex has the same plan position as the first. Open entities and texts are not filled.

The fill is a 3D surface passing through all the vertices of the entity: on a sloping roof it follows the slope, and on a façade it is a vertical wall. If the vertices do not lie on a single plane, the surface consists of triangles between them.

A closed outline inside another does not make a hole in its fill.

### Prism walls

Some tools draw buildings, barriers or walls by their edges: a closed outline at the top, sometimes another at the bottom, and a vertical line at each vertex, all with the same code. If that code is filled, the walls are filled too:

* **With bottom and top outlines**: if both have the same vertices in plan, the walls go from one to the other, even if a vertical line is missing.
* **With a top outline only**: the walls go between each two consecutive vertical lines reaching the outline. If the vertical line is missing at a corner, both sides of that corner have no wall.

On multi-pitched roofs, the triangle of the façade below the ridge is not filled.

Working documents (point cloud, image, DTM or drawing opened with the viewer) do not show these fills.
