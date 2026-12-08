# Configuración
<!-- id: configuracion -->

![Cuadro de diálogo Configuración](../../../../images/configuracion.png)

Este cuadro de diálogo permite configurar Digi3D.AI.

## Abrir el cuadro de diálogo

Para abrir este cuadro de diálogo selecciona la opción del menú **Herramientas/Configuración...**.

## Uso del cuadro de diálogo

Las configuraciones están agrupadas por categorías.

Para cambiar una opción:

* Localiza la categoría que contiene la opción que quieres cambiar.
* Abre la categoría haciendo doble clic o pulsando la flecha de la izquierda.
* Localiza dentro de la categoría el parámetro que quieres cambiar.
* Cambia el valor.
* Pulsa el botón **Aceptar**.

El cuadro de diálogo tiene además estos elementos:

* **Buscar**: filtra las opciones por texto, sin distinguir mayúsculas de minúsculas. Sí distingue las vocales acentuadas: `area` no encuentra **Área**. Muestra las opciones cuyo nombre contiene el texto y las categorías que las contienen, y despliega esas categorías. Si el texto aparece en el nombre de una categoría, se muestra la categoría plegada, con todas sus opciones. Con el campo vacío se muestran todas las categorías, plegadas.
* **Área de descripción**: la parte inferior del cuadro de diálogo muestra en negrita el nombre del elemento seleccionado y, debajo, su descripción. Las categorías y algunas opciones no tienen descripción y solo muestran el nombre.
* **Aceptar**: guarda los cambios. Si Digi3D.AI no se ejecuta como administrador, el botón muestra el escudo del Control de cuentas de usuario de _Windows_.
* **Cancelar**: cierra el cuadro de diálogo sin guardar los cambios. Las opciones que añaden algunas extensiones, como [EXT puede extender fuera de límites](ext/ext-puede-extender-fuera-de-limites.md), no se guardan, pero Digi3D.AI usa el valor nuevo hasta que se cierra la aplicación.

Al pulsar F1, se abre la página de ayuda de la opción seleccionada. Si la opción no tiene página asignada, se abre la de su categoría o, si tampoco la tiene, esta página.

Al aceptar, si has cambiado alguna opción que no se aplica hasta reiniciar, por ejemplo **Tema**, **Configuración para un único monitor**, **Interfaz para seleccionar código** u **Orden dibujo (multi código)**, Digi3D.AI muestra el mensaje «Los cambios no serán visibles hasta que reinicie la aplicación».

## Opciones de configuración

Las opciones están agrupadas en las siguientes secciones. Haz clic en el título de cada opción para ver una explicación detallada de su significado y de los valores que admite.

### Aceleración de manivelas

Acelera el desplazamiento de las imágenes al mover las manivelas.

* **[Tiempo de muestreo para aceleración](aceleracion-de-manivelas/tiempo-de-muestreo-para-aceleracion.md)** — Tiempo en milisegundos para los cálculos de aceleración.
* **[Pulsos](aceleracion-de-manivelas/pulsos.md)** — Número mínimo de pulsos que desencadenan la aceleración.
* **[Factor de multiplicación](aceleracion-de-manivelas/factor-de-multiplicacion.md)** — Valor por el que se multiplica la velocidad al acelerar.
* **[Tiempo de parada](aceleracion-de-manivelas/tiempo-de-parada.md)** — Tiempo sin movimiento tras el que finaliza la aceleración.

### Archivos de referencia

Configura qué guarda Digi3D.AI en el archivo de archivos de referencia de cada archivo de dibujo.

* **[Almacenar los archivos de referencia en un archivo .reference_files.json](archivos-de-referencia/almacenar-los-archivos-de-referencia-en-un-archivo-json.md)** — Guarda los archivos de referencia del archivo de dibujo, con sus parámetros de importación y sus transformaciones, y los carga al abrir el archivo de dibujo.
* **[Almacenar el proyecto fotogramétrico o el modelo fotogramétrico como archivo de referencia](archivos-de-referencia/almacenar-el-proyecto-o-el-modelo-fotogrametrico.md)** — Guarda la ruta del proyecto fotogramétrico o del archivo de modelo fotogramétrico, y carga ese proyecto o abre ese modelo al abrir el archivo de dibujo.

### Arcos y circunferencias

Configura cómo se generan los arcos y las circunferencias.

* **[Mínimo de puntos](arcos-y-circunferencias/minimo-de-puntos.md)** — Número mínimo de vértices de un arco.
* **[Máximo de puntos](arcos-y-circunferencias/maximo-de-puntos.md)** — Número máximo de vértices de un arco.

### Asistente de IA

Configura el panel de chat con IA: la URL, la clave de API y el tiempo de espera de cada proveedor, y el comportamiento del panel.

* **[URL](asistente-de-ia/url-del-proveedor-de-ia.md)** — Dirección base de la API de un proveedor.
* **[Clave de API](asistente-de-ia/clave-de-api-del-proveedor-de-ia.md)** — Clave que da el proveedor para usar su API.
* **[Tiempo de espera de recepción (segundos)](asistente-de-ia/tiempo-de-espera-del-proveedor-de-ia.md)** — Segundos que se espera la respuesta del proveedor antes de cancelar la petición.
* **[Mostrar el código de run_python](asistente-de-ia/mostrar-codigo-run-python.md)** — Muestra en el chat el código Python que ejecuta el asistente.
* **[Mostrar el contador de tokens](asistente-de-ia/mostrar-contador-de-tokens.md)** — Muestra en la cabecera del panel los tokens de la conversación.
* **[Confirmar las operaciones peligrosas](asistente-de-ia/confirmar-operaciones-peligrosas.md)** — Pide confirmación antes de borrar geometrías, escribir o borrar archivos o acceder a la red.
* **[Crear el panel de chat al iniciar](asistente-de-ia/crear-panel-de-chat-al-iniciar.md)** — Crea el panel de chat al arrancar Digi3D.AI.

### Barras de herramientas

Configura el aspecto de las barras de herramientas.

* **[Ancho de la ventana de coordenadas](barras-de-herramientas/ancho-de-la-ventana-de-coordenadas.md)** — Ancho de la ventana que muestra las coordenadas en las barras Coordenadas y Tentativo.

### Base de datos

Configura el comportamiento de Digi3D.AI con la base de datos.

* **[Nombre a mostrar](base-de-datos/nombre-a-mostrar.md)** — Texto que se usa como nombre de los campos de la base de datos.
* **[Forzar registro de la geometría original](base-de-datos/forzar-registro-de-la-geometria-original.md)** — Si se activa esta opción, las geometrías derivadas se vinculan al registro de la geometría original.
* **[Mostrar campos no visibles en el panel Propiedades de la entidad seleccionada](base-de-datos/mostrar-campos-no-visibles.md)** — Muestra los campos marcados como no visibles.

### Buscar centroide

Configura la orden BUSCAR\_CENTROIDE.

* **[Tipo de zoom](buscar-centroide/tipo-de-zoom.md)** — Centra la ventana en el centroide localizado o hace zoom sobre él.

### Comportamiento de la ventana de dibujo

Contiene la opción **Número de recientes**.

* **[Número de recientes](comportamiento-de-diging/numero-de-recientes.md)** — Número de archivos de la lista de recientes.

### Comunicación con el usuario

Configura los parámetros relacionados con la comunicación y la interfaz de usuario.

