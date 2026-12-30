# Topologies
<!-- id: digi21.diging.digitab.digitab.topologies -->
<!-- origen: 2bfaf6d11ba5714a95ff8d91a07b4c9bbcb1a572 -->

Namespace: `Digi21.DigiNG.DigiTab`  
Assembly: [Digi21.DigiNG](/digi3d-ai/programacion/.net/referencia/digi21.diging/)

Definitions of the topologies in the code table, in the order in which they are stored.

Requires Digi3D.AI 2027.0.0.428 or later and the `Digi21.DigiNG` 26.2.0 package or later.

```csharp
public IReadOnlyList<TopologyDefinition> Topologies { get; }
```

## Property value

Read-only list with one [TopologyDefinition](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/clases/topologydefinition.md) for each topology in the code table. The list is empty if the table defines none.

Each read of `Topologies` creates new objects with a copy of the code table data at that moment. Later changes to the table do not modify the objects already created. Each `TopologyDefinition` keeps references to the native code table until its `Dispose` is called: call `Dispose` on each element of the list when you finish using them.

## Example

```csharp
using var tabla = DigiTab.Load(@"C:\Tablas\tabla.tab.xml");

var topologías = tabla.Topologies;
foreach (var topología in topologías)
    Console.WriteLine($"{topología.Name}: {topología.Codes.Count} códigos, {topología.Centroids.Count} centroides");

foreach (var topología in topologías)
    topología.Dispose();
```
