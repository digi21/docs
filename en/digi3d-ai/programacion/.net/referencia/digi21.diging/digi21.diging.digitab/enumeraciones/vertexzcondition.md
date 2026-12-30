# VertexZCondition
<!-- id: digi21.diging.digitab.vertexzcondition -->
<!-- origen: cf85ec7315024a4ee1b828439b7ab367fdea6e8a -->

Namespace: `Digi21.DigiNG.DigiTab`  
Assembly: [Digi21.DigiNG](/digi3d-ai/programacion/.net/referencia/digi21.diging/)

Condition under which a [VertexZAction](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/enumeraciones/vertexzaction.md) is applied to the intermediate vertices of a segment. It is the value of [TopologyZRule.VertexCondition](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/clases/topologyzrule.md).

Requires Digi3D.AI 2027.0.0.428 or later and the `Digi21.DigiNG` 26.2.0 package or later.

```csharp
public enum VertexZCondition
```

## Values

| Value | Number | Meaning |
| :--- | :--- | :--- |
| `Always` | 0 | The action is always applied. |
| `IfBothEndpointsMatchAdjacentSegmentsInXyz` | 1 | The action is applied if, at each endpoint, the segment and the adjacent segment have the same X, Y and Z. |
| `IfAtLeastOneEndpointMatchesAdjacentSegmentInXyz` | 2 | The action is applied if, at one or both endpoints, the segment and the segment adjacent to that endpoint have the same X, Y and Z. |
| `IfBothNodesUseCurrentSegmentZ` | 3 | The action is applied if both nodes receive the Z coordinate of the segment to which the rule is applied. |

## Action when the condition is false

If the condition is false, the intermediate vertices of the segment do not receive the `VertexAction` action and receive another one:

| `VertexAction` | Action applied if the condition is false |
| :--- | :--- |
| `Keep` | `Interpolate` |
| `Interpolate` | `Keep` |
| `CentroidZ` | `Keep` |
| `ProjectOnDtm` | `Interpolate` |

Other cases:

- If the polygon has no centroid, `CentroidZ` applies `Keep`.
- If the native code of Digi3D.AI has no function for projecting onto a digital terrain model (DTM), `ProjectOnDtm` applies `Interpolate`. `TopologyAnalyzer.CreatePolygon` and `CreatePolygons` always provide that function to the native code: if `projectZ` is `null` or returns `null`, the function returns the Z coordinate of the vertex itself and `ProjectOnDtm` keeps that Z. The .NET methods `CreatePolygon` and `CreatePolygons` never reach the case in which `ProjectOnDtm` applies `Interpolate`.