* **[Tema](comunicacion-con-el-usuario/tema.md)** — Tema visual del programa.
* **[Idioma](comunicacion-con-el-usuario/idioma.md)** — Idioma de la interfaz y de los nombres de las órdenes.
* **[Configuración para un único monitor](comunicacion-con-el-usuario/configuracion-para-un-unico-monitor.md)** — Abre las ventanas fotogramétricas dentro del marco principal o como aplicación independiente.
* **[Sonidos](comunicacion-con-el-usuario/sonidos.md)** — Dispositivo con el que se emiten los sonidos.
* **[Dato](comunicacion-con-el-usuario/dato.md)** — Sonido al pulsar el botón/pedal de Dato.
* **[Fin orden](comunicacion-con-el-usuario/fin-orden.md)** — Sonido al finalizar una orden.
* **[Error](comunicacion-con-el-usuario/error.md)** — Sonido al producirse un error.
* **[Entrar](comunicacion-con-el-usuario/entrar.md)** — Sonido al entrar en el polígono de LIMITE_1.
* **[Salir](comunicacion-con-el-usuario/salir.md)** — Sonido al salir del polígono de LIMITE_1.
* **[Texto a voz en barra de estado](comunicacion-con-el-usuario/texto-a-voz-en-barra-de-estado.md)** — Narra por voz los mensajes de la barra de estado.
* **[Texto a voz en globos](comunicacion-con-el-usuario/texto-a-voz-en-globos.md)** — Narra por voz el contenido de los globos.
* **[Las órdenes pueden abrir la ventana de resultados](comunicacion-con-el-usuario/las-ordenes-pueden-abrir-la-ventana-de-resultados.md)** — Las órdenes, guiones y complementos abren la ventana de resultados al escribir en ella.
* **[Confidencia reconocimiento voz](comunicacion-con-el-usuario/confidencia-reconocimiento-voz.md)** — Factor de confidencia del reconocimiento de voz.
* **[Color de la ventana de tentativo](comunicacion-con-el-usuario/color-de-la-ventana-de-tentativo.md)** — Color de las coordenadas en la barra Tentativo.
* **[Mostrar ayudas por código](comunicacion-con-el-usuario/mostrar-ayudas-por-codigo.md)** — Muestra la ayuda HTML del código activo.
* **[Directorio de ayudas de códigos](comunicacion-con-el-usuario/directorio-de-ayudas-de-codigos.md)** — Directorio de los archivos HTML de ayuda de los códigos.
* **[Utilizar archivos de proyecto](comunicacion-con-el-usuario/utilizar-archivos-de-proyecto.md)** — Simplifica la pestaña de archivo de dibujo del nuevo proyecto.
* **[Mostrar todas las etiquetas](comunicacion-con-el-usuario/mostrar-todas-las-etiquetas.md)** — Muestra todas las etiquetas de la tabla de códigos.
* **[Preguntar qué archivos de referencia cargar](comunicacion-con-el-usuario/preguntar-que-archivos-de-referencia-cargar.md)** — Al abrir un archivo de dibujo con archivos de referencia, pregunta cuáles se cargan.

### Comunicación con Internet

Esta sección permite elegir cómo se conecta Digi3D.AI a Internet y configurar la comprobación de nuevas versiones, incluidas las versiones BETA.

* **[Tipo de conexión](comunicacion-con-internet/tipo-de-conexion.md)** — Indica si la conexión a Internet es directa o usa la configuración de proxy de Windows.
* **[Comprobar versión nueva](comunicacion-con-internet/comprobar-version-nueva.md)** — Comprueba si existe una versión nueva cada vez que se inicia la aplicación.
* **[Permitir instalar versiones BETA](comunicacion-con-internet/permitir-instalar-versiones-beta.md)** — Incluye las versiones BETA al comprobar si hay una versión nueva.

Las opciones **Comprobar versión nueva** y **Permitir instalar versiones BETA** no aparecen en las versiones BETA de Digi3D.AI.

### Conector con PostGis

Configuración del conector con bases de datos PostGIS.

* **[Añadir códigos desconocidos](conector-con-postgis/anadir-codigos-desconocidos.md)** — Añade a la tabla de códigos activa los códigos no localizados.
* **[Preguntar por capas a cargar](conector-con-postgis/preguntar-por-capas-a-cargar.md)** — Pregunta por las capas a cargar al abrir un archivo.
* **[Regiones de interés de tamaño constante](conector-con-postgis/regiones-de-interes-de-tamano-constante.md)** — Permite configurar el tamaño de las regiones de interés solicitadas a PostGIS.
* **[Tipo de recorte de geometrías](conector-con-postgis/tipo-de-recorte-de-geometrias.md)** — Recorta las geometrías a la región de interés en el servidor, en local o no las recorta.
* **[Solo lectura silencioso](conector-con-postgis/solo-lectura-silencioso.md)** — No guarda cambios en PostGIS y no muestra ningún error.

### Control de producción

Configura el control de producción del equipo.

* **[Controlar producción](control-de-produccion/controlar-produccion.md)** — Indica si se controla la producción en este equipo.
* **[Tiempo de visualización](control-de-produccion/tiempo-de-visualizacion.md)** — Tiempo en minutos que se muestra la barra de producción.

### Control topológico

Configura la orden CONTROL\_TOPOLOGICO\_CASES.

* **[Criterio de comparación de centroides](control-topologico/criterio-de-comparacion-de-centroides.md)** — Compara los centroides de los polígonos vecinos por su texto o por su código y atributos.

### Copia de seguridad

Configura las copias de seguridad del archivo de dibujo.

* **[Destino de copias de seguridad](copia-de-seguridad/destino-de-copias-de-seguridad.md)** — Ruta y nombre del archivo de copia de seguridad (admite macros).
* **[Generar copia de seguridad cada (minutos)](copia-de-seguridad/generar-copia-de-seguridad-cada-minutos.md)** — Cada cuántos minutos se genera una copia de seguridad (0 la deshabilita).
* **[Generar copia de seguridad al salir](copia-de-seguridad/generar-copia-de-seguridad-al-salir.md)** — Genera una copia de seguridad al cerrar la ventana de dibujo.
* **[Generar copia de seguridad al comprimir](copia-de-seguridad/generar-copia-de-seguridad-al-comprimir.md)** — Genera una copia de seguridad antes de comprimir.
* **[Destino de copias de seguridad al comprimir](copia-de-seguridad/destino-de-copias-de-seguridad-al-comprimir.md)** — Ruta y nombre de la copia generada al comprimir.

### Creación de archivos de nivel de detalle de PointCloud

Configura la creación de los archivos de nivel de detalle (LOD) de las nubes de puntos.

* **[Porcentaje de RAM a consumir](creacion-de-archivos-de-nivel-de-detalle-de-pointcloud/porcentaje-de-ram-a-consumir.md)** — Porcentaje máximo de RAM que puede consumir el algoritmo.
* **[Decimar](creacion-de-archivos-de-nivel-de-detalle-de-pointcloud/decimar.md)** — Carga solo un punto de cada X.
* **[Puntos por tesela](creacion-de-archivos-de-nivel-de-detalle-de-pointcloud/puntos-por-tesela.md)** — Número de puntos que se desea tener en cada tesela.
* **[Directorio de Nivel de Detalle](creacion-de-archivos-de-nivel-de-detalle-de-pointcloud/directorio-de-nivel-de-detalle.md)** — Ruta donde se almacenan los archivos de nivel de detalle.

### CREAR\_POLIGONO

Configura qué hace la orden CREAR\_POLIGONO con las líneas que forman el polígono.

* **[Acción a realizar con el contorno exterior](crear-poligono/accion-a-realizar-con-el-contorno-exterior.md)** — Conserva, elimina o pregunta por la línea del contorno exterior.
* **[Acción a realizar con los huecos](crear-poligono/accion-a-realizar-con-los-huecos.md)** — Conserva, elimina o pregunta por las líneas de los huecos.

### CREAR\_TOPOLOGIA\_CODIGOS\_VISIBLES

Configura el nombre de la topología y los errores que detecta la orden CREAR\_TOPOLOGIAS\_CODIGOS\_VISIBLES.

