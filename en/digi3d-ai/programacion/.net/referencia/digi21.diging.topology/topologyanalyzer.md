# TopologyAnalyzer
<!-- id: digi21.diging.topology.topologyanalyzer -->
<!-- origen: 5841e249325e317fdcc7170e21a74f1d6e33ca04 -->

Namespace: `Digi21.DigiNG.Topology`  
Assembly: [Digi21.DigiNG.Topology](/digi3d-ai/programacion/.net/referencia/digi21.diging.topology/)

Forms polygons enclosed by a set of lines (the topology) and assigns a centroid to each polygon, that is, text located inside it.

```csharp
public static class TopologyAnalyzer
```

## How polygons are formed

`AnalyzeTopology` works with arcs and nodes. An arc is a line; a node is an XY coordinate where an arc ends. The algorithm traverses arcs around each node, sorted by azimuth, and forms closed rings:

- A ring with positive area is a polygon: returned as a [ClosedLoopWithHoles](/digi3d-ai/programacion/.net/referencia/digi21.diging.topology/closedloopwithholes.md).
- A ring with negative area is an island. Islands are not returned as polygons. If `analyzePolygonRelationship` is `true`, each island inside a polygon is added to its `Holes`; an island inside another island of the same polygon is not added.
- A ring passing through the same vertex twice encloses no area and is not returned. It is reported through `openPolygon`.

Only lines form arcs, and only line endpoints (first and last vertices) are nodes: two lines crossing without a common endpoint are not split at the crossing. Use [IntersectionDetector](/digi3d-ai/programacion/.net/referencia/digi21.diging.topology/intersectiondetector.md) to find those intersections.

Entities considered:

| Entity | Use |
| :--- | :--- |
| `ReadOnlyLine` with 2 or more vertices | Arc. |
| `ReadOnlyLine` with fewer than 2 vertices, `ReadOnlyPoint` | Reported through `entityWithOnlyOnePoint` and the method throws an exception. |
| `ReadOnlyText` | Stored as a centroid, but `AnalyzeTopology` does not assign it to any polygon: call `AnalyzeCentroids`. |
| `ReadOnlyPolygon`, `ReadOnlyComplex` | Ignored. |

Deleted (`Deleted`) entities, hidden entities and those without any code turned on in the drawing window are also ignored.

## Static methods

The `AnalyzeTopology` overloads that receive `TopologyDefinition` and the `CreatePolygon` and `CreatePolygons` methods use a [topology definition](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/clases/topologydefinition.md) from the code table and require the `Digi21.DigiNG.Topology` 26.1.0 package and Digi3D.AI 2027.0.0.428 or later. The other overloads are in the package since version 26.0.0.

### AnalyzeTopology

```csharp
public static IEnumerable<ClosedLoopWithHoles> AnalyzeTopology(
    this IEnumerable<Entity> entities, bool analyzePolygonRelationship)

public static IEnumerable<ClosedLoopWithHoles> AnalyzeTopology(
    this IEnumerable<Entity> entities, bool analyzePolygonRelationship, Action<int> progressChanged)

public static IEnumerable<ClosedLoopWithHoles> AnalyzeTopology(
    this IEnumerable<Entity> entities,
    bool analyzePolygonRelationship,
    Action<int> progressChanged,
    Action<ReadOnlyLine> lineWithDoublePoints,
    Action<Entity> entityWithOnlyOnePoint,
    Action<IEnumerable<ReadOnlyLine>> openPolygon)
```

Forms the polygons of `entities` and returns them in a list. Parameters absent from shorter overloads are `null`, and a `null` delegate is not called.

| Parameter | Description |
| :--- | :--- |
| `entities` | Topology entities. The sequence is iterated only once, at the start of analysis. |
| `analyzePolygonRelationship` | `true` to find islands inside each polygon and add them to its `Holes`. With `false`, `Holes` remains empty. |
| `progressChanged` | Receives progress percentage, from 0 to 99. Called while forming rings and again, starting from 0, while finding islands. |
| `lineWithDoublePoints` | Receives each line whose first two or last two vertices have the same X and Y. |
| `entityWithOnlyOnePoint` | Receives each point and each line with fewer than 2 vertices. |
| `openPolygon` | Receives the lines of each ring passing through the same vertex twice. A line traversed by the ring in both directions appears twice. |

The `lineWithDoublePoints` and `entityWithOnlyOnePoint` delegates are called with all problematic entities, and the method then throws the exception:

