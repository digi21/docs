# 2D simulation
<!-- id: hidrologia-simulacion-2d -->
<!-- origen: 5c5fd3927bae339e79d759892c8479106244d071 -->

[VirtuaLand Hydrology](/mdtopx/fichas-de-herramientas/ficha-de-herramientas-virtualand/virtualand-hidrologia.md)

This tool simulates how the water of a storm runs over the DEM, minute by minute: where it flows down, where it gathers, with which depth, at which velocity and when it reaches each place. The main result is a set of maps of the land with the water in colours and their legend, and a report that explains it.

[Ponding](encharcamiento.md) gives where the water of a rainfall ends up; the 2D simulation also gives how and when it gets there.

## How it computes

It solves the shallow water equations with the local inertial scheme of Bates, Horritt and Fewtrell (2010), the one of LISFLOOD-FP:

1. Each node of the DEM is a cell with its water depth. Between every two neighbouring cells passes a flow that depends on the difference in water level and on the friction of the land (Manning's n).
2. The time step adjusts itself, from the maximum depth, so that the computation is stable (Courant condition).
3. The rain falls on the whole DEM at once, following the hyetograph, and the losses method takes its part.
4. The water that reaches the edge of the DEM, or a node without data, leaves with the normal depth flow, if so chosen.
5. With fast flow in steep channels the scheme becomes unstable: that is why the flow of each side is limited to that of a Froude number (1 by default).

The volume is conserved: the rainfall equals the losses, plus what leaves the DEM, plus what remains.

## Dialog box

* **Rainfall**
  * **Hyetograph**: the rainfall intensity, in mm/h, of each time block, separated by spaces. By default, "20 60 100 40" with 10-minute blocks: a storm of 36.7 mm in 40 minutes, peaking in the third block. After the last block it does not rain.
  * **Duration of each block**: in minutes.
* **Losses**
  * **None**: all the rain runs off.
  * **P0 (5.2-IC)**: the runoff threshold P0, in mm (5 by default). While the cumulative rainfall P does not exceed P0 nothing runs off; after that, the cumulative net rainfall is (P − P0)² / (P + 4 · P0), as in the Spanish Instruction 5.2-IC. With a P0 that is high for the rainfall hardly any water runs off and no flooding is seen: with P0 = 10 mm, little more than 1 mm of an 18 mm rainfall runs off.
  * **Horton**: the infiltration capacity decreases with time, f(t) = fc + (f0 − fc) · e^(−k·t), with f0 and fc in mm/h and k in 1/h. It infiltrates from the water in each cell.
* **Flow**
  * **Simulated time**: in minutes. It can be longer than the rain, to see how the land drains afterwards.
  * **Manning's n**: the friction, the same on the whole DEM. Guide values: 0.015 on asphalt, 0.03 on pasture and farmland and 0.05 to 0.1 on scrub and forest.
  * **Max. Froude (0: no limit)**: the velocity limit on each side, u ≤ Fr · √(g · h). With 1 the computation is as stable as possible, and in steep channels the water goes somewhat slower and deeper than in reality; with 2 it runs down faster. With 0 there is no limit, and on steep slopes the water piles up unrealistically.
  * **Leaves through the edge** and **and the no-data holes**: if unchecked, the edge or the holes are walls and the water stays.
* **Results**
  * **Zones: minimum depth** and **Zones: minimum area**: what counts as flooded (by default, more than 5 cm of water) and the smallest zones, which are not drawn.
  * **Map: maximum depth**, **Map: hazard** and **Map: arrival time**: a new image for each one, georeferenced, with the shaded land, the water in colours and the legend on the right. They are the easiest to read; by default the first two are made. They can be saved as TIFF.
  * **Drawing with the zones**: a drawing with the outline of the flooded zones and the control points, with their table, to take it to a plan or a GIS.
  * **DEM: maximum depth**, **DEM: maximum velocity**, **DEM: arrival time** and **DEM: final depth**: the values of each cell as new DEMs, to compute with them or export them. Seen as a DEM they do not read well: to look at the result, use the maps.
* **Report**
  * **Control points (file, optional)**: a file of points (Shape, DXF, DGN, BIN, GeoPackage, KML, TXT or CSV). The depth at each point is stored about 120 times during the simulation, and the report draws how the water rises and falls. If left empty, there are no control points.
  * **HTML report**: the page that explains everything: what happened, in sentences; the three maps with their legend; the hydrograph of each control point; the rainfall, the water balance, the largest zones and the parameters. It is proposed next to the DEM; the **...** button chooses another file. If the file exists, it is replaced. When the tool finishes, the report opens in the browser.

When **OK** is pressed, the hyetograph, the existence of the control points file (if one was typed) and the report folder are checked; if something fails, the dialog stays open with the field selected. During the computation the progress bar advances with the simulated time, and it can be cancelled.

## Result

* The maps that were checked, as new images: "Depth map of", "Hazard map of" and "Arrival map of", followed by the name of the DEM.
* In the information window, what happened in a few sentences: how much it rained and how much ran off, how many hectares are flooded and how deep the water gets, how many have high hazard, when the water arrives and how much leaves the DEM. If almost no water runs off, it says so and explains why.
* If checked, the HTML report, which opens in the browser.
* If checked, the drawing and the DEMs with the data. The drawing ("2D simulation of" and the name of the DEM) has the codes **INUN2D** (the outline of each zone) and **CONTROL** (the control points), linked to their row of the table **SIMULACION_2D**:

  | Field | Content |
  |---|---|
  | ZONA | Number of the zone, from larger to smaller area (0 for the control points) |
  | PUNTO | Name of the control point (empty for the zones) |
  | AREA | Area of the zone, in m² |
  | CALADO_MAX | Maximum depth, in m |
  | VELOC_MAX | Maximum velocity, in m/s |
  | LLEGA_MIN | Minutes until the water arrived (1 cm); −1 if it did not arrive |

## How to read the result

![Depth map of a 36.7 mm storm on a DEM 1.1 km wide](../../../images/hidrologia-simulacion-ejemplo.png)

* **The depth map** is the shaded land with the deepest water each place had during the simulation. The very light blues that follow the slopes are the film of water that runs, 1 to 5 cm. The darker blues are the water that gathers in valley bottoms, channels and depressions; the legend gives the depth of each colour (its labels are in Spanish).
* **The hazard map** marks in red where the water is dangerous for people and property: where the depth exceeds 1 m, the velocity 1 m/s or their product 0.5 m²/s (the criterion of the preferential flow zone of the Spanish Hydraulic Public Domain Regulation). In blue, the rest of the flooded land.
* **The arrival map** colours the flooded land by the minute the water started arriving: the light colours flood first.
* In the example, the default storm (36.7 mm in 40 minutes, P0 = 5 mm, n = 0.05) on a DEM 1.1 km wide with a 1 m step: 17.7 mm run off on average; 6.9 ha are flooded with more than 5 cm of water and the deepest water reaches 2.2 m, in a depression; 1.9 ha have high hazard, almost all in the main channels; the water reaches half of the flooded land before minute 22, and 27 % of the water that runs off leaves the DEM.
* To follow a given place, set it as a control point: the report draws how the water rises and falls there.

## Limits

* The scheme lacks the advective term of the shallow water equations. It is suitable for floodplains and slow flow. In steep channels the Froude limit keeps it stable, at the cost of the water going slower and somewhat deeper than in reality.
* Next to the edge of the DEM or to a no-data hole, where the land does not fall outwards, the water leaves slowly (with the minimum slope of 0.001) and a few centimetres pile up that are not real: leave a margin around the area of interest.
* Next to an outlet, on slopes with fast flow, the depth can alternate from one cell to the next, 5 or 10 % above and below.
* Each node of the DEM is a cell, and the time step goes down as the maximum depth goes up: a large DEM with a fine step takes time. In the example, 40 simulated minutes took about four and a half minutes.
