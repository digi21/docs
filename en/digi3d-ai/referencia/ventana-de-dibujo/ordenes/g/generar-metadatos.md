# GENERATE\_METADATA
<!-- id: generar-metadatos -->
<!-- origen: e9571cd64cd81dc8ecd48e9add2d9e3c878bdba7 -->

Creates one ISO 19139 (a standard of the International Organization for Standardization, ISO) metadata file for each layer of the files in a folder or in a list of files. Each metadata file is a copy of an Extensible Markup Language (XML) template in which the command replaces the template values with the corresponding layer data: identifier, coordinate reference system (CRS), geographic bounding box, geometry type, number of objects, character set, and dates.

The command reads layers from shapefiles (`.shp`), GeoPackage files (`.gpkg`), and GeoMedia files (`.mdb`), and from File Geodatabase folders (`.gdb`). In a GeoPackage, the command also saves the metadata of each layer inside the file itself. In a File Geodatabase and in a GeoMedia file, the command only writes the XML files and does not modify the geodatabase or the GeoMedia file.

## Parameters

| Parameter number | Description | Values |
| :--- | :--- | :--- |
| 1 | Metadata template | Path of an ISO 19139 XML file whose root element is `gmd:MD_Metadata` |
| 2 | Folder or list of files | Path of a folder, or paths of `.shp`, `.gpkg`, or `.mdb` files and `.gdb` folders separated by `;` |
| 3 | Creation date | Optional. Date in `YYYY-MM-DD` format, for example `2025-03-14`. If omitted, the command uses the current date |

Format:

GENERATE\_METADATA=\[template\] \[folder or list of files\] \[creation date\]

Paths with spaces go in quotes. A list of files counts as a single parameter: if any path in the list contains spaces, the whole list goes in quotes.

If no parameter is given, the command opens the _Open_ dialog box to choose the template and then the folder selection dialog box. If only the template is given, the command opens the folder selection dialog box in the template folder. If you click **Cancel** in either dialog box, the command ends without creating anything.

### Examples

`GENERATE_METADATA="C:\Metadata\Template.xml" "C:\Delivery\shp"`

`GENERATE_METADATA="C:\Metadata\Template.xml" "C:\Delivery\shp\Buildings.shp;C:\Delivery\shp\Roads.shp" 2025-03-14`

The command shows an error message, plays the error sound, and ends without creating anything in these cases:

* The creation date is not in `YYYY-MM-DD` format or does not exist, such as `2025-02-30`.
* The template cannot be read or is not a valid XML file.
* The root element of the template is not `gmd:MD_Metadata`, or the template has no `gmd:identificationInfo/gmd:MD_DataIdentification/gmd:citation/gmd:CI_Citation` element.
* The folder contains no `.shp`, `.gpkg`, or `.mdb` file and no `.gdb` folder.

## Remarks

### Files processed by the command

If the second parameter is a folder, the command processes the `.shp`, `.gpkg`, and `.mdb` files and the `.gdb` folders it contains, in alphabetical order. Each `.gdb` folder is processed as a File Geodatabase. The command does not process the files in other subfolders. Extensions are recognized in uppercase and lowercase.

If the second parameter is a list, the command processes the files in list order. If a file in the list does not exist or does not have a supported extension, the command adds an error to the Tasks pane and continues with the next file.

### Metadata file of each layer

Each shapefile layer is the `.shp` file, and its name is the filename without the extension. The command writes the layer metadata in the shapefile folder, in the `<layer name>.xml` file: the metadata of `Buildings.shp` is written in `Buildings.xml`. The command does not modify the `Buildings.shp.xml` file created by ArcGIS. The metadata identifier of the layer is the layer name.

Each feature table of a GeoPackage, that is, each table in `gpkg_contents` whose `data_type` is `features`, is a layer, and its name is the table name. The command writes the layer metadata in the GeoPackage folder, in the `<GeoPackage name without extension>_<layer name>.xml` file, and the layer metadata identifier is `<GeoPackage name without extension>_<table name>`, without replacing characters: the metadata of the `Roads` table of `Delivery.gpkg` is written in `Delivery_Roads.xml` with the identifier `Delivery_Roads`.

Each feature class of a File Geodatabase is a layer, including the feature classes inside a feature dataset, and its name is the feature class name. The command writes the layer metadata in the folder that contains the `.gdb` folder, in the `<.gdb folder name without extension>_<layer name>.xml` file, and the layer metadata identifier is `<.gdb folder name without extension>_<feature class name>`: the metadata of the `Roads` feature class of `Delivery.gdb` is written in `Delivery_Roads.xml` with the identifier `Delivery_Roads`.