| Exception | When |
| :--- | :--- |
| `Exception` with message "Detected lines with double points" | A line's first two or last two vertices are equal in XY. "Detected lines with double points" takes precedence over "Entities detected with a single point". |
| `Exception` with message "Entities detected with a single point" | `entities` contains a point or a line with fewer than 2 vertices. |
| `Exception` with message "There is not enough data" | `entities` contains no valid line. |

Messages are displayed in Digi3D.AI's language. Duplicate vertices in the middle of a line do not cause an error.

### AnalyzeCentroids

```csharp
public static void AnalyzeCentroids(
    this IEnumerable<ClosedLoopWithHoles> polygons, IEnumerable<ReadOnlyText> centroids)

public static void AnalyzeCentroids(
    this IEnumerable<ClosedLoopWithHoles> polygons, IEnumerable<ReadOnlyText> centroids,
    Action<int> progressChanged)

public static void AnalyzeCentroids(
    this IEnumerable<ClosedLoopWithHoles> polygons, IEnumerable<ReadOnlyText> centroids,
    Action<ClosedLoopWithHoles, IEnumerable<ReadOnlyText>> duplicatedCentroids)

public static void AnalyzeCentroids(
    this IEnumerable<ClosedLoopWithHoles> polygons, IEnumerable<ReadOnlyText> centroids,
    Action<ClosedLoopWithHoles, IEnumerable<ReadOnlyText>> duplicatedCentroids,
    Action<int> progressChanged)
```

Assigns each polygon's `Centroid` property in `polygons` the first text in `centroids`, in increasing Y order, whose insertion point is inside the polygon or on its boundary. A point inside a polygon's hole is outside. If the polygon contains no text, `Centroid` remains unchanged.

| Parameter | Description |
| :--- | :--- |
| `polygons` | Polygons returned by `AnalyzeTopology`. |
| `centroids` | Text entities that can serve as centroids. |
| `duplicatedCentroids` | Receives each polygon containing more than one text entity, along with all those text entities (including the assigned one). |
| `progressChanged` | Receives progress percentage, from 0 to 99: called before analyzing each polygon when the percentage changes. |

Polygons are analyzed in `polygons` order. Text assigned as one polygon's centroid is not considered for subsequent polygons, either for assignment or for `duplicatedCentroids`. Text contained by a polygon but not assigned to it remains available to subsequent polygons.

Throws `NullReferenceException` if an element of `polygons` has `Polygon` set to `null`, for example a `ClosedLoopWithHoles` created through its constructor.

### AnalyzeTopology with a topology definition

```csharp
public static IEnumerable<ClosedLoopWithHoles> AnalyzeTopology(
    this IEnumerable<Entity> entities, TopologyDefinition topology)

public static IEnumerable<ClosedLoopWithHoles> AnalyzeTopology(
    this IEnumerable<Entity> entities, TopologyDefinition topology, TopologyAnalysisHandlers handlers)
```

Forms the topology of `entities` with the code table [topology definition](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/clases/topologydefinition.md) specified by `topology`, as the [BINTOP](/digi3d-ai/referencia/ventana-de-dibujo/ordenes/b/bintop.md)`=#nombre` command does. Requires the `Digi21.DigiNG.Topology` 26.1.0 package and Digi3D.AI 2027.0.0.428 or later.

| Parameter | Description |
| :--- | :--- |
| `entities` | Entities to analyze. Only entities that are not deleted, not hidden, not outside the area of interest and that have a code of the topology take part. |
| `topology` | Topology definition. Provides the codes, the 3D continuity requirement (`Requires3DContinuity`) and the text of hole centroids (`HoleCentroidText`). |
| `handlers` | Delegates that receive progress and errors and that evaluate exclusion conditions. Can be `null`. See [TopologyAnalysisHandlers](/digi3d-ai/programacion/.net/referencia/digi21.diging.topology/topologyanalysishandlers.md). |

Returns the valid polygons that are not holes, each with its holes and centroid. The centroid is `null` if the polygon contains none. The collection is empty if no entity has a code of the topology or if no polygon is formed.

The polygons returned by the method keep references to the entities in `entities`, and `CreatePolygon` reads the native coordinates of those entities. Do not release the entities or close the drawing file they were read from while you use the polygons.

