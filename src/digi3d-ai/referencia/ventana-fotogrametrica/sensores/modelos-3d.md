# Modelos 3D
<!-- id: modelos-3d -->

El sensor Modelos 3D muestra en estereoscopía mallas OBJ y tilesets de 3D Tiles, y permite medir sobre su superficie. Las dos imágenes del par estereoscópico las generan dos cámaras virtuales separadas por la base indicada en el panel. El modelo no se forma con imágenes reales y la cámara se puede colocar en cualquier punto del espacio y apuntar en cualquier dirección.

El sensor dibuja con OpenGL 3.3. El instalador de Digi3D.AI lo instala con el componente **Sensor Modelos 3D**.

## Modelos que carga el sensor

Un mismo proyecto puede combinar estos dos tipos de modelo:

* **Mallas OBJ**: archivos `.obj` (formato Wavefront) del disco local. Una malla OBJ no se puede cargar desde una URL.
* **Tilesets de 3D Tiles**: archivos `.json` (3D Tiles 1.0 y 1.1) del disco local, o URL `http` y `https` de un archivo `.json`. Un tileset es un árbol de teselas; cada tesela apunta al archivo que contiene su geometría. Digi3D.AI carga solo las teselas necesarias para la vista actual.

### Mallas OBJ

Digi3D.AI lee del archivo `.obj` los vértices (`v`), las coordenadas de textura (`vt`) y las caras (`f`), y divide cada cara en triángulos. Lee también los materiales: `mtllib` indica el archivo `.mtl` y `usemtl` el material de cada grupo de caras. Del archivo `.mtl` usa el color difuso (`Kd`, que vale gris 0,8 si el material no lo define) y la textura difusa (`map_Kd`). Decodifica las texturas con stb_image (entre otros formatos, JPEG y PNG) y con libwebp (WebP).

Si Digi3D.AI no encuentra o no puede leer el archivo `.mtl` o una textura, no muestra ningún mensaje: dibuja el grupo de caras afectado con el color difuso y sin textura. Digi3D.AI descarta los grupos sin triángulos. Si el archivo no tiene ningún triángulo, el sensor no lo abre y muestra el mensaje «La malla OBJ ... no contiene ningún triángulo.».

Digi3D.AI suma a las coordenadas de los vértices un origen que toma, por este orden:

1. El último comentario válido `# origen X Y Z` del archivo `.obj`.
2. La primera línea sin comentario con tres números del archivo `<nombre>_origen.txt`, en la carpeta del `.obj`, donde `<nombre>` es el nombre del `.obj` sin extensión.
3. El origen (0, 0, 0), si no existe ninguno de los dos.

