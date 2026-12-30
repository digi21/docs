# TopologiasDesdeTabla
<!-- id: ejemplo-net-topologias-desde-tabla -->
<!-- origen: b32bcaf832ee574f2e84c4b587705634d8ac2318 -->

`TopologiasDesdeTabla` is a **console application** that creates polygons from the topologies of a code table and adds them to each `.bind` file in a folder. It does outside Digi3D.AI what the [TOPOLOGY\_FROM\_POLYGON](/digi3d-ai/referencia/ventana-de-dibujo/ordenes/t/topologia-a-poligono.md) command does. If a topology projects the Z coordinate onto a digital terrain model (DTM), the program obtains that Z from an `.mdt` file.

Code: [TopologiasDesdeTabla on GitHub](https://github.com/digi21/Ejemplos-Programacion-Digi3D/tree/main/TopologiasDesdeTabla).
## Build

The project uses .NET 10 and these packages:

| Package | Version |
|---|---|
| `Digi21.DigiNG` | 26.2.0 |
| `Digi21.DigiNG.Topology` | 26.1.0 |
| `Digi21.DigiNG.Dtm` | 26.0.0 |
| `Digi21.DigiNG.IO.BinDouble` | 26.0.1 |

The program requires Digi3D.AI 2027.0.0.428 or later installed on the computer. Build the project from the repository folder:

```
dotnet build TopologiasDesdeTabla\TopologiasDesdeTabla.csproj -c Release -o C:\Herramientas\TopologiasDesdeTabla
```

## Run

```
C:\Herramientas\TopologiasDesdeTabla\TopologiasDesdeTabla.exe <carpeta> <tabla.tab.xml> [modelo.mdt] [topología...]
```

| Argument | Description |
|---|---|
| `<carpeta>` | Folder whose `.bind` files are processed, in case-insensitive alphabetical order. The program does not process files in subfolders. |
| `<tabla.tab.xml>` | Code table file with the topologies. |
| `[modelo.mdt]` | `.mdt` file onto which the polygons are projected. The program interprets the third argument as a DTM only if its extension is `.mdt`; otherwise it is the name of a topology. Without a DTM, the rules that project onto a DTM keep the original Z of each vertex. |
| `[topología...]` | Names of the topologies to process. If none is given, the program processes all the topologies in the code table. |

Examples:

```
TopologiasDesdeTabla C:\Datos tabla.tab.xml
TopologiasDesdeTabla C:\Datos tabla.tab.xml terreno.mdt EDIFICIO ACERA
```

If arguments are missing, the program writes the usage format to standard error and exits with code 1. It also exits with code 1 if the folder does not exist, if the code table does not define any topology or if loading the table or the DTM fails.

## What it does with each file

For each `.bind` file, the program writes `Archivo <ruta>` and opens the file for reading and writing with the code table. It stores in a list the entities that the file has when it is opened. For each topology, in the given order:

1. Gets the topology definition from the table. If the name does not exist, writes `[<topología>] No se puede obtener la topología: <mensaje>` to standard error and moves on to the next topology.
2. Analyzes the entities in the list with `AnalyzeTopology` and writes the analysis warnings to the console: lines with double points, points or lines with fewer than two vertices, contours that enclose no area, enclosures without a centroid, enclosures with several centroids, centroids outside every enclosure and entities that are not part of any valid enclosure. Each warning begins with `[<topología>] Aviso:` and gives, where applicable, the X and Y coordinates near the detected problem.
3. Creates the polygons of the enclosures with `CreatePolygons`, which projects Z onto the DTM when the topology definition specifies that the Z coordinate is projected onto a DTM. Enclosures without a centroid generate no polygon.
4. Adds each polygon to the file with `Add` and releases it with `Dispose`.
5. Writes `[<topología>] <n> recintos, <m> polígonos añadidos`.

The analysis of each topology uses the list of entities stored when the file was opened, so the polygons that the program adds for one topology are not part of the analysis of the following topologies.

## Errors and special cases

- **Errors in a topology.** Any exception from the analysis, the creation of the polygons or the writing is shown as `[<topología>] Se localizó el siguiente error: <mensaje>` on standard error, and the program continues with the next topology. `AnalyzeTopology` throws an exception, after writing the warnings, if the file has lines with double points or entities with a single point.
- **Exclusion conditions.** The program does not skip topologies that have codes with an exclusion condition, nor does it define a delegate to evaluate exclusion conditions. If a topology has codes with exclusion conditions, `AnalyzeTopology` throws `ArgumentException` and the program writes the error for the topology. To evaluate exclusion conditions, assign to [EvaluateExcludeCondition](/digi3d-ai/programacion/.net/referencia/digi21.diging.topology/topologyanalysishandlers.md) your own delegate that interprets the Python expression.
- **Read-only files.** If a file has the read-only attribute, `BinDouble` opens it read-only without throwing any exception and `Add` fails when adding the first polygon. The program writes the error of each topology that has polygons to add and does not modify the file. The program continues processing the other files.
- **Errors in a file.** If opening a file fails, the program writes `Se localizó el siguiente error: <mensaje>` and continues with the next file.
- **Repeated runs.** The program keeps the polygons that the file already has and adds those it generates. If you run it twice on the same file, the second run adds the same polygons again.
- **Coordinate system.** `DigitalTerrainModel.Project` does not transform coordinates. The DTM and the `.bind` files must be in the same horizontal coordinate system. The system of the DTM is in `DigitalTerrainModel.CoordinateSystemWkt` and that of the `.bind` file in `BinDouble.Wkt`.

## How it works

If an `.mdt` file is provided, the program opens it only once and adds the model to a [DigitalTerrainModelCollection](/digi3d-ai/programacion/.net/referencia/digi21.diging.dtm/digitalterrainmodelcollection.md) collection with an empty tag, so that the model is used with any projection rule. The program passes `modelos.Project` to `CreatePolygons`:

```csharp
var modelos = new DigitalTerrainModelCollection();
using var modelo = rutaMdt is null ? null : DigitalTerrainModel.Open(rutaMdt);
if (modelo is not null)
    modelos.Add(modelo, "");

// The entidades list contains the entities present when the file was opened;
// the analysis of the following topologies does not include the polygons added during this run.
using var archivo = new BinDouble(rutaArchivo, tabla);
var entidades = archivo.ToList();

// Inside CreaYAnadePoligonosDeTopologia:
var recintos = entidades.AnalyzeTopology(definicion, manejadoresAvisosAnalisisTopologico).ToList();
var polígonos = recintos.CreatePolygons(definicion, modelos.Project);
foreach (var polígono in polígonos)
{
    archivo.Add(polígono);
    polígono.Dispose();
}
```

API references: [TopologyAnalyzer](/digi3d-ai/programacion/.net/referencia/digi21.diging.topology/topologyanalyzer.md), [TopologyAnalysisHandlers](/digi3d-ai/programacion/.net/referencia/digi21.diging.topology/topologyanalysishandlers.md) and [DigitalTerrainModel](/digi3d-ai/programacion/.net/referencia/digi21.diging.dtm/digitalterrainmodel.md).