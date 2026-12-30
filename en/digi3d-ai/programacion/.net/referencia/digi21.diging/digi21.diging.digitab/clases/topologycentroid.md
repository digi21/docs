# TopologyCentroid
<!-- id: digi21.diging.digitab.topologycentroid -->
<!-- origen: 0acb75cdc9f5286faf07774a5961227627d08c06 -->

Namespace: `Digi21.DigiNG.DigiTab`  
Assembly: [Digi21.DigiNG](/digi3d-ai/programacion/.net/referencia/digi21.diging/)

Text, or text prefix, that identifies a centroid in a topology, with the configuration applied to the polygons containing a centroid whose text matches the configured text or begins with the configured prefix.

Requires Digi3D.AI 2027.0.0.428 or later and the `Digi21.DigiNG` 26.2.0 package or later.

```csharp
public sealed class TopologyCentroid
```

The class has no public constructors. A `TopologyCentroid` object is obtained from [TopologyDefinition.Centroids](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/clases/topologydefinition.md). The properties of `TopologyCentroid` are read-only.

The data corresponds to the centroids configured in the [Add centroid](/digi3d-ai/referencia/editor-de-tablas-de-codigos/pestanas/topologias/anadir-centroide.md) dialog box of the code table editor. [Centroid](/digi3d-ai/referencia/editor-de-tablas-de-codigos/pestanas/topologias/centroide.md) explains what a centroid is and its value dictionary.

## Properties

| Property | Description |
| :--- | :--- |
| `string Text` | Centroid text or, if `IsPrefix` is `true`, its prefix. |
| `bool IsPrefix` | `true` if `Text` is a prefix: any centroid text that begins with `Text` matches. |
| `string Description` | Centroid description. |
| `string FillColor` | Fill color of the polygons that contain this centroid. |
| [PolygonZSource](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/enumeraciones/polygonzsource.md)`?` `PolygonZSource` | Source of the Z coordinate of the polygon. With `null`, the polygon uses the source in [TopologyDefinition.PolygonZSource](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/clases/topologydefinition.md). |
| `IReadOnlyDictionary<string, string>` `FieldValues` | Names and values of the fields used by the database substitutions of the `EXPORT_TOPOLOGY` command. `TopologyAnalyzer.CreatePolygon` and `CreatePolygons` do not apply `FieldValues` to the polygon. |

## Example

This program displays the centroids of a topology:

```csharp
using Digi21.DigiNG.DigiTab;

if (args.Length != 2)
{
    Console.WriteLine("Uso: CentroidesDeTopologia <tabla.tab.xml> <nombre de la topología>");
    return 1;
}

using var tabla = DigiTab.Load(args[0]);
using var topología = tabla.GetTopology(args[1]);

if (topología is null)
{
    Console.WriteLine($"La tabla de códigos no define la topología {args[1]}.");
    return 1;
}

foreach (var centroide in topología.Centroids)
{
    var origenZ = centroide.PolygonZSource?.ToString() ?? $"{topología.PolygonZSource} (el de la topología)";
    Console.WriteLine($"{centroide.Text}{(centroide.IsPrefix ? "*" : "")}: {centroide.Description}; Z: {origenZ}; {centroide.FieldValues.Count} valores");
}

return 0;
```
