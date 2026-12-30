# DigitalTerrainModel
<!-- id: digi21.diging.dtm.digitalterrainmodel -->
<!-- origen: d7ce27094de6d9055085299c416f72d217dc7616 -->

Namespace: `Digi21.DigiNG.Dtm`  
Assembly: [Digi21.DigiNG.Dtm](/digi3d-ai/programacion/.net/referencia/digi21.diging.dtm/)

Digital terrain model (DTM) represented by a triangulated irregular network (TIN), which is read from an MDTopX `.mdt` file and returns the Z coordinate of the terrain at a point. This is the format that Digi3D.AI imports with the [DTM importer](/digi3d-ai/referencia/ventana-de-dibujo/importadores-y-exportadores/mdt.md).

```csharp
public sealed class DigitalTerrainModel : IDisposable
```

Implements: `IDisposable`.

The class has no public constructors. A `DigitalTerrainModel` is obtained with [Open](#open). Call `DigitalTerrainModel.Dispose` (or use `using`) to release the memory of the model's triangles.

## Properties

| Property | Description |
| :--- | :--- |
| `string FilePath` | Full path of the `.mdt` file. |
| `string CoordinateSystemWkt` | Coordinate system definition in WKT (*Well-Known Text*) format, read from the `.prj` file that is next to the `.mdt` file and has the same name. The WKT text can span several lines of the `.prj` file. `CoordinateSystemWkt` is `null` if the `.prj` file does not exist. |
| `Window3D Bounds` | Minimum and maximum coordinates of the model, in ground coordinates. |

## Static methods

### Open

```csharp
public static DigitalTerrainModel Open(string filePath)
```

Reads the whole `.mdt` file, on the thread that calls the method.

| Parameter | Description |
| :--- | :--- |
| `filePath` | `.mdt` file path. |

Returns the digital terrain model. Call `DigitalTerrainModel.Dispose` to release the memory of the model's triangles.

`Open` does not display dialog boxes, does not check the license and does not create the coordinate system's `.prj` file: it only reads it to set `CoordinateSystemWkt`.

| Exception | When |
| :--- | :--- |
| `ArgumentNullException` | `filePath` is `null`. |
| `NotSupportedException` | The extension of `filePath` is not `.mdt` (case-insensitive). |
| `FileNotFoundException` | The file does not exist. |
| `IOException` | The file exists but cannot be opened. |
| `InvalidDataException` | The file is not a valid MDTopX digital terrain model. |
| `DllNotFoundException` | Digi3D.AI is not installed on the computer or its installation is incomplete. |

## Methods

### Project

```csharp
public double? Project(Point3D groundPoint)
```

Returns the Z coordinate of the terrain at the X and Y of a point.

| Parameter | Description |
| :--- | :--- |
| `groundPoint` | Point in ground coordinates. `Project` ignores the Z coordinate of `groundPoint`. |

Returns the Z coordinate of the terrain at the X and Y of the point, calculated in the triangle that contains it. Returns `null` in these cases:

- the point is outside the bounds of the model or outside all its triangles;
- the X or Y of the point is not a finite number;
- the X or Y of the point, converted to the integer coordinates of the model, does not fit in a 32-bit integer.

| Exception | When |
| :--- | :--- |
| `ObjectDisposedException` | `Dispose` has been called on the model. |

Several threads can call `Project` at the same time. Do not call `Dispose` while a call to `Project` is in progress.

For a point located on an edge shared by two triangles, the Z coordinate can differ by a rounding error from the value that Digi3D.AI returns for the same model. The measured difference is 2 mm.

### Dispose

```csharp
public void Dispose()
```

Releases the memory of the model's triangles. After `Dispose`, `Project` throws `ObjectDisposedException`.

## Example

This program opens a DTM and calculates the terrain Z on a grid of points with a maximum of 8 threads:

```csharp
using Digi21.DigiNG.Dtm;
using Digi21.Math;

if (args.Length != 1)
{
    Console.WriteLine("Uso: RejillaDeZ <modelo.mdt>");
    return 1;
}

using var modelo = DigitalTerrainModel.Open(args[0]);
var límites = modelo.Bounds;

var puntos = new List<Point3D>();
for (var indiceFilaDeRejilla = 0; indiceFilaDeRejilla < 100; indiceFilaDeRejilla++)
    for (var indiceColumnaDeRejilla = 0; indiceColumnaDeRejilla < 100; indiceColumnaDeRejilla++)
        puntos.Add(new Point3D(
            límites.Xmin.Value + (límites.Xmax - límites.Xmin.Value) * (indiceColumnaDeRejilla + 0.5) / 100,
            límites.Ymin + (límites.Ymax - límites.Ymin) * (indiceFilaDeRejilla + 0.5) / 100,
            0));

var coordenadasZDelTerreno = new double?[puntos.Count];

// Project supports simultaneous calls from several threads.
Parallel.For(0, puntos.Count, new ParallelOptions { MaxDegreeOfParallelism = 8 },
    indicePuntoDeRejilla => coordenadasZDelTerreno[indicePuntoDeRejilla] = modelo.Project(puntos[indicePuntoDeRejilla]));

Console.WriteLine($"{coordenadasZDelTerreno.Count(z => z.HasValue)} de {puntos.Count} puntos tienen una coordenada Z del terreno calculada.");
return 0;
```
