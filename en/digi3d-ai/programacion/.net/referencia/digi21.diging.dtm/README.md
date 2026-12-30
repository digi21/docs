# Digi21.DigiNG.Dtm
<!-- id: digi21.diging.dtm -->
<!-- origen: 691d911e94527017732e7f1288b81bf94683d0bb -->

This [NuGet](https://www.nuget.org/packages/Digi21.DigiNG.Dtm/) package opens a digital terrain model (DTM) in MDTopX `.mdt` format and obtains the Z coordinate of the terrain at a point, without running Digi3D.AI. An `.mdt` DTM is a triangulated irregular network (TIN).

Requires Digi3D.AI 2027.0.0.428 or later.

### Package manager
```bash
Install-Package Digi21.DigiNG.Dtm -Version 26.0.0
```

### .NET CLI
```
dotnet add package Digi21.DigiNG.Dtm --version 26.0.0
```

### Package reference
```markup
<PackageReference Include="Digi21.DigiNG.Dtm" Version="26.0.0" />
```

The package contains a reference assembly and depends on `Digi21.DigiNG` 26.2.0.

All types are in the `Digi21.DigiNG.Dtm` namespace.

## Types

| Type | Description |
| :--- | :--- |
| [DigitalTerrainModel](/digi3d-ai/programacion/.net/referencia/digi21.diging.dtm/digitalterrainmodel.md) | Digital terrain model from an `.mdt` file. Returns the Z coordinate of the terrain at a point. |
| [DigitalTerrainModelCollection](/digi3d-ai/programacion/.net/referencia/digi21.diging.dtm/digitalterrainmodelcollection.md) | Set of digital terrain models, each with a tag. Returns the Z coordinate of the terrain at a point by querying the models with a tag. |

## Use with topology

The signature of `DigitalTerrainModelCollection.Project(Point3D, string)` matches the `projectZ` parameter of `TopologyAnalyzer.CreatePolygons` and `CreatePolygon` in the [Digi21.DigiNG.Topology](/digi3d-ai/programacion/.net/referencia/digi21.diging.topology/topologyanalyzer.md) package. The [TopologiasDesdeTabla](/digi3d-ai/programacion/.net/ejemplos/topologias-desde-tabla.md) example uses the `Digi21.DigiNG.Dtm` and `Digi21.DigiNG.Topology` packages.

## Example

This program opens a DTM and displays its coordinate system, its extent and the terrain Z at the center:

```csharp
using Digi21.DigiNG.Dtm;
using Digi21.Math;

if (args.Length != 1)
{
    Console.WriteLine("Uso: ZEnElCentro <modelo.mdt>");
    return 1;
}

using var modelo = DigitalTerrainModel.Open(args[0]);

Console.WriteLine($"Sistema de coordenadas en formato Well-Known Text (WKT): {modelo.CoordinateSystemWkt ?? "(sin archivo .prj)"}");
Console.WriteLine($"X de {modelo.Bounds.Xmin} a {modelo.Bounds.Xmax}; Y de {modelo.Bounds.Ymin} a {modelo.Bounds.Ymax}");

var centro = new Point3D((modelo.Bounds.Xmin.Value + modelo.Bounds.Xmax) / 2, (modelo.Bounds.Ymin + modelo.Bounds.Ymax) / 2, 0);
var z = modelo.Project(centro);

Console.WriteLine(z.HasValue ? $"Z del terreno en el centro: {z.Value:F2}" : "El centro está fuera del modelo.");
return 0;
```
