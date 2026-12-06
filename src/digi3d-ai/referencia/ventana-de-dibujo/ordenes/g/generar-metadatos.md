# GENERAR\_METADATOS
<!-- id: generar-metadatos -->

Crea un archivo de metadatos ISO 19139, norma de la Organización Internacional de Normalización (ISO), por cada capa de los archivos de una carpeta o de una lista de archivos. Cada archivo de metadatos es una copia de una plantilla en lenguaje de marcado extensible (XML) en la que la orden sustituye los valores de la plantilla por los datos correspondientes a la capa: identificador, sistema de referencia de coordenadas, rectángulo geográfico, tipo de geometría, número de objetos, juego de caracteres y fechas.

La orden lee capas de archivos shapefile (`.shp`), GeoPackage (`.gpkg`) y GeoMedia (`.mdb`) y de carpetas File Geodatabase (`.gdb`). En un GeoPackage, la orden guarda los metadatos de cada capa también dentro del propio archivo. En una File Geodatabase y en un archivo GeoMedia, la orden solo escribe los archivos XML y no modifica la geodatabase ni el archivo GeoMedia.

## Parámetros

| Número de parámetro | Descripción | Valores |
| :--- | :--- | :--- |
| 1 | Plantilla de metadatos | Ruta de un archivo XML ISO 19139 cuyo elemento raíz es `gmd:MD_Metadata` |
| 2 | Carpeta o lista de archivos | Ruta de una carpeta, o rutas de archivos `.shp`, `.gpkg` o `.mdb` y de carpetas `.gdb` separadas por `;` |
| 3 | Fecha de creación | Opcional. Fecha con el formato `AAAA-MM-DD`, por ejemplo `2025-03-14`. Si no se indica, la orden usa la fecha del día |

Formato:

GENERAR\_METADATOS=\[plantilla\] \[carpeta o lista de archivos\] \[fecha de creación\]

Las rutas con espacios van entre comillas. Una lista de archivos cuenta como un único parámetro: si alguna ruta de la lista tiene espacios, la lista entera va entre comillas.

Si no se indica ningún parámetro, la orden muestra el cuadro _Abrir_ para elegir la plantilla y, a continuación, el cuadro de selección de carpeta. Si solo se indica la plantilla, la orden muestra el cuadro de selección de carpeta, que se abre en la carpeta de la plantilla. Si se pulsa **Cancelar** en cualquiera de los dos cuadros, la orden termina sin crear nada.

### Ejemplos

`GENERAR_METADATOS="C:\Metadatos\Plantilla.xml" "C:\Entrega\shp"`

`GENERAR_METADATOS="C:\Metadatos\Plantilla.xml" "C:\Entrega\shp\Edificios.shp;C:\Entrega\shp\Viales.shp" 2025-03-14`

La orden muestra un mensaje de error, emite el sonido de error y termina sin crear nada en estos casos:

* La fecha de creación no tiene el formato `AAAA-MM-DD` o no existe, como `2025-02-30`.
* La plantilla no se puede leer o no es un archivo XML válido.
* El elemento raíz de la plantilla no es `gmd:MD_Metadata`, o la plantilla no tiene el elemento `gmd:identificationInfo/gmd:MD_DataIdentification/gmd:citation/gmd:CI_Citation`.
* La carpeta no contiene ningún archivo `.shp`, `.gpkg` o `.mdb` ni ninguna carpeta `.gdb`.

## Observaciones

### Archivos que procesa la orden

Si el segundo parámetro es una carpeta, la orden procesa los archivos `.shp`, `.gpkg` y `.mdb` y las carpetas `.gdb` que contiene, por orden alfabético. Cada carpeta `.gdb` se procesa como una File Geodatabase. La orden no procesa los archivos de las demás subcarpetas. Las extensiones se reconocen tanto en mayúsculas como en minúsculas.

Si el segundo parámetro es una lista, la orden procesa los archivos en el orden de la lista. Si un archivo de la lista no existe o no tiene una extensión admitida, la orden añade un error al panel de tareas y continúa con el archivo siguiente.

### Archivo de metadatos de cada capa

Cada capa de un shapefile es el archivo `.shp`, y su nombre es el del archivo sin la extensión. La orden escribe los metadatos de la capa en la carpeta del shapefile, en el archivo `<nombre de la capa>.xml`: los metadatos de `Edificios.shp` se escriben en `Edificios.xml`. La orden no modifica el archivo `Edificios.shp.xml`, que es el que crea ArcGIS. El identificador de los metadatos de la capa es el nombre de la capa.

