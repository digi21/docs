# ClosingNodeZ
<!-- id: digi21.diging.digitab.closingnodez -->
<!-- origen: 62dec982d307ba3f193b9314f8206bf132da4a53 -->

Namespace: `Digi21.DigiNG.DigiTab`  
Assembly: [Digi21.DigiNG](/digi3d-ai/programacion/.net/referencia/digi21.diging/)

Operation that a topology performs when the first and last vertices of the contour of a polygon, which match in X and Y, have different Z coordinates. It is the value of [TopologyDefinition.ClosingNodeZ](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/clases/topologydefinition.md).

Requires Digi3D.AI 2027.0.0.428 or later and the `Digi21.DigiNG` 26.2.0 package or later.

```csharp
public enum ClosingNodeZ
```

## Values

| Value | Number | Meaning |
| :--- | :--- | :--- |
| `Unchanged` | 0 | The contour is not modified, so it may not close in Z. |
| `FirstVertex` | 1 | The Z coordinate of the first vertex is written to both vertices. |
| `LastVertex` | 2 | The Z coordinate of the last vertex is written to both vertices. |
| `Highest` | 3 | The higher of the two Z coordinates is written to both vertices. |
| `Lowest` | 4 | The lower of the two Z coordinates is written to both vertices. |
| `Average` | 5 | The average of the two Z coordinates is written to both vertices. |
