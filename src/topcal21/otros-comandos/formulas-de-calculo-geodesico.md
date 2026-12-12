# Fórmulas de cálculo geodésico
<!-- id: topcal21-otros-comandos-formulas-de-calculo-geodesico -->

Topcal21 tiene dos conjuntos de fórmulas para algunos cálculos, y en esos cálculos usa el conjunto elegido. El cuadro «Fórmulas de cálculo geodésico» pide al usuario que elija uno de los dos conjuntos cuando un cálculo depende de la elección y todavía no hay ninguna elección guardada para el proyecto o, si el archivo no pertenece a ningún proyecto, para la sesión de Topcal21.

![Cuadro Fórmulas de cálculo geodésico](../../images/topcal21-formulas-de-calculo-geodesico.png)

## Las dos opciones

El cuadro tiene dos opciones. **Fórmulas de Topcal21** está marcada cuando se abre el cuadro.

| Opción | Texto del cuadro | Fórmulas que aplica Topcal21 |
|---|---|---|
| **Fórmulas de Topcal21** | «Utilizar las fórmulas de Topcal21 de escritorio» | Las fórmulas propias de Topcal21. |
| **Fórmulas EPSG (crskit)** | «Estas fórmulas están validadas con los datos de prueba GIGS de IOGP y con los ejemplos de la Guidance Note 7-2. Los resultados coinciden con los de otros programas que usan EPSG.» | Las fórmulas de crskit, la biblioteca de sistemas de referencia de coordenadas de Digi21, que usa la base de datos EPSG. |

EPSG es un catálogo público de sistemas de referencia de coordenadas y de sus fórmulas que mantiene IOGP (International Association of Oil & Gas Producers). GIGS (Geospatial Integrity of Geoscience Software) es una serie de datos de prueba de IOGP. La Guidance Note 7-2 es un documento de IOGP que contiene las fórmulas de los métodos de EPSG.

El cuadro también muestra esta nota: «La diferencia entre los resultados de las dos fórmulas es menor de 1 mm dentro del huso UTM, y de centímetros o metros fuera del huso, en la proyección Lambert y en algunos cambios de datum.» UTM es la sigla de proyección universal transversa de Mercator. El huso UTM es la zona de 6° de longitud en la que se define cada proyección UTM.

Los botones del cuadro son **Aceptar**, **Ayuda** y **Cancelar**. **Aceptar** guarda la opción marcada y Topcal21 continúa con el cálculo. **Cancelar** cierra el cuadro sin guardar ninguna opción y Topcal21 no ejecuta el cálculo. **Ayuda** (o la tecla F1) abre esta página en el navegador.

## Qué cálculos dependen de la elección

Las dos opciones dan resultados distintos en estos cálculos:

* La conversión entre coordenadas proyectadas (UTM y Lambert de un paralelo) y coordenadas geográficas (latitud y longitud).
* La reducción de las distancias y de los desniveles a la proyección, con el coeficiente de anamorfosis (UTM, Lambert de 2 paralelos y Lambert de 1 paralelo). La anamorfosis es el factor por el que la proyección multiplica las distancias en un punto.
* El cambio de altura según rejilla (UTM, Lambert de 2 paralelos y Lambert de 1 paralelo).
* La conversión de las líneas base a coordenadas del sistema de referencia en **Mínimos cuadrados 3D** (proyección UTM).
* Las coordenadas que se escriben en la exportación de un croquis a KML (Keyhole Markup Language).

Además, **Struve a Hayford**, **Cálculo de distancias** y **Generar reseñas › Vértices** piden la elección con cualquier sistema de referencia.

## Cuándo muestra Topcal21 el cuadro

Topcal21 muestra el cuadro cuando el cálculo depende de la elección y no hay ninguna elección guardada para el proyecto o, si el archivo no pertenece a ningún proyecto, para la sesión de Topcal21. Si ya hay una elección, Topcal21 calcula con ella y no muestra el cuadro.

| Orden | Cuándo pide las fórmulas |
|---|---|
| **Herramientas › Radiación...**, **Poligonales...**, **Poligonales alternas...**, **Bisección mixta...**, **Cálculo de altimetría...**, **Replanteo...** y **Generar libreta...** | Al pulsar **Siguiente** en el paso 1, si el sistema de referencia con el que calcula el asistente tiene la proyección UTM, Lambert de 2 paralelos o Lambert de 1 paralelo. |
| **Herramientas › Mínimos cuadrados...** y **Mínimos cuadrados 3D...** | Al pasar al paso 4, «Selección de visuales», si el sistema de referencia tiene la proyección UTM, Lambert de 2 paralelos o Lambert de 1 paralelo y el asistente compensa distancias o altimetría. **Mínimos cuadrados 3D...** también pide las fórmulas en ese paso si hay que convertir las líneas base y el sistema de referencia tiene la proyección UTM. |
| **Cálculos › Transformaciones › Entre sistemas de referencia...** y **Entre sistemas de referencia utilizando rejilla NTV2...** | Al pulsar **Siguiente** en el paso 1, si el sistema de entrada tiene la proyección UTM o Lambert de 1 paralelo, o si el sistema de salida tiene la proyección UTM. |
| **Cálculos › Transformaciones › Cambio de altura según rejilla...** | Al ejecutar la orden, si el sistema de referencia del archivo de puntos activo tiene la proyección UTM, Lambert de 2 paralelos o Lambert de 1 paralelo. |
| **Cálculos › Transformaciones › Coordenadas geográficas...** y **Coordenadas geográficas manual...** | Al ejecutar la orden, si el sistema de referencia del archivo de puntos activo tiene la proyección UTM o Lambert de 1 paralelo. |
| **Cálculos › Transformaciones › Struve a Hayford...**, **Cálculos › Cálculo de distancias › UTM...** y **Geográficas...**, y **Cálculos › Generar reseñas › Vértices...** | Al ejecutar la orden, con cualquier sistema de referencia. |
| **Archivo › Exportar...** de un croquis con el tipo KML | Al aceptar el cuadro de exportación, si el croquis tiene alguna nube de puntos con puntos no borrados y con un sistema de referencia sin proyección, con la proyección UTM o con Lambert de 1 paralelo. |

