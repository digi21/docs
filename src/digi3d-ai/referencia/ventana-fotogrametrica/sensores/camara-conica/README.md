# Cónico
<!-- id: camara-conica-2 -->

El sensor Cónico permite trabajar con modelos fotogramétricos obtenidos con cámaras métricas o cónicas (fotogrametría aérea y terrestre clásica): orientación interna, relativa y absoluta, medida de aerotriangulación, etc.

Puede obtener las calibraciones de cámara y las orientaciones de los modelos de distintos programas y formatos. Consulta sus [extensiones](extensiones/README.md).

## Crear un modelo

Los modelos del sensor Cónico se crean con el cuadro de diálogo [Crear modelo](../../../cuadros-de-dialogo/crear-modelo.md), seleccionando el sensor **Cónico** en el cuadro de diálogo Crear proyecto fotogramétrico. El nombre del modelo que propone el cuadro de diálogo es el nombre de la imagen izquierda, un guion y el nombre de la imagen derecha, sin extensión: con las imágenes `107.tif` y `108.tif` propone **107-108** y crea el archivo **107-108.d3d** en el directorio de trabajo. Puedes escribir otro nombre en el campo **Nombre del archivo .d3d**. Un modelo que se abre desde un archivo `.d3d` toma el nombre de ese archivo sin la extensión, también cuando has renombrado el archivo. Consulta [Nombre del modelo](../README.md#nombre-del-modelo).

## Propiedades del sensor

* **Archivo de aerotriangulación**: archivo del que se leen las orientaciones exteriores de las dos imágenes y, si el archivo la incluye, la calibración de la cámara. Admite los formatos de las [extensiones](extensiones/README.md) activadas. Si el trabajo no está aerotriangulado, deja vacío el campo.
* **Imagen izquierda** e **Imagen derecha**: archivos de imagen del modelo.

## De dónde salen las orientaciones

Al cargar un modelo, el sensor lee los archivos del directorio de trabajo del modelo. `<izquierda>` y `<derecha>` son los nombres de las imágenes sin extensión.

### Cámara

1. Si el modelo tiene **Archivo de aerotriangulación** y no tiene archivo de cámara, el sensor busca la calibración en el archivo de aerotriangulación.
2. Si no la encuentra, usa el archivo de cámara del modelo.
3. Si tampoco hay archivo de cámara, muestra el cuadro **Archivo de cámara para la imagen izquierda** (o **derecha**) para seleccionar uno. Si se cancela, el modelo no se carga.

Para crear o editar un archivo de cámara, o para convertir a `.cam` de Digi3D la cámara de otro formato o de un proyecto, usa el cuadro de diálogo [Editor de archivos de cámara](../../../cuadros-de-dialogo/editor-archivos-camara.md).

### Orientación relativa

* **Con Archivo de aerotriangulación**: las extensiones intentan leer ese archivo. Si una extensión lee el archivo de aerotriangulación, obtiene de ese archivo las orientaciones exteriores. Los archivos `<izquierda>-<derecha>.rel.xml`, `<izquierda>-<derecha>.rel` y `<imagen>.orientation.xml` del directorio de trabajo solo se usan si ninguna extensión lee el archivo de aerotriangulación.
* **Sin Archivo de aerotriangulación**: el sensor carga, por este orden, `<izquierda>-<derecha>.rel.xml`, `<izquierda>-<derecha>.rel` o el par `<izquierda>.orientation.xml` y `<derecha>.orientation.xml`. Con el par de `.orientation.xml`, la orientación relativa no se puede modificar.
* Si no se encuentra ninguna orientación, el sensor crea una orientación relativa provisional en un sistema de referencia de coordenadas desconocido, que se puede medir con la orden [ORI\_RELATIVA](../../ordenes/o/ori_relativa.md).

Con **Archivo de aerotriangulación**, la ventana [Resultados](../../../paneles/resultados.md) puede mostrar uno de estos mensajes al cargar el modelo:

* «Ninguna extensión de cámara ha podido leer el archivo de aerotriangulación *archivo*: el modelo se ha cargado sin las orientaciones exteriores de ese archivo.»: ninguna extensión activada reconoce el archivo, por su formato o por su extensión.
* «Se ignora el archivo de orientación relativa *archivo .rel.xml* porque el modelo carga sus orientaciones exteriores del archivo de aerotriangulación *archivo*. Para usar la orientación relativa, quita el archivo de aerotriangulación del modelo.»: existe un `<izquierda>-<derecha>.rel.xml`, por ejemplo de una orientación relativa medida antes de declarar el archivo de aerotriangulación.

### Orientación absoluta

La orientación absoluta se lee del archivo de aerotriangulación si la extensión que lo lee la proporciona. Si la extensión no proporciona orientación absoluta, el sensor lee la orientación absoluta de `<izquierda>-<derecha>.abs.xml` (o del formato antiguo `<izquierda>-<derecha>.abs2`). La orden [ORI\_ABSOLUTA](../../ordenes/o/ori-absoluta.md) guarda la orientación absoluta en `<izquierda>-<derecha>.abs.xml`, aunque el archivo `.d3d` del modelo tenga otro nombre. Sin orientación absoluta del archivo de aerotriangulación ni de los archivos de orientación absoluta, el modelo no tiene transformación absoluta: las coordenadas del modelo son las de la orientación relativa.

## Sistema de referencia de coordenadas

Si el archivo de aerotriangulación no indica el sistema de referencia de coordenadas, o lo indica sin componente vertical, al cargar el modelo aparece un cuadro que pregunta por él. Consulta [Modelo sin sistema de referencia de coordenadas](sistema-de-referencia-del-modelo.md).

## Z automática

Con el sensor estereoscópico, la orden [Z\_AUTOMATICA](../../ordenes/z/z-automatica.md) y el botón **Z automática** de la barra de herramientas del sensor activan el cálculo de la Z del cursor por correlación de las dos imágenes, sin un modelo digital del terreno cargado.

Al abrir por primera vez un modelo con el sensor estereoscópico, Digi3D.AI busca por correlación un [punto del terreno](../../ordenes/i/ir-a-punto-origen.md) próximo al punto de origen del modelo y, si lo encuentra, mueve el cursor al punto encontrado.
