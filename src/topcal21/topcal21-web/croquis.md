# Croquis
<!-- id: topcal21-web-croquis -->

Un croquis (`.crq`) contiene las entidades de dibujo de un proyecto (líneas, arcos, símbolos, textos y hojas) y las rutas de los archivos de puntos con los que está relacionado. Topcal21 web abre, dibuja, edita, guarda y exporta croquis con las reglas de [Topcal21 para Windows](../estructura-de-archivos/fichero-de-croquis.md).

## Abrir y crear un croquis

* Un croquis del proyecto se abre al pulsar su icono en el [panel del proyecto](espacio-de-trabajo.md).
* **Archivo › Abrir...** (botón **AbreArch**) abre el selector de «Mis archivos» con los archivos `.pts`, `.obs` y `.crq` de la carpeta actual. El croquis se añade al grupo «Otros archivos».
* El botón **Abrir en Topcal21** de un archivo `.crq` en [Mis archivos](mis-archivos.md) abre el croquis en el espacio de trabajo.
* **Archivo › Nuevo...** abre el cuadro «Fichero nuevo». El tipo **Croquis** solo está en la lista cuando hay un proyecto abierto. Escribe el nombre del croquis, sin la extensión `.crq`, y pulsa **Aceptar**. La web añade el croquis, sin elementos, al proyecto abierto y a su carpeta; el croquis queda con cambios sin guardar hasta que se ejecuta **Guardar** o **Guardar proyecto**. A continuación la web abre el cuadro «Relacionar ficheros de puntos».

El nombre del croquis no puede estar vacío ni contener los caracteres `\ / : * ? " < > |`, y no puede coincidir con el nombre de otro archivo del proyecto ni con un archivo que ya existe en la carpeta del proyecto en «Mis archivos».