Cada tabla de entidades de un GeoPackage, es decir, cada tabla de `gpkg_contents` cuyo `data_type` es `features`, es una capa, y su nombre es el de la tabla. La orden escribe los metadatos de la capa en la carpeta del GeoPackage, en el archivo `<nombre del GeoPackage sin extensión>_<nombre de la capa>.xml`, y el identificador de los metadatos de la capa es `<nombre del GeoPackage sin extensión>_<nombre de la tabla>`, sin sustituir caracteres: los metadatos de la tabla `Viales` de `Entrega.gpkg` se escriben en `Entrega_Viales.xml` con el identificador `Entrega_Viales`.

Cada clase de entidades de una File Geodatabase es una capa, también las clases que están dentro de un dataset de entidades, y su nombre es el de la clase. La orden escribe los metadatos de la capa en la carpeta que contiene la carpeta `.gdb`, en el archivo `<nombre de la carpeta .gdb sin la extensión>_<nombre de la capa>.xml`, y el identificador de los metadatos de la capa es `<nombre de la carpeta .gdb sin la extensión>_<nombre de la clase>`: los metadatos de la clase `Viales` de `Entrega.gdb` se escriben en `Entrega_Viales.xml` con el identificador `Entrega_Viales`.

Cada clase de entidades de un archivo GeoMedia, es decir, cada fila de la tabla `GFeatures`, es una capa, salvo las clases de textos (`GeometryType` igual a 5), que la orden no procesa. El nombre de la capa es el de la clase. La orden escribe los metadatos de la capa en la carpeta del archivo GeoMedia, en el archivo `<nombre del archivo GeoMedia sin extensión>_<nombre de la capa>.xml`, y el identificador de los metadatos de la capa es `<nombre del archivo GeoMedia sin extensión>_<nombre de la clase>`: los metadatos de la clase `Viales` de `Entrega.mdb` se escriben en `Entrega_Viales.xml` con el identificador `Entrega_Viales`.

En el nombre del archivo XML de una capa de un GeoPackage, una File Geodatabase o un archivo GeoMedia, la orden sustituye por `_` los caracteres que Windows no admite en un nombre de archivo (`< > : " / \ | ? *`); el identificador conserva el nombre de la capa sin cambios.

Si el archivo de metadatos ya existe, la orden lo sobrescribe sin pedir confirmación. Si el archivo de metadatos es la propia plantilla, la orden no lo sobrescribe y añade un error al panel de tareas.

Por cada archivo creado, la orden escribe en el panel Resultados _Archivo de metadatos creado: \<ruta\>_. Al terminar, la orden escribe en el panel Resultados y en la barra de estado el número de archivos de metadatos creados y el número de archivos o capas con errores.

### Metadatos dentro del GeoPackage

Después de escribir el archivo XML de una capa de un GeoPackage, la orden guarda el mismo XML dentro del GeoPackage con la extensión de metadatos de la norma GeoPackage del Open Geospatial Consortium (OGC), `gpkg_metadata`:

* En la tabla `gpkg_metadata`, un registro con `md_scope` igual a `dataset`, `md_standard_uri` igual a `http://www.isotc211.org/2005/gmd`, `mime_type` igual a `text/xml` y el XML en la columna `metadata`.
* En la tabla `gpkg_metadata_reference`, un registro que asocia el registro de `gpkg_metadata` a la capa, con `reference_scope` igual a `table` y `table_name` igual al nombre de la tabla.

Si el GeoPackage no tiene las tablas `gpkg_metadata`, `gpkg_metadata_reference` o `gpkg_extensions`, la orden las crea con la definición de la norma y registra la extensión `gpkg_metadata` en `gpkg_extensions`.

Si la capa ya tiene un registro ISO 19139 (con `md_standard_uri` igual a `http://www.isotc211.org/2005/gmd`) cuyo `gmd:fileIdentifier` es el identificador de los metadatos de la capa, la orden sustituye el XML de ese registro y actualiza la fecha (`timestamp`) de su referencia en `gpkg_metadata_reference`. Si ningún registro ISO 19139 asociado a la capa tiene el identificador de los metadatos de la capa, la orden añade un registro con ese identificador. La orden no modifica los demás registros de metadatos del archivo, como los de GDAL (*Geospatial Data Abstraction Library*) o los ISO 19139 con otro identificador.

La orden guarda los metadatos de cada capa en una transacción. Si la orden no puede guardar los metadatos de la capa, por ejemplo porque otro programa mantiene bloqueado el GeoPackage durante más de 5 segundos, la orden descarta los cambios de esa capa en el GeoPackage, conserva el archivo XML, añade el error al panel de tareas y continúa con la capa siguiente.

