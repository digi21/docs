# Fórmulas de cálculo geodésico
<!-- id: topcal21-web-formulas-de-calculo-geodesico -->

Topcal21 web calcula algunos resultados con dos conjuntos de fórmulas. El cuadro «Fórmulas de cálculo geodésico» pide al usuario que elija uno de los dos conjuntos de fórmulas antes del primer cálculo que depende de la elección. Topcal21 para Windows tiene el mismo cuadro con las mismas dos opciones; ver [Fórmulas de cálculo geodésico](../otros-comandos/formulas-de-calculo-geodesico.md).

## Las dos opciones

El cuadro tiene dos opciones. **Fórmulas de Topcal21** está marcada cuando se abre el cuadro.

| Opción | Texto del cuadro | Fórmulas que aplica la web |
|---|---|---|
| **Fórmulas de Topcal21** | «Utilizar las fórmulas de Topcal21 de escritorio» | Las mismas fórmulas que Topcal21 para Windows. |
| **Fórmulas EPSG (crskit)** | «Estas fórmulas están validadas con los datos de prueba GIGS de IOGP y con los ejemplos de la Guidance Note 7-2. Los resultados coinciden con los de otros programas que usan EPSG.» | Las fórmulas de crskit, la biblioteca de sistemas de referencia de coordenadas de Digi21, que usa la base de datos EPSG. |

EPSG es un catálogo público de sistemas de referencia de coordenadas y de sus fórmulas que mantiene IOGP (International Association of Oil & Gas Producers). GIGS (Geospatial Integrity of Geoscience Software) es una serie de datos de prueba de IOGP. La Guidance Note 7-2 es un documento de IOGP que contiene las fórmulas de los métodos de EPSG.

El cuadro también muestra esta nota: «La diferencia entre los resultados de las dos fórmulas es menor de 1 mm dentro del huso UTM, y de centímetros o metros fuera del huso, en la proyección Lambert y en algunos cambios de datum.» UTM es la sigla de proyección universal transversa de Mercator. El huso UTM es la zona de 6° de longitud en la que se define cada proyección UTM.

Los botones del cuadro son **Aceptar**, **Cancelar** y **Ayuda**. **Aceptar** guarda la opción marcada y la web continúa con el cálculo. **Cancelar** cierra el cuadro sin guardar ninguna opción y la web no ejecuta el cálculo. **Ayuda** abre esta página en una pestaña nueva.

## Qué resultados dependen de la elección

Las dos opciones dan resultados distintos en estos cálculos:

* La conversión entre coordenadas UTM y coordenadas geográficas (latitud y longitud).
* La conversión de coordenadas Lambert de un paralelo a coordenadas geográficas.
* El polinomio de la transformación de Struve a Hayford.
* La anamorfosis de las reseñas. La anamorfosis es el factor por el que la proyección multiplica las distancias en un punto.
* El coeficiente de anamorfosis y la latitud con las que se reducen las distancias y los desniveles a la proyección.
* La distancia entre dos puntos con coordenadas geográficas.

## Cuándo muestra la web el cuadro

La web muestra el cuadro cuando el cálculo depende de la elección y no se ha guardado ninguna elección de fórmulas para el proyecto o, si el archivo está fuera del proyecto, para la sesión de trabajo actual. Si ya hay una elección, la web calcula con ella y no muestra el cuadro.

