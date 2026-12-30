# NodeZRule
<!-- id: digi21.diging.digitab.nodezrule -->
<!-- origen: c456bf6425e0ada91cb253035510ca07d194e2af -->

Namespace: `Digi21.DigiNG.DigiTab`  
Assembly: [Digi21.DigiNG](/digi3d-ai/programacion/.net/referencia/digi21.diging/)

Z coordinate that a node, which is the endpoint shared by two segments, receives when the two segments have different Z coordinates at that endpoint. It is the value of [TopologyZRule.NodeRule](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/clases/topologyzrule.md). It corresponds to the **Z coordinate that a section with this code provides to the node** option of the [Select codes for topology](/digi3d-ai/referencia/editor-de-tablas-de-codigos/pestanas/topologias/seleccionar-codigos-para-topologia.md#z-coordinate-that-a-section-with-this-code-provides-to-the-node-for-the-general-case) dialog box.

Requires Digi3D.AI 2027.0.0.428 or later and the `Digi21.DigiNG` 26.2.0 package or later.

```csharp
public enum NodeZRule
```

## Values

| Value | Number | Meaning |
| :--- | :--- | :--- |
| `HighestPriorityLine` | 0 | The Z coordinate of the segment whose code has the highest priority ([TopologyCode.Priority](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/clases/topologycode.md)). |
| `ThisCode` | 1 | The Z coordinate of the segment that has this code. |
| `OtherCode` | 2 | The Z coordinate of the other segment. |
| `HighestZ` | 3 | The higher of the Z coordinates of the two segments. |
| `LowestZ` | 4 | The lower of the Z coordinates of the two segments. |
| `CentroidZ` | 5 | The Z coordinate of the polygon centroid. If the polygon has no centroid, the node receives the Z coordinate of the segment to which the rule is applied. |
| `Interpolate` | 6 | Value 6 of the code table, which the code table editor displays as **Interpolate**. It does not interpolate: it assigns to the node the Z coordinate of the polygon centroid or, if the polygon has no centroid, the Z coordinate of the segment to which the rule is applied. |
| `ProjectOnDtm` | 7 | The Z coordinate obtained by projecting the node onto a digital terrain model (DTM). |

The `Interpolate` value (6, **Interpolate** in the code table editor) does not interpolate between the two segments: it assigns to the node the Z coordinate of the polygon centroid or, if there is no centroid, that of the segment to which the rule is applied. The name `Interpolate` is the public name of the value in the assembly and in the package.