* **[Nombre de la topología por defecto](crear-topologia-codigos-visibles/nombre-de-la-topologia-por-defecto.md)** — Nombre de la topología si no se pasa como parámetro \(admite macros\).
* **[Detectar polígonos sin área](crear-topologia-codigos-visibles/detectar-poligonos-sin-area.md)** — Añade una tarea por cada polígono sin área.
* **[Detectar centroides duplicados](crear-topologia-codigos-visibles/detectar-centroides-duplicados.md)** — Añade una tarea por cada centroide duplicado.
* **[Detectar líneas de un solo punto](crear-topologia-codigos-visibles/detectar-lineas-de-un-solo-punto.md)** — Añade una tarea por cada línea con un único punto.
* **[Detectar líneas con puntos dobles](crear-topologia-codigos-visibles/detectar-lineas-con-puntos-dobles.md)** — Añade una tarea por cada línea con puntos dobles.

### Depuración

Genera archivos de depuración que permiten detectar problemas.

* **[Crear archivo de LOG](depuracion/crear-archivo-de-log.md)** — Si se activa, el programa almacenará en un archivo de LOG información para ayudar a detectar errores.
* **[Ruta al archivo de LOG](depuracion/ruta-al-archivo-de-log.md)** — Ruta al archivo de LOG a crear.

### Dispositivos de entrada

Configura el comportamiento de los dispositivos de entrada (pedales, manivelas y codificadores).

* **[Prioridad del hilo](dispositivos-de-entrada/prioridad-del-hilo.md)** — Prioridad del hilo que se comunica con los codificadores.
* **[Tras leer coordenada](dispositivos-de-entrada/tras-leer-coordenada.md)** — Si el hilo cede el control tras leer una coordenada o sigue analizando.
* **[Tiempo de espera para pedales](dispositivos-de-entrada/tiempo-de-espera-para-pedales.md)** — Milisegundos que se ignoran los pedales tras un evento (evita ruido).
* **[Tiempo de espera para modo contínuo](dispositivos-de-entrada/tiempo-de-espera-para-modo-continuo.md)** — Tiempo con el botón de Dato pulsado para bloquearlo.
* **[Analizar doble clic](dispositivos-de-entrada/analizar-doble-clic.md)** — Detecta las pulsaciones dobles del botón/pedal de Dato.
* **[Milisegundos doble clic](dispositivos-de-entrada/milisegundos-doble-clic.md)** — Tiempo por debajo del cual dos pulsaciones se consideran doble clic.
* **[Capturar el dispositivo de entrada al moverlo](dispositivos-de-entrada/capturar-el-dispositivo-de-entrada-al-moverlo.md)** — Mover el dispositivo lo selecciona en la ventana de dibujo.

### Editor de la base de datos

Configura el comportamiento del editor de la base de datos.

* **[Permitir editar la base de datos](editor-de-la-base-de-datos/permitir-editar-la-base-de-datos.md)** — Permite al usuario editar la base de datos.
* **[Tablas/Registros a mostrar](editor-de-la-base-de-datos/tablas-registros-a-mostrar.md)** — Qué tablas y registros muestra el panel.
* **[Acción al hacer doble clic](editor-de-la-base-de-datos/accion-al-hacer-doble-clic.md)** — Comportamiento de la ventana al hacer doble clic sobre una entidad.

### Envío de coordenadas por puerto serie

Configura el envío de las coordenadas de la ventana fotogramétrica por el puerto serie.

* **[Activar](envio-de-coordenadas-por-puerto-serie/activar.md)** — La ventana fotogramétrica envía coordenadas por el puerto serie.
* **[Puerto serie](envio-de-coordenadas-por-puerto-serie/puerto-serie.md)** — Puerto serie por el que se envía la información.
* **[Velocidad en baudios](envio-de-coordenadas-por-puerto-serie/velocidad-en-baudios.md)** — Velocidad a la que se envía la información.
* **[Formato de comunicación exterior](envio-de-coordenadas-por-puerto-serie/formato-de-comunicacion-exterior.md)** — Formato en el que se envían las coordenadas.
* **[Finalización del mensaje](envio-de-coordenadas-por-puerto-serie/finalizacion-del-mensaje.md)** — Bytes con los que finaliza cada mensaje.
* **[Milisegundos de espera para modo continuo](envio-de-coordenadas-por-puerto-serie/milisegundos-de-espera-para-modo-continuo.md)** — Espera antes de empezar a enviar coordenadas con el pedal pulsado.

### EXT

Configura la orden EXT.

* **[EXT puede extender fuera de límites](ext/ext-puede-extender-fuera-de-limites.md)** — Considera infinitos el primer y el último segmento de la línea seleccionada.

### GeoPackage

Configuración del importador/exportador de archivos GeoPackage.

* **[Preguntar por capas al cargar](geopackage/preguntar-por-capas-al-cargar.md)** — Pregunta por las capas a cargar si el archivo tiene varias.
* **[Añadir códigos desconocidos](geopackage/anadir-codigos-desconocidos.md)** — Añade a la tabla de códigos activa los códigos no localizados.

### Importador Exportador de FileGdb

Configuración del importador/exportador de FileGDB.

* **[Añadir códigos desconocidos](importador-exportador-de-filegdb/anadir-codigos-desconocidos.md)** — Añade a la tabla de códigos activa los códigos no localizados.

### Importador/Exportador de archivos Bentley MicroStation v8 (*.dgn)

Configuración del importador/exportador de archivos Bentley MicroStation v8 (DGN).

* **[Archivos de recursos](importador-exportador-de-archivos-bentley-microstation-v8/archivos-de-recursos.md)** — Ruta a los archivos de recursos (.rsc) de MicroStation.
* **[Archivo de células](importador-exportador-de-archivos-bentley-microstation-v8/archivo-de-celulas.md)** — Archivo de células (.cel) relacionado con el DGN.
* **[Añadir códigos desconocidos](importador-exportador-de-archivos-bentley-microstation-v8/anadir-codigos-desconocidos.md)** — Añade a la tabla de códigos activa los códigos no localizados.
* **[Mostrar modal al guardar](importador-exportador-de-archivos-bentley-microstation-v8/mostrar-modal-al-guardar.md)** — Muestra un cuadro de diálogo modal mientras se guarda.

### Importador/Exportador de archivos binarios de doble precisión (*.bind)

Configuración del importador/exportador de archivos binarios de doble precisión (BIND).

* **[Añadir códigos desconocidos](importador-exportador-de-archivos-binarios-de-doble-precision/anadir-codigos-desconocidos.md)** — Añade a la tabla de códigos activa los códigos no localizados.
* **[Carga de registros](importador-exportador-de-archivos-binarios-de-doble-precision/carga-de-registros.md)** — Momento en que se cargan los atributos de cada código.

### Importador/Exportador de archivos binarios de precisión simple (*.bin)

Configuración del importador/exportador de archivos binarios de precisión simple (BIN).

* **[Copia de seguridad con API CopyFile](importador-exportador-de-archivos-binarios-de-precision-simple/copia-de-seguridad-con-api-copyfile.md)** — Método con el que se hace la copia de seguridad.
* **[Añadir códigos desconocidos](importador-exportador-de-archivos-binarios-de-precision-simple/anadir-codigos-desconocidos.md)** — Añade a la tabla de códigos activa los códigos no localizados.
* **[Permitir atributos con Tabla=1](importador-exportador-de-archivos-binarios-de-precision-simple/permitir-atributos-con-tabla-1.md)** — Trata la tabla 1 como tabla de base de datos.

### Importador/Exportador de archivos Datawarehouse de Geomedia

Configuración del importador/exportador de archivos Datawarehouse de Geomedia.

* **[Añadir códigos desconocidos](importador-exportador-de-archivos-datawarehouse-de-geomedia/anadir-codigos-desconocidos.md)** — Añade a la tabla de códigos activa los códigos no localizados.
* **[Preguntar por capas a cargar](importador-exportador-de-archivos-datawarehouse-de-geomedia/preguntar-por-capas-a-cargar.md)** — Pregunta por las capas a cargar al abrir un archivo.