| Exception | When |
| :--- | :--- |
| `ArgumentNullException` | `entities` or `topology` is `null`. |
| `ArgumentException` | A code of the topology has a non-empty exclusion condition and there is no `EvaluateExcludeCondition` delegate: the overload without `handlers` always throws the exception, and the overload with `handlers` throws it if `handlers` or its `EvaluateExcludeCondition` property is `null`. Also if `entities` contains a `null` element. |
| `ObjectDisposedException` | `Dispose` has been called on `topology`. |
| `Exception` | The first two or last two vertices of a line have the same X and Y, or an entity is a point or a line with fewer than two vertices. Before throwing the exception, the method passes each affected entity to the `LineWithDoublePoints` or `EntityWithFewerThanTwoVertices` delegate, if it is not `null`. |

#### Differences from the BINTOP command

- `AnalyzeTopology` throws an exception when it detects double points or entities with a single point; the command displays a balloon notification.
- Errors and warnings are reported through the `TopologyAnalysisHandlers` delegates; the command adds them to the Tasks pane and, if requested, to an error file.
- With no entities bearing the codes of the topology, the method returns an empty collection; the command writes "No entities to be worked with have been found".
- The result is the collection returned by the method; the method does not save it under any name.
- When it detects double points or entities with a single point, `AnalyzeTopology` throws an exception without correcting the double points or removing the point entities. The command corrects the double points and removes the entities with a single point when it is run from its dialog box.

### CreatePolygon

```csharp
public static Polygon CreatePolygon(
    this ClosedLoopWithHoles loop, TopologyDefinition topology)

public static Polygon CreatePolygon(
    this ClosedLoopWithHoles loop, TopologyDefinition topology, Func<Point3D, double?> projectZ)

public static Polygon CreatePolygon(
    this ClosedLoopWithHoles loop, TopologyDefinition topology, Func<Point3D, string, double?> projectZ)
```

Creates the polygon that the code table topology definition generates for an enclosure, as the [TOPOLOGY\_FROM\_POLYGON](/digi3d-ai/referencia/ventana-de-dibujo/ordenes/t/topologia-a-poligono.md) command does. Requires the `Digi21.DigiNG.Topology` 26.1.0 package and Digi3D.AI 2027.0.0.428 or later.

| Parameter | Description |
| :--- | :--- |
| `loop` | Enclosure with a centroid returned by `AnalyzeTopology`. |
| `topology` | Topology definition. Provides the polygon code (`PolygonCode`), the Z coordinate rules and the text of hole centroids. |
| `projectZ` | Function that returns the Z coordinate of a point on a digital terrain model (DTM), or `null` if no DTM contains the point. `CreatePolygon` calls `projectZ` when it applies the Z coordinate rules that project onto a DTM. If `projectZ` is `null` or returns `null`, `CreatePolygon` keeps the original Z coordinate of the vertex. |

The three overloads differ in how the Z of a DTM is obtained:

| Overload | Effect |
| :--- | :--- |
| Without `projectZ` | In rules that project onto a DTM, each vertex keeps its original Z coordinate. |
| `Func<Point3D, double?>` | `CreatePolygon` calls `projectZ` with the point, without a DTM tag. |
| `Func<Point3D, string, double?>` | `CreatePolygon` calls `projectZ` with the point and the DTM tag specified by the rule ([TopologyDefinition.DtmTag](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/clases/topologydefinition.md) or [TopologyZRule.DtmTag](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/clases/topologyzrule.md)). An empty tag means any DTM. [DigitalTerrainModelCollection.Project](/digi3d-ai/programacion/.net/referencia/digi21.diging.dtm/digitalterrainmodelcollection.md) has this signature. |

If you pass the `null` literal as `projectZ`, the compiler cannot choose between the two overloads with a delegate: cast the `null` to the delegate type, for example `(Func<Point3D, double?>)null`.

