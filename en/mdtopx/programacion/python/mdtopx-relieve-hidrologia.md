# Terrain and hydrology
<!-- id: mdtopx-relieve-hidrologia -->

Functions of the [`mdtopx`](mdtopx.md) package that analyze how water drains over the terrain: the breaklines of the hydrological method (on a grid or on a triangulation), drainage basins, hydrology grids, flood zones, ponding from rainfall and the 2D flood simulation. They are the same ones used by the MDTopX tools [Extract breaklines](../../modulo-virtualand/extraer-lineas-de-ruptura.md) and the [Hydrology panel](../../modulo-virtualand/hidrologia/README.md).

Grids are [`Grid`](mdtopx-mde.md#grid) objects and triangulations are `Mesh` objects (those of [`triangulate`](mdtopx-triangulacion.md)). Areas are in m², volumes in m³ and discharges in m³/s.

## Breaklines

### `hydrological_breaklines` and `hydrological_breaklines_tin`

```python
hydrological_breaklines(grid, params=HydrologicalBreaklineParams())
hydrological_breaklines_tin(mesh, params=HydrologicalBreaklineParams())
```

They return a `HydrologicalBreaklines` with the valley lines (the stream network, with its hierarchy), the ridge lines (the borders between basins, only where there is a crest) and the summits, bottoms and saddles with their persistence.

* On a **grid**, the lines are fitted to the bottom or the crest of the bicubic surface if the grid is smoothed.
* On a **triangulation**, the lines follow the edges of the mesh (`mesh_vertices` gives the vertex of each one) and the points are vertices. Nothing needs to be smoothed.

| `HydrologicalBreaklineParams` | Contents |
|---|---|
| `threshold` | Area (m²) that must drain towards a point for a valley line to start there; 0 (default): 0.2 % of the area. |
| `valley_area` | `True` (default): the threshold applies to the valley bottom area; `False`: to the whole drained area. |
| `point_persistence` | Minimum persistence (m) of the summits, bottoms and saddles; 1 by default. |
| `half_width` | Half width (m) of the profile of the fitting to the bicubic surface; 0: the grid step. Not used on a triangulation. |
| `min_crest_vertices` | Minimum vertices of a ridge piece with a crest; 3 by default. |

`HydrologicalBreaklines` has `lines` (first the valley lines, in the order of the stream segments, then the ridge lines) and `points`.

| `HydrologicalBreakline` | Contents |
|---|---|
| `kind` | `BreaklineKind.Valley` or `BreaklineKind.Ridge`. |
| `vertices` | List of `BreaklineVertex`: `x`, `y`, `z`, `fitted` (the cross profile has a bottom or a crest), `offset`, `curvature` and `slope_jump`. |
| `mesh_vertices` | Triangulation: the index in the mesh of each vertex. Empty for a grid. |
| `downstream` | Valley lines: index of the valley line it flows into; −1 if it leaves the model. |
| `order`, `shreve`, `horton`, `hack`, `tributaries` | Strahler, Shreve, Horton and Hack orders and tributaries (for ridge lines, `order` is the order of the valley line where the two basins meet). |
| `area_start`, `area_end` | Valley lines: area drained by their first and last points. |
| `length`, `drop` | Length in plan and drop (first point minus last point). |
| `slope_change`, `fitted_fraction`, `weight` | Mean slope change, fraction of fitted vertices and importance from 0 to 1. |

| `HydrologicalCriticalPoint` | Contents |
|---|---|
| `kind` | `CriticalPointKind.Summit`, `Pit` or `Saddle`. |
| `x`, `y`, `z` | Position. `at_critical` is `True` if it is at the critical point of the surface (always, on a triangulation). |
| `persistence` | Prominence (summits; infinite for the highest), depth to the overflow point (bottoms) or that of the summit or bottom it separates (saddles). |
| `area`, `volume` | Bottoms: what would be flooded before overflowing. Summits: what lies above their saddle. |

### `breaklines_scene`

```python
breaklines_scene(breaklines, codes=BreaklineCodes())
```

The lines and points as a `Scene`, with the attribute table RUPTURAS (that of the MDTopX tool) linked to each entity. `BreaklineCodes` has the codes (`valleys`, `ridges`, `summits`, `pits`, `saddles`), `code_by_order` (code followed by the order: A1, A2…), `include_points` and the height and position of the elevation texts (`text_height`, `text_dx`, `text_dy`).

## Basins and hydrology grids

### `basins`

```python
basins(grid, outlets, params=BasinParams())
```

The basins of a list of `Outlet(x, y, name)`, in their order; returns a list of `Basin`. With an empty `outlets` and `params.auto_outlets = N`, the N largest basins that leave the grid.

| `BasinParams` | Contents |
|---|---|
| `snap_radius` | m: the outlet is moved to the node with the largest accumulation within that distance; 0: two grid steps. |
| `network_threshold` | Drained area (m²) of the stream network of the sub-basins; 0: 0.2 % of the area. |
| `sub_basins` | One sub-basin per stream segment (`True` by default). |
| `auto_outlets` | With no outlets: the N largest basins. |
| `pd`, `i1_id`, `p0` | Rational method of the Spanish standard 5.2-IC: daily rainfall (mm), torrentiality index I1/Id and runoff threshold P0 (mm). With the three greater than 0 the discharge is computed. |

Each `Basin` has the snapped outlet (`x`, `y`, `z`), `area`, `perimeter`, `gravelius`, the elevations (`min_elevation`, `mean_elevation`, `max_elevation`), `mean_slope`, the main channel (`channel_length`, `channel_drop`, `channel_slope`, `main_channel`), the hypsometric curve (`hypsometric`, 11 elevations, and `hypsometric_integral`), the times of concentration (`tc_temez`, `tc_kirpich`, in hours), the rational method (`ka`, `intensity`, `runoff_coefficient`, `kt`, `discharge`) with its scope warnings (`tc_below_quarter_hour`, `area_over_50km2`), the off-stream outlet warning (`off_channel`: within 25 m, or 10 cells, a node drains ten times more; `nearby_channel_distance` and `nearby_channel_area`, its distance and what it drains), the outline (`rings`) and the sub-basins (`sub_basins`).

`write_basins_report(basins, params, path, title)` writes the HTML report of the basins and `basins_scene(basins, codes=BasinCodes())` returns them as a `Scene` with the table CUENCAS.

### `hydrology_grids`

```python
hydrology_grids(grid, network_threshold=0.0)
```

Returns a `HydrologyGrids` with seven grids: `accumulation` (m² drained), `slope` (tan β), `twi`, `spi`, `ls`, `hand` (height above the nearest stream downstream, m) and `distance_to_stream` (m along the flow path).

## Flood zones: `flood_zones_hand`

```python
flood_zones_hand(grid, params=FloodParams())
```

The flood zones from the height above the nearest drainage (HAND): with a constant water height (`height`, 1 m by default) or, with `specific_discharge` (m³/s per km² drained), with the water height of each stream segment given by its discharge through Manning's rating curve (`manning`, 0.035 by default). `network_threshold` is the drained area of the streams.

Returns a `FloodResult`: `depth` (grid of water depth), `zones` (outline, `area`, `volume`, `max_depth`), `area`, `volume` and, with a discharge, `reaches` (per stream segment: `length`, `slope`, `discharge`, `height` and `overflows`). `flood_scene(result, code="INUNDA")` returns them as a `Scene`.

## Ponding: `ponding`

```python
ponding(grid, params=PondingParams())
```

The water of a uniform rainfall (`rain`, mm; with `p0`, the runoff of the 5.2-IC) that stays in the depressions: they fill, spill into the neighboring one and merge. Returns a `PondingResult`: `depth`, `ponds` (each `Pond` with its outline, `level`, `area`, `volume`, `max_depth`, `spill_level`, `spills` and the saddle `spill_x`, `spill_y`), `runoff`, `runoff_volume`, `stored_volume`, `outflow_volume`, `depressions` and `total_ponds`. `min_area` and `min_depth` filter the ponds given as polygons. `ponding_scene(result, code="ENCHAR")` returns them as a `Scene`.

## 2D simulation: `simulation_2d`

```python
simulation_2d(grid, params=Simulation2DParams())
```

The flood over time with the shallow water equations (local inertial scheme). The main parameters:

| `Simulation2DParams` | Contents |
|---|---|
| `duration` | Seconds simulated (3600 by default). |
| `hyetograph`, `hyetograph_block` | Rainfall in mm/h of each block and length of the blocks in s (600 by default). |
| `infiltration` | `Infiltration.NONE`, `P0` (with `p0`, mm) or `HORTON` (with `horton_initial`, `horton_final` and `horton_k`). |
| `manning`, `manning_grid` | Manning's n (0.035) or a grid with that of each cell. |
| `inflows`, `levels`, `control_points` | Inflows with their hydrograph (`Inflow`), imposed levels (`ImposedLevel`) and control points (`ControlPoint`). |
| `open_edge`, `open_holes`, `outlet_slope` | Water leaves through the edge and the no-data holes, with the outlet slope (0.001). |
| `arrival_threshold` | Depth (m) of the arrival time; 0.01 by default. |

Returns a `Simulation2DResult` with the grids `max_depth`, `max_velocity`, `arrival_time`, `final_depth` and `max_depth_velocity`, the summary figures (`flooded_area`, `high_hazard_area`, `median_arrival`), the zones, the series of the control points and the volume balance (`rain_volume`, `infiltrated_volume`, `outflow_volume`, `final_volume`, `volume_error`…). `simulation_2d_scene`, `write_simulation_2d_report` and `simulation_2d_map` (with `MapLayer.MAX_DEPTH`, `HAZARD` or `ARRIVAL_TIME`) give the drawing, the HTML report and the color maps.

## Example

```python
import mdtopx
from mdtopx import (BreaklineKind, HydrologicalBreaklineParams, Options, Point3, hydrological_breaklines_tin,
                    breaklines_scene, triangulate)

# a triangulation of some points (here, a grid of a V-shaped valley along x = 50)
points = [Point3(i * 2.5, j * 2.5, 100 + 0.2 * abs(i * 2.5 - 50) + 0.05 * j * 2.5) for j in range(41) for i in range(41)]
mesh = triangulate(points, Options()).mesh

breaklines = hydrological_breaklines_tin(mesh)
valleys = [l for l in breaklines.lines if l.kind == BreaklineKind.Valley]
main = max(valleys, key=lambda l: l.length)
print(len(valleys), 'valley lines; the main one is', round(main.length, 1), 'm long and of order', main.order)

scene = breaklines_scene(breaklines)   # with the table RUPTURAS, to save it with any drawing format
```