Each feature class of a GeoMedia file, that is, each row of the `GFeatures` table, is a layer, except text feature classes (`GeometryType` set to 5), which the command does not process. The layer name is the feature class name. The command writes the layer metadata in the GeoMedia file folder, in the `<GeoMedia file name without extension>_<layer name>.xml` file, and the layer metadata identifier is `<GeoMedia file name without extension>_<feature class name>`: the metadata of the `Roads` feature class of `Delivery.mdb` is written in `Delivery_Roads.xml` with the identifier `Delivery_Roads`.

In the XML filename of a layer of a GeoPackage, a File Geodatabase, or a GeoMedia file, the command replaces with `_` the characters that Windows does not allow in a filename (`< > : " / \ | ? *`); the identifier keeps the layer name unchanged.

If the metadata file already exists, the command overwrites it without asking for confirmation. If the metadata file is the template itself, the command does not overwrite it and adds an error to the Tasks pane.

For each file created, the command writes _Metadata file created: \<path\>_ in the Results pane. When it finishes, the command writes the number of metadata files created and the number of files or layers with errors in the Results pane and in the status bar.

### Metadata inside the GeoPackage

After writing the XML file of a GeoPackage layer, the command saves the same XML inside the GeoPackage using the metadata extension of the Open Geospatial Consortium (OGC) GeoPackage standard, `gpkg_metadata`:

* In the `gpkg_metadata` table, a record with `md_scope` set to `dataset`, `md_standard_uri` set to `http://www.isotc211.org/2005/gmd`, `mime_type` set to `text/xml`, and the XML in the `metadata` column.
* In the `gpkg_metadata_reference` table, a record that links the record in `gpkg_metadata` to the layer, with `reference_scope` set to `table` and `table_name` set to the table name.

If the GeoPackage does not have the `gpkg_metadata`, `gpkg_metadata_reference`, or `gpkg_extensions` tables, the command creates them with the definition in the standard and registers the `gpkg_metadata` extension in `gpkg_extensions`.

If the layer already has an ISO 19139 record (with `md_standard_uri` set to `http://www.isotc211.org/2005/gmd`) whose `gmd:fileIdentifier` is the metadata identifier of the layer, the command replaces the XML of that record and updates the date (`timestamp`) of its reference in `gpkg_metadata_reference`. If no ISO 19139 record associated with the layer has the layer metadata identifier, the command adds a record with that identifier. The command does not modify the other metadata records of the file, such as those written by GDAL (Geospatial Data Abstraction Library) or ISO 19139 records with another identifier.

The command saves the metadata of each layer in a transaction. If the command cannot save the layer metadata, for example because another program keeps the GeoPackage locked for more than 5 seconds, the command discards the changes made to the GeoPackage for that layer, keeps the XML file, adds the error to the Tasks pane, and continues with the next layer.

For each layer whose metadata it saves, the command writes _Metadata for layer \<layer\> saved inside the file \<path\>_ in the Results pane.

### Data calculated from the layer

#### Shapefile

The command reads the CRS from the `.prj` file and gets the coordinate reference system's code in the EPSG (European Petroleum Survey Group) registry. The command skips the layer and adds an error to the Tasks pane if the shapefile has no `.prj` file, if the `.prj` file cannot be read, or if its CRS has no EPSG code.

The number of objects is the number of records in the `.shp` file with geometry, excluding records with null geometry, geometries without vertices, and records that Digi3D.AI has marked as deleted in the `.dbf` file. The geographic bounding box is calculated from the same records. If the shapefile importer is configured to mark deleted entities with the value of a `.dbf` field, the command does not recognize those marks and counts those entities.

If the layer has no geometry, the command adds a warning to the Tasks pane and writes the metadata without a geographic bounding box.

The geometry type depends on the shapefile type:

| Shapefile type | `MD_GeometricObjectTypeCode` |
| :--- | :--- |
| Point, MultiPoint, and their Z and M variants | `point` |
| PolyLine, PolyLineZ, and PolyLineM | `curve` |
| Polygon, PolygonZ, and PolygonM | `surface` |
| MultiPatch | `complex` |

The attribute character set is read from the `.cpg` file. If there is no `.cpg` file, the command reads the attribute character set from the language driver identifier in the `.dbf` header; a `.dbf` file without a language driver identifier is read using UTF-8 (8-bit Unicode Transformation Format) encoding, as the shapefile importer does. If the code page has no equivalent value in `MD_CharacterSetCode`, for example code page 850, the command keeps the template value.

#### GeoPackage

