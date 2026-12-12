# Catálogo EPSG
<!-- id: topcal21-otros-comandos-sistemas-de-referencia-catalogo-epsg -->

El cuadro «Catálogo EPSG» muestra los sistemas de referencia de coordenadas (CRS, del inglés *coordinate reference system*) proyectados de la base de datos de EPSG y permite elegir uno para crear un sistema de referencia de Topcal21. EPSG es un catálogo público de sistemas de referencia de coordenadas que mantiene IOGP (International Association of Oil & Gas Producers). Un CRS proyectado es un sistema de coordenadas planas (este y norte) obtenido de un datum y una proyección cartográfica.

![Catálogo EPSG](../../../images/topcal21-catalogo-epsg.png)

Topcal21 abre el cuadro desde dos botones:

* **Desde EPSG...** del cuadro [Sistemas de referencia](listado-de-sistemas-de-referencia.md). La búsqueda empieza vacía y la lista muestra todos los sistemas del catálogo.
* **Cambiar sistema EPSG...** del cuadro [Sistema de referencia nuevo](sistema-de-referencia-nuevo.md). Si el sistema que se edita tiene código EPSG, la búsqueda empieza con ese código.

La lista muestra los nombres y los ámbitos de uso en inglés, tal como están en la base de datos de EPSG.

## Campos del cuadro

* **Buscar por código EPSG o por palabras del nombre**: cada vez que se cambia el texto, Topcal21 actualiza la lista con los sistemas cuyo nombre o código contienen todas las palabras escritas, separadas por espacios. La búsqueda no distingue mayúsculas de minúsculas y compara solo letras y dígitos: «WGS 84» y «WGS-84» coinciden. Los sistemas cuyo código es igual a una de las palabras van primero; dentro de cada grupo, la lista está ordenada por código. Sin texto, la lista muestra todos los sistemas. Las teclas de flecha arriba y abajo mueven la selección de la lista sin salir del campo de búsqueda.
* **Sistemas encontrados**: número de sistemas de la lista y número total de sistemas del catálogo, con el formato «Sistemas encontrados: 1 de 5766».
* **Lista de sistemas**: columnas **Código EPSG**, **Nombre** y **Ámbito** (descripción de la zona en la que EPSG define el sistema). Los sistemas que Topcal21 no admite se escriben en gris, salvo el sistema seleccionado.
* **Sistema seleccionado**: definición del sistema seleccionado en la lista. Si no hay ninguno seleccionado, el cuadro indica: «Seleccione un sistema de la lista para ver su definición.» El texto contiene:
  * El código y el nombre del sistema, con el formato «EPSG:25830 - ETRS89 / UTM zone 30N».
  * Si Topcal21 no admite el sistema, la frase «Topcal21 no admite este sistema.» y el motivo.
  * El **Datum** (con su código EPSG, o «Datum desconocido» si EPSG no tiene ningún CRS geográfico para ese datum), el **Elipsoide** y el método de proyección con su código EPSG.
  * El **Ámbito de uso** y los parámetros de la proyección (latitud y longitud de origen, paralelos, factor de escala, falso este y falso norte, según el método).
  * El tipo de proyección con el que Topcal21 guardará el sistema: «Topcal21 guardará el sistema seleccionado con el tipo de proyección *tipo*.» si los parámetros del sistema coinciden con los de un tipo de proyección de Topcal21, o «Topcal21 guardará el sistema seleccionado con el tipo de proyección EPSG y calculará las coordenadas proyectadas con el método de proyección del sistema seleccionado.» en otro caso. Si el método de proyección no conserva los ángulos (no es conforme), el texto añade: «Las reducciones de distancias no son posibles: crskit no calcula el factor de escala puntual de este método de proyección (el método no es conforme).»

## Sistemas que Topcal21 no admite

Si Topcal21 no admite el sistema seleccionado, el botón **Aceptar** está desactivado. Los motivos son:

* «EPSG marca este sistema como obsoleto.»
* «El sistema de coordenadas del CRS seleccionado no tiene dos ejes en metros; Topcal21 guarda X e Y en metros.»
* «Los ejes del CRS seleccionado no son este y norte, en ese orden; Topcal21 guarda el este en X y el norte en Y.»
* «El método de proyección no está implementado en la biblioteca de cálculo (crskit).»
* «EPSG no tiene ningún CRS geográfico del datum de este sistema. Topcal21 guarda el datum como el código EPSG de un CRS geográfico, y el sistema seleccionado no tiene ese código.»

## Botones

* **Aceptar**: elige el sistema seleccionado y cierra el cuadro. El botón solo está activo si el sistema seleccionado es admitido. Hacer doble clic en una fila de la lista equivale a pulsar **Aceptar**.
* **Ayuda**: abre la ayuda de este cuadro.
* **Salir**: cierra el cuadro sin elegir ningún sistema.

Si Topcal21 no puede leer la base de datos de EPSG, el cuadro muestra el mensaje «No se pudo leer la base de datos de EPSG.», oculta la lista y desactiva el campo de búsqueda y el botón **Aceptar**.
