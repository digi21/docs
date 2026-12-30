# GetTopology
<!-- id: digi21.diging.digitab.digitab.gettopology -->
<!-- origen: b0236d9f0c68172c8f235e7a843a362cfbde0139 -->

Namespace: `Digi21.DigiNG.DigiTab`  
Assembly: [Digi21.DigiNG](/digi3d-ai/programacion/.net/referencia/digi21.diging/)

Returns the definition of the topology with the given name.

Requires Digi3D.AI 2027.0.0.428 or later and the `Digi21.DigiNG` 26.2.0 package or later.

```csharp
public TopologyDefinition GetTopology(string name)
```

## Parameters

| Parameter | Description |
| :--- | :--- |
| `name` | Topology name. The comparison is case-insensitive. |

## Returns

A new [TopologyDefinition](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/clases/topologydefinition.md) with a copy of the topology data, or `null` if the code table does not define any topology with that name. Each call that finds a topology with the given name creates a new object. Call `Dispose` (or use `using`) when you no longer need the definition.

## Exceptions

| Exception | When |
| :--- | :--- |
| `ArgumentNullException` | `name` is `null`. |

## Example

```csharp
using var tabla = DigiTab.Load(@"C:\Tablas\tabla.tab.xml");
using var topología = tabla.GetTopology("ACERA");

if (topología is null)
    Console.WriteLine("La tabla de códigos no define la topología ACERA.");
else
    Console.WriteLine($"Los polígonos de ACERA tienen el código {topología.PolygonCode}.");
```