Returns a new polygon that does not belong to any drawing file. The code and Z coordinate of the polygon, and the database data it receives from the centroid, are explained in [What the polygon takes from the topology definition](#what-the-polygon-takes-from-the-topology-definition). Add the polygon to a file with `IDrawingFile.Add(Polygon)` and call `Dispose` when you no longer need it.

| Exception | When |
| :--- | :--- |
| `ArgumentNullException` | `loop` or `topology` is `null`. |
| `ArgumentException` | `loop` has no centroid, the centroid has no code, the centroid text is the definition's `HoleCentroidText`, or a ring has no lines or contains a line with fewer than two vertices. |
| `ObjectDisposedException` | `Dispose` has been called on `topology`. |

### CreatePolygons

```csharp
public static IReadOnlyList<Polygon> CreatePolygons(
    this IEnumerable<ClosedLoopWithHoles> loops, TopologyDefinition topology, Func<Point3D, string, double?> projectZ)
```

Creates the polygons that the topology definition generates for several enclosures, as the `TOPOLOGY_FROM_POLYGON` command does. Skips enclosures without a centroid and enclosures whose centroid has the `HoleCentroidText` text. Requires the `Digi21.DigiNG.Topology` 26.1.0 package and Digi3D.AI 2027.0.0.428 or later.

| Parameter | Description |
| :--- | :--- |
| `loops` | Enclosures returned by `AnalyzeTopology`. |
| `topology` | Topology definition. |
| `projectZ` | Function that returns the Z coordinate of a point on the DTMs with a tag, or `null` if none contains the point. It receives the point and the DTM tag of the rule; an empty tag means any DTM. If `projectZ` is `null` or returns `null`, `CreatePolygons` keeps the original Z coordinate of the vertex. |

Returns the new polygons, which do not belong to any drawing file, in the order of `loops`. Add the polygons to a file with `IDrawingFile.Add(Polygon)` and call `Dispose` on each one when you no longer need them.

| Exception | When |
| :--- | :--- |
| `ArgumentNullException` | `loops` or `topology` is `null`. |
| `ArgumentException` | `loops` contains a `null` element, the centroid of an enclosure has no code, or a ring has no lines or contains a line with fewer than two vertices. |
| `ObjectDisposedException` | `Dispose` has been called on `topology`. |

#### What the polygon takes from the topology definition

- The polygon code is `PolygonCode`, with these variables replaced: `$(CodigoCentroide)`, `$(CodCentroid)`, `$(CentroidCode)` and `$(CenrtoidCode)` are replaced with the code of the enclosure's centroid, and `$(TextoCentroide)` and `$(TextCentroid)` with the centroid text.
- With `CopyTableAndRecordFromCentroid` set to `true`, the polygon receives the database table and record identifier of the first code of the centroid. With `CopyDatabaseAttributesFromCentroid` set to `true`, it receives the database attributes of the first code of the centroid.
- `TopologyCentroid.FieldValues` is not applied to the polygon: it is used by the database substitutions of the `EXPORT_TOPOLOGY` command.
- If `Centroids` contains an element that matches the text of the enclosure's centroid and its `PolygonZSource` property has a value, `CreatePolygon` uses that value as the source of the Z coordinate; otherwise, it uses `TopologyDefinition.PolygonZSource`. With `FromGeometries`, the Z is determined by the [Z coordinate rules](/digi3d-ai/programacion/.net/referencia/digi21.diging/digi21.diging.digitab/clases/topologyzrule.md) of the codes of the enclosure's lines.
- With `ProjectOnDtm`, the Z coordinate of the vertices is given by `projectZ`. If `projectZ` is `null` or returns no value for a vertex, the vertex keeps its original Z coordinate. This also applies to the Z rules of the codes that project onto a DTM (`NodeZRule.ProjectOnDtm`, `VertexZAction.ProjectOnDtm`): the native code always receives a Z function, and that function returns the Z of the vertex when `projectZ` gives no value.

## Example

This program builds the topology of a `.bin` file and shows each polygon's area, hole count and centroid text:

```csharp
using Digi21.DigiNG.Entities;
using Digi21.DigiNG.IO.Bin;
using Digi21.DigiNG.Topology;
using Digi21.Math;

if (args.Length != 1)
{
    Console.WriteLine("Uso: Parcelas <archivo.bin>");
    return 1;
}

using var archivo = new Bin(args[0], 2, new Point3D(0, 0, 0), true);

// The file can only be iterated once: retain its entities.
var entidades = archivo.Where(entidad => !entidad.Deleted).ToList();

try
{
    var polígonos = entidades
        .AnalyzeTopology(
            analyzePolygonRelationship: true,
            progressChanged: null,
            lineWithDoublePoints: línea => Console.WriteLine($"Puntos dobles: {línea}"),
            entityWithOnlyOnePoint: entidad => Console.WriteLine($"Un solo punto: {entidad}"),
            openPolygon: líneas => Console.WriteLine($"Anillo sin área de {líneas.Count()} líneas"))
        .ToList();

    polígonos.AnalyzeCentroids(
        entidades.OfType<ReadOnlyText>(),
        (polígono, textos) => Console.WriteLine($"{textos.Count()} centroides en un polígono"));

    foreach (var polígono in polígonos)
    {
        var centroide = polígono.Centroid?.Txt ?? "(sin centroide)";
        Console.WriteLine($"{centroide}: {polígono.Polygon.Area:F2} m², {polígono.Holes.Count} huecos");
    }
}
catch (Exception ex)
{
    Console.WriteLine(ex.Message);
    return 1;
}

return 0;
```