Por cada capa cuyos metadatos guarda, la orden escribe en el panel Resultados _Metadatos de la capa \<capa\> guardados dentro del archivo \<ruta\>_.

### Datos que la orden calcula de la capa

#### Shapefile

La orden lee el sistema de referencia de coordenadas del archivo `.prj` y obtiene el código del sistema de referencia de coordenadas en el registro EPSG (European Petroleum Survey Group). La orden omite la capa y añade un error al panel de tareas si el shapefile no tiene archivo `.prj`, si el archivo `.prj` no se puede leer o si su sistema de referencia de coordenadas no tiene código EPSG.

El número de objetos es el número de registros del archivo `.shp` con geometría, sin contar los registros con geometría nula, las geometrías sin vértices ni los registros que Digi3D.AI ha marcado como borrados en el archivo `.dbf`. El rectángulo geográfico se calcula con esos mismos registros. Si el importador de shapefiles está configurado para marcar las entidades borradas con el valor de un campo del archivo `.dbf`, la orden no reconoce esas marcas y cuenta esas entidades.

Si la capa no tiene ninguna geometría, la orden añade un aviso al panel de tareas y escribe los metadatos sin rectángulo geográfico.

El tipo de geometría depende del tipo del shapefile:

| Tipo del shapefile | `MD_GeometricObjectTypeCode` |
| :--- | :--- |
| Point, MultiPoint y sus variantes Z y M | `point` |
| PolyLine, PolyLineZ y PolyLineM | `curve` |
| Polygon, PolygonZ y PolygonM | `surface` |
| MultiPatch | `complex` |

El juego de caracteres de los atributos se obtiene del archivo `.cpg`. Si el archivo `.cpg` no existe, la orden obtiene el juego de caracteres de los atributos del identificador de idioma de la cabecera del archivo `.dbf`; un archivo `.dbf` sin identificador de idioma se interpreta con la codificación UTF-8 (Unicode Transformation Format de 8 bits), como hace el importador de shapefiles. Si la página de códigos no tiene un valor equivalente en `MD_CharacterSetCode`, por ejemplo la 850, la orden conserva el valor de la plantilla.

#### GeoPackage

La orden lee el sistema de referencia de coordenadas de la columna de geometría de la capa en la tabla `gpkg_geometry_columns` y busca su definición en la tabla `gpkg_spatial_ref_sys`. Si la organización del sistema es `EPSG`, el código EPSG es el de la columna `organization_coordsys_id`. Si la organización del sistema de referencia de coordenadas no es `EPSG`, la orden obtiene el código EPSG de la definición del sistema en formato WKT (*Well-Known Text*), como con el archivo `.prj` de un shapefile. La orden omite la capa y añade un error al panel de tareas si el sistema no está definido (`srs_id` igual a 0 o a -1, o sin fila en `gpkg_spatial_ref_sys`), si su definición no se puede leer o si no tiene código EPSG.

El número de objetos es el número de filas de la tabla de la capa con geometría, sin contar las geometrías nulas, las geometrías vacías ni las filas que Digi3D.AI ha marcado como borradas, que son las que tienen en la columna `DIGI3D_DELETED` un valor distinto de 0. El rectángulo geográfico se calcula con las geometrías de esas mismas filas; la orden no usa el rectángulo envolvente almacenado en la tabla `gpkg_contents`.

Si la capa no tiene ninguna geometría, la orden añade un aviso al panel de tareas y escribe los metadatos sin rectángulo geográfico.

El tipo de geometría depende del valor de `geometry_type_name` en `gpkg_geometry_columns`:

| `geometry_type_name` | `MD_GeometricObjectTypeCode` |
| :--- | :--- |
| `POINT` y `MULTIPOINT` | `point` |
| `LINESTRING`, `MULTILINESTRING`, `CIRCULARSTRING`, `COMPOUNDCURVE`, `CURVE` y `MULTICURVE` | `curve` |
| `POLYGON`, `MULTIPOLYGON`, `CURVEPOLYGON`, `SURFACE`, `MULTISURFACE`, `POLYHEDRALSURFACE`, `TIN` y `TRIANGLE` | `surface` |
| `GEOMETRYCOLLECTION` | `complex` |
| `GEOMETRY` y cualquier otro valor | El tipo de las geometrías de la capa si todas son del mismo tipo; si no, `complex` |

El juego de caracteres de los atributos es `utf8`.

#### File Geodatabase

