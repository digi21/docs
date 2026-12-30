# DigitalTerrainModelCollection
<!-- id: digi21.diging.dtm.digitalterrainmodelcollection -->
<!-- origen: 1ed85c3c20138836e349a2ee170fc96a0c7afb12 -->

Namespace: `Digi21.DigiNG.Dtm`  
Assembly: [Digi21.DigiNG.Dtm](/digi3d-ai/programacion/.net/referencia/digi21.diging.dtm/)

Set of digital terrain models (DTMs), each with a tag, which returns the Z coordinate of the terrain at a point. It queries the models that have the requested tag or, if the requested tag is `null` or empty, the models with any tag, and returns the first Z coordinate that is not `null`.

The collection reproduces the tags of the DTMs loaded in Digi3D.AI, which are configured in the [topology](/digi3d-ai/referencia/editor-de-tablas-de-codigos/pestanas/topologias/anadir-topologia.md#tag-of-the-dtm-to-project-onto) and in the Z rules of its [codes](/digi3d-ai/referencia/editor-de-tablas-de-codigos/pestanas/topologias/seleccionar-codigos-para-topologia.md#tag-assigned-to-the-dtm).

```csharp
public sealed class DigitalTerrainModelCollection
```

The collection does not own the models: call `Dispose` on each [DigitalTerrainModel](/digi3d-ai/programacion/.net/referencia/digi21.diging.dtm/digitalterrainmodel.md) after the last call to `Project`.

## Constructors

```csharp
public DigitalTerrainModelCollection()
```

Creates an empty collection.

## Properties

| Property | Description |
| :--- | :--- |
| `int Count` | Number of models that have been added. |

## Methods

### Add

```csharp
public void Add(DigitalTerrainModel model, string tag)
```

Adds a model with a tag.

| Parameter | Description |
| :--- | :--- |
| `model` | Digital terrain model. |
| `tag` | Model tag. A `null` tag is stored as an empty tag. |

Throws `ArgumentNullException` if `model` is `null`. Do not call `Add` while another thread is calling `Project`.

### Project

```csharp
public double? Project(Point3D groundPoint, string tag)
```

Returns the Z coordinate of the terrain at the X and Y of a point, from the first model queried according to `tag` that returns a Z coordinate.

| Parameter | Description |
| :--- | :--- |
| `groundPoint` | Point in ground coordinates. `Project` ignores the Z coordinate of `groundPoint`. |
| `tag` | Tag of the models to query. The comparison is case-sensitive (ordinal comparison). If `tag` is `null` or empty, `Project` queries all the models, grouped by tag in the ordinal order of the tag and, within each tag, in the order in which they were added. |

Returns the value that [DigitalTerrainModel.Project](/digi3d-ai/programacion/.net/referencia/digi21.diging.dtm/digitalterrainmodel.md#project) returns for the first model that returns a Z coordinate. Returns `null` if no queried model returns a Z coordinate. A `null` or empty tag selects the models with any tag.

Throws `ObjectDisposedException` if any queried model has been released with `Dispose`.

Several threads can call `Project` at the same time. The signature matches the `projectZ` parameter of [TopologyAnalyzer.CreatePolygon and CreatePolygons](/digi3d-ai/programacion/.net/referencia/digi21.diging.topology/topologyanalyzer.md#createpolygon), so `coleccion.Project` can be passed as `projectZ`.

## Example

This program loads one DTM with the tag `MDT` and another with the tag `MDS`, and queries the Z of a point with each tag and without a tag:

```csharp
using Digi21.DigiNG.Dtm;
using Digi21.Math;

if (args.Length != 4)
{
    Console.WriteLine("Uso: ConsultaZ <terreno.mdt> <superficie.mdt> <x> <y>");
    return 1;
}

using var terreno = DigitalTerrainModel.Open(args[0]);
using var superficie = DigitalTerrainModel.Open(args[1]);

var modelos = new DigitalTerrainModelCollection();
modelos.Add(terreno, "MDT");
modelos.Add(superficie, "MDS");

var punto = new Point3D(
    double.Parse(args[2], System.Globalization.CultureInfo.InvariantCulture),
    double.Parse(args[3], System.Globalization.CultureInfo.InvariantCulture),
    0);

Console.WriteLine($"{modelos.Count} modelos.");
Console.WriteLine($"Etiqueta MDT: {modelos.Project(punto, "MDT")?.ToString("F2") ?? "sin coordenada Z calculada"}");
Console.WriteLine($"Etiqueta MDS: {modelos.Project(punto, "MDS")?.ToString("F2") ?? "sin coordenada Z calculada"}");
Console.WriteLine($"Cualquier etiqueta: {modelos.Project(punto, "")?.ToString("F2") ?? "sin coordenada Z calculada"}");
return 0;
```