### Importador/Exportador de archivos de Google Earth (*.kml)

Configuración del importador/exportador de archivos de Google Earth (KML).

* **[Añadir códigos desconocidos](importador-exportador-de-archivos-de-google-earth/anadir-codigos-desconocidos.md)** — Añade a la tabla de códigos activa los códigos no localizados.

### Importador/Exportador de archivos DWG

Configuración del importador/exportador de archivos DWG.

* **[Añadir códigos desconocidos](importador-exportador-de-archivos-dwg/anadir-codigos-desconocidos.md)** — Añade a la tabla de códigos activa los códigos no localizados.

### Importador/Exportador de archivos Shapefile

Configuración del importador/exportador de archivos Shapefile.

* **[Añadir códigos desconocidos](importador-exportador-de-archivos-shapefile/anadir-codigos-desconocidos.md)** — Añade a la tabla de códigos activa los códigos no localizados.
* **[Preguntar por capas a cargar](importador-exportador-de-archivos-shapefile/preguntar-por-capas-a-cargar.md)** — Pregunta por las capas a cargar al abrir un archivo.
* **[Modo de eliminación de geometrías](importador-exportador-de-archivos-shapefile/modo-de-eliminacion-de-geometrias.md)** — Cómo se marca una geometría como eliminada en el Shapefile.
* **[Campo en el que almacenar marca de eliminado](importador-exportador-de-archivos-shapefile/campo-en-el-que-almacenar-marca-de-eliminado.md)** — Campo del DBF que marca una geometría como eliminada.
* **[Valor a asignar cuando se elimina la geometría](importador-exportador-de-archivos-shapefile/valor-a-asignar-cuando-se-elimina-la-geometria.md)** — Valor que se almacena en el campo al eliminar una geometría.
* **[Valor que indica que la geometría NO está eliminada](importador-exportador-de-archivos-shapefile/valor-que-indica-que-la-geometria-no-esta-eliminada.md)** — Valor del campo que identifica una geometría no eliminada.
* **[Permitir comprimir](importador-exportador-de-archivos-shapefile/permitir-comprimir.md)** — Permite comprimir un archivo abierto con este importador/exportador.

### Importador/Exportador de formato VEC de Latino

Configuración del importador/exportador del formato VEC de Latino.

* **[Añadir códigos desconocidos](importador-exportador-de-formato-vec-de-latino/anadir-codigos-desconocidos.md)** — Añade a la tabla de códigos activa los códigos no localizados.

### Importador de Centros de Proyección y Giros (.eo, .imu)

Configura el importador de orientaciones a partir de archivos de centros de proyección y giros (.eo, .imu).

* **[Unidades de los giros](importador-de-centros-de-proyeccion-y-giros/unidades-de-los-giros.md)** — Unidades en las que están almacenados los giros.
* **[Orden de los giros](importador-de-centros-de-proyeccion-y-giros/orden-de-los-giros.md)** — Orden de los giros para la matriz de Euler.

### Importador de orientaciones de Access

Configura el importador de orientaciones a partir de una base de datos Microsoft Access.

* **[Tabla](importador-de-orientaciones-de-access/tabla.md)** — Tabla donde se localizan las orientaciones.
* **[Imagen](importador-de-orientaciones-de-access/imagen.md)** — Campo con el nombre de la imagen.
* **[X](importador-de-orientaciones-de-access/x.md)** — Campo con la coordenada X del centro de proyección.
* **[Y](importador-de-orientaciones-de-access/y.md)** — Campo con la coordenada Y del centro de proyección.
* **[Z](importador-de-orientaciones-de-access/z.md)** — Campo con la coordenada Z del centro de proyección.
* **[Omega](importador-de-orientaciones-de-access/omega.md)** — Campo con el ángulo Omega.
* **[Phi](importador-de-orientaciones-de-access/phi.md)** — Campo con el ángulo Phi.
* **[Kappa](importador-de-orientaciones-de-access/kappa.md)** — Campo con el ángulo Kappa.
* **[Nombre de la imagen con extensión](importador-de-orientaciones-de-access/nombre-de-la-imagen-con-extension.md)** — Si el nombre de la imagen incluye la extensión.
* **[Unidades de los giros](importador-de-orientaciones-de-access/unidades-de-los-giros.md)** — Unidades en las que están almacenados los giros.
* **[Orden de los giros](importador-de-orientaciones-de-access/orden-de-los-giros.md)** — Orden de los giros para la matriz de Euler.

### Inpho

Configura el importador de cámaras, modelos y proyectos de Trimble Inpho. Los cabezales de un proyecto multicámara se reconocen por el `$CAMERA_ID` de cada foto, sin configuración.

* **[Solicitar salto de fotos](inpho/solicitar-salto-de-fotos.md)** — Solicita el número de fotos a saltar al cargar.
* **[Omitir modelos para los cuales no hay foto](inpho/omitir-modelos-para-los-cuales-no-hay-foto.md)** — Omite los modelos sin foto localizada.

### INSERTAR\_HUECO

Configura la orden INSERTAR\_HUECO.

* **[Acción a realizar con la geometría que se inserta en INSERTAR\_HUECO](insertar-hueco/accion-a-realizar-con-la-geometria-que-se-inserta.md)** — Conserva, elimina o pregunta por la geometría que se inserta como hueco.
* **[Permitir añadir más de un hueco](insertar-hueco/permitir-anadir-mas-de-un-hueco.md)** — Permite añadir varios huecos hasta pulsar la barra espaciadora.

### Instantáneas

Configura cómo se guardan las instantáneas que generan algunas órdenes.

* **[Directorio relativo](instantaneas/directorio-relativo.md)** — Subdirectorio donde se almacenan las instantáneas.
* **[Tamaño](instantaneas/tamano.md)** — Tamaño en píxeles de las instantáneas.

### Interpolación de subpixel

Configura si se usa interpolación de subpixel en los cálculos, cuando el sensor lo admite.

* **[Al desplazarse por el modelo](interpolacion-de-subpixel/al-desplazarse-por-el-modelo.md)** — Interpolación de subpixel al desplazarse por el modelo.
* **[Al proyectar las entidades en cada cámara](interpolacion-de-subpixel/al-proyectar-las-entidades-en-cada-camara.md)** — Interpolación de subpixel al proyectar las entidades.

### Medida de aerotriangulación

Configura la medida de aerotriangulación del sensor Cónico.

* **[Esquemas](medida-de-aerotriangulacion/esquemas.md)** — Ruta al archivo de esquemas de medida de aerotriangulación.

### Orden EDITAR, EDITAR\_XY, EDITAR\_XYZ

Configura las órdenes EDITAR, EDITAR\_XY y EDITAR\_XYZ.

* **[Desplazar automático](orden-editar/desplazar-automatico.md)** — Desplaza el cursor al vértice siguiente o al anterior al pulsar Dato.

### Orden línea

Configura la orden LINEA.

* **[Finalizar con doble clic](orden-linea/finalizar-con-doble-clic.md)** — Finaliza la línea que se está registrando al hacer doble clic.

### Orden ZOOMV

Configura la orden ZOOMV.

* **[Modo de trabajo](orden-zoomv/modo-de-trabajo.md)** — Marca las esquinas de la ventana con dos pulsaciones de Dato o arrastrando y soltando.

### Órdenes comunes de Digi3D

Configura el comportamiento de las órdenes comunes de la ventana fotogramétrica.

* **[Zoom extendido](ordenes-comunes-de-digi3d/zoom-extendido.md)** — Acción que realiza la orden Zoom extendido.

### Orientación absoluta

Configura el comportamiento de la orientación absoluta del sensor Cónico.

