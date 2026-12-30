# TopologyCodeRelationship
<!-- id: digi21.diging.digitab.topologycoderelationship -->
<!-- origen: a640871811762aff90e17e03ecbb311648dc448b -->

Namespace: `Digi21.DigiNG.DigiTab`  
Assembly: [Digi21.DigiNG](/digi3d-ai/programacion/.net/referencia/digi21.diging/)

Effect of the presence of a code in a ring on the decision that the ring forms a polygon. It is the value of [TopologyCode.Relationship](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/clases/topologycode.md). It corresponds to the **Relationship of these codes with the topology** option of the [Select codes for topology](/digi3d-ai/referencia/editor-de-tablas-de-codigos/pestanas/topologias/seleccionar-codigos-para-topologia.md#relationship-of-these-codes-with-the-topology) dialog box of the code table editor.

Requires Digi3D.AI 2027.0.0.428 or later and the `Digi21.DigiNG` 26.2.0 package or later.

```csharp
public enum TopologyCodeRelationship
```

## Values

| Value | Number | Meaning |
| :--- | :--- | :--- |
| `Required` | 0 | The code must be present in the ring for it to form a polygon. |
| `GuaranteesPolygon` | 1 | If the code is present in the ring, the ring forms a polygon. |
| `DoesNotGuaranteePolygon` | 2 | The presence of the code does not make the ring form a polygon. |
| `GuaranteesOnlyHoles` | 3 | If the code is present in the ring, the ring forms a hole and does not form a polygon. |
