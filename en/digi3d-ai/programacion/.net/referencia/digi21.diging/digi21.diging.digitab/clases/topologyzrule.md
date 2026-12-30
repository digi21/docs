# TopologyZRule
<!-- id: digi21.diging.digitab.topologyzrule -->
<!-- origen: 5680d3095900bbff323e1954af9e209660cf8071 -->

Namespace: `Digi21.DigiNG.DigiTab`  
Assembly: [Digi21.DigiNG](/digi3d-ai/programacion/.net/referencia/digi21.diging/)

Rule that determines the Z coordinates of the nodes and vertices of a segment of a topology.

Requires Digi3D.AI 2027.0.0.428 or later and the `Digi21.DigiNG` 26.2.0 package or later.

```csharp
public sealed class TopologyZRule
```

The class has no public constructors. A `TopologyZRule` object is obtained from [TopologyCode.DefaultZRule](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/clases/topologycode.md) and from [TopologyCode.ZRulesByOtherCode](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/clases/topologycode.md). The properties of `TopologyZRule` are read-only.

The rule corresponds to the **Z coordinate that a section with this code provides to the node** and **Z coordinate to assign to the vertices of a section with this code** options of the [Select codes for topology](/digi3d-ai/referencia/editor-de-tablas-de-codigos/pestanas/topologias/seleccionar-codigos-para-topologia.md#z-coordinate-that-a-section-with-this-code-provides-to-the-node-for-the-general-case) dialog box. `TopologyAnalyzer.CreatePolygon` and `CreatePolygons` apply these rules if the source of the polygon's Z coordinate is `FromGeometries`. That source is the [TopologyCentroid.PolygonZSource](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/clases/topologycentroid.md) value of the element of `Centroids` that matches the text of the enclosure's centroid; if no element matches or its value is `null`, it is the [TopologyDefinition.PolygonZSource](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/clases/topologydefinition.md) value.

## Properties

| Property | Description |
| :--- | :--- |
| [NodeZRule](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/enumeraciones/nodezrule.md) `NodeRule` | Rule applied to the node at the ends of the segment. |
| [VertexZAction](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/enumeraciones/vertexzaction.md) `VertexAction` | Operation applied to the intermediate vertices of the segment. |
| [VertexZCondition](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/enumeraciones/vertexzcondition.md) `VertexCondition` | Condition under which `VertexAction` is applied. |
| `string DtmTag` | Tag of the digital terrain models (DTMs) onto which the nodes and intermediate vertices are projected. An empty tag allows any DTM. |

## Example

This program displays the default Z rule (`DefaultZRule`) of each code of a topology:

```csharp
using Digi21.DigiNG.DigiTab;

if (args.Length != 2)
{
    Console.WriteLine("Uso: ReglasZ <tabla.tab.xml> <nombre de la topología>");
    return 1;
}

using var tabla = DigiTab.Load(args[0]);
using var topología = tabla.GetTopology(args[1]);

if (topología is null)
{
    Console.WriteLine($"La tabla de códigos no define la topología {args[1]}.");
    return 1;
}

foreach (var código in topología.Codes)
{
    var regla = código.DefaultZRule;
    Console.WriteLine($"{código.Name}: nodo {regla.NodeRule}, vértices {regla.VertexAction} ({regla.VertexCondition}), etiqueta de MDT «{regla.DtmTag}»");
}

return 0;
```