* **[Auto remedir](orientacion-absoluta/auto-remedir.md)** — Entra en modo remedir al seleccionar un punto.
* **[Auto remedir peor](orientacion-absoluta/auto-remedir-peor.md)** — Localiza el punto de mayor residuo al pulsar Peor.
* **[Remedir múltiple](orientacion-absoluta/remedir-multiple.md)** — Solicita remedir el mismo punto repetidamente.
* **[Almacenar instantánea](orientacion-absoluta/almacenar-instantanea.md)** — Guarda una instantánea al medir un punto.
* **[Tiempo real](orientacion-absoluta/tiempo-real.md)** — Muestra los resultados del cálculo antes de digitalizar.
* **[Correlar misma pasada](orientacion-absoluta/correlar-misma-pasada.md)** — Correla un punto ya medido en la misma pasada.
* **[Correlar otra pasada](orientacion-absoluta/correlar-otra-pasada.md)** — Correla un punto ya medido en otra pasada.
* **[Almacenar .orientation.xml](orientacion-absoluta/almacenar-orientation-xml.md)** — Genera un .orientation.xml al aceptar.

### Orientación interna

Configura el comportamiento de la orientación interna del sensor Cónico.

* **[Auto remedir](orientacion-interna/auto-remedir.md)** — Entra en modo remedir al seleccionar un punto.
* **[Al remedir, ir a](orientacion-interna/al-remedir-ir-a.md)** — A qué coordenadas se desplaza la vista al remedir.
* **[Al correlar ir al peor punto](orientacion-interna/al-correlar-ir-al-peor-punto.md)** — Desplaza la vista al punto de peores residuos tras correlar.

### Orientación relativa

Configura el comportamiento de la orientación relativa del sensor Cónico.

* **[Calcular en la nube](orientacion-relativa/calcular-en-la-nube.md)** — Calcula la orientación relativa en la nube de digi21.net.
* **[Esquemas](orientacion-relativa/esquemas.md)** — Ruta al archivo de esquemas de orientación relativa.
* **[Calcular recubrimiento por correlación](orientacion-relativa/calcular-recubrimiento-por-correlacion.md)** — Calcula el recubrimiento por correlación.
* **[Factor de correlación](orientacion-relativa/factor-de-correlacion.md)** — Umbral de correlación por debajo del cual avisa de error.
* **[Puntos para calcular](orientacion-relativa/puntos-para-calcular.md)** — Número de puntos para calcular la orientación relativa.
* **[Estimadores robustos](orientacion-relativa/estimadores-robustos.md)** — Usa el método de estimadores robustos.
* **[Auto remedir](orientacion-relativa/auto-remedir.md)** — Entra en modo remedir al seleccionar un punto.
* **[Tamaño de la marca](orientacion-relativa/tamano-de-la-marca.md)** — Tamaño de la marca de cada punto medido.
* **[Color de la marca](orientacion-relativa/color-de-la-marca.md)** — Color de la marca de cada punto medido.

### Ortofoto estereoscópica

Configura el sensor Ortofoto estereoscópica. Solo aparece si está instalada la extensión de este sensor.

* **[Tipo de zoom](ortofoto-estereoscopica/tipo-de-zoom.md)** — Cambia el zoom modificando la focal o la posición de la cámara.
* **[Proyectar la Z de los vectores](ortofoto-estereoscopica/proyectar-la-z-de-los-vectores.md)** — Proyecta siempre la Z de los vectores en la ventana fotogramétrica.
* **[Filtrar MDT](ortofoto-estereoscopica/filtrar-mdt.md)** — Sustituye por la Z media de la tesela la Z de los puntos que se alejan de ella.
* **[Distancia de filtrado](ortofoto-estereoscopica/distancia-de-filtrado.md)** — Diferencia de Z a partir de la cual se filtra un punto.
* **[Factor de zoom](ortofoto-estereoscopica/factor-de-zoom.md)** — Factor que aplican las órdenes de zoom acercar y alejar.

### Panel de tareas

Configura el comportamiento del panel de tareas.

* **[Vaciar automáticamente](panel-de-tareas/vaciar-automaticamente.md)** — Limpia el panel al añadir la primera tarea de una orden nueva.
* **[Agrupar tareas por coordenadas](panel-de-tareas/agrupar-tareas-por-coordenadas.md)** — Agrupa las tareas que comparten coordenada.

### Parámetros del ajuste RPCBA

Configura las precisiones del ajuste RPCBA del sensor Satélite RPC. Solo aparece si está instalada la extensión de este sensor.

* **[Precisión de las coordenadas imagen](parametros-del-ajuste-rpcba/precision-de-las-coordenadas-imagen.md)** — Precisión, en píxeles, de las coordenadas imagen medidas.
* **[Precisión de los parámetros de ajuste](parametros-del-ajuste-rpcba/precision-de-los-parametros-de-ajuste.md)** — Precisión a priori de los parámetros del ajuste.
* **[Precisión planimétrica del apoyo](parametros-del-ajuste-rpcba/precision-planimetrica-del-apoyo.md)** — Precisión planimétrica de los puntos de apoyo.
* **[Precisión altimétrica del apoyo](parametros-del-ajuste-rpcba/precision-altimetrica-del-apoyo.md)** — Precisión altimétrica, en metros, de los puntos de apoyo.
* **[Número de puntos para calcular](parametros-del-ajuste-rpcba/numero-de-puntos-para-calcular.md)** — Número mínimo de puntos medidos para calcular el ajuste.

### PhotoScan

Configura el importador de orientaciones de Agisoft PhotoScan/Metashape.

* **[Coordenadas Z en proyecto son ortométricas haciéndose pasar por elipsoidales](photoscan/coordenadas-z-en-proyecto-son-ortometricas-haciendose-pasar-por-elipsoidales.md)** — Cómo se introdujeron las coordenadas Z en PhotoScan.

### Proyecto fotogramétrico

Configura el comportamiento del panel de proyecto fotogramétrico.

* **[Mostrar solo modelos cargados](proyecto-fotogrametrico/mostrar-solo-modelos-cargados.md)** — Muestra solo los modelos que se han podido cargar.

### Puntos medidos

Configura cómo se almacenan y se representan los puntos medidos.

* **[Directorio relativo](puntos-medidos/directorio-relativo.md)** — Subdirectorio donde se almacenan los puntos medidos.
* **[Tamaño del círculo](puntos-medidos/tamano-del-circulo.md)** — Tamaño en píxeles del círculo que marca un punto medido.
* **[Rellenar círculo](puntos-medidos/rellenar-circulo.md)** — Rellena el círculo de los puntos medidos.
* **[Puntos de apoyo](puntos-medidos/puntos-de-apoyo.md)** — Color de las marcas de los puntos de apoyo.
* **[Puntos de aerotriangulación](puntos-medidos/puntos-de-aerotriangulacion.md)** — Color de las marcas de los puntos de aerotriangulación.
* **[Fuente](puntos-medidos/fuente.md)** — Fuente con la que se rotulan los puntos medidos.

### Python

Configura el entorno de Python que utiliza Digi3D.AI.

* **[Directorio Home de Python](python/directorio-home-de-python.md)** — Directorio donde se localizan las bibliotecas de Python.

### Renomcod

Configura la orden RENOMCOD.

* **[Atributos de BBDD del código destino](renomcod/atributos-de-bbdd-del-codigo-destino.md)** — Cómo se rellenan los atributos de base de datos del código destino.

### Resultados de la búsqueda

Configura el panel Resultados de la búsqueda y los campos que muestra.