The command reads the CRS of the layer geometry column from the `gpkg_geometry_columns` table and looks up its definition in the `gpkg_spatial_ref_sys` table. If the organization of the CRS is `EPSG`, the EPSG code is the value of the `organization_coordsys_id` column. If the organization of the CRS is not `EPSG`, the command gets the EPSG code from the Well-Known Text (WKT) definition of the CRS, as with the `.prj` file of a shapefile. The command skips the layer and adds an error to the Tasks pane if the CRS is undefined (`srs_id` set to 0 or -1, or no row in `gpkg_spatial_ref_sys`), if its definition cannot be read, or if it has no EPSG code.

The number of objects is the number of rows in the layer table with geometry, excluding null geometries, empty geometries, and rows that Digi3D.AI has marked as deleted, which are the rows with a value other than 0 in the `DIGI3D_DELETED` column. The geographic bounding box is calculated from the geometries of the same rows; the command does not use the bounding box stored in the `gpkg_contents` table.

If the layer has no geometry, the command adds a warning to the Tasks pane and writes the metadata without a geographic bounding box.

The geometry type depends on the value of `geometry_type_name` in `gpkg_geometry_columns`:

| `geometry_type_name` | `MD_GeometricObjectTypeCode` |
| :--- | :--- |
| `POINT` and `MULTIPOINT` | `point` |
| `LINESTRING`, `MULTILINESTRING`, `CIRCULARSTRING`, `COMPOUNDCURVE`, `CURVE`, and `MULTICURVE` | `curve` |
| `POLYGON`, `MULTIPOLYGON`, `CURVEPOLYGON`, `SURFACE`, `MULTISURFACE`, `POLYHEDRALSURFACE`, `TIN`, and `TRIANGLE` | `surface` |
| `GEOMETRYCOLLECTION` | `complex` |
| `GEOMETRY` and any other value | The type of the layer geometries if all of them have the same type; otherwise, `complex` |

The attribute character set is `utf8`.

#### File Geodatabase

The command reads the CRS from the geometry column definition of each feature class, both in the feature classes at the root of the geodatabase and in those inside a feature dataset. If the CRS identifier (WKID) is between 1 and 32767, inclusive, the command uses it as the EPSG code. Otherwise, the command gets the EPSG code from the WKT definition of the CRS; if the definition has no EPSG code, the command uses the `LatestWKID` value of the feature class definition when it is between 1 and 32767, inclusive. The command skips the layer and adds an error to the Tasks pane if the feature class has an unknown CRS, if the feature class definition cannot be read, or if no EPSG code can be obtained for the CRS.

The number of objects is the number of rows in the feature class with geometry, excluding null geometries, empty geometries, and rows that Digi3D.AI has marked as deleted, which are the rows with a value other than 0 in the short integer `DIGI3D_DELETED` column. The geographic bounding box is calculated from the geometries of the same rows.

If the layer has no geometry, the command adds a warning to the Tasks pane and writes the metadata without a geographic bounding box.

The geometry type depends on the geometry type of the feature class:

| Feature class geometry type | `MD_GeometricObjectTypeCode` |
| :--- | :--- |
| Point and Multipoint | `point` |
| Polyline | `curve` |
| Polygon | `surface` |
| MultiPatch | `complex` |

The attribute character set is `utf8`.

#### GeoMedia

The command opens the GeoMedia file in read-only mode and does not create in it the `DIGI3D_Tablas` and `DIGI3D_Eliminados` tables that the GeoMedia importer creates.

The command gets the CRS from the row of the `GCoordSystem` table that the `GeometryProperties` table assigns to the geometry column of the feature class. If `GeometryProperties` assigns no CRS to the column, the command uses the first row of `GCoordSystem`, as the GeoMedia importer does. The EPSG code depends on the projection (`ProjAlgorithm`), the datum (`GeodeticDatum`), the zone (`Zone`), and the hemisphere (`Hemisphere`, in which 0 or an empty value means the northern hemisphere):

| Projection | Datum | EPSG code |
| :--- | :--- | :--- |
| UTM (8) | ETRS89 (49), northern hemisphere | 25800 + zone |
| UTM (8) | WGS84 (17) | 32600 + zone in the northern hemisphere; 32700 + zone in the southern hemisphere |
| Geographic (39) | ETRS89 (49) | 4258 |
| Geographic (39) | WGS84 (17) | 4326 |

The command skips the layer and adds an error to the Tasks pane if the CRS assigned to the column has no row in `GCoordSystem` or if its combination of projection, datum, zone, and hemisphere is not in the previous table.

The number of objects is the number of rows in the feature class with geometry, excluding null geometries, geometries without vertices, geometries of a type that the GeoMedia importer does not read, and rows that Digi3D.AI has marked as deleted, which are the rows whose primary key is in the `DIGI3D_Eliminados` table. The geographic bounding box is calculated from the vertices of the same geometries, with the coordinates stored in the file, as the GeoMedia importer reads them.

