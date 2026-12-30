# PolygonZSource
<!-- id: digi21.diging.digitab.polygonzsource -->
<!-- origen: bcbef00e14953136faa0b5ed2436bd0b3200c5e7 -->

Namespace: `Digi21.DigiNG.DigiTab`  
Assembly: [Digi21.DigiNG](/digi3d-ai/programacion/.net/referencia/digi21.diging/)

Source of the Z coordinate of the polygons formed by a topology. It is the value of [TopologyDefinition.PolygonZSource](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/clases/topologydefinition.md) and [TopologyCentroid.PolygonZSource](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/clases/topologycentroid.md). It corresponds to the **Polygon Z coordinates** option of the [Add topology](/digi3d-ai/referencia/editor-de-tablas-de-codigos/pestanas/topologias/anadir-topologia.md#polygon-z-coordinates) dialog box of the code table editor.

Requires Digi3D.AI 2027.0.0.428 or later and the `Digi21.DigiNG` 26.2.0 package or later.

```csharp
public enum PolygonZSource
```

## Values

| Value | Number | Meaning |
| :--- | :--- | :--- |
| `Centroid` | 0 | The vertices of the contour receive the Z coordinate of the centroid. |
| `FromGeometries` | 1 | 2.5D: the Z coordinate rules of each code ([TopologyZRule](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/clases/topologyzrule.md)) determine the Z of the contour. |
| `FromGeometries3D` | 2 | 3D: the Z coordinates of the geometries are kept unchanged. |
| `ProjectOnDtm` | 3 | The Z coordinate is obtained by projecting the contour onto a digital terrain model (DTM). |
| `HighestVertex` | 4 | The Z coordinate of the highest vertex of each ring. |

The numbers are the same in the NuGet package and in the installed assembly, unlike [GeometryType](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/enumeraciones/geometrytype.md).

## How Z is obtained with `ProjectOnDtm`

The types in [Digi21.DigiNG.Topology](/digi3d-ai/programacion/.net/referencia/digi21.diging.topology/) do not read any DTM. For each vertex that is projected, `TopologyAnalyzer.CreatePolygon` and `CreatePolygons` call the delegate that each method receives in the `projectZ` parameter. To obtain the Z coordinate of a vertex from an `.mdt` file, use [DigitalTerrainModelCollection.Project](/digi3d-ai/programacion/.net/referencia/digi21.diging.dtm/digitalterrainmodelcollection.md). The [TopologiasDesdeTabla](/digi3d-ai/programacion/.net/ejemplos/topologias-desde-tabla.md) example shows how to obtain Z from `.mdt` files when creating the polygons of a topology.