Si existe `<archivo.obj>.transform.json` en la misma carpeta que el archivo `.obj`, Digi3D.AI lee ese archivo JSON y aplica a cada posición «origen + vértice» la matriz 4x4 del campo `matrix`. El campo contiene 16 números, ordenados por filas, y la matriz debe describir un giro, una escala uniforme y una traslación. Con la transformación, el origen del archivo queda incorporado en las coordenadas que resultan de la matriz. Digi3D.AI no reproyecta las mallas OBJ: considera sus coordenadas, con o sin matriz, expresadas en el sistema de referencia de coordenadas (SRC) del proyecto. El campo `crs_wkt` del archivo, si existe, se ignora. Si el archivo `.transform.json` no se puede leer o la matriz no es válida, el sensor no abre la malla y muestra el mensaje de la tabla de [Errores al abrir el modelo](#errores-al-abrir-el-modelo).

### Tilesets de 3D Tiles

Digi3D.AI admite estos elementos de un tileset:

* **Contenido de una tesela**: la propiedad `content` (también `content.url` de 3D Tiles 1.0) o la lista `contents`. El contenido puede ser un archivo `.glb` (glTF 2.0 binario), un archivo `.b3dm` (*Batched 3D Model* de 3D Tiles 1.0, que contiene un `.glb`) o un tileset externo `.json`. Digi3D.AI reconoce un `.b3dm` por los cuatro primeros bytes del contenido (`b3dm`).
* **Volúmenes envolventes**: `box`, `region` y `sphere`.
* **Refinado**: `REPLACE` (las teselas hijas sustituyen a la tesela) y `ADD` (las teselas hijas se dibujan junto con la tesela). Una tesela sin `refine` usa el de su tesela padre; la raíz debe declarar `refine`.
* **Transformaciones**: la propiedad `transform` de cada tesela, acumulada con la de sus teselas padre.
* **Eje vertical del glTF**: en 3D Tiles 1.0, `asset.gltfUpAxis` (`Y` si falta); en 3D Tiles 1.1, siempre `Y`.

Digi3D.AI ignora `viewerRequestVolume`, `metadata`, `extras` y las extensiones que el tileset no declara como obligatorias. No admite estos casos:

* Un tileset con `extensionsRequired` no vacío o con teselado implícito (`implicitTiling`).
* Un contenido `.i3dm`, `.pnts`, `.cmpt` o `.gltf`.
* Un `.glb` cuyo `extensionsRequired` contenga una extensión distinta de `KHR_materials_unlit`, `KHR_mesh_quantization`, `EXT_texture_webp` y `CESIUM_RTC`.

De un `.glb`, Digi3D.AI dibuja solo las primitivas de triángulos. De los materiales usa el color base (`baseColorFactor` y `baseColorTexture` con `texCoord` 0). Con `alphaMode` `MASK`, descarta los fragmentos cuyo alfa es menor que `alphaCutoff`; con los demás modos de alfa, dibuja el material como opaco. Los modelos se dibujan sin iluminación: el color de cada píxel es el color de la textura multiplicado por el color difuso del material.

Cuando un contenido de un tileset no se puede cargar, Digi3D.AI cuenta el fallo en **Errores de carga** del panel y sigue dibujando las demás teselas. Digi3D.AI no vuelve a pedir un contenido si el error es «no encontrado» (HTTP 404 o 410), «acceso denegado» o «tamaño máximo superado». Con otros errores de lectura, lo vuelve a pedir tras una espera, hasta 5 fallos seguidos.

## Crear el modelo

En la pestaña [Sensores fotogramétricos](../../cuadros-de-dialogo/nuevo-proyecto/sensores-fotogrametricos.md) del cuadro de diálogo **Nuevo proyecto**, cuando seleccionas **Crear un archivo de modelo fotogramétrico nuevo** y eliges **Modelos 3D** en **Tipo de sensor**, la sección **Propiedades del sensor** muestra estas propiedades. El cuadro de diálogo [Crear modelo](../../cuadros-de-dialogo/crear-modelo.md) muestra las mismas propiedades.

| Propiedad | Descripción |
|---|---|
| **Archivos de modelos 3D** | Mallas OBJ (`.obj`) y tilesets de 3D Tiles (`tileset.json`) que se cargan. El botón de la propiedad abre un cuadro de diálogo de selección de varios archivos, con el filtro **Modelos 3D (\*.obj; \*.json)**. También puedes escribir las rutas separadas por punto y coma. Al confirmar la selección de archivos, Digi3D.AI sustituye todo el texto de la propiedad por las rutas de los archivos seleccionados, separadas por punto y coma. |
| **URL de tilesets de 3D Tiles** | Direcciones (`https://...`) de los tilesets de 3D Tiles que se cargan, separadas por punto y coma. Digi3D.AI guarda la dirección en el proyecto con su consulta, incluida la firma de acceso compartido (SAS, *Shared Access Signature*) si la tiene. |

Cada una de las dos propiedades admite rutas de archivos locales y URL. Digi3D.AI deduce el tipo de cada modelo de la extensión de su ruta, sin distinguir mayúsculas: `.json` es un tileset y `.obj` es una malla OBJ. En una URL, la extensión es la del último segmento de la ruta, sin la consulta.

Para crear un modelo:

1. Selecciona los archivos locales en **Archivos de modelos 3D**. Escribe las direcciones de los tilesets remotos en **URL de tilesets de 3D Tiles**, por ejemplo:

   ```
   https://servidor.example/tilesets/ciudad/tileset.json?sv=2024-01-01&sig=...
   ```

2. Pulsa **Aceptar** (en el cuadro de diálogo Crear modelo, **Crear**). Digi3D.AI comprueba los modelos, muestra el cuadro de diálogo de selección del sistema de referencia de coordenadas (consulta [Sistema de referencia de coordenadas](#sistema-de-referencia-de-coordenadas)) y crea el archivo de modelo. Con **Aceptar**, abre además la ventana fotogramétrica.

Al pulsar **Aceptar** en **Nuevo proyecto** o **Crear** en **Crear modelo**, Digi3D.AI conecta con el servidor de cada URL para leer su `tileset.json` y lee la tesela raíz de cada tileset. Si una comprobación falla, muestra un mensaje, el cuadro de diálogo sigue abierto y no se crea el archivo de modelo. Digi3D.AI se detiene en la primera comprobación que falla y recorre los modelos en este orden: primero los de **Archivos de modelos 3D** y después los de **URL de tilesets de 3D Tiles**. La tabla siguiente muestra los mensajes.

| Condición | Mensaje |
|---|---|
| No hay ningún archivo ni ninguna URL. | «Especifique al menos un archivo local de modelo 3D o una URL de tileset de 3D Tiles.» |
| Windows no crea o no configura la sesión HTTP para leer una URL. | «Windows no puede crear o configurar la sesión HTTP necesaria para leer tilesets desde una URL.» |
| Una URL no es válida. | «La URL ... no es válida.» |
| La ruta de una URL no termina en `.json`. | «El modelo remoto ... debe estar configurado como tileset de 3D Tiles y la ruta de su URL debe tener la extensión .json. Las mallas OBJ deben ser archivos locales.» |
| El servidor deniega el acceso (HTTP 401 o 403). | «El servidor ha denegado el acceso a .... Compruebe la firma de acceso compartido (SAS) de la URL y si ha caducado.» |
| El servidor no encuentra el archivo (HTTP 404 o 410). | «El servidor no encuentra ... (HTTP 404 o 410).» |
| La conexión falla, se interrumpe o supera el tiempo de espera. | «No se puede leer ...: la conexión con el servidor ha fallado, se ha interrumpido o ha agotado el tiempo de espera. Compruebe la conexión de red y la configuración del proxy.» |
| El servidor devuelve una respuesta no esperada o incompleta. | «El servidor ha devuelto una respuesta no esperada o incompleta para ....» |
| El archivo supera el tamaño máximo (8 MiB para un tileset). | «... supera el tamaño máximo que se puede leer: 8 MiB para un tileset y 64 MiB para un archivo .glb o uno de sus recursos.» |
| Otro fallo al leer el `tileset.json` de una URL. | «No se puede leer el archivo de tileset ....» |
| Un archivo local no existe. | «El archivo ... no existe.» |
| La extensión de un archivo local no es `.obj` ni `.json`. | «El archivo ... no es una malla OBJ (.obj) ni un tileset de 3D Tiles (.json).» |
| Un tileset no se puede leer como tileset de 3D Tiles. | «No se ha podido leer el archivo ... como tileset de 3D Tiles. Compruebe que es accesible, contiene un tileset válido y no supera 8 MiB.» |
| El proyecto combina tilesets en coordenadas geocéntricas con tilesets en otras coordenadas. | «Un proyecto no puede combinar tilesets en coordenadas geocéntricas con tilesets en otras coordenadas. Cree un proyecto distinto para cada tipo de coordenadas.» |
| El sistema de referencia elegido no usa metros en alguno de sus tres ejes. | «El sistema de referencia de coordenadas debe usar metros en cada uno de sus tres ejes.» |
| Digi3D.AI no puede crear la transformación de coordenadas geocéntricas (EPSG:4978) al sistema elegido. | «No se puede crear la transformación de coordenadas geocéntricas (EPSG:4978) al sistema de referencia de coordenadas elegido: ...» |

Si cierras el cuadro de diálogo de selección del sistema de referencia sin elegir ningún sistema, Digi3D.AI no crea el modelo y no muestra ningún mensaje. Las URL se muestran en los mensajes sin la consulta, para no mostrar la firma de acceso compartido.

## Sistema de referencia de coordenadas

El modelo guarda un sistema de referencia de coordenadas (SRC) que Digi3D.AI usa para las coordenadas del cursor y de la cámara. Al crear el modelo, Digi3D.AI muestra el cuadro de diálogo **Sistema de referencia de coordenadas de los modelos 3D**, con un sistema propuesto, y el SRC que confirmas queda guardado en el archivo del modelo. El SRC debe tener tres ejes y los tres deben usar el metro como unidad.

Digi3D.AI clasifica cada tileset por el centro del volumen envolvente de su tesela raíz:

* **En coordenadas geocéntricas** (EPSG:4978, WGS84): el centro está a una distancia del centro de la Tierra de entre 6.350.000 y 6.400.000 metros, ambos incluidos. Digi3D.AI transforma las coordenadas del tileset al SRC del modelo con la cadena EPSG:4978, EPSG:4979 (geográfico 3D) y el SRC elegido, que puede ser un SRC compuesto (horizontal más vertical).
* **En otras coordenadas**: Digi3D.AI considera que las coordenadas del tileset ya están en el SRC que elijas y no las transforma. Las mallas OBJ siguen la misma regla.

Un proyecto no puede combinar tilesets de las dos clases. Las mallas OBJ no cuentan para esta regla.

### Sistema propuesto

Con tilesets en coordenadas geocéntricas, Digi3D.AI propone un SRC compuesto a partir de la posición del centro del primer tileset geocéntrico:

| Zona del centro del tileset | SRC horizontal propuesto | SRC vertical propuesto |
|---|---|---|
| Canarias | REGCAN95 / UTM 28N (EPSG:4083) | El asociado al rectángulo de isla más cercano (EPSG:9395 a 9401) |
| Baleares | ETRS89 / UTM 31N (EPSG:25831) | El asociado al rectángulo de isla más cercano (EPSG:9392 a 9394 y 10352) |
| España peninsular | ETRS89 / UTM del huso (EPSG:25829 a 25831) | Altitud de Alicante (EPSG:5782) |
| Zona de ETRS89 | ETRS89 / UTM del huso (EPSG:25828 a 25837) | EGM2008 (EPSG:3855) |
| Resto del mundo | WGS84 / UTM norte (EPSG:326zz) o sur (EPSG:327zz) | EGM2008 (EPSG:3855) |

Las zonas se definen con polígonos y rectángulos aproximados; confirma o cambia siempre el sistema propuesto.

Sin tilesets en coordenadas geocéntricas, Digi3D.AI propone el sistema del primer archivo `.prj` que tenga contenido. El archivo `.prj` de un modelo local está en la misma carpeta que el archivo del modelo y tiene su mismo nombre sin extensión, con la extensión `.prj`. Digi3D.AI obtiene la URL del archivo `.prj` de un modelo remoto sustituyendo por `.prj` la extensión del último segmento de la ruta de la URL del modelo y conservando la consulta; Digi3D.AI lee ese archivo solo si mide como máximo 1 MiB. Si ningún modelo tiene `.prj`, o si Digi3D.AI no puede crear la propuesta para unas coordenadas geocéntricas, propone un sistema local (Horizontal local + Vertical local). La etiqueta del sistema desconocido en el cuadro de diálogo es **Desconocido**.

### Transformación de coordenadas

Al crear el modelo, Digi3D.AI comprueba que existe una transformación de EPSG:4978 al SRC elegido, sin mostrar el cuadro de diálogo de selección de operación. Si no puede crear la transformación con la primera operación de la lista, prueba la siguiente, hasta agotar la lista.

Al abrir el modelo, si hay varias operaciones posibles y ninguna memorizada, Digi3D.AI muestra el cuadro de diálogo de selección de transformación. Si marcas **Utilizar siempre esta transformación**, Digi3D.AI guarda la elección en el valor `Código2` de la clave `HKEY_CURRENT_USER\Software\Digi21\Digi3D.NET\App\TransformacionesMemorizadas\<origen>\<destino>` y no vuelve a mostrar el cuadro de diálogo de selección de transformación para ese par de sistemas de referencia de origen y destino. Consulta [Transformaciones memorizadas](../../cuadros-de-dialogo/transformaciones-memorizadas.md). Si Digi3D.AI se ejecuta con una interfaz desatendida (sin mostrar cuadros de diálogo), usa la operación memorizada; si no hay ninguna, no abre el modelo y muestra el mensaje «No se pueden abrir los modelos 3D sin elegir la transformación de coordenadas. Abra los modelos 3D en Digi3D en modo interactivo y seleccione la transformación de coordenadas.».

## Nombre del archivo de modelo

El sensor propone `SensorModelos3D.d3d` como nombre del archivo de modelo. Puedes escribir otro nombre en el campo **Nombre del archivo .d3d** del cuadro de diálogo [Crear modelo](../../cuadros-de-dialogo/crear-modelo.md) o de la pestaña [Sensores fotogramétricos](../../cuadros-de-dialogo/nuevo-proyecto/sensores-fotogrametricos.md). Si Digi3D.AI abre el modelo desde un archivo `.d3d`, el nombre del modelo es el nombre de ese archivo sin la extensión.

## Abrir el modelo

Al abrir el modelo, Digi3D.AI carga los modelos del archivo `.d3d` y muestra el panel **Modelos 3D**. Si falta alguno de los archivos locales, Digi3D.AI abre los demás sin mostrar ningún mensaje. Las URL no se comprueban antes de abrir el modelo: un fallo de lectura de una URL produce el mensaje de la tabla de [Errores al abrir el modelo](#errores-al-abrir-el-modelo).

Digi3D.AI abre primero los tilesets: lee el `tileset.json` de cada uno y crea su árbol de teselas. Las teselas se cargan después, en segundo plano, según lo que muestra la vista. Después abre las mallas OBJ.

### Cargar las mallas OBJ

Si el modelo tiene mallas OBJ, Digi3D.AI las lee en un hilo de trabajo y muestra el cuadro de diálogo **Cargando las mallas OBJ**, con dos barras de progreso: **Progreso parcial en la fase actual** y **Progreso total**. El título del cuadro de diálogo indica la fase: «Leyendo» seguido del nombre del archivo de la malla, o «Creando el octree de» seguido del nombre del archivo de la malla. El octree es un árbol que subdivide el espacio en ocho regiones por nodo; Digi3D.AI lo crea con los triángulos de la malla para calcular intersecciones. Cada malla ocupa la misma parte de la barra de progreso total: la lectura ocupa el 90 % de esa parte y la creación del octree, el 10 %.

El botón **Cancelar** y la tecla Esc piden la cancelación: el botón se desactiva y el título cambia a **Cancelando...**. Después, Digi3D.AI muestra el mensaje «Se ha cancelado la carga de la malla OBJ ...» y el modelo no se abre. La tecla Intro no cierra el cuadro de diálogo mientras el hilo de trabajo lee las mallas.

### Errores al abrir el modelo

Cuando falla la apertura, Digi3D.AI muestra uno de estos mensajes y no abre el modelo. Para una URL, los mensajes de lectura (acceso denegado, no encontrado, fallo de conexión, respuesta no esperada y tamaño máximo) son los de la tabla de [Crear el modelo](#crear-el-modelo).

| Condición | Mensaje |
|---|---|
| El archivo del modelo no contiene ningún modelo. | «No se ha especificado ningún archivo de modelo 3D.» |
| No existe ninguno de los archivos locales y el modelo no tiene URL. | «No existe ninguno de los archivos de modelo 3D.» |
| El archivo del modelo no contiene el SRC. | «El proyecto no tiene sistema de referencia de coordenadas para los modelos 3D.» |
| No se puede crear la transformación de coordenadas. | «No se puede crear la transformación de coordenadas geocéntricas (EPSG:4978) al sistema de referencia de coordenadas elegido: ...» |
| No se puede leer un tileset. | «No se puede leer el archivo de tileset ....» |
| Un tileset no es de 3D Tiles 1.0 ni 1.1. | «El archivo ... no es un tileset válido de 3D Tiles 1.0 o 1.1.» |
| Los volúmenes envolventes de un tileset no se pueden transformar al SRC. | «Los volúmenes envolventes del tileset ... no se pueden transformar al sistema de referencia de coordenadas de los modelos 3D.» |
| No se puede crear el árbol de teselas. | «No se puede crear el árbol de teselas del tileset ....» |
| Un parámetro de carga no es válido. | «No se puede abrir el tileset ... porque un parámetro de carga no es válido.» |
| Otro fallo al abrir un tileset. | «No se puede abrir el tileset ....» |
| Se produce un error inesperado al abrir un tileset. | «Se ha producido un error inesperado al abrir el tileset ....» |
| No hay memoria suficiente. | «No hay memoria suficiente para abrir el modelo 3D ....» |
| No se puede leer una malla OBJ. | «No se puede leer la malla OBJ ....» |
| Una malla OBJ no tiene triángulos. | «La malla OBJ ... no contiene ningún triángulo.» |
| No se puede leer el archivo `.transform.json` de una malla OBJ, o el campo `matrix` no contiene 16 números que describan un giro, una escala uniforme y una traslación. | «No se puede leer el archivo de transformación de la malla OBJ ..., o el campo "matrix" del archivo de transformación no contiene 16 números que describan un giro, una escala uniforme y una traslación.» |
| Una URL del archivo `.d3d` está guardada con `type="obj"`, o la ruta de la URL no termina en `.json`. | «El modelo remoto ... debe estar configurado como tileset de 3D Tiles y la ruta de su URL debe tener la extensión .json. Las mallas OBJ deben ser archivos locales.» |
| Windows no crea la ventana que recibe los avisos de carga de las teselas. | «No se pueden abrir los modelos 3D porque Windows no ha podido crear la ventana que recibe los avisos de carga de las teselas.» |
| No compila el sombreador de los modelos. | «No se ha podido compilar el sombreador de los modelos 3D, así que no se dibujará ningún modelo 3D.» seguido de «Detalle:» y el texto del compilador. |
| No compila el sombreador de las geometrías. | «No se ha podido compilar el sombreador de las geometrías, así que no se dibujará la cartografía vectorial.» seguido de «Detalle:» y el texto del compilador. |

### Cámara inicial

Si el archivo `.d3d` contiene la cámara (consulta [Valores que se conservan](#valores-que-se-conservan)), Digi3D.AI la restaura y sitúa el cursor delante de ella, a la distancia guardada. Si no la contiene, Digi3D.AI coloca la cámara en una vista superior sobre el centro de la caja que envuelve las teselas raíz de los tilesets y las mallas OBJ. El cursor queda en el centro de la cara superior de la caja y la cámara a la distancia con la que el mayor lado horizontal de la caja, con un margen del 10 %, cabe en el campo de visión vertical. Si esa distancia es menor que 10 veces la distancia cercana (**Near**), usa 10 veces la distancia cercana.

## Panel Modelos 3D

Al cargar el sensor, Digi3D.AI añade a la derecha de la ventana el panel **Modelos 3D**, que no se puede cerrar. La zona inferior del panel muestra la descripción de la propiedad seleccionada. Los cambios se aplican en el momento.

### Modelos

La categoría tiene una casilla por cada modelo del archivo `.d3d`. La casilla muestra el nombre del archivo de una ruta local o, en una URL, la dirección sin la consulta. **Sí** dibuja el modelo y **No** lo oculta. Un modelo oculto tampoco interviene en la búsqueda del punto que hay bajo el ratón, en la Z automática ni en la orden [ACOTA\_H\_AUTOMATICA](../../ventana-de-dibujo/ordenes/a/acota-h-automatica.md). Si el modelo oculto es un tileset, Digi3D.AI libera la memoria gráfica de sus teselas.

### Cámara

| Propiedad | Descripción |
|---|---|
| **Base estereoscópica** | Separación entre las dos cámaras virtuales, en milésimas de la distancia del plano de la cámara al cursor. La separación es la distancia por el valor de la propiedad dividido entre 1000. Debe ser un número finito mayor o igual que 0; con otro valor, la propiedad recupera el valor anterior. Valor por defecto: 100. Cuanto mayor es la base, mayor es el relieve que se percibe. |
| **Campo de visión** | Campo de visión vertical de la cámara, en grados sexagesimales. Debe ser mayor que 0 y menor que 180; con otro valor, la propiedad recupera el valor anterior. Valor por defecto: 45. |

### SpaceMouse

Estas propiedades afectan al control de la cámara con un SpaceMouse de 3Dconnexion.

| Propiedad | Descripción |
|---|---|
| **Velocidad de desplazamiento** | Distancia, en unidades del sistema de referencia de coordenadas, que se desplaza la cámara por cada unidad que envía el SpaceMouse. Valor por defecto: 0,001. |
| **Velocidad angular** | Ángulo, en grados, que gira la cámara por cada unidad que envía el SpaceMouse. Valor por defecto: 0,001. |
| **Anular cabeceo (pitch)** | Si se activa, la cámara ignora los giros del SpaceMouse sobre el eje de cabeceo (pitch). |
| **Anular guiñada (yaw)** | Si se activa, la cámara ignora los giros del SpaceMouse sobre el eje de guiñada (yaw). |
| **Anular desplazamiento** | Si se activa, la cámara ignora los desplazamientos del SpaceMouse en los tres ejes. |

Las dos velocidades deben ser números finitos; con otro valor, la propiedad recupera el valor anterior. Los giros sobre el eje de alabeo (roll) se ignoran siempre: el horizonte de la cámara permanece fijo.

### Estadísticas

Las cuatro propiedades son de solo lectura. Muestran **—** hasta que Digi3D.AI calcula los valores, y los actualiza cada 500 milisegundos, solo si han cambiado.

| Propiedad | Descripción |
|---|---|
| **Teselas en memoria gráfica** | Número de contenidos de teselas (archivos `.glb` o `.b3dm`) de todos los tilesets que están en la memoria de la unidad de procesamiento gráfico (GPU). No incluye las mallas OBJ. |
| **Memoria gráfica (MB)** | Memoria de la GPU que ocupan las teselas y las mallas OBJ, en millones de bytes, con un decimal. |
| **Peticiones en curso** | Número de lecturas de archivos `.glb` y de tilesets externos que están en curso. |
| **Errores de carga** | Número de fallos de carga de contenidos de los tilesets, más el número de mallas OBJ cuyos recursos de GPU no se han podido crear. La descripción de la propiedad muestra, para cada tileset remoto con algún fallo, el último fallo, una línea por tileset. |

### Valores que se conservan

Digi3D.AI guarda en el registro de Windows, en el momento de cambiarlos, los valores de **Base estereoscópica**, **Campo de visión**, **Velocidad de desplazamiento** y **Velocidad angular**. **Anular cabeceo (pitch)**, **Anular guiñada (yaw)** y **Anular desplazamiento** vuelven a su valor inicial cada vez que se carga el sensor. Las casillas de **Modelos** no se guardan en el registro: su valor es el del atributo `visible` del archivo `.d3d`. Los valores del archivo `.d3d` tienen prioridad sobre los del registro.

Al crear el modelo y al cerrarlo, Digi3D.AI escribe en el archivo `.d3d`, dentro del nodo `<models3D>`, estos datos:

| Elemento | Atributos | Contenido |
|---|---|---|
| `<model>` (uno por modelo) | `type`, `path`, `visible` | `type` vale `tileset` u `obj`. `path` es la ruta local o la URL, incluida su consulta. `visible` vale `1` o `0`. |
| `<crs>` | `wkt` | El SRC del modelo, en formato Well-Known Text (WKT). |
| `<lod>` | `screenSpaceErrorPixels` | Umbral de error en pantalla, en píxeles, con el que se decide si una tesela se sustituye por sus hijas. Valor por defecto: 16. |
| `<camera>` | `x`, `y`, `z`, `yaw`, `pitch`, `fov`, `near`, `far`, `base`, `indexDistance` | Solo existe si la cámara se ha inicializado. `x`, `y`, `z`, `near`, `far` e `indexDistance` están en unidades del SRC; `yaw`, `pitch` y `fov`, en grados; `base`, en milésimas de la distancia del plano de la cámara al cursor. `indexDistance` es la distancia con signo del cursor al plano de la cámara; es negativa si el cursor está delante de la cámara. |

El umbral `screenSpaceErrorPixels` no tiene propiedad en el panel; para cambiarlo, edita el archivo `.d3d`. Al abrir el modelo, Digi3D.AI usa el umbral si es un número finito mayor que 0. De los atributos de `<camera>`, `x`, `y`, `z`, `yaw` y `pitch` son obligatorios: si falta alguno o no es un número finito, Digi3D.AI no restaura la cámara. Los demás atributos que faltan o no son válidos conservan su valor por defecto (`fov` debe ser mayor que 0 y menor que 180, `near` mayor que 0, `far` mayor que `near`, `base` mayor o igual que 0 e `indexDistance` distinto de 0).

## Barra de herramientas

El sensor añade siete botones a la barra de herramientas del sensor. En [pantalla completa](../pantalla-completa.md), Digi3D.AI copia estos botones en una barra situada en la parte superior de la ventana principal.

| Botón | Descripción |
|---|---|
| **Z automática** | Alterna la Z automática. El botón aparece marcado mientras está activa. Descripción: «Cuando la Z automática está activa, la Z del cursor es la Z de la superficie visible más alta de los modelos 3D situada sobre o bajo el cursor, si existe dicha superficie.» La Z automática está desactivada cada vez que se carga el sensor. |
| **Superior** | Vista desde arriba. |
| **Inferior** | Vista desde abajo. |
| **Izquierda** | Vista desde la izquierda. |
| **Derecha** | Vista desde la derecha. |
| **Frontal** | Vista desde el frente. |
| **Trasera** | Vista desde atrás. |

Cada botón de vista gira la cámara alrededor del cursor hasta la dirección elegida. La cámara conserva la distancia al cursor y queda delante de él. Si la distancia con signo del cursor al plano de la cámara (`indexDistance`) es positiva, Digi3D.AI le cambia el signo; si es 0, la cámara queda a una distancia igual a 10 veces la distancia cercana (**Near**).

## Navegación

El cursor está siempre en el eje de visión de la cámara, a una distancia del plano de la cámara que Digi3D.AI conserva al girar la cámara.

* **Arrastrar con el botón izquierdo**: gira la cámara alrededor del cursor. Cada píxel que mueves el ratón gira la cámara 0,1 grados: el movimiento horizontal cambia la guiñada (yaw) y el vertical, el cabeceo (pitch). Durante el arrastre, Digi3D.AI oculta el puntero y lo devuelve a su posición inicial después de cada movimiento.
* **Arrastrar con el botón derecho**: desplaza la cámara y el cursor de modo que el punto que había bajo el ratón al pulsar el botón siga bajo el ratón. Digi3D.AI busca ese punto en la intersección del rayo que pasa por el píxel pulsado con los modelos visibles. Si el rayo no corta ningún modelo, usa el punto en el que el rayo corta el plano perpendicular a la dirección de visión que contiene el cursor.
* **Doble clic con el botón izquierdo**: desplaza el cursor y la cámara hasta el punto que hay bajo el ratón, que se busca como en el arrastre con el botón derecho. El desplazamiento se hace en 18 pasos, con un intervalo solicitado de 16 milisegundos.
* **Órdenes [REST\_ZOOM\_IN](../ordenes/r/rest-zoomin.md) y [REST\_ZOOM\_OUT](../ordenes/r/rest-zoomout.md)**: acercan y alejan la cámara del cursor. REST\_ZOOM\_IN divide por el factor de zoom la distancia entre la cámara y el cursor, y REST\_ZOOM\_OUT la multiplica por el factor de zoom. El factor de zoom es 1,2 por defecto y como mínimo 1,0 (consulta [Valores sin interfaz](#valores-sin-interfaz)).
* **SpaceMouse**: el movimiento de traslación mueve la cámara a la derecha, hacia arriba y hacia delante o atrás, y los giros sobre los ejes de cabeceo (pitch) y de guiñada (yaw) giran la cámara. Después de cada movimiento, Digi3D.AI recalcula el cursor para que conserve su distancia a la cámara. La distancia del movimiento y el ángulo del giro por cada unidad que envía el SpaceMouse se indican en las propiedades de la categoría **SpaceMouse**.
* **Orden [IR\_A\_PUNTO\_ORIGEN](../ordenes/i/ir-a-punto-origen.md)**: lleva el cursor al centro de la caja que envuelve los modelos y sitúa la cámara a la distancia y en la dirección indicadas en [Valores sin interfaz](#valores-sin-interfaz).

Las líneas y los textos de los archivos de dibujo abiertos se dibujan sin prueba de profundidad, encima de los modelos. Con la disposición «3D lado a lado a medio ancho (Half SBS)» (consulta [Estereoscopía](../../cuadros-de-dialogo/configuracion/ventana-fotogrametrica/estereoscopia.md)), el sensor dibuja los modelos con las proporciones correctas. El sensor aplica a los modelos el brillo, el contraste, la gamma, el negativo y los tonos de gris de la ventana fotogramétrica.

## Medir sobre los modelos

El sensor calcula la Z mediante intersecciones con los triángulos de los modelos visibles. Para los tilesets usa los triángulos de las teselas que están cargadas en ese momento, así que la Z puede cambiar al cargarse teselas de más detalle. Para las mallas OBJ usa todos los triángulos de la malla.

* **Z automática**: con el botón **Z automática** activo, cuando el cursor se mueve a unas coordenadas X e Y, Digi3D.AI sustituye su Z por la de la primera superficie que corta un rayo vertical que baja desde 1 unidad del SRC por encima de la caja que envuelve los modelos, en esa X e Y. Es la Z de la superficie visible más alta. Si el rayo no corta ninguna superficie, el cursor conserva su Z.
* **Orden [ACOTA\_H\_AUTOMATICA](../../ventana-de-dibujo/ordenes/a/acota-h-automatica.md)**: acota la distancia vertical entre la superficie más cercana por debajo y la más cercana por encima del punto indicado, entre todos los modelos visibles. Si falta una de las dos superficies, la orden no acota.

## Teselas, memoria gráfica y caché

### Selección de teselas y memoria gráfica

En cada cuadro, Digi3D.AI elige las teselas de cada tileset según el volumen visible de las dos cámaras virtuales y el error en pantalla. Digi3D.AI usa las teselas hijas de una tesela mientras el error geométrico de la tesela, proyectado en pantalla, supera el umbral `screenSpaceErrorPixels` (16 píxeles por defecto). Si los bytes de las teselas que está usando superan el 90 % del presupuesto de memoria gráfica del tileset, Digi3D.AI multiplica el umbral por un factor, hasta un máximo de 64 veces el umbral base; cuando esos bytes quedan por debajo del 50 % del presupuesto durante 30 cuadros seguidos, reduce el factor. Digi3D.AI carga los contenidos y los sube a la memoria de la GPU en segundo plano: sube como máximo 32 MiB y emplea como máximo 6 milisegundos por cuadro. Las texturas de las mallas OBJ se suben en franjas de hasta 4 MiB; hasta que una textura está completa, Digi3D.AI dibuja los grupos de caras con el color difuso.

El presupuesto de memoria gráfica de los modelos es el 70 % de la memoria que Windows permite usar al proceso, con un mínimo de 512 MiB y un máximo de 8 GiB. Digi3D.AI resta al presupuesto la memoria de las mallas OBJ y reparte el resto en partes iguales entre los tilesets visibles, con un mínimo de 64 MiB por tileset. Cuando un tileset supera su parte, Digi3D.AI libera las teselas que no usa.

Para cada tileset local, Digi3D.AI carga los archivos `.glb` con un número de hilos igual a la mitad de los procesadores lógicos, limitado al intervalo de 2 a 8 hilos. Para cada tileset remoto, Digi3D.AI usa 32 hilos, porque cada hilo espera la respuesta del servidor.

### Tilesets remotos

Digi3D.AI lee las URL con WinHTTP, con el proxy configurado en Windows, HTTP/2 si el servidor lo admite y descompresión gzip y deflate. Cada lectura tiene estos tiempos máximos: 10 segundos para resolver el nombre del servidor, 10 segundos para conectar, 15 segundos para enviar la petición, 15 segundos para recibir cada bloque de la respuesta y 60 segundos para la petición completa. Si la conexión falla, Digi3D.AI repite la petición una vez. Cada archivo `.glb` o recurso mide como máximo 64 MiB y cada archivo de tileset, 8 MiB.

Las referencias de un tileset a otros archivos solo se siguen si apuntan al mismo esquema, servidor y puerto que la URL del tileset. Si una referencia no lleva consulta, Digi3D.AI añade a la URL referenciada la consulta de la URL del tileset, incluida la firma de acceso compartido (SAS) de Azure Blob Storage si la consulta contiene una.

Si la respuesta incluye la cabecera `Content-MD5` y la lectura puede comprobarla, Digi3D.AI compara el resumen MD5 del cuerpo recibido con ese valor y rechaza la respuesta si no coinciden.

### Caché de tilesets remotos

Digi3D.AI guarda en disco las respuestas HTTP 200 de las lecturas remotas, salvo las que llevan `Cache-Control: no-store`, en la carpeta temporal de Windows, en `Digi3D.NET\Caché 3D Tiles`. La clave de cada entrada es el resumen SHA-256 de la URL sin la consulta, así que la caché no contiene la firma de acceso compartido y una firma renovada sigue usando las mismas entradas.

* **Tamaño máximo**: 4 GiB por defecto. Si las entradas suman más, Digi3D.AI borra primero las entradas cuya última utilización es más antigua, hasta que sumen el 90 % del máximo.
* **Vigencia de una entrada**: `max-age` de `Cache-Control`. Sin `max-age`, el 10 % del tiempo entre `Last-Modified` y `Date`, con un máximo de 24 horas; sin `Last-Modified`, 0 segundos. Mientras una entrada está vigente, Digi3D.AI la sirve sin consultar al servidor, salvo si lleva `Cache-Control: no-cache`.
* **Revalidación**: cuando una entrada ya no está vigente, Digi3D.AI pide el archivo con `If-None-Match` (si la entrada guarda `ETag`) y `If-Modified-Since` (si guarda `Last-Modified`). Con una respuesta 304, sirve la entrada. Si la revalidación falla por un error de red y la entrada no exige revalidación en cada uso, sirve la entrada guardada. Con una respuesta 404 o 410, borra la entrada.

## Valores sin interfaz

Estos valores no tienen propiedad en el panel ni opción en el cuadro de diálogo **Configuración**. Cada valor está en uno de estos dos sitios:

* **Registro de Windows**: valor de la clave `HKEY_CURRENT_USER\Software\Digi21\Digi3D.NET\Digi3D\Extensiones\Digi3D.Models3D`. Digi3D.AI lo lee al cargar el sensor, excepto `TamanoMaximoCacheTilesetsRemotosMiB`, que lee al abrir el primer tileset remoto.
* **[Archivo de configuración Digi3DNET.db](../../archivos/archivo-de-configuracion-digi3dnet.db.md)**: valor de la carpeta `Digi3D\Extensiones\Digi3D.Models3D`, en la tabla indicada. Digi3D.AI lo lee cada vez que ejecuta la orden correspondiente.

| Valor | Ubicación | Por defecto | Qué hace |
|---|---|---|---|
| `Near` | Registro de Windows | 0,3 | Distancia cercana de la cámara, en unidades del SRC. Digi3D.AI no dibuja nada que esté más cerca de la cámara que este valor. |
| `Far` | Registro de Windows | 200000 | Distancia lejana de la cámara, en unidades del SRC. Digi3D.AI no selecciona las teselas de los tilesets que están más lejos de la cámara que este valor. |
| `TamanoMaximoCacheTilesetsRemotosMiB` | Registro de Windows | 4096 | Tamaño máximo de la caché de tilesets remotos, en MiB. Debe ser un número finito mayor que 0. |
| `FactorZoom` | `Digi3DNET.db`, tabla `Doubles` | 1,2 | Factor por el que las órdenes REST\_ZOOM\_IN y REST\_ZOOM\_OUT dividen o multiplican la distancia de la cámara al cursor. Si el valor es menor que 1, Digi3D.AI usa 1. |
| `DistanciaCamaraIrPuntoOrigen` | `Digi3DNET.db`, tabla `Doubles` | 10 | Distancia, en unidades del SRC, a la que la orden IR\_A\_PUNTO\_ORIGEN sitúa la cámara. Si el valor no es finito o su valor absoluto es menor que `Near`, Digi3D.AI usa 10. |
| `AnguloCamaraIrPuntoOrigen` | `Digi3DNET.db`, tabla `Ints` | 0 | Dirección desde la que mira la cámara tras IR\_A\_PUNTO\_ORIGEN: 0 Superior, 1 Inferior, 2 Izquierda, 3 Derecha, 4 Frontal y 5 Trasera. |

`Base`, `Fov`, `Velocidad` y `VelocidadAngular` son los valores que guarda el panel (consulta [Valores que se conservan](#valores-que-se-conservan)); están en la misma clave del registro de Windows que `Near` y `Far`.