If the layer has no geometry, the command adds a warning to the Tasks pane and writes the metadata without a geographic bounding box.

The geometry type depends on the value of `GeometryType` in the `GFeatures` table:

| `GeometryType` | `MD_GeometricObjectTypeCode` |
| :--- | :--- |
| 10 (points) | `point` |
| 1 (lines) | `curve` |
| 2 (areas) | `surface` |
| 3 (any spatial type), 4 (coverage), and any other value | `complex` |
| 5 (text) | The command does not process the feature class |

The attribute character set is `ucs2`, because Microsoft Access stores text in 16-bit Unicode.

### Template elements changed by the command

The command copies the template and changes these elements. If an element does not exist in the template, the command creates it in the position required by the ISO 19139 schema, except `alternateTitle` and `identifier`, which are only changed if they exist.

| Element | Value |
| :--- | :--- |
| `gmd:fileIdentifier` | Metadata identifier of the layer |
| `gmd:characterSet` | `utf8`, because the command writes the metadata file in UTF-8 |
| `gmd:parentIdentifier` | Value of `gmd:fileIdentifier` in the template. If the template has no `gmd:fileIdentifier`, the command preserves the value of `gmd:parentIdentifier` in the template |
| `gmd:dateStamp` | Date on which the command runs |
| `gmd:spatialRepresentationInfo/gmd:MD_VectorSpatialRepresentation` | `gmd:geometricObjects` with the geometry type and number of objects of the layer. If the template has no `gmd:topologyLevel`, the command creates it with the value `geometryOnly` |
| `gmd:code` of the first `gmd:RS_Identifier` in `gmd:referenceSystemInfo` | `http://www.opengis.net/def/crs/EPSG/0/<EPSG code>`. If the `gmd:codeSpace` of that identifier is `EPSG`, only the code |
| `gmd:alternateTitle` of the citation | Metadata identifier of the layer |
| `gmd:code` of the citation `gmd:identifier` | Metadata identifier of the layer. The rest of the identifier, such as `gmd:codeSpace`, does not change |
| `gmd:CI_Date` of type `creation` in the citation | Creation date from the third parameter or, if omitted, the current date |
| `gmd:spatialRepresentationType` | `vector` |
| `gmd:characterSet` of `gmd:MD_DataIdentification` | Attribute character set of the layer |
| `gmd:EX_GeographicBoundingBox` | West and east longitudes and south and north latitudes, in degrees in the European Terrestrial Reference System 1989 (ETRS89, EPSG:4258) with 6 decimal places. If the layer has no geometry, the command removes the `gmd:geographicElement` that contains the bounding box and keeps the rest of `gmd:EX_Extent` |

The codes created by the command use the same code list location in `codeList` as the template. The geographic bounding box is calculated by transforming to ETRS89 21 points on each side of the rectangle that contains the layer geometries.

The command keeps the rest of the template, including comments and multi-line text. When the file is saved, the attributes of each element are written on a single line and each line break consists of a carriage return (CR) followed by a line feed (LF).

### Errors

The command adds the errors and warnings of each file and layer to the Tasks pane, with the file path, and continues with the next layer. The messages about a layer include the layer name. If there is any error, the command ends with the error sound.

With a GeoPackage, a File Geodatabase, or a GeoMedia file, the command also adds these errors and continues with the next file or .gdb folder:

* If the file or .gdb folder cannot be opened or does not have the expected format, the command adds an error with the file or folder name instead of the layer name. A `.gdb` folder without the catalog of a File Geodatabase (the `a00000001.gdbtable` file) and a `.mdb` file that is not a Microsoft Access database do not have the expected format.
* If the file or .gdb folder has no feature layer, the command adds the error _The file \<path\> contains no feature layer._ A GeoMedia file that only has text feature classes has no layer.
* If the command cannot load the importer library of the format (`Digi21.IO.GeoPackage.dll`, `Digi21.IO.FileGDB.dll`, or `Digi21.IO.Geomedia.dll`), it adds the error _Cannot load the library \<path\>, which reads files in \<format\> format (Windows error \<code\>)._

## Command characteristics

| Command type | [Immediate command](/digi3d-ai/referencia/ordenes/ordenes-no-interactivas.md) |
| :--- | :--- |
| Repeats automatically | No |
| Menu option | _This command has no associated menu option_ |
| Toolbar | _This command has no associated toolbar button_ |
| Extension | DigiNG.OrdenesStandard.dll |
| Implementation | Native |
| Related variables | No related variables |
| Related commands | No related commands |
| Internal name | {08CBD16E-AD57-4509-9136-C5DB7D122A8A} |