* **[Acción al hacer doble clic](resultados-de-la-busqueda/accion-al-hacer-doble-clic.md)** — Comportamiento de la ventana al hacer doble clic sobre una entidad.
* **[Segundos a mostrar la entidad seleccionada](resultados-de-la-busqueda/segundos-a-mostrar-la-entidad-seleccionada.md)** — Segundos que se resalta la entidad al hacer doble clic.
* **[Mostrar el campo Primer código](resultados-de-la-busqueda/mostrar-el-campo-primer-codigo.md)** — Muestra u oculta el campo Primer código.
* **[Mostrar el campo Texto](resultados-de-la-busqueda/mostrar-el-campo-texto.md)** — Muestra u oculta el campo Texto.
* **[Mostrar el campo Número de puntos](resultados-de-la-busqueda/mostrar-el-campo-numero-de-puntos.md)** — Muestra u oculta el campo Número de puntos.
* **[Mostrar el campo Número de códigos](resultados-de-la-busqueda/mostrar-el-campo-numero-de-codigos.md)** — Muestra u oculta el campo Número de códigos.
* **[Mostrar el campo Número de huecos](resultados-de-la-busqueda/mostrar-el-campo-numero-de-huecos.md)** — Muestra u oculta el campo Número de huecos.
* **[Mostrar el campo Número de entidades](resultados-de-la-busqueda/mostrar-el-campo-numero-de-entidades.md)** — Muestra u oculta el campo Número de entidades.
* **[Mostrar el campo Cerrado](resultados-de-la-busqueda/mostrar-el-campo-cerrado.md)** — Muestra u oculta el campo Cerrado.
* **[Cerrado 2D](resultados-de-la-busqueda/cerrado-2d.md)** — Muestra u oculta el campo Cerrado 2D.
* **[Mostrar el campo Perímetro](resultados-de-la-busqueda/mostrar-el-campo-perimetro.md)** — Muestra u oculta el campo Perímetro.
* **[Mostrar el campo Área](resultados-de-la-busqueda/mostrar-el-campo-area.md)** — Muestra u oculta el campo Área.
* **[Mostrar el campo Ancho](resultados-de-la-busqueda/mostrar-el-campo-ancho.md)** — Muestra u oculta el campo Ancho.
* **[Mostrar el campo Alto](resultados-de-la-busqueda/mostrar-el-campo-alto.md)** — Muestra u oculta el campo Alto.
* **[Mostrar el campo Largo](resultados-de-la-busqueda/mostrar-el-campo-largo.md)** — Muestra u oculta el campo Largo.
* **[Mostrar el campo Xmin](resultados-de-la-busqueda/mostrar-el-campo-xmin.md)** — Muestra u oculta el campo Xmin.
* **[Mostrar el campo Ymin](resultados-de-la-busqueda/mostrar-el-campo-ymin.md)** — Muestra u oculta el campo Ymin.
* **[Mostrar el campo Zmin](resultados-de-la-busqueda/mostrar-el-campo-zmin.md)** — Muestra u oculta el campo Zmin.
* **[Mostrar el campo Xmax](resultados-de-la-busqueda/mostrar-el-campo-xmax.md)** — Muestra u oculta el campo Xmax.
* **[Mostrar el campo Ymax](resultados-de-la-busqueda/mostrar-el-campo-ymax.md)** — Muestra u oculta el campo Ymax.
* **[Mostrar el campo Zmax](resultados-de-la-busqueda/mostrar-el-campo-zmax.md)** — Muestra u oculta el campo Zmax.
* **[Mostrar el campo Rotación](resultados-de-la-busqueda/mostrar-el-campo-rotacion.md)** — Muestra u oculta el campo Rotación.
* **[Mostrar el campo Archivo de dibujo](resultados-de-la-busqueda/mostrar-el-campo-archivo-de-dibujo.md)** — Muestra u oculta el campo Archivo de dibujo.
* **[Mostrar el campo Índice](resultados-de-la-busqueda/mostrar-el-campo-indice.md)** — Muestra u oculta el campo Índice.
* **[Mostrar el campo Offset](resultados-de-la-busqueda/mostrar-el-campo-offset.md)** — Muestra u oculta el campo Offset.

### Rueda del ratón

Configura el comportamiento de la rueda del ratón en la ventana de dibujo.

* **[Porcentaje de zoom rueda](rueda-del-raton/porcentaje-de-zoom-rueda.md)** — Factor de zoom por cada movimiento de la rueda.
* **[Animaciones zoom rueda](rueda-del-raton/animaciones-zoom-rueda.md)** — Número de animaciones en los zooms con rueda.
* **[Sincronizar zooms con Digi3D](rueda-del-raton/sincronizar-zooms-con-digi3d.md)** — Sincroniza el zoom de la ventana de dibujo con el de las vistas de Digi3D.

### Rutas

Configura las rutas de trabajo de Digi3D.AI.

* **[Sustituir rutas por sustituidores](rutas/sustituir-rutas-por-sustituidores.md)** — Evita directorios absolutos en los archivos de configuración.
* **[Directorio temporal](rutas/directorio-temporal.md)** — Directorio temporal donde se almacenan, entre otros, los archivos de errores.

### Satélite RPC (estereoscópico)

La sección «Satélite RPC (estereoscópico)» permite configurar la orientación del norte en las imágenes. Esta sección aparece únicamente si está instalada la extensión del sensor Satélite RPC.

* **[Mantener el norte en la mitad superior de la pantalla](satelite-rpc-estereoscopico/mantener-el-norte-en-la-mitad-superior-de-la-pantalla.md)** — Con esta opción en Sí, Digi3D.AI gira 180 grados las dos imágenes si el norte quedaría en la mitad inferior de la pantalla.

### Sensor ADS 40/80 (Monoscópico)

Configura la orientación exterior y la correlación de puntos del sensor ADS. Solo aparece si está instalada la extensión de este sensor.

* **[Mínimo iteraciones](sensor-ads-40-80-monoscopico/minimo-iteraciones.md)** — Número mínimo de iteraciones en la búsqueda de la orientación exterior.
* **[Ancho búsqueda en plano focal](sensor-ads-40-80-monoscopico/ancho-busqueda-en-plano-focal.md)** — Ancho para la búsqueda de la mejor ecuación de orientación exterior.
* **[Interpolación subpixel](sensor-ads-40-80-monoscopico/interpolacion-subpixel.md)** — Realiza los cálculos con interpolación de subpixel.
* **[Ancho referencia x4](sensor-ads-40-80-monoscopico/ancho-referencia-x4.md)** — Ancho de la ventana de referencia en el nivel piramidal x4.
* **[Alto referencia x4](sensor-ads-40-80-monoscopico/alto-referencia-x4.md)** — Alto de la ventana de referencia en el nivel piramidal x4.
* **[Ancho referencia x1](sensor-ads-40-80-monoscopico/ancho-referencia-x1.md)** — Ancho de la ventana de referencia en el nivel piramidal x1.
* **[Alto referencia x1](sensor-ads-40-80-monoscopico/alto-referencia-x1.md)** — Alto de la ventana de referencia en el nivel piramidal x1.
* **[Ancho Busqueda x4](sensor-ads-40-80-monoscopico/ancho-busqueda-x4.md)** — Ancho de la ventana de búsqueda en el nivel piramidal x4.
* **[Alto Busqueda x4](sensor-ads-40-80-monoscopico/alto-busqueda-x4.md)** — Alto de la ventana de búsqueda en el nivel piramidal x4.
* **[Ancho Busqueda x1](sensor-ads-40-80-monoscopico/ancho-busqueda-x1.md)** — Ancho de la ventana de búsqueda en el nivel piramidal x1.
* **[Alto Busqueda x1](sensor-ads-40-80-monoscopico/alto-busqueda-x1.md)** — Alto de la ventana de búsqueda en el nivel piramidal x1.

### Sensor Cónico

Configura el comportamiento general del sensor Cónico (cámara métrica).

