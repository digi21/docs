# TopologyDefinition
<!-- id: digi21.diging.digitab.topologydefinition -->
<!-- origen: 398b905614cd31a5d24d896950899822506cc20d -->

Namespace: `Digi21.DigiNG.DigiTab`  
Assembly: [Digi21.DigiNG](/digi3d-ai/programacion/.net/referencia/digi21.diging/)

Definition of a topology stored in a code table: the codes that take part, the centroids, the code of the resulting polygon and the Z coordinate rules. It is the configuration that the code table editor saves in the [Topologies](/digi3d-ai/referencia/editor-de-tablas-de-codigos/pestanas/topologias/README.md) tab.

Requires Digi3D.AI 2027.0.0.428 or later and the `Digi21.DigiNG` 26.2.0 package or later.

```csharp
public sealed class TopologyDefinition : IDisposable
```

Implements: `IDisposable`.

The class has no public constructors. A `TopologyDefinition` object is obtained in two ways:

- With the [DigiTab.Topologies](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/clases/digitab/propiedades/topologies.md) property, which creates one definition for each topology in the code table.
- With the [DigiTab.GetTopology](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/clases/digitab/metodos/gettopology.md) method, which creates the definition of the topology with the given name.

The properties are a copy of the code table data taken when the object is created. Modifying the code table after creating a `TopologyDefinition` does not change the properties of that object. The properties are read-only.

Each `TopologyDefinition` keeps references to the native definition and to the native code table until `Dispose` is called. Call `Dispose` (or use `using`) when you no longer use the definition, also with the definitions returned by `Topologies`. After `Dispose`, passing the definition to `TopologyAnalyzer.AnalyzeTopology`, `CreatePolygon` or `CreatePolygons` throws `ObjectDisposedException`. The properties of the definition keep their value.

The definition is used with the methods of [TopologyAnalyzer](/digi3d-ai/programacion/.net/referencia/digi21.diging.topology/topologyanalyzer.md), which reproduce the [BINTOP](/digi3d-ai/referencia/ventana-de-dibujo/ordenes/b/bintop.md)`=#nombre` and [TOPOLOGY\_FROM\_POLYGON](/digi3d-ai/referencia/ventana-de-dibujo/ordenes/t/topologia-a-poligono.md) commands.

## Properties

| Property | Description |
| :--- | :--- |
| `string Name` | Topology name. |
| `string Submenu` | Submenu of the Topology menu in which the topology appears. |
| `string PolygonCode` | Code assigned to the polygons formed by the topology. `CreatePolygon` replaces in `PolygonCode` the variables `$(CodigoCentroide)`, `$(CodCentroid)`, `$(CentroidCode)` and `$(CenrtoidCode)` with the code of the enclosure's centroid, and `$(TextoCentroide)` and `$(TextCentroid)` with its text. |
| [PolygonZSource](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/enumeraciones/polygonzsource.md) `PolygonZSource` | Source of the Z coordinate of the polygons. If an element of `Centroids` matches the text of the enclosure's centroid and its [TopologyCentroid.PolygonZSource](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/clases/topologycentroid.md) property has a value, `CreatePolygon` uses that value instead of `TopologyDefinition.PolygonZSource`. |
| [ClosingNodeZ](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/enumeraciones/closingnodez.md) `ClosingNodeZ` | Operation performed when the first and last vertices of the contour of a polygon have different Z coordinates. |
| `string DtmTag` | Tag of the digital terrain models (DTMs) onto which the polygons are projected. Only used with `PolygonZSource.ProjectOnDtm`. An empty tag allows any DTM. |
| `bool Requires3DContinuity` | `true` if the topology only forms the polygons that have 3D continuity, that is, whose arcs are joined by also comparing the Z of their endpoints. |
| `bool ReportPolygonsWithoutCentroid` | `true` if topology generation reports polygons without a centroid as errors; with `false`, generation ignores those polygons. |
| `string HoleCentroidText` | Centroid text that declares that the polygon is a hole. |
| `bool CopyTableAndRecordFromCentroid` | `true` if `CreatePolygon` copies to the polygon the database table and record identifier of the first code of the centroid. |
| `bool CopyDatabaseAttributesFromCentroid` | `true` if `CreatePolygon` copies to the polygon the database attributes of the first code of the centroid. |
| `string FillColorWithoutCentroid` | Fill color of the polygons without a centroid. |
| `string FillColorUnknownCentroid` | Fill color of the polygons whose centroid text is not defined in `Centroids`. |
| `IReadOnlyList<`[TopologyCode](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/clases/topologycode.md)`>` `Codes` | Codes that take part in the topology. |
| `IReadOnlyList<`[TopologyCentroid](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/clases/topologycentroid.md)`>` `Centroids` | Centroids defined by the topology. |

The properties correspond to the fields of the [Add topology](/digi3d-ai/referencia/editor-de-tablas-de-codigos/pestanas/topologias/anadir-topologia.md) dialog box and of the lists of codes and centroids in the [Topologies](/digi3d-ai/referencia/editor-de-tablas-de-codigos/pestanas/topologias/README.md) tab.

## Methods

| Method | Description |
| :--- | :--- |
| `void Dispose()` | Releases the references to the native definition and to the native code table. |

## Example

This program displays the data of each topology in a code table:

```csharp
using Digi21.DigiNG.DigiTab;

if (args.Length != 1)
{
    Console.WriteLine("Uso: ListaTopologias <tabla.tab.xml>");
    return 1;
}

using var tabla = DigiTab.Load(args[0]);

// Each read of Topologies creates new objects: it is read once.
var topologías = tabla.Topologies;

try
{
    foreach (var topología in topologías)
    {
        Console.WriteLine($"{topología.Name} (submenú «{topología.Submenu}»): polígonos con el código {topología.PolygonCode}, Z {topología.PolygonZSource}");
        Console.WriteLine($"  Continuidad 3D: {topología.Requires3DContinuity}; centroide de huecos: «{topología.HoleCentroidText}»");
        Console.WriteLine($"  Códigos: {string.Join(", ", topología.Codes.Select(código => código.Name))}");
        Console.WriteLine($"  Centroides: {string.Join(", ", topología.Centroids.Select(centroide => centroide.Text))}");
    }
}
finally
{
    foreach (var topología in topologías)
        topología.Dispose();
}

return 0;
```
