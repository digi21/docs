# VertexZAction
<!-- id: digi21.diging.digitab.vertexzaction -->
<!-- origen: b2cb1c08be8e7674739899261cde46de4c2f400c -->

Namespace: `Digi21.DigiNG.DigiTab`  
Assembly: [Digi21.DigiNG](/digi3d-ai/programacion/.net/referencia/digi21.diging/)

Operation that a topology performs with the Z coordinate of the intermediate vertices of a segment, which are the vertices that are not nodes. It is the value of [TopologyZRule.VertexAction](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/clases/topologyzrule.md). The action is applied according to the [VertexZCondition](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/enumeraciones/vertexzcondition.md) condition.

Requires Digi3D.AI 2027.0.0.428 or later and the `Digi21.DigiNG` 26.2.0 package or later.

```csharp
public enum VertexZAction
```

## Values

| Value | Number | Meaning |
| :--- | :--- | :--- |
| `Keep` | 0 | The vertex keeps its Z coordinate. |
| `Interpolate` | 1 | The Z coordinate is linearly interpolated between the two nodes of the segment. |
| `CentroidZ` | 2 | The vertex receives the Z coordinate of the polygon centroid. |
| `ProjectOnDtm` | 3 | The vertex receives the Z coordinate that the digital terrain model (DTM) gives at the X and Y of the vertex. |