* **[Modo de presentación de imágenes](sensor-conico/modo-de-presentacion-de-imagenes.md)** — Cómo se muestran las imágenes (proyectadas u ortogonales).
* **[Oblicuas con el horizonte arriba](sensor-conico/oblicuas-con-el-horizonte-arriba.md)** — Gira 180 grados los pares oblicuos que miran hacia abajo de la pantalla.
* **[Transformar la escala en función de la proyección](sensor-conico/transformar-la-escala-en-funcion-de-la-proyeccion.md)** — Aplica el factor de escala K en modelos UTM.
* **[Almacenar Orientation.xml al cargar modelo](sensor-conico/almacenar-orientation-xml-al-cargar-modelo.md)** — Genera un .orientation.xml por foto al cargar.
* **[Activar epipolar por defecto](sensor-conico/activar-epipolar-por-defecto.md)** — Activa la rectificación epipolar al cargar el par.
* **[Rectificación epipolar](sensor-conico/rectificacion-epipolar.md)** — Tipo de rectificación epipolar.
* **[Mantener el norte arriba](sensor-conico/rotar-el-modelo-para-respetar-el-norte.md)** — Gira el modelo 180 grados si el norte quedaría abajo, proyectando y en ortogonal.
* **[Proyecto fotogramétrico: Comprobar imágenes](sensor-conico/proyecto-fotogrametrico-comprobar-imagenes.md)** — Comprueba la compatibilidad de las imágenes del proyecto.
* **[Proyecto fotogramétrico: Correlar internas](sensor-conico/proyecto-fotogrametrico-correlar-internas.md)** — Correla las internas que falten.
* **[Proyecto fotogramétrico: Correlar relativas](sensor-conico/proyecto-fotogrametrico-correlar-relativas.md)** — Correla las relativas que falten.

### Servidor de archivos de referencia

Permite a varios equipos compartir en tiempo real las modificaciones de los archivos de dibujo de referencia.

* **[Crear servidor](servidor-de-archivos-de-referencia/crear-servidor.md)** — Crea un servidor para informar al resto de equipos cuando se actualiza un archivo de dibujo.
* **[Puerto](servidor-de-archivos-de-referencia/puerto.md)** — Puerto en el que se crea el servidor.
* **[Conectar con servidores](servidor-de-archivos-de-referencia/conectar-con-servidores.md)** — Se conecta con el servidor que ha bloqueado un archivo de dibujo para recibir sus modificaciones en tiempo real.

### Servidor MCP

Configura el servidor que permite a Claude Code, Claude Desktop u otro cliente MCP trabajar en Digi3D.AI.

* **[Activado](servidor-mcp/activar-servidor-mcp.md)** — Activa el servidor MCP.
* **[Puerto](servidor-mcp/puerto-del-servidor-mcp.md)** — Puerto TCP en el que escucha el servidor.
* **[Token](servidor-mcp/token-del-servidor-mcp.md)** — Clave que envían los clientes para conectar.
* **[Claude Code](servidor-mcp/conectar-claude-code.md)** — Copia la orden que conecta Claude Code.
* **[Claude Desktop](servidor-mcp/conectar-claude-desktop.md)** — Copia la configuración que conecta Claude Desktop.

### Sistema de referencia de coordenadas

Configura el comportamiento con los sistemas de referencia de coordenadas.

* **[Solicitar sistema vertical para sensores](sistema-de-referencia-de-coordenadas/solicitar-sistema-vertical-para-sensores.md)** — Pregunta por el sistema vertical cuando el sensor no lo proporciona.
* **[Trabajar con sistemas 2D (horizontales) si el vertical es desconocido](sistema-de-referencia-de-coordenadas/trabajar-con-sistemas-2d-si-el-vertical-es-desconocido.md)** — Crea sistemas 2D cuando el vertical es desconocido.
* **[Crear cadenas WKT compatibles con](sistema-de-referencia-de-coordenadas/crear-cadenas-wkt-compatibles-con.md)** — Tipo de cadenas WKT que crea el programa.

### Tentativos

Configura el comportamiento de los tentativos.

* **[Aceptar tentativos al pulsar dato](tentativos/aceptar-tentativos-al-pulsar-dato.md)** — Acepta el tentativo al pulsar Dato en vez de al soltarlo.
* **[Tentativo corta la línea seleccionada](tentativos/tentativo-corta-la-linea-seleccionada.md)** — Cuándo corta el tentativo la línea seleccionada.
* **[Tentativo inserta un vértice en la línea seleccionada](tentativos/tentativo-inserta-un-vertice-en-la-linea-seleccionada.md)** — Cuándo inserta el tentativo un vértice en la línea seleccionada.

### Topologías no definidas en la tabla de códigos

Configura cómo se representan las topologías no definidas en la tabla de códigos (las que se crean con BINTOP o CREAR_TOPOLOGIA_CODIGOS_VISIBLES).

* **[Color de relleno (polígonos con centroide)](topologias-no-definidas-en-la-tabla-de-codigos/color-de-relleno-poligonos-con-centroide.md)** — Color de los polígonos con centroide.
* **[Color de relleno (polígonos sin centroide)](topologias-no-definidas-en-la-tabla-de-codigos/color-de-relleno-poligonos-sin-centroide.md)** — Color de los polígonos sin centroide.
* **[Texto de centroide para huecos](topologias-no-definidas-en-la-tabla-de-codigos/texto-de-centroide-para-huecos.md)** — Textos que marcan un polígono como hueco.

### Topologías por inundación

Configura la orden GENERAR\_TOPOLOGIA\_INUNDACION\_SIN\_ISLAS.

* **[Orden de los polígonos](topologias-por-inundacion/orden-de-los-poligonos.md)** — Ordena los polígonos de menor a mayor área o al revés.

### Unir

Configura la orden UNIR.

* **[Si las dos líneas tienen códigos distintos](unir/si-las-dos-lineas-tienen-codigos-distintos.md)** — Pregunta el código de la línea resultante o no une las líneas.

### Ventana de dibujo

Agrupa las opciones de la ventana de dibujo: zoom, selección de códigos, órdenes, clonado, directorios de macroinstrucciones y de símbolos, y el campo **Sistema de referencia de coordenadas** del cuadro de diálogo **Nuevo proyecto**.

* **[Limitar el zoom máximo](diging/limitar-el-zoom-maximo.md)** — Impone un factor de zoom máximo en la ventana de dibujo.
* **[Tamaño de ventana](diging/tamano-de-ventana.md)** — Tamaño mínimo que podrá representar la ventana de dibujo.
* **[ZOOM\_ANTERIOR incluye los cambios del factor de zoom](diging/zoom-anterior-incluye-factor-zoom.md)** — Indica si ZOOM+, ZOOM-, ZOOMIN, ZOOMOUT y la rueda del ratón guardan la vista que restaura ZOOM\_ANTERIOR.
* **[Reiniciar las variables al abrir un archivo de dibujo](diging/reiniciar-variables-al-abrir-dibujo.md)** — Indica si abrir o crear un archivo de dibujo devuelve las variables a su valor inicial.
* **[Interfaz para seleccionar código](diging/interfaz-para-seleccionar-codigo.md)** — Ventana que se usa para seleccionar el código activo.
* **[Permitir seleccionar códigos inexistentes](diging/permitir-seleccionar-codigos-inexistentes.md)** — Permite seleccionar como activo un código que no existe en la tabla.
* **[Permitir códigos repetidos](diging/permitir-codigos-repetidos.md)** — Permite asignar el mismo código varias veces a una geometría.
* **[Orden dibujo (multi código)](diging/orden-dibujo-multi-codigo.md)** — Orden en el que se dibujan los códigos de una geometría multicódigo.
* **[Permitir vértices consecutivos con la misma coordenada XY](diging/permitir-vertices-consecutivos-con-la-misma-coordenada-xy.md)** — Permite vértices consecutivos con la misma XY y distinta Z.
* **[Dibujar polígonos en 3D](diging/dibujar-poligonos-en-3d.md)** — Dibuja los polígonos con coordenada Z.
* **[Directorio de macroinstrucciones](diging/directorio-de-macroinstrucciones.md)** — Directorio de los archivos de macroinstrucciones.
* **[Directorio de símbolos](diging/directorio-de-simbolos.md)** — Directorio de la definición de células.
* **[Opacidad para entidades no de interés](diging/opacidad-para-entidades-no-de-interes.md)** — Opacidad de las geometrías que no son de interés.
* **[Ejecutar órdenes asignadas a códigos al clonar](diging/ejecutar-ordenes-asignadas-a-codigos-al-clonar.md)** — Ejecuta las órdenes de los códigos al clonar una entidad.
* **[Avisar de órdenes desconocidas](diging/avisar-de-ordenes-desconocidas.md)** — Escribe un aviso en la ventana de resultados al ejecutar una orden que no existe.
* **[Copiar atributos de BBDD al clonar](diging/copiar-atributos-de-bbdd-al-clonar.md)** — Copia los atributos de base de datos al clonar.
* **[Clonar copia Tabla y Registro](diging/clonar-copia-tabla-y-registro.md)** — Copia el enlace a Tabla y Registro al clonar.
* **[Bloqueo de mayúsculas actúa como mayúsculas](diging/bloqueo-de-mayusculas-actua-como-mayusculas.md)** — El bloqueo de mayúsculas se interpreta como Shift + tecla.
* **[Reset vacía la pila de órdenes](diging/reset-vacia-la-pila-de-ordenes.md)** — RESET anula todas las órdenes de la pila.
* **[Escape vacía la pila de órdenes](diging/escape-vacia-la-pila-de-ordenes.md)** — Esc vacía toda la pila de órdenes.
* **[Auto-pulsar Añadir... en los diálogos que solicitan códigos](diging/auto-pulsar-anadir-en-los-dialogos-que-solicitan-codigos.md)** — Pulsa automáticamente Añadir en los diálogos que piden códigos.
* **[Mostrar campo Sistema de referencia de coordenadas](diging/mostrar-campo-sistema-de-referencia-de-coordenadas.md)** — Muestra el campo SRC en la pestaña Archivo de dibujo de Nuevo proyecto.