La orden lee el sistema de referencia de coordenadas de la definición de la columna de geometría de cada clase, tanto en las clases de la raíz de la geodatabase como en las de un dataset de entidades. Si el identificador del sistema (WKID) está entre 1 y 32767, ambos incluidos, la orden lo usa como código EPSG. Si no, la orden obtiene el código EPSG de la definición del sistema en formato WKT; si la definición no tiene código EPSG, la orden usa el valor de `LatestWKID` de la definición de la clase cuando está entre 1 y 32767, ambos incluidos. La orden omite la capa y añade un error al panel de tareas si la clase tiene el sistema de referencia de coordenadas desconocido, si no se puede leer la definición de la clase o si no se puede obtener un código EPSG para el sistema de referencia de coordenadas.

El número de objetos es el número de filas de la clase con geometría, sin contar las geometrías nulas, las geometrías vacías ni las filas que Digi3D.AI ha marcado como borradas, que son las que tienen un valor distinto de 0 en la columna `DIGI3D_DELETED` de tipo entero corto. El rectángulo geográfico se calcula con las geometrías de esas mismas filas.

Si la capa no tiene ninguna geometría, la orden añade un aviso al panel de tareas y escribe los metadatos sin rectángulo geográfico.

El tipo de geometría depende del tipo de geometría de la clase:

| Tipo de geometría de la clase | `MD_GeometricObjectTypeCode` |
| :--- | :--- |
| Point y Multipoint | `point` |
| Polyline | `curve` |
| Polygon | `surface` |
| MultiPatch | `complex` |

El juego de caracteres de los atributos es `utf8`.

#### GeoMedia

La orden abre el archivo GeoMedia en modo de solo lectura y no crea en él las tablas `DIGI3D_Tablas` y `DIGI3D_Eliminados` que crea el importador de GeoMedia.

La orden obtiene el sistema de referencia de coordenadas de la fila de la tabla `GCoordSystem` que la tabla `GeometryProperties` asigna a la columna de geometría de la clase. Si `GeometryProperties` no asigna ningún sistema a la columna, la orden usa la primera fila de `GCoordSystem`, como el importador de GeoMedia. El código EPSG depende de la proyección (`ProjAlgorithm`), del datum (`GeodeticDatum`), del huso (`Zone`) y del hemisferio (`Hemisphere`, en el que 0 o un valor vacío indican el hemisferio norte):

| Proyección | Datum | Código EPSG |
| :--- | :--- | :--- |
| UTM (8) | ETRS89 (49), hemisferio norte | 25800 + huso |
| UTM (8) | WGS84 (17) | 32600 + huso en el hemisferio norte; 32700 + huso en el hemisferio sur |
| Geográficas (39) | ETRS89 (49) | 4258 |
| Geográficas (39) | WGS84 (17) | 4326 |

La orden omite la capa y añade un error al panel de tareas si el sistema asignado a la columna no tiene fila en `GCoordSystem` o si su combinación de proyección, datum, huso y hemisferio no aparece en la tabla anterior.

El número de objetos es el número de filas de la clase con geometría, sin contar las geometrías nulas, las geometrías sin vértices, las geometrías de un tipo que el importador de GeoMedia no lee ni las filas que Digi3D.AI ha marcado como borradas, que son las que tienen su clave primaria en la tabla `DIGI3D_Eliminados`. El rectángulo geográfico se calcula con los vértices de esas mismas geometrías, con las coordenadas almacenadas en el archivo, como las lee el importador de GeoMedia.

Si la capa no tiene ninguna geometría, la orden añade un aviso al panel de tareas y escribe los metadatos sin rectángulo geográfico.

El tipo de geometría depende del valor de `GeometryType` en la tabla `GFeatures`:

| `GeometryType` | `MD_GeometricObjectTypeCode` |
| :--- | :--- |
| 10 (puntos) | `point` |
| 1 (líneas) | `curve` |
| 2 (áreas) | `surface` |
| 3 (cualquier tipo espacial), 4 (cobertura) y cualquier otro valor | `complex` |
| 5 (textos) | La orden no procesa la clase |

El juego de caracteres de los atributos es `ucs2`, porque Microsoft Access guarda los textos en Unicode de 16 bits.

### Elementos de la plantilla que cambia la orden

La orden copia la plantilla y cambia estos elementos. Si un elemento no existe en la plantilla, la orden lo crea en la posición que indica el esquema ISO 19139, salvo `alternateTitle` y `identifier`, que solo se cambian si existen.

