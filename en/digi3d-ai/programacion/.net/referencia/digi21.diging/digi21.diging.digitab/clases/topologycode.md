# TopologyCode
<!-- id: digi21.diging.digitab.topologycode -->
<!-- origen: 0c81ff6c48090c28167620dfbadc7c58c4ca027b -->

Namespace: `Digi21.DigiNG.DigiTab`  
Assembly: [Digi21.DigiNG](/digi3d-ai/programacion/.net/referencia/digi21.diging/)

Code that takes part in a topology, with the configuration it has in that topology.

Requires Digi3D.AI 2027.0.0.428 or later and the `Digi21.DigiNG` 26.2.0 package or later.

```csharp
public sealed class TopologyCode
```

The class has no public constructors. A `TopologyCode` object is obtained from [TopologyDefinition.Codes](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/clases/topologydefinition.md). The properties of `TopologyCode` are read-only.

The data corresponds to the [Select codes for topology](/digi3d-ai/referencia/editor-de-tablas-de-codigos/pestanas/topologias/seleccionar-codigos-para-topologia.md) dialog boxes of the code table editor.

## Properties

| Property | Description |
| :--- | :--- |
| `string Name` | Code name. Can contain the `*` and `?` wildcards. |
| [TopologyCodeRelationship](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/enumeraciones/topologycoderelationship.md) `Relationship` | Effect of the presence of the code in a ring on the decision that the ring forms a polygon. |
| `string ExcludeCondition` | Python expression that excludes a geometry from the topology when its result is true. An empty string disables the exclusion condition. To analyze a topology with an exclusion condition, `TopologyAnalyzer.AnalyzeTopology` needs the [TopologyAnalysisHandlers.EvaluateExcludeCondition](/digi3d-ai/programacion/.net/referencia/digi21.diging.topology/topologyanalysishandlers.md) delegate. |
| `int Priority` | Code priority. If a line has several codes of the topology, the configuration of the code with the highest priority is used. The [NodeZRule.HighestPriorityLine](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/enumeraciones/nodezrule.md) node rule compares this value between the two segments. |
| [TopologyZRule](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/clases/topologyzrule.md) `DefaultZRule` | Z coordinate rule of the segments with this code, when `ZRulesByOtherCode` has no entry for the code of the adjacent segment. |
| `IReadOnlyDictionary<string, TopologyZRule>` `ZRulesByOtherCode` | Z coordinate rules that replace `DefaultZRule` when the segment meets a segment whose code is the dictionary key. |

## Example

This program displays the codes of a topology with their relationship, priority and exclusion condition:

```csharp
using Digi21.DigiNG.DigiTab;

if (args.Length != 2)
{
    Console.WriteLine("Uso: CodigosDeTopologia <tabla.tab.xml> <nombre de la topología>");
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
    var exclusión = código.ExcludeCondition.Length == 0 ? "sin condición de exclusión" : $"excluye si {código.ExcludeCondition}";
    Console.WriteLine($"{código.Name}: {código.Relationship}, prioridad {código.Priority}, {exclusión}, {código.ZRulesByOtherCode.Count} reglas de Z por otro código");
}

return 0;
```