### Ventana fotogramétrica

Configura la visualización estereoscópica y el comportamiento de la ventana fotogramétrica.

* **[Mostrar panel lateral](ventana-fotogrametrica/mostrar-panel-lateral.md)** — Muestra el panel lateral de radiometría.
* **[Modo benchmark](ventana-fotogrametrica/modo-benchmark.md)** — Regenera la vista continuamente para medir el rendimiento.
* **[Estereoscopía](ventana-fotogrametrica/estereoscopia.md)** — Método de visualización estereoscópica.
* **[Origen del píxel](ventana-fotogrametrica/origen-del-pixel.md)** — Origen del píxel (centro o esquina superior izquierda).
* **[Índice pequeño](ventana-fotogrametrica/indice-pequeno.md)** — Imagen PNG del índice pequeño del cursor.
* **[Índice mediano](ventana-fotogrametrica/indice-mediano.md)** — Imagen PNG del índice mediano del cursor.
* **[Índice grande](ventana-fotogrametrica/indice-grande.md)** — Imagen PNG del índice grande del cursor.
* **[Índice aspa](ventana-fotogrametrica/indice-aspa.md)** — Imagen PNG del índice con forma de aspa.
* **[Índice cruz](ventana-fotogrametrica/indice-cruz.md)** — Imagen PNG del índice con forma de cruz.
* **[Índice personalizado](ventana-fotogrametrica/indice-personalizado.md)** — Imagen PNG del índice personalizado.
* **[Consumo de memoria por cámara](ventana-fotogrametrica/consumo-de-memoria-por-camara.md)** — Memoria máxima (MB) por cámara al cargar un modelo.
* **[Consumo de memoria bajo demanda](ventana-fotogrametrica/consumo-de-memoria-bajo-demanda.md)** — Solicita memoria a medida que se carga la imagen.
* **[Tamaño de las teselas](ventana-fotogrametrica/tamano-de-las-teselas.md)** — Tamaño de las teselas para imágenes no teseladas (JPG…).
* **[Proyectar solo geometrías que solapan con modelo (BETA)](ventana-fotogrametrica/proyectar-solo-geometrias-que-solapan-con-modelo.md)** — Proyecta solo las geometrías que solapan con el modelo.
* **[Prioridad de los hilos de carga](ventana-fotogrametrica/prioridad-de-los-hilos-de-carga.md)** — Prioridad de los hilos de carga de teselas en segundo plano.
* **[Proyectar vectores](ventana-fotogrametrica/proyectar-vectores.md)** — Proyección de vectores síncrona o asíncrona.
* **[Permitir animaciones de opacidad](ventana-fotogrametrica/permitir-animaciones-de-opacidad.md)** — Muestra las teselas recién cargadas con una animación.
* **[Duración mínima del desplazamiento animado (s)](ventana-fotogrametrica/duracion-minima-del-desplazamiento-animado.md)** — Duración mínima de las animaciones de desplazamiento; con 0, ningún desplazamiento se anima.
* **[Duración máxima del desplazamiento animado (s)](ventana-fotogrametrica/duracion-maxima-del-desplazamiento-animado.md)** — Duración de la animación de un desplazamiento igual a la distancia máxima, si supera la duración mínima.
* **[Distancia máxima del desplazamiento animado](ventana-fotogrametrica/distancia-maxima-del-desplazamiento-animado.md)** — Distancia por encima de la cual el desplazamiento se aplica sin animación.
* **[Cambiar resolución](ventana-fotogrametrica/cambiar-resolucion.md)** — Cambia la resolución del monitor al abrir la vista estereoscópica.
* **[Monitor a cambiar la resolución](ventana-fotogrametrica/monitor-a-cambiar-la-resolucion.md)** — Pantalla cuya resolución se cambia.
* **[Resolución](ventana-fotogrametrica/resolucion.md)** — Resolución a seleccionar para el monitor.
* **[Frecuencia](ventana-fotogrametrica/frecuencia.md)** — Frecuencia (Hz) a seleccionar para el monitor.
* **[Capturar el ratón al hacer clic](ventana-fotogrametrica/capturar-el-raton-al-hacer-clic.md)** — Captura el ratón en la vista estereoscópica al hacer clic.
* **[Decimales de precisión](ventana-fotogrametrica/decimales-de-precision.md)** — Decimales para mostrar coordenadas y residuos.
* **[Memorizar parámetros](ventana-fotogrametrica/memorizar-parametros.md)** — Memoriza coordenadas, zoom, etc. para la próxima carga del modelo.

### Vértices de entidades seleccionadas

Configura la marca que se muestra sobre los vértices de las entidades seleccionadas.

* **[Tipo de marca](vertices-de-entidades-seleccionadas/tipo-de-marca.md)** — Marca que se muestra sobre los vértices.
* **[Tamaño](vertices-de-entidades-seleccionadas/tamano.md)** — Semiancho en píxeles de la marca.
* **[Color](vertices-de-entidades-seleccionadas/color.md)** — Color de la marca.

### Visualización de PointCloud

Configura la visualización de las nubes de puntos.

* **[Distancia inicial de la cámara al índice](visualizacion-de-pointcloud/distancia-inicial-de-la-camara-al-indice.md)** — Distancia de la cámara al índice al ir al punto de origen.
* **[Ángulo inicial de la cámara](visualizacion-de-pointcloud/angulo-inicial-de-la-camara.md)** — Lado desde el que mira la cámara al ir al punto de origen.
* **[Factor de zoom](visualizacion-de-pointcloud/factor-de-zoom.md)** — Factor que aplican las órdenes de zoom acercar y alejar.

### VM Quasi-Panoramic

Configura el sensor VM Quasi-Panoramic.

* **[Activar epipolar por defecto](vm-quasi-panoramic/activar-epipolar-por-defecto.md)** — Activa la rectificación epipolar automáticamente al cargar el par.

## Observaciones

Los parámetros configurados con este cuadro de diálogo se almacenan en el archivo de configuración [Digi3DNET.db](../../archivos/archivo-de-configuracion-digi3dnet.db.md) o en la entrada del registro **Computer\HKEY_CURRENT_USER\SOFTWARE\Digi21\Digi3D.NET**.
