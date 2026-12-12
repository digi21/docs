# Paso 2: Selección de la operación entre datums
<!-- id: topcal21-transformacion-de-coordenadas-entre-diferentes-sistemas-de-referencia-paso-2-seleccion-de-la-operacion-entre-datums -->

Este paso solo aparece cuando los datums de los dos sistemas de referencia son distintos (ver [Paso 1: Selección de los sistemas de referencia](paso-1-seleccion-de-los-sistemas-de-referencia.md)). Si los datums no son distintos, el asistente pasa del paso 1 a la selección de puntos. Con datums distintos, la selección de puntos es el paso 3 y la salida de datos es el paso 4.

En este paso el usuario elige la operación de EPSG que transforma las coordenadas del datum del sistema de entrada al datum del sistema de salida. EPSG es un catálogo público de sistemas de referencia de coordenadas y de operaciones entre ellos que mantiene IOGP (International Association of Oil & Gas Producers). Cada operación tiene un código EPSG, una exactitud y un ámbito (la zona en la que EPSG la define) y puede necesitar uno o varios archivos de rejilla.

![Paso 2: Selección de la operación entre datums](../../../images/topcal21-cambio-de-sistema-operacion-entre-datums.png)

El cuadro muestra estos datos:

* **Datum de entrada** y **Datum de salida**: el datum del sistema de entrada y el del sistema de salida, por ejemplo «ED50 (EPSG:4230)».
* **Lista de operaciones**: las operaciones entre los dos datums, ordenadas por el valor de la columna **Exactitud (m)**, de menor a mayor (las operaciones sin exactitud van al final) y, a igualdad de exactitud, por código EPSG. Las columnas son:
  * **Operación**: nombre de la operación en EPSG.
  * **Código EPSG**: código de la operación.
  * **Exactitud (m)**: exactitud de la operación en metros, con hasta tres decimales. La columna está vacía si EPSG no indica la exactitud.
  * **Ámbito**: nombre de la zona de uso de la operación en EPSG.
  * **Rejilla**: contiene «Falta la rejilla: no se puede elegir la operación» si la operación necesita un archivo de rejilla que no está en la carpeta de rejillas. La carpeta de rejillas es la carpeta **Rejillas** que Topcal21 instala junto a la biblioteca TopcalIO.dll. La columna está vacía si la operación no necesita rejilla o si el archivo está en esa carpeta.

Topcal21 escribe en gris las operaciones a las que les falta un archivo de rejilla y no permite seleccionarlas. Si alguna operación necesita un archivo de rejilla que no está en la carpeta de rejillas, debajo de la lista aparece el texto «Las operaciones que necesitan una rejilla que no está en la carpeta de rejillas no se pueden elegir.» En rojo, debajo de ese texto, Topcal21 puede mostrar estos avisos:

* «No se han encontrado operaciones EPSG no obsoletas entre los datums de los dos sistemas.»
* «Ninguna operación se puede elegir: a todas les falta una rejilla.»
* «El rectángulo del ámbito de la operación elegida no contiene todos los puntos seleccionados: los puntos que queden fuera no se calcularán.» Este aviso indica que algún punto seleccionado queda fuera del rectángulo (latitud y longitud mínimas y máximas) del ámbito de la operación.

Al entrar en el paso, si alguna operación se puede elegir, Topcal21 selecciona una: la que se eligió antes en este asistente o la que quedó guardada de una ejecución anterior de la herramienta, si se puede elegir; en otro caso, la primera operación elegible de la lista cuyo rectángulo contiene los puntos seleccionados o, si no hay ninguna que lo contenga, la primera operación elegible. La lista muestra siempre seleccionada la operación elegida. El botón **Siguiente** solo está activo si hay una operación elegida.

Cuando se haya elegido la operación se puede pulsar el botón **Siguiente** para acceder a la [selección de puntos](paso-2-seleccion-de-puntos.md), que en este caso es el paso 3, o volver al [Paso 1: Selección de los sistemas de referencia](paso-1-seleccion-de-los-sistemas-de-referencia.md) pulsando el botón **Anterior**.
El botón **Ayuda** de este paso abre el tema del paso 1.