| Elemento | Valor |
| :--- | :--- |
| `gmd:fileIdentifier` | Identificador de los metadatos de la capa |
| `gmd:characterSet` | `utf8`, porque la orden escribe el archivo de metadatos en UTF-8 |
| `gmd:parentIdentifier` | Valor de `gmd:fileIdentifier` de la plantilla. Si la plantilla no tiene `gmd:fileIdentifier`, la orden conserva el valor de `gmd:parentIdentifier` de la plantilla |
| `gmd:dateStamp` | Fecha del día en que se ejecuta la orden |
| `gmd:spatialRepresentationInfo/gmd:MD_VectorSpatialRepresentation` | `gmd:geometricObjects` con el tipo de geometría y el número de objetos de la capa. Si la plantilla no tiene `gmd:topologyLevel`, la orden lo crea con el valor `geometryOnly` |
| `gmd:code` del primer `gmd:RS_Identifier` de `gmd:referenceSystemInfo` | `http://www.opengis.net/def/crs/EPSG/0/<código EPSG>`. Si el `gmd:codeSpace` de ese identificador es `EPSG`, solo el código |
| `gmd:alternateTitle` de la cita | Identificador de los metadatos de la capa |
| `gmd:code` del `gmd:identifier` de la cita | Identificador de los metadatos de la capa. El resto del identificador, como `gmd:codeSpace`, no cambia |
| `gmd:CI_Date` de tipo `creation` de la cita | Fecha de creación del tercer parámetro o, si no se indica, fecha del día |
| `gmd:spatialRepresentationType` | `vector` |
| `gmd:characterSet` de `gmd:MD_DataIdentification` | Juego de caracteres de los atributos de la capa |
| `gmd:EX_GeographicBoundingBox` | Longitudes oeste y este y latitudes sur y norte, en grados del Sistema de Referencia Terrestre Europeo de 1989 (ETRS89, EPSG:4258) con 6 decimales. Si la capa no tiene geometrías, la orden elimina el `gmd:geographicElement` que contiene el rectángulo y conserva el resto de `gmd:EX_Extent` |

Los códigos que crea la orden usan en `codeList` la misma ubicación de las listas de códigos que la plantilla. El rectángulo geográfico se calcula transformando a ETRS89 21 puntos de cada lado del rectángulo que contiene las geometrías de la capa.

La orden conserva el resto de la plantilla, incluidos los comentarios y los textos de varias líneas. Al guardar el archivo, los atributos de cada elemento quedan en una sola línea y cada salto de línea consta de un retorno de carro (CR) seguido de un avance de línea (LF).

### Errores

La orden añade al panel de tareas los errores y avisos de cada archivo y de cada capa, con la ruta del archivo, y continúa con la capa siguiente. Los mensajes de una capa incluyen el nombre de la capa. Si hay algún error, la orden termina con el sonido de error.

Con un GeoPackage, una File Geodatabase o un archivo GeoMedia, la orden añade además estos errores y continúa con el siguiente archivo o carpeta .gdb:

* Si el archivo o la carpeta .gdb no se pueden abrir o no tienen el formato esperado, la orden añade un error con el nombre del archivo o de la carpeta en lugar del nombre de la capa. Una carpeta `.gdb` sin el catálogo de una File Geodatabase (el archivo `a00000001.gdbtable`) y un archivo `.mdb` que no es una base de datos de Microsoft Access no tienen el formato esperado.
* Si el archivo o la carpeta .gdb no contienen ninguna capa de entidades, la orden añade el error _El archivo \<ruta\> no contiene ninguna capa de entidades._ Un archivo GeoMedia que solo tiene clases de textos no tiene ninguna capa.
* Si la orden no puede cargar la biblioteca del importador del formato (`Digi21.IO.GeoPackage.dll`, `Digi21.IO.FileGDB.dll` o `Digi21.IO.Geomedia.dll`), añade el error _No se puede cargar la biblioteca \<ruta\>, que lee los archivos en formato \<formato\> (error de Windows \<código\>)._

## Características de la orden

| Tipo de orden | [Orden inmediata](/digi3d-ai/referencia/ordenes/ordenes-no-interactivas.md) |
| :--- | :--- |
| Repite automáticamente | No |
| Opción del menú donde aparece la orden | _Esta orden no tiene asociada ninguna opción de menú_ |
| Barra de herramientas en la que aparece la orden | _Esta orden no tiene asociado ningún botón en ninguna barra de herramientas_ |
| Extensión | DigiNG.OrdenesStandard.dll |
| Implementación | Nativa |
| Variables relacionadas | No tiene variables relacionadas |
| Órdenes relacionadas | No tiene órdenes relacionadas |
| Nombre interno | {08CBD16E-AD57-4509-9136-C5DB7D122A8A} |
