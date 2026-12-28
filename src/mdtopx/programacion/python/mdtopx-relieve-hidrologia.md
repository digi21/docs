# Relieve e hidrología
<!-- id: mdtopx-relieve-hidrologia -->

Funciones del paquete [`mdtopx`](mdtopx.md) que analizan cómo drena el agua por el terreno: las líneas de ruptura del método hidrológico (sobre una rejilla o sobre una triangulación), las cuencas, las rejillas hidrológicas, las zonas inundables, el encharcamiento por lluvia y la simulación 2D de la inundación. Son las mismas que usan las herramientas de MDTopX [Extraer líneas de ruptura](../../modulo-virtualand/extraer-lineas-de-ruptura.md) y el [panel Hidrología](../../modulo-virtualand/hidrologia/README.md).

Las rejillas son objetos [`Grid`](mdtopx-mde.md#grid) y las triangulaciones, objetos `Mesh` (los de [`triangulate`](mdtopx-triangulacion.md)). Las superficies van en m², los volúmenes en m³ y los caudales en m³/s.

## Líneas de ruptura

### `hydrological_breaklines` y `hydrological_breaklines_tin`

```python
hydrological_breaklines(grid, params=HydrologicalBreaklineParams())
hydrological_breaklines_tin(mesh, params=HydrologicalBreaklineParams())
```

Devuelven un `HydrologicalBreaklines` con las vaguadas (la red de cauces, con su jerarquía), las divisorias (los límites entre cuencas, solo donde hay cresta) y las cumbres, fondos y collados con su persistencia.

* Sobre una **rejilla**, las líneas se ajustan al fondo o a la cresta de la superficie bicúbica si la rejilla está suavizada.
* Sobre una **triangulación**, las líneas van por las aristas de la malla (`mesh_vertices` da el vértice de cada una) y los puntos son vértices. No hace falta suavizar nada.

| `HydrologicalBreaklineParams` | Contenido |
|---|---|
| `threshold` | Área (m²) que tiene que drenar hacia un punto para que empiece una vaguada; 0 (por omisión): el 0,2 % del área. |
| `valley_area` | `True` (por omisión): el umbral es sobre el área de fondo de valle; `False`: sobre toda el área drenada. |
| `point_persistence` | Persistencia mínima (m) de las cumbres, fondos y collados; 1 por omisión. |
| `half_width` | Semiancho (m) del perfil del ajuste a la bicúbica; 0: el paso de la rejilla. No se usa en una triangulación. |
| `min_crest_vertices` | Vértices mínimos de un trozo de divisoria con cresta; 3 por omisión. |
| `max_gap` | Hueco (m) que se cierra entre trozos de divisoria; 0 (por omisión): no se une nada. Primero, dentro de la misma divisoria, siguiendo su trazado; después, entre divisorias distintas, por los extremos que son el más cercano el uno del otro. No se une nada que cruce una vaguada. |
| `merge_streams` | `True`: una vaguada por cauce principal, desde su cabecera hasta donde sale del modelo o desemboca en otro; `False` (por omisión): una por tramo. |
| `find_points` | `False`: no se buscan las cumbres, los fondos ni los collados, y `points` sale vacío. En un modelo grande tarda mucho menos, y las líneas son las mismas. `True` por omisión. |

`HydrologicalBreaklines` tiene `lines` (primero las vaguadas, en el orden de los tramos, y luego las divisorias) y `points`.

| `HydrologicalBreakline` | Contenido |
|---|---|
| `kind` | `BreaklineKind.Valley` o `BreaklineKind.Ridge`. |
| `vertices` | Lista de `BreaklineVertex`: `x`, `y`, `z`, `fitted` (el perfil transversal tiene un fondo o una cresta), `offset`, `curvature` y `slope_jump`. |
| `mesh_vertices` | Triangulación: el índice en la malla de cada vértice. Vacío en una rejilla. |
| `downstream` | Vaguadas: índice de la vaguada en la que desemboca; −1 si sale del modelo. |
| `order`, `shreve`, `horton`, `hack`, `tributaries` | Órdenes de Strahler, Shreve, Horton y Hack y afluentes (en las divisorias, `order` es el orden de la vaguada en la que se juntan las dos cuencas). |
| `area_start`, `area_end` | Vaguadas: área drenada por su primer y su último punto. |
| `length`, `drop` | Longitud en planta y desnivel (primer punto menos el último). |
| `slope_change`, `fitted_fraction`, `weight` | Cambio de pendiente medio, parte de los vértices ajustados e importancia de 0 a 1. |

| `HydrologicalCriticalPoint` | Contenido |
|---|---|
| `kind` | `CriticalPointKind.Summit`, `Pit` o `Saddle`. |
| `x`, `y`, `z` | Posición. `at_critical` es `True` si está en el punto crítico de la superficie (siempre, en una triangulación). |
| `persistence` | Prominencia (cumbres; infinita en la más alta), profundidad hasta el rebose (fondos) o la de la cumbre o el fondo que separa (collados). |
| `area`, `volume` | Fondos: lo que se inundaría hasta rebosar. Cumbres: lo que queda por encima de su collado. |

### `breaklines_scene`

```python
breaklines_scene(breaklines, codes=BreaklineCodes())
```

Las líneas y los puntos como una `Scene`, con la tabla de atributos RUPTURAS (la de la herramienta de MDTopX) enlazada a cada entidad. `BreaklineCodes` tiene los códigos (`valleys`, `ridges`, `summits`, `pits`, `saddles`), `code_by_order` (código seguido del orden: A1, A2…), `include_points` y la altura y la posición de los textos de cota (`text_height`, `text_dx`, `text_dy`).

## Cuencas y rejillas hidrológicas

### `basins`

```python
basins(grid, outlets, params=BasinParams())
```

Las cuencas de una lista de `Outlet(x, y, name)`, en su orden; devuelve una lista de `Basin`. Con `outlets` vacía y `params.auto_outlets = N`, las N cuencas mayores que salen de la rejilla.

| `BasinParams` | Contenido |
|---|---|
| `snap_radius` | m: el desagüe se lleva al nodo de más acumulación a esa distancia; 0: dos pasos de rejilla. |
| `network_threshold` | Área drenada (m²) de la red de cauces de las subcuencas; 0: el 0,2 % del área. |
| `sub_basins` | Una subcuenca por tramo de la red (`True` por omisión). |
| `auto_outlets` | Sin desagües: las N cuencas mayores. |
| `pd`, `i1_id`, `p0` | Método racional de la Instrucción 5.2-IC: precipitación diaria (mm), índice de torrencialidad I1/Id y umbral de escorrentía P0 (mm). Con los tres mayores que 0 se calcula el caudal. |

Cada `Basin` tiene el desagüe ajustado (`x`, `y`, `z`), `area`, `perimeter`, `gravelius`, las cotas (`min_elevation`, `mean_elevation`, `max_elevation`), `mean_slope`, el cauce principal (`channel_length`, `channel_drop`, `channel_slope`, `main_channel`), la curva hipsométrica (`hypsometric`, 11 cotas, e `hypsometric_integral`), los tiempos de concentración (`tc_temez`, `tc_kirpich`, en horas), el método racional (`ka`, `intensity`, `runoff_coefficient`, `kt`, `discharge`) con sus avisos de ámbito (`tc_below_quarter_hour`, `area_over_50km2`), el aviso de desagüe fuera del cauce (`off_channel`: a menos de 25 m, o 10 pasos, hay un nodo que drena diez veces más; `nearby_channel_distance` y `nearby_channel_area`, la distancia y lo que drena), el contorno (`rings`) y las subcuencas (`sub_basins`).

`write_basins_report(basins, params, path, title)` escribe el informe HTML de las cuencas y `basins_scene(basins, codes=BasinCodes())` las devuelve como una `Scene` con la tabla CUENCAS.

### `hydrology_grids`

```python
hydrology_grids(grid, network_threshold=0.0)
```

Devuelve un `HydrologyGrids` con siete rejillas: `accumulation` (m² drenados), `slope` (tan β), `twi`, `spi`, `ls`, `hand` (altura sobre el cauce más cercano aguas abajo, m) y `distance_to_stream` (m por el recorrido del agua).

## Zonas inundables: `flood_zones_hand`

```python
flood_zones_hand(grid, params=FloodParams())
```

Las zonas inundables por la altura sobre el cauce (HAND): con una lámina constante (`height`, 1 m por omisión) o, con `specific_discharge` (m³/s por km² drenado), con la lámina de cada tramo que da su caudal por la curva de gasto de Manning (`manning`, 0,035 por omisión). `network_threshold` es el área drenada de los cauces.

Devuelve un `FloodResult`: `depth` (rejilla de calados), `zones` (contorno, `area`, `volume`, `max_depth`), `area`, `volume` y, con caudal, `reaches` (por tramo: `length`, `slope`, `discharge`, `height` y `overflows`). `flood_scene(result, code="INUNDA")` las devuelve como una `Scene`.

## Encharcamiento: `ponding`

```python
ponding(grid, params=PondingParams())
```

El agua de una lluvia uniforme (`rain`, mm; con `p0`, la escorrentía de la 5.2-IC) que se queda en las depresiones: se llenan, rebosan a la vecina y se juntan. Devuelve un `PondingResult`: `depth`, `ponds` (cada `Pond` con su contorno, `level`, `area`, `volume`, `max_depth`, `spill_level`, `spills` y el collado `spill_x`, `spill_y`), `runoff`, `runoff_volume`, `stored_volume`, `outflow_volume`, `depressions` y `total_ponds`. `min_area` y `min_depth` filtran las láminas que salen como polígono. `ponding_scene(result, code="ENCHAR")` las devuelve como una `Scene`.

## Simulación 2D: `simulation_2d`

```python
simulation_2d(grid, params=Simulation2DParams())
```

La inundación en el tiempo con las ecuaciones de aguas someras (esquema inercial local). Los parámetros principales:

| `Simulation2DParams` | Contenido |
|---|---|
| `duration` | Segundos simulados (3600 por omisión). |
| `hyetograph`, `hyetograph_block` | Lluvia en mm/h de cada bloque y duración de los bloques en s (600 por omisión). |
| `infiltration` | `Infiltration.NONE`, `P0` (con `p0`, mm) o `HORTON` (con `horton_initial`, `horton_final` y `horton_k`). |
| `manning`, `manning_grid` | n de Manning (0,035) o una rejilla con el de cada celda. |
| `inflows`, `levels`, `control_points` | Entradas con su hidrograma (`Inflow`), niveles impuestos (`ImposedLevel`) y puntos de control (`ControlPoint`). |
| `open_edge`, `open_holes`, `outlet_slope` | El agua sale por el borde y por los huecos sin datos, con la pendiente de salida (0,001). |
| `arrival_threshold` | Calado (m) del tiempo de llegada; 0,01 por omisión. |

Devuelve un `Simulation2DResult` con las rejillas `max_depth`, `max_velocity`, `arrival_time`, `final_depth` y `max_depth_velocity`, las cifras del resumen (`flooded_area`, `high_hazard_area`, `median_arrival`), las zonas, las series de los puntos de control y el balance de volúmenes (`rain_volume`, `infiltrated_volume`, `outflow_volume`, `final_volume`, `volume_error`…). `simulation_2d_scene`, `write_simulation_2d_report` y `simulation_2d_map` (con `MapLayer.MAX_DEPTH`, `HAZARD` o `ARRIVAL_TIME`) dan el dibujo, el informe HTML y los mapas en color.

## Ejemplo

```python
import mdtopx
from mdtopx import (BreaklineKind, HydrologicalBreaklineParams, Options, Point3, hydrological_breaklines_tin,
                    breaklines_scene, triangulate)

# una triangulación de unos puntos (aquí, una rejilla de un valle en V a lo largo de x = 50)
puntos = [Point3(i * 2.5, j * 2.5, 100 + 0.2 * abs(i * 2.5 - 50) + 0.05 * j * 2.5) for j in range(41) for i in range(41)]
malla = triangulate(puntos, Options()).mesh

rupturas = hydrological_breaklines_tin(malla)
vaguadas = [l for l in rupturas.lines if l.kind == BreaklineKind.Valley]
principal = max(vaguadas, key=lambda l: l.length)
print(len(vaguadas), 'vaguadas; la principal mide', round(principal.length, 1), 'm y es de orden', principal.order)

escena = breaklines_scene(rupturas)   # con la tabla RUPTURAS, para guardarla con cualquier formato de dibujo
```
