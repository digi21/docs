# TopologyAnalysisHandlers
<!-- id: digi21.diging.topology.topologyanalysishandlers -->
<!-- origen: a87e53ee53dbebae78be4cc8368f580f32cb7acf -->

Namespace: `Digi21.DigiNG.Topology`  
Assembly: [Digi21.DigiNG.Topology](/digi3d-ai/programacion/.net/referencia/digi21.diging.topology/)

Delegates that [TopologyAnalyzer.AnalyzeTopology](/digi3d-ai/programacion/.net/referencia/digi21.diging.topology/topologyanalyzer.md) invokes while it forms the topology of a [TopologyDefinition](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/clases/topologydefinition.md). The notification delegates can be `null`. `EvaluateExcludeCondition` is required if any code of the topology has a non-empty exclusion condition.

Requires the `Digi21.DigiNG.Topology` 26.1.0 package and Digi3D.AI 2027.0.0.428 or later.

```csharp
public sealed class TopologyAnalysisHandlers
```

## Constructors

```csharp
public TopologyAnalysisHandlers()
```

Creates an object with all the delegates set to `null`.

## Properties

Each property can be read and assigned. `AnalyzeTopology` reads the properties only once, when it starts: assigning a property during the analysis does not affect the analysis in progress.

| Property | Description |
| :--- | :--- |
| `Action<int> ProgressChanged` | Receives the progress percentage, from 0 to 100, of each phase of the analysis: the formation of the rings and the assignment of holes and centroids to the rings. The percentage starts again at 0 in each phase. |
| `Action<ReadOnlyLine> LineWithDoublePoints` | Receives each line with a code of the topology whose first two vertices, or last two, have the same X and Y. If any line is reported, `AnalyzeTopology` throws an exception when the analysis finishes. |
| `Action<Entity> EntityWithFewerThanTwoVertices` | Receives each point and each line with fewer than two vertices that has a code of the topology. If any entity is reported, `AnalyzeTopology` throws an exception when the analysis finishes. |
| `Action<IEnumerable<ReadOnlyLine>> RingWithoutArea` | Receives the lines of each ring that encloses no area. That ring does not form a polygon. |
| `Action<ClosedLoopWithHoles> PolygonWithoutCentroid` | Receives each polygon that contains no centroid. Only invoked if [TopologyDefinition.ReportPolygonsWithoutCentroid](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/clases/topologydefinition.md) is `true`; if it is `false`, `AnalyzeTopology` discards those polygons without reporting them. |
| `Action<IEnumerable<ReadOnlyText>> DuplicatedCentroids` | Receives the centroids of each polygon that contains more than one centroid. If no entity has a code of the topology, so that no ring can be formed, it receives all the texts that have been read as centroids. |
| `Action<IEnumerable<ReadOnlyText>> CentroidsWithoutPolygon` | Receives, only once, the centroids that are not inside any polygon. |
| `Action<Entity> EntityNotInValidPolygon` | Receives each line or polygon that has a code with the [Required or GuaranteesPolygon](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/enumeraciones/topologycoderelationship.md) relationship and is not part of any valid polygon. Only invoked if `ReportPolygonsWithoutCentroid` is `false`. Receives the same instance that was passed in the `entities` collection. |
| `Func<Entity, string, bool> EvaluateExcludeCondition` | Evaluates the [exclusion condition](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/clases/topologycode.md) of a code for an entity that has that code, and returns `true` to exclude the entity from the topology. Receives the entity and the condition, which is a Python expression. Required if any code of the topology has a non-empty exclusion condition. |

## Exceptions thrown by the delegates

If a delegate throws an exception, `AnalyzeTopology` stops invoking delegates, lets the native analysis finish and throws that exception when it finishes.

## Exclusion conditions outside Digi3D.AI

The exclusion conditions of the codes are Python expressions that Digi3D.AI evaluates with its interpreter. `AnalyzeTopology` does not evaluate the exclusion conditions by itself: the program has to evaluate the expression with its own code in `EvaluateExcludeCondition`, or not analyze the topologies that have any exclusion condition. The [TopologiasDesdeTabla](/digi3d-ai/programacion/.net/ejemplos/topologias-desde-tabla.md) example does not define the `EvaluateExcludeCondition` delegate and shows the error produced by a topology with exclusion conditions.

## Example

This program forms a topology from a code table on a `.bind` file and counts the errors reported by each delegate:

```csharp
using Digi21.DigiNG.DigiTab;
using Digi21.DigiNG.IO.BinDouble;
using Digi21.DigiNG.Topology;

if (args.Length != 3)
{
    Console.WriteLine("Uso: Recintos <archivo.bind> <tabla.tab.xml> <nombre de la topología>");
    return 1;
}

using var tabla = DigiTab.Load(args[1]);
using var topología = tabla.GetTopology(args[2]);

if (topología is null)
{
    Console.WriteLine($"La tabla de códigos no define la topología {args[2]}.");
    return 1;
}

using var archivo = new BinDouble(args[0], tabla, true);
var entidades = archivo.ToList();

int numeroDeAnillosSinArea = 0, numeroDePoligonosSinCentroide = 0, numeroDePoligonosConVariosCentroides = 0, numeroDeCentroidesSinPoligono = 0;
var manejadores = new TopologyAnalysisHandlers
{
    RingWithoutArea = líneas => numeroDeAnillosSinArea++,
    PolygonWithoutCentroid = recinto => numeroDePoligonosSinCentroide++,
    DuplicatedCentroids = textos => numeroDePoligonosConVariosCentroides++,
    CentroidsWithoutPolygon = textos => numeroDeCentroidesSinPoligono += textos.Count(),
};

try
{
    var recintos = entidades.AnalyzeTopology(topología, manejadores).ToList();
    Console.WriteLine($"{recintos.Count} polígonos; {numeroDeAnillosSinArea} anillos sin área; {numeroDePoligonosSinCentroide} polígonos sin centroide; " +
        $"{numeroDePoligonosConVariosCentroides} polígonos con varios centroides; {numeroDeCentroidesSinPoligono} centroides fuera de un polígono.");
}
catch (Exception ex)
{
    Console.WriteLine(ex.Message);
    return 1;
}

return 0;
```