Los asistentes de cálculo también crean croquis o añaden los elementos del cálculo a croquis existentes. Ver [Incluir en croquis](calculos.md#incluir-en-croquis).

## La vista de dibujo

Con un croquis activo, el área central del [espacio de trabajo](espacio-de-trabajo.md) muestra el croquis en una vista de dibujo del navegador. La barra inferior de cálculo se sustituye por las barras **Dibujo** y **Paleta**, y el menú Dibujo y las órdenes de edición del croquis quedan habilitados. La barra de estado muestra las instrucciones de la herramienta activa.

Las barras tienen una posición fija: no se pueden acoplar ni mover.

### Barra Dibujo

La barra [Dibujo](../barras-de-herramientas/barra-de-herramientas-dibujo.md) tiene los botones **Línea**, **Círculo**, **Cuadro**, **Rectang**, **Símbolo**, **ZoomE**, **ZoomXY**, **Regen**, **Códigos**, **Croquis**, **LibSimb** y **Hoja**. Cada botón ejecuta la misma orden que su entrada del menú Dibujo o del menú Editar.

### Barra Paleta

La barra [Paleta](../barras-de-herramientas/barra-de-herramientas-paleta.md) tiene los botones **Puntero**, **Info**, **Zoom**, **Centrar**, **Zoom V**, **Mover V**, **Borrar** y **Rotar**. Un botón de la paleta queda marcado mientras su herramienta está activa. El botón **Rotar** está siempre deshabilitado, igual que en Topcal21 para Windows.

Con la herramienta **Puntero**, el botón derecho del ratón abre un menú con **Ver preferencias...**, **Insertar hoja...**, **Propiedades del objeto...** y **Copiar** (esta última entrada permanece deshabilitada con un croquis).

### Zoom y desplazamiento

| Acción | Efecto |
|---|---|
| **Dibujo › Zoom extensión** (botón **ZoomE**) | Ajusta la vista para mostrar todo el croquis. |
| **Dibujo › Regenera vista** (botón **Regen**, tecla **F5**) | Vuelve a dibujar el croquis. |
| **Dibujo › Zoom centrado...** (botón **ZoomXY**) | Pide un punto o unas coordenadas y centra la vista en ese punto sin cambiar la escala. |
| **Dibujo › Aumentar Zoom** (tecla **Av Pág**) y **Reducir Zoom** (tecla **Re Pág**) | Cambian el zoom en el centro de la ventana. |
| **Dibujo › Mover ventana** (botón **Mover V**) | Mueve la vista con el botón izquierdo pulsado. Mantén pulsada la barra espaciadora para usar esta herramienta temporalmente. |
| Herramienta **Zoom** (botón **Zoom**) | El botón izquierdo acerca la vista y el botón derecho la aleja. Mantén pulsada la tecla **Ctrl** para usar esta herramienta temporalmente. |
| Herramienta **Centrar** | Centra la vista en el punto pulsado con el botón izquierdo. |
| Herramienta **Zoom V** | La primera pulsación izquierda fija una esquina de la ventana, la segunda fija la esquina opuesta y el botón derecho cancela la selección de la ventana. |
| Rueda del ratón | Cada paso de la rueda acerca o aleja la vista en el centro de la ventana. |
| Flechas | Las flechas izquierda y derecha desplazan la vista un 75 % del ancho de la ventana; las flechas arriba y abajo, un 75 % de su altura. |

## Editar el croquis

Las órdenes del menú Dibujo y de las barras funcionan como en Topcal21 para Windows; ver [Menú Dibujo](../menus-de-la-aplicacion/menu-dibujo.md). Las herramientas gráficas eligen puntos de los archivos de puntos relacionados con el croquis.

| Orden | Explicación en Topcal21 para Windows |
|---|---|
| Insertar línea (herramienta gráfica y **Insertar por teclado › Línea...**) | [Dibujar entidad](../dibujo/dibuja-entidad.md) |
| Insertar cuadrado (herramienta gráfica y **Insertar por teclado › Cuadrado...**) | [Insertar cuadrado](../dibujo/insertar-cuadrado.md) |
| Insertar rectángulo (herramienta gráfica y **Insertar por teclado › Rectángulo...**) | [Insertar rectángulo](../dibujo/insertar-rectangulo.md) |
| Insertar círculo... | [Insertar círculo](../dibujo/insertar-circulo.md) |
| Insertar símbolo... | [Insertar símbolo](../dibujo/insertar-simbolo.md) |
| Insertar hoja... | [Insertar hoja](../dibujo/insertar-hoja.md) |
| Cortar línea... y Juntar líneas... | [Menú Dibujo](../menus-de-la-aplicacion/menu-dibujo.md) |
| Información de elemento (herramienta **Info**) | [Información del punto](../dibujo/informacion-del-punto.md), [precisión planimétrica](../dibujo/informacion-de-la-precision-planimetrica.md) y [precisión altimétrica](../dibujo/informacion-de-la-precision-altimetrica.md) |
| Borrar entidades (herramienta **Borrar**) | [Menú Dibujo](../menus-de-la-aplicacion/menu-dibujo.md) |
| Releer códigos de croquización | [Menú Dibujo](../menus-de-la-aplicacion/menu-dibujo.md) |

En las herramientas gráficas:

* El botón izquierdo del ratón elige el punto que está bajo el cursor. Una pulsación sin punto bajo el cursor no hace nada.
* En la herramienta **Línea**, **Mayúsculas** + botón izquierdo elige un punto de arco.
* La tecla **Retroceso** borra el último punto elegido.
* El botón derecho termina el dibujo de la entidad actual y abre el cuadro donde se elige la capa.
* En la herramienta **Borrar**, el botón izquierdo selecciona una entidad o, al arrastrar, todas las entidades de una ventana. Una pulsación posterior del botón izquierdo borra la selección.

Si el croquis no tiene ningún archivo de puntos relacionado, las órdenes de inserción muestran un mensaje de error.

La orden **Insertar paralela...** no está disponible en la web.

Las ediciones del croquis son pasos del historial de **Deshacer** y **Rehacer**. Con la cuenta suspendida, la web deshabilita las órdenes que modifican el croquis.

## Relacionar archivos de puntos y croquizar por códigos

**Editar › Relacionar ficheros de puntos...** abre un cuadro con los archivos de puntos del proyecto que no están relacionados con el croquis y los que sí lo están. Los botones **<<** y **>>** pasan los archivos seleccionados de una lista a la otra, y los campos de separadores indican cómo se leen los códigos de los puntos. Al aceptar, la web ofrece añadir a la librería de códigos de croquización los códigos de punto que la librería de códigos de croquización no contiene y croquiza de nuevo los puntos. Esta orden no es un paso del historial: el croquis queda con cambios sin guardar que **Deshacer** no revierte. Ver [Menú Editar](../menus-de-la-aplicacion/menu-editar.md).

**Dibujo › Releer códigos de croquización** vuelve a leer el campo **Código** de los archivos de puntos relacionados y crea de nuevo las líneas automáticas.

## Preferencias del croquis

| Cuadro | Dónde se guarda | Explicación en Topcal21 para Windows |
|---|---|---|
| **Editar › Preferencias de croquis...** | `Preferencias.json` | [Preferencias de croquis](../opciones-de-visualizacion/preferencias-de-croquis.md) |
| **Editar › Lista de códigos de dibujo...** (botón **Códigos**) | `Preferencias.json` | [Listado de códigos de dibujo](../opciones-de-visualizacion/preferencias-de-dibujo/listado-de-codigos-de-dibujo.md) |
| **Editar › Lista de códigos de croquización...** (botón **Croquis**) | `Libreria de Codigos.ini` | [Lista de códigos de croquización](../opciones-de-visualizacion/preferencias-de-croquizacion/lista-de-codigos-de-croquizacion.md) |
| **Editar › Librería de símbolos...** (botón **LibSimb**) | `Simbolos.dat` | [Librería de símbolos](../opciones-de-visualizacion/preferencias-de-simbolizacion/libreria-de-simbolos.md) |

Los archivos están en la carpeta `.topcal21` del [espacio de archivos](preferencias-instrumentos-y-sistemas-de-referencia.md). Cada cuadro guarda los cambios al pulsar **Aceptar**. Si otro proceso modificó el archivo desde que se abrió el cuadro, la web lo indica y no guarda. Con la cuenta suspendida, la web no guarda los cambios de estos cuadros.

Estos botones están deshabilitados en la web:

* **Carga Digi.Tab** y **Carga Xml** del cuadro «Lista de códigos».
* **Carga desde DGN...** del cuadro «Librería de símbolos».

Los botones **Cargar...** de las listas y librerías de códigos leen un archivo del ordenador del usuario. El botón **Salvar...** de la lista de códigos de dibujo descarga al ordenador el archivo `Codigos_dibujo.txt`. El botón **Salvar...** de la librería de códigos de croquización descarga al ordenador el archivo `Codigos.txt`.

## Exportar un croquis

**Archivo › Exportar...** está habilitada cuando el documento activo es un croquis; la web no exporta archivos de puntos ni de visuales. El cuadro «Exportar archivo» pide:

* El **Tipo** de archivo: DIGI (`.bin`), DXF (`.dxf`), DXF 2000 (`.dxf`), ASCII de DIGI (`.asc`) o KML (`.kml`). El tipo DGN aparece deshabilitado.
* El nombre del archivo, que la web escribe en la carpeta del croquis de «Mis archivos». Si ya existe un archivo con ese nombre, la web pide confirmación antes de sustituirlo.
* El **Denominador de la escala**, que la web usa para calcular el tamaño de los textos y de los símbolos en coordenadas del terreno. El valor inicial es el denominador de la escala del croquis, y el valor debe ser un entero mayor que 0.
* Las casillas **Exportar símbolos como puntos** y, con los tipos DXF y DXF 2000, **Exportar entidades en 2 dimensiones**. La web recuerda el estado de las dos casillas.

La exportación se cancela si dura más de 60 segundos o si el archivo resultante supera el tamaño máximo de archivo de la cuenta.

### Exportación a KML

KML es el formato de archivo que usa Google Earth para mostrar datos geográficos. El archivo KML solo contiene los puntos del croquis: la web no escribe las líneas, los textos ni las hojas. Para cada punto no borrado de la nube de puntos propia del croquis y de cada nube de puntos relacionada, el archivo tiene una marca de posición con el número del punto, la longitud y la latitud en grados con 6 decimales, y la cota Z con 3 decimales. Con la casilla **Exportar símbolos como puntos** desmarcada, que es su valor por defecto, el archivo no incluye los puntos que tienen un símbolo en el croquis. La longitud y la latitud están en el sistema geográfico WGS 84 (EPSG:4326) cuando el datum de origen es WGS 84 o la transformación a WGS 84 tiene éxito. Si el datum es desconocido, la web lo supone equivalente a WGS 84; si ninguna operación transforma un datum conocido distinto de WGS 84, la web conserva las coordenadas del datum de origen. EPSG es un catálogo público de sistemas de referencia de coordenadas.

Si la web no puede convertir un punto a coordenadas geográficas con crskit, por ejemplo porque sus coordenadas X o Y no son números finitos, escribe «nan» en la longitud y en la latitud de ese punto. La web calcula la longitud y la latitud de cada punto con el sistema de referencia de la nube a la que pertenece el punto. La nube de puntos propia del croquis y cada nube relacionada pueden tener un sistema distinto.

* **Sistema sin proyección.** La web interpreta X e Y como coordenadas UTM del huso 30 norte con el elipsoide WGS 84, igual que Topcal21 para Windows.
* **Sistema con proyección.** La web convierte cada punto a coordenadas geográficas con la proyección y el elipsoide del sistema. Si el sistema es de tipo Mercator o Estereográfica Polar y no tiene un código EPSG válido, la web no exporta el croquis y muestra un error con este texto: «El sistema de referencia «…» tiene la proyección … sin un código EPSG válido de un sistema de referencia de coordenadas proyectado, y Topcal21 no puede convertir sus coordenadas a geográficas. Elige el sistema en «Sistemas de referencia», con «Desde EPSG...».» Ver [Sistemas de referencia del catálogo EPSG](sistemas-de-referencia-epsg.md).
* **Datum.** El datum es el modelo de la Tierra y el origen de coordenadas que usa un sistema de referencia. Si el datum del sistema es conocido y distinto de WGS 84, la web transforma cada punto a WGS 84 con las operaciones de transformación entre datums de EPSG que ofrece crskit, la biblioteca de sistemas de referencia de coordenadas de Digi21. El datum es conocido si el sistema lo guarda (ver [Sistemas de referencia del catálogo EPSG](sistemas-de-referencia-epsg.md)) o, si no lo guarda, si el elipsoide es Internacional (ED50) o GRS 1980 (ETRS89). Si el datum no es conocido, la web supone que equivale a WGS 84 y no transforma los puntos.

Para cada punto, la web ordena las operaciones de transformación de más a menos exacta y usa la primera que cumple estas tres condiciones: tiene en el servidor los archivos de rejilla que necesita, el rectángulo de latitudes y longitudes de su ámbito de uso contiene el punto y transforma el punto. Si ninguna operación cumple las tres condiciones, la web prueba con las operaciones de traslación geocéntrica, de Helmert y de Molodensky, sin comprobar el ámbito de uso. Si ninguna operación transforma el punto, la web escribe en el KML las coordenadas del datum del sistema sin transformar y no muestra ningún aviso.

Con un sistema sin proyección, con proyección UTM o con Lambert de 1 paralelo, la conversión a coordenadas geográficas depende de las [fórmulas de cálculo geodésico](formulas-de-calculo-geodesico.md): al exportar, la web pide la elección si el trabajo todavía no la tiene.

Topcal21 para Windows exporta el KML con las mismas reglas que la web: con un sistema sin proyección interpreta X e Y como coordenadas UTM del huso 30 norte con el elipsoide WGS 84, y con un sistema con proyección convierte las coordenadas de cada punto a coordenadas geográficas con la proyección y el elipsoide del sistema y, si el datum es conocido y distinto de WGS 84, transforma las coordenadas del punto a WGS 84 con las operaciones de crskit. Al exportar un croquis sin una elección de fórmulas guardada, Topcal21 para Windows pide elegir las fórmulas de cálculo geodésico si alguna nube del croquis con puntos sin borrar usa un sistema sin proyección, UTM o Lambert de 1 paralelo; ver [Fórmulas de cálculo geodésico](../otros-comandos/formulas-de-calculo-geodesico.md). Una versión de Topcal21 para Windows sin crskit interpreta X e Y de todos los puntos como coordenadas UTM del huso 30 norte con el elipsoide WGS 84, con cualquier sistema de referencia, y no transforma el datum.

## Propiedades del croquis

**Ver › Propiedades del objeto...** con un croquis activo abre el cuadro de propiedades del croquis (nombre, escala, exageraciones y archivos de puntos relacionados). Ver [Propiedades del archivo de croquis](../opciones-de-visualizacion/propiedades-de-los-objetos/propiedades-del-archivo-de-croquis.md) y [Proyectos](proyectos.md#propiedades-del-objeto).