Si el usuario pulsa **Cancelar** cuando un asistente de las tres primeras filas pide las fórmulas, Topcal21 muestra un mensaje con el título «Fórmulas de cálculo geodésico» y el asistente no avanza: sigue en el paso desde el que se pulsó **Siguiente**. En las dos primeras filas, el mensaje es «No se puede continuar porque no se han elegido las fórmulas de cálculo geodésico con las que se reducen las distancias y los desniveles.» En la tercera fila, el mensaje es «No se puede continuar porque no se han elegido las fórmulas de cálculo geodésico con las que se convierten las coordenadas entre la proyección y las geográficas.» En **Mínimos cuadrados 3D...**, si el usuario pulsa **Cancelar** cuando se piden las fórmulas para convertir las líneas base, el mensaje es «Las líneas base no se convierten al sistema del fichero de puntos porque no se han elegido las fórmulas de cálculo geodésico.» Si el usuario pulsa **Cancelar** cuando una orden de las demás filas pide las fórmulas, Topcal21 no ejecuta la orden y no muestra ningún mensaje.

## Cuándo Topcal21 no pide la elección

* **Sistemas de tipo «EPSG».** Topcal21 calcula siempre con crskit las coordenadas de los sistemas de referencia con el tipo de proyección «EPSG». El usuario elige esos sistemas en el [Catálogo EPSG](sistemas-de-referencia/catalogo-epsg.md) y no equivalen a un tipo de proyección de Topcal21. Topcal21 no tiene fórmulas propias para ellos.
* **Lambert de 1 paralelo con un factor de escala distinto de 1.** Las fórmulas de Topcal21 que convierten coordenadas Lambert de 1 paralelo a coordenadas geográficas no aplican el factor de escala. Con un factor de escala distinto de 1, Topcal21 calcula siempre con las fórmulas EPSG y no muestra el cuadro.

Cada excepción vale para los cálculos cuyo sistema de referencia cumple su condición. Un cambio de sistema de referencia cuyo sistema de salida es UTM pide las fórmulas aunque el sistema de entrada sea de tipo «EPSG» o Lambert de 1 paralelo con un factor de escala distinto de 1.

## Dónde se guarda la elección

* **Archivo del proyecto.** Si el archivo pertenece a un proyecto, Topcal21 guarda la elección en el proyecto y el cuadro indica: «La elección se guarda en el proyecto y se puede cambiar en «Propiedades de proyecto». Cada listado indica qué fórmulas se usaron.» Con **Aceptar**, el proyecto queda con cambios sin guardar. Topcal21 escribe la elección en el archivo `.prt` cuando se guarda el proyecto, en un bloque de 16 bytes que empieza con la marca `TFGE` y que va detrás de las rutas de los archivos. Si el proyecto no tiene fórmulas elegidas, el `.prt` no contiene ese bloque.
* **Archivos fuera de un proyecto.** Si el archivo no pertenece a ningún proyecto, Topcal21 conserva la elección hasta que se cierre Topcal21 y la aplica a todos los archivos que no pertenecen a un proyecto. Topcal21 no tiene ningún cuadro para cambiar esa elección: en la siguiente ejecución de Topcal21, el cálculo vuelve a pedir las fórmulas. En este caso, el cuadro indica: «El archivo no pertenece a ningún proyecto: la elección se conserva hasta que se cierre Topcal21. Cada listado indica qué fórmulas se usaron.»

## Cambiar las fórmulas de un proyecto

1. Ejecuta **Ver › Propiedades del proyecto...** para abrir el cuadro [Propiedades de proyecto](../opciones-de-visualizacion/propiedades-de-los-objetos/propiedades-del-proyecto.md).
2. Elige **Fórmulas de Topcal21** o **Fórmulas EPSG (crskit)** en la lista desplegable del grupo «Fórmulas de cálculo geodésico». Si eliges **Sin elegir**, Topcal21 borra la elección del proyecto y el primer cálculo que depende de ella vuelve a mostrar el cuadro «Fórmulas de cálculo geodésico».
3. Pulsa **Aceptar**.