| Orden | Cuándo pide las fórmulas |
|---|---|
| **Herramientas › Radiación...**, **Poligonales...**, **Poligonales alternas...**, **Bisección mixta...**, **Cálculo de altimetría...**, **Replanteo...** y **Generar libreta...** | Al pulsar **Siguiente >>** en el paso 1, si el sistema de referencia con el que calcula el asistente tiene la proyección UTM, Lambert de 2 paralelos o Lambert de 1 paralelo. |
| **Herramientas › Mínimos cuadrados...** y **Mínimos cuadrados 3D...** | Al entrar en el paso 4, «Selección de visuales», si el sistema de referencia tiene la proyección UTM, Lambert de 2 paralelos o Lambert de 1 paralelo y el cuadro compensa distancias o desniveles. El cuadro **Mínimos cuadrados 3D...** también pide las fórmulas geodésicas al convertir las líneas base de un sistema con la proyección UTM. |
| **Cálculos › Transformaciones › Entre sistemas de referencia...** y **Entre sistemas de referencia utilizando rejilla NTV2...** | Al pulsar **Siguiente >>** en el paso 1, si el sistema de entrada tiene la proyección UTM o Lambert de 1 paralelo, o si el sistema de salida tiene la proyección UTM. |
| **Cálculos › Transformaciones › Cambio de altura según rejilla...** | Al ejecutar la orden, si el sistema de referencia del archivo de puntos activo tiene la proyección UTM, Lambert de 2 paralelos o Lambert de 1 paralelo. |
| **Cálculos › Transformaciones › Coordenadas geográficas...** y **Coordenadas geográficas manual...** | Al ejecutar la orden, si el sistema de referencia del archivo de puntos activo tiene la proyección UTM o Lambert de 1 paralelo. |
| **Cálculos › Transformaciones › Struve a Hayford...**, **Cálculos › Cálculo de distancias › UTM...** y **Geográficas...**, y **Cálculos › Generar reseñas › Vértices...** | Al ejecutar la orden, con cualquier sistema de referencia. |
| **Archivo › Exportar...** con el tipo KML | Al aceptar el cuadro «Exportar archivo», si el croquis tiene alguna nube de puntos con puntos no borrados y con un sistema de referencia sin proyección, con la proyección UTM o con Lambert de 1 paralelo. Ver [Exportar un croquis](croquis.md#exportar-un-croquis). |

Si el usuario pulsa **Cancelar** en el cuadro cuando lo pide un asistente, el asistente muestra un mensaje con el título «Fórmulas de cálculo geodésico» y no avanza al paso siguiente. En las dos primeras filas, el mensaje es «No se puede continuar porque no se han elegido las fórmulas de cálculo geodésico con las que se reducen las distancias y los desniveles.» En la tercera fila, el mensaje es «No se puede continuar porque no se han elegido las fórmulas de cálculo geodésico con las que se convierten las coordenadas entre la proyección y las geográficas.» Si el usuario pulsa **Cancelar** cuando lo pide una orden de las demás filas, la web no ejecuta la orden.

## Dónde se guarda la elección

* **Archivo del proyecto.** Si hay un proyecto abierto y el cálculo usa el proyecto o un archivo que pertenece a él, la web guarda la elección en el proyecto y el cuadro indica: «La elección se guarda en el proyecto y se puede cambiar en «Propiedades de proyecto». Cada listado indica qué fórmulas se usaron.» Esa información aparece solo en los listados de cálculo indicados en la sección «Fórmulas en los listados de cálculo» y solo cuando el cálculo depende de la elección. Con **Aceptar**, la web escribe la elección en el archivo `.prt`, salvo en estos casos, en los que el proyecto queda con cambios sin guardar: la cuenta está suspendida, el proyecto tiene archivos nuevos sin guardar o el `.prt` está en la carpeta `.topcal21`. Si otro proceso modificó o eliminó el `.prt` desde que se abrió, la web no lo escribe y muestra el cuadro de conflicto de guardado, en el que eliges cómo resolverlo.
* **Archivos fuera del proyecto.** Si el archivo no pertenece al proyecto abierto o no hay ningún proyecto abierto, la web conserva la elección hasta que se cierre la sesión de trabajo. La web no tiene ningún cuadro para cambiar esa elección: en la sesión de trabajo siguiente, el cálculo vuelve a pedir las fórmulas. En este caso, el cuadro indica: «El archivo no pertenece al proyecto abierto: la elección se conserva hasta que se cierre la sesión de trabajo. Cada listado indica qué fórmulas se usaron.» Esa información aparece solo en los listados de cálculo indicados en la sección «Fórmulas en los listados de cálculo» y solo cuando el cálculo depende de la elección.

La web guarda la elección en el `.prt` en un bloque de 16 bytes que escribe detrás de las rutas de los archivos del proyecto. Topcal21 para Windows lee y escribe ese mismo bloque en el mismo lugar del `.prt`, así que Topcal21 para Windows aplica al abrir el proyecto la elección guardada con la web, y la web aplica al abrir el proyecto la elección guardada con Topcal21 para Windows. Una versión de Topcal21 para Windows sin el cuadro «Fórmulas de cálculo geodésico» abre el `.prt` sin leer ese bloque y lo descarta cuando guarda el proyecto; después de guardar el proyecto con esa versión, la web vuelve a pedir las fórmulas en el primer cálculo que depende de la elección.

## Cambiar las fórmulas de un proyecto

1. Ejecuta **Ver › Propiedades del proyecto...** para abrir el cuadro «Propiedades de proyecto». Ver [Proyectos](proyectos.md).
2. En el grupo «Fórmulas de cálculo geodésico», marca **Fórmulas de Topcal21** o **Fórmulas EPSG (crskit)**. Si el proyecto no tiene fórmulas elegidas, ninguna opción está marcada y el cuadro indica: «No se han elegido las fórmulas de cálculo geodésico: Topcal21 pide elegirlas al iniciar el primer cálculo que depende de ellas.»
3. Pulsa **Aceptar**.

Con la cuenta suspendida, el cuadro «Propiedades de proyecto» muestra las opciones deshabilitadas.

## Fórmulas en los listados de cálculo

Los listados que se enumeran a continuación incluyen, cuando el cálculo depende de la elección, la línea «Fórmulas de cálculo geodésico : Fórmulas de Topcal21» o «Fórmulas de cálculo geodésico : Fórmulas EPSG (crskit)». La línea está en los listados de Radiación, Poligonales, Bisección mixta, Cálculo de altimetría, Replanteo, Generar libreta, Mínimos cuadrados 2D y 3D, y Transformación de coordenadas geográficas. Un listado de un cálculo que no depende de la elección, por ejemplo un listado con un sistema de referencia sin proyección, no tiene la línea.

## Cuándo la web no pide la elección

La web calcula con las fórmulas EPSG y no muestra el cuadro en estos casos:

* **Sistema de tipo «EPSG».** Los sistemas de referencia que el usuario elige del catálogo EPSG y que no equivalen a un tipo de proyección de Topcal21 siempre se calculan con crskit. Topcal21 no tiene fórmulas propias para los sistemas de tipo «EPSG». Ver [Sistemas de referencia del catálogo EPSG](sistemas-de-referencia-epsg.md).
* **Lambert de 1 paralelo con un factor de escala distinto de 1.** La conversión de coordenadas Lambert de un paralelo a geográficas de las fórmulas de Topcal21 no aplica el factor de escala. Con un factor de escala distinto de 1, la web calcula con las fórmulas EPSG aunque el trabajo tenga elegidas las fórmulas de Topcal21, y no muestra el cuadro. La diferencia entre las dos fórmulas crece con la distancia al origen de la proyección. En el sistema EPSG:3200 (FD58 / Iraq zone, factor de escala 0,9987864078), medido con la base de datos de crskit 0.10.0, la diferencia es de unos 1,2 m por kilómetro de distancia al origen: 122 m a 100 km, 243 m a 200 km y 607 m a 500 km. A 50 km del origen, 114 sistemas del catálogo EPSG con Lambert de 1 paralelo y un factor de escala distinto de 1 difieren más de 1 mm entre las dos fórmulas; en el origen difieren 13 µm. El listado de estos cálculos escribe la línea «Fórmulas de cálculo geodésico : Fórmulas EPSG (crskit)».

Con Lambert de 1 paralelo y un factor de escala igual a 1, la web sí pide la elección, porque las dos fórmulas no coinciden en las reducciones de distancias. La conversión de Lambert de un paralelo a coordenadas geográficas difiere menos de 0,1 mm entre las dos fórmulas: hasta 500 km del origen, como máximo 2,3·10⁻⁵ m en los sistemas EPSG:2102, EPSG:24200, EPSG:3448 y EPSG:8327. La excepción es EPSG:3337 (Le Pouce 1934 / Mauritius Grid), cuya latitud de origen es negativa: con las fórmulas de Topcal21, la conversión devuelve una latitud no válida (NaN, del inglés «not a number», «no es un número»). Con las fórmulas de Topcal21, el coeficiente de anamorfosis de las reducciones de distancias es el coeficiente UTM aproximado de Topcal21 para Windows, 0,9996·(1 + 0,012325·q²), con q = (X − 500.000 m) / 1.000.000 m, y solo depende de la coordenada X de la estación. Con las fórmulas EPSG, el coeficiente de anamorfosis de las reducciones de distancias es el factor de escala puntual de la proyección, que vale 1 en el origen. Con elipsoide Internacional, latitud de origen 40° y falso este 500.000 m, la diferencia entre los dos coeficientes (Topcal21 menos EPSG) es de −4,0·10⁻⁴ en el origen (0,4 m por kilómetro), de −2,8·10⁻⁴ a 100 km al este o al oeste, de +2,7·10⁻³ a 500 km al este o al oeste y de −3,5·10⁻³ a 500 km al norte. Al cambiar el falso este, cambia la diferencia entre el coeficiente de Topcal21 y el factor de escala puntual de EPSG.

Cada excepción se aplica a los cálculos cuyo sistema de referencia cumple su condición. Un cambio de sistema de referencia cuyo sistema de salida es UTM sigue pidiendo las fórmulas, aunque el sistema de entrada sea de tipo «EPSG» o de Lambert de 1 paralelo con un factor de escala distinto de 1. **Struve a Hayford**, **Cálculo de distancias** y **Generar reseñas › Vértices...** piden las fórmulas con cualquier sistema de referencia.

## Diferencias con Topcal21 para Windows

Topcal21 para Windows tiene los dos conjuntos de fórmulas y las mismas excepciones de la sección anterior: con un sistema de tipo «EPSG», o con Lambert de 1 paralelo y un factor de escala distinto de 1, calcula con crskit y no muestra el cuadro. Con la opción **Fórmulas de Topcal21**, los cálculos de esta página usan las mismas fórmulas en la web y en Topcal21 para Windows; con la opción **Fórmulas EPSG (crskit)**, los dos programas usan las fórmulas de crskit. Ver [Fórmulas de cálculo geodésico](../otros-comandos/formulas-de-calculo-geodesico.md) y [Diferencias con Topcal21 para Windows](diferencias-con-el-escritorio.md).
