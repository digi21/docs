# Sistemas de referencia del catálogo EPSG
<!-- id: topcal21-web-sistemas-de-referencia-epsg -->

Topcal21 web permite crear un sistema de referencia a partir del catálogo EPSG. EPSG es un catálogo público de sistemas de referencia de coordenadas que mantiene IOGP (International Association of Oil & Gas Producers). El botón **Desde EPSG...** del cuadro «Sistemas de referencia» abre el cuadro «Catálogo EPSG», que lista los sistemas proyectados del catálogo. Un sistema proyectado tiene una proyección cartográfica y da las coordenadas planas (este y norte) en una unidad de longitud. Topcal21 para Windows tiene el mismo botón y el mismo cuadro; ver [Catálogo EPSG](../otros-comandos/sistemas-de-referencia/catalogo-epsg.md).

Topcal21 web lee el catálogo con crskit, la biblioteca de sistemas de referencia de coordenadas de Digi21. Los nombres de los sistemas, de los datums, de los elipsoides y de los métodos y los ámbitos de uso están en inglés, como en la base de datos EPSG.

## Crear un sistema desde el catálogo

1. Ejecuta **Editar › Sistemas de referencia...** (botón **SistRef**) para abrir el cuadro «Sistemas de referencia». Ver [Preferencias, instrumentos y sistemas de referencia](preferencias-instrumentos-y-sistemas-de-referencia.md#sistemas-de-referencia).
2. Pulsa **Desde EPSG...** para abrir el cuadro «Catálogo EPSG».
3. Busca el sistema, selecciónalo y pulsa **Aceptar**. Al hacer doble clic en una fila o pulsar **Intro** con el foco en una fila, la web acepta el sistema de esa fila, igual que al pulsar **Aceptar**.
4. En el cuadro «Sistema de referencia nuevo» que se abre con el sistema elegido, cambia el nombre si quieres y pulsa **Aceptar**. Si la lista ya tiene un sistema con el mismo nombre, el cuadro «Sistema de referencia nuevo» se cierra, aparece un cuadro «Error» con el texto «Existe otro sistema de referencia con el mismo nombre» y, al cerrar el cuadro «Error», el cuadro «Sistema de referencia nuevo» vuelve a abrirse con el nombre que habías escrito.
5. Pulsa **Aceptar** en el cuadro «Sistemas de referencia» para guardar la lista en `Sistema de Referencia.dat`.

**Salir** en el cuadro «Catálogo EPSG» o en el cuadro «Sistema de referencia nuevo» no añade ningún sistema a la lista.

## El cuadro «Catálogo EPSG»

El cuadro lee el catálogo la primera vez que se abre después de iniciar el servidor y muestra «Cargando el catálogo EPSG…». Si la lectura falla, muestra «No se pudo leer el catálogo EPSG. Inténtalo de nuevo más tarde.»

### Búsqueda

El campo «Buscar por código EPSG o por palabras del nombre» filtra la lista al escribir:

* La web separa el texto por espacios y busca cada palabra en el código y en el nombre de cada sistema. Un sistema aparece en la lista si cada palabra está en su código o en su nombre, en cualquier orden y como parte del texto del código o del nombre.
* La comparación ignora las mayúsculas, las tildes y, en los nombres, los espacios y los signos de puntuación. Por ejemplo, «WGS84 30N» encuentra «WGS 84 / UTM zone 30N» (EPSG:32630).
* El sistema cuyo código es igual a una de las palabras va primero; los demás sistemas van ordenados por código. La web selecciona ese primer sistema solo si el sistema que estaba seleccionado antes de escribir ya no está en la lista; si sigue en la lista, conserva la selección anterior.
* La búsqueda compara solo el código y el nombre. «Amersfoort» no encuentra ningún sistema, porque EPSG llama «RD» al sistema EPSG:28992 y «Amersfoort» es el nombre de su datum. «28992» encuentra EPSG:28992.
* Con el campo vacío, la lista contiene todos los sistemas del catálogo.

Debajo del campo, el cuadro indica cuántos sistemas cumplen la búsqueda, por ejemplo «Sistemas encontrados: 1 de 5766». Si ninguno la cumple, la lista muestra «Ningún sistema coincide con la búsqueda.»

### Lista

La lista tiene tres columnas: **Código**, **Nombre** y **Ámbito de uso**. Un clic selecciona una fila. Las flechas arriba y abajo mueven la selección una fila, desde el campo de búsqueda o desde una fila; la tecla **Espacio** selecciona la fila con el foco.

### Panel «Sistema seleccionado»

Con un sistema seleccionado, el panel muestra:

* El código y el nombre, con el formato «EPSG:25830 - ETRS89 / UTM zone 30N».
* **Datum**: el nombre y el código del sistema geográfico 2D del datum del sistema, por ejemplo «ETRS89 (EPSG:4258)». Un datum es el modelo de la Tierra y el origen de coordenadas que usa un sistema de referencia.
* **Elipsoide**: el nombre, el semieje mayor en metros y el inverso del aplanamiento, por ejemplo «GRS 1980 (6378137.000 m, 1 / 298.257222)».
* **Método de proyección**: el nombre y el código EPSG del método, por ejemplo «Transverse Mercator (EPSG:9807)».
* **Ámbito de uso**: el texto de EPSG que describe las zonas donde se usa el sistema.
* Los parámetros de la proyección: **Latitud origen**, **Longitud origen**, **Escala** (o **Paralelo 1** y **Paralelo 2** con Lambert de 2 paralelos), **Falso Este** y **Falso Norte**. Las longitudes se miden desde el meridiano de Greenwich. Con el método de EPSG:28992 (estereográfica oblicua), el de EPSG:3857 (Pseudo-Mercator) y otros métodos para los que crskit no devuelve los parámetros, el panel no muestra parámetros.
* Una frase que indica el tipo de proyección con el que Topcal21 guarda el sistema, por ejemplo «Topcal21 guardará el sistema seleccionado con el tipo de proyección «UTM - 30N».»

Los botones del cuadro son **Aceptar**, **Ayuda** y **Salir**. **Aceptar** está habilitado cuando hay un sistema seleccionado y Topcal21 lo admite.

## Sistemas que Topcal21 no admite

El catálogo incluye los sistemas proyectados de la base de datos de crskit 0.10.0: 5.766 sistemas, de los que Topcal21 admite 2.946. Un sistema no admitido aparece en la lista en cursiva y con el texto atenuado, y su fila muestra el motivo como texto emergente. Puedes seleccionar un sistema no admitido para ver sus datos: el panel «Sistema seleccionado» muestra «Topcal21 no admite este sistema.» seguido del motivo, y **Aceptar** queda deshabilitado. Un doble clic o la tecla **Intro** en su fila no cierran el cuadro.

Un sistema puede tener varios motivos. El cuadro muestra consecutivamente los motivos por los que Topcal21 no admite el sistema.

| Motivo | Texto del cuadro | Sistemas del catálogo | Ejemplo |
|---|---|---|---|
| Obsoleto | «EPSG marca este sistema como obsoleto.» | 363 | EPSG:3785 (Popular Visualisation CRS / Mercator) |
| Ejes en metros | «El sistema de coordenadas del CRS seleccionado no tiene dos ejes en metros; Topcal21 guarda X e Y en metros.» | 1.026 | EPSG:2227 (NAD83 / California zone 3 (ftUS)), que usa pies |
| Orden de los ejes | «Los ejes del CRS seleccionado no son este y norte, en ese orden; Topcal21 guarda el este en X y el norte en Y.» | 1.661 | EPSG:3068 (DHDN / Soldner Berlin) y EPSG:3034 (ETRS89-extended / LCC Europe) |
| Método sin proyección directa | «El método de proyección no está implementado en la biblioteca de cálculo (crskit).» | 5 sin otro motivo | EPSG:5514 (S-JTSK / Krovak East North) |
| Sin datum | «EPSG no tiene ningún sistema geográfico del datum de este sistema, y Topcal21 guarda ese datum en el sistema de referencia.» | 0 | |

CRS significa sistema de referencia de coordenadas. El recuento del catálogo cambia cuando se actualiza crskit.

## Sistemas con reducciones de distancias no posibles

Topcal21 admite 86 sistemas para los que crskit no calcula el factor de escala puntual, porque su método de proyección no es conforme (por ejemplo, Albers, Cassini y Lambert acimutal). Una proyección conforme conserva los ángulos. Para estos sistemas, el panel «Sistema seleccionado» y el cuadro «Sistema de referencia nuevo» muestran «Las reducciones de distancias no son posibles: el método de proyección no es conforme.» La web convierte las coordenadas entre geográficas y proyectadas con estos 86 sistemas, pero un cálculo que reduce distancias muestra un error con el texto «Las reducciones de distancias del sistema de referencia «…» (EPSG:…) no se pueden calcular: necesitan el factor de escala de la proyección, y el método de proyección «…» (EPSG …) no conserva los ángulos (no es conforme), por lo que crskit no calcula el factor de escala puntual de ese método. Elige otro sistema de referencia.»

Ejemplo: EPSG:3857 (WGS 84 / Pseudo-Mercator) es admitido y no permite las reducciones de distancias.

## Tipo de proyección

La web guarda cada sistema creado desde el catálogo con el tipo de proyección que equivale al método de EPSG y, si no hay equivalente, con el tipo «EPSG».

| Método de EPSG | Tipo de proyección que guarda la web |
|---|---|
| Transversa de Mercator (9807) con los parámetros de UTM: factor de escala 0,9996, falso este 500.000 m, falso norte 0 m o 10.000.000 m, latitud de origen 0°, meridiano central igual a 6·huso − 183 grados con un número de huso entero de 1 a 60, ambos incluidos, y meridiano de origen del datum en Greenwich | UTM, con el huso y con el hemisferio norte (falso norte 0 m) o sur (falso norte 10.000.000 m) |
| Lambert cónica conforme de 1 paralelo (9801) | Lambert 1 paralelo |
| Lambert cónica conforme de 2 paralelos (9802) | Lambert 2 paralelos |
| Mercator, variante A (9804) | Mercator |
| Estereográfica polar, variantes A y B (9810 y 9829) | Estereográfica Polar |
| Cualquier otro método, incluida la transversa de Mercator con otros parámetros | EPSG |

Ejemplos:

* EPSG:25830 (ETRS89 / UTM zone 30N): UTM - 30N.
* EPSG:2154 (ETRS89-FRA [RGF93 v1] / Lambert-93): Lambert 2 paralelos.
* EPSG:2062 (Madrid 1870 (Madrid) / Spain LCC): Lambert 1 paralelo. Su meridiano origen es el de Madrid y la web guarda el meridiano central medido desde Greenwich.
* EPSG:3395 (WGS 84 / World Mercator): Mercator.
* EPSG:28992 (RD, estereográfica oblicua) y EPSG:3857 (Pseudo-Mercator): EPSG.

Si el elipsoide de EPSG coincide con uno de los elipsoides predefinidos de Topcal21 (diferencia del semieje mayor de hasta 0,0005 m y de la primera excentricidad al cuadrado de hasta 5·10⁻¹⁰), la web guarda el elipsoide predefinido de Topcal21 que coincide. Si el elipsoide de EPSG no coincide con ningún elipsoide predefinido de Topcal21, la web guarda el elipsoide de EPSG como un elipsoide definido por el usuario.

### El tipo «EPSG»

Con el tipo «EPSG», el registro del sistema guarda 0 en el huso, en los falsos este y norte, en los ángulos y en el factor de escala. Los parámetros están solo en la base de datos de crskit, y la web los obtiene con el código EPSG del sistema. Topcal21 web calcula siempre con crskit con los sistemas de este tipo y no pide las [fórmulas de cálculo geodésico](formulas-de-calculo-geodesico.md). Topcal21 para Windows también calcula siempre con crskit con los sistemas de este tipo. El cuadro «Catálogo EPSG» avisa de que Topcal21 guardará el sistema seleccionado con el tipo de proyección «EPSG» y usará crskit para transformar entre coordenadas geográficas y proyectadas.

Con un sistema de tipo UTM o Lambert creado desde el catálogo, la web calcula con la proyección de EPSG si el trabajo tiene elegidas las fórmulas EPSG, y con los parámetros guardados en el registro del sistema si el trabajo tiene elegidas las fórmulas de Topcal21, salvo con Lambert de 1 paralelo y un factor de escala distinto de 1, que siempre se calcula con la proyección de EPSG.

## Editar un sistema del catálogo

**Editar...**, **Duplicar...** y un doble clic en la lista abren el cuadro «Sistema de referencia nuevo». Con un sistema creado desde el catálogo, el cuadro tiene un grupo «Sistema EPSG» con el código y el nombre del sistema de EPSG, y estos controles:

* El nombre del sistema es lo único que puedes cambiar. El nombre que propone la web es el de EPSG, con un máximo de 223 caracteres de la codificación Windows-1252: la web trunca el nombre más largo y sustituye por «?» los caracteres que esa codificación no tiene. El tipo de proyección, los parámetros, el elipsoide y el datum aparecen deshabilitados. Con el tipo «EPSG», el grupo muestra también el método de proyección y los parámetros que devuelve crskit.
* **Cambiar sistema EPSG...** abre el cuadro «Catálogo EPSG» con el sistema actual seleccionado. Si aceptas otro sistema, la web sustituye el tipo de proyección, los parámetros, el elipsoide, el datum y el código EPSG por los del sistema nuevo. El nombre cambia al nombre de EPSG del sistema nuevo si estaba vacío o si era el nombre de EPSG del sistema anterior; si habías cambiado el nombre del sistema, la web conserva el nombre que escribiste.
* **Definir manualmente** quita el código EPSG del sistema y habilita el tipo de proyección, los parámetros, el elipsoide y el datum con los valores que tienen. La web guarda el sistema sin código EPSG, como un sistema creado a mano. Con el tipo «EPSG», **Aceptar** muestra «Elija otro sistema EPSG o un tipo de proyección de Topcal21.» hasta que elijas otro tipo de proyección, porque el tipo de proyección «EPSG» solo se puede guardar con un código EPSG.

En la lista del cuadro «Sistemas de referencia», un sistema de tipo «EPSG» muestra «EPSG» en la columna «Proyección». En «Características de la proyección», un sistema con código EPSG muestra una línea «Sistema EPSG» con el código y, si el sistema tiene datum, una línea «Datum».

## Compatibilidad con Topcal21 para Windows

La web y Topcal21 para Windows guardan el código EPSG y el código del datum en el registro del sistema de referencia, dentro de `Sistema de Referencia.dat` y de cada archivo de puntos (`.pts`) que usa el sistema. Los códigos ocupan los bytes 224 a 255 del campo de 256 bytes del nombre, detrás del nombre. Una versión de Topcal21 para Windows sin el catálogo EPSG lee el nombre hasta el primer carácter nulo, así que abre los archivos y muestra el nombre sin los códigos.

* **Tipos UTM, Lambert 1 paralelo y Lambert 2 paralelos.** Topcal21 para Windows lee el tipo y los parámetros del registro y calcula con ellos igual que con un sistema creado a mano, con las fórmulas que elige el usuario.
* **Tipos Mercator y Estereográfica Polar.** La lista «Tipo de proyección» del cuadro «Sistema de referencia nuevo» de las versiones publicadas de Topcal21 para Windows no incluye estos dos tipos. Las reducciones de distancias de Topcal21 para Windows aplican el factor de escala de la proyección a los tipos UTM, Lambert y «EPSG», pero no a Mercator ni a Estereográfica Polar.
* **Tipo «EPSG».** Topcal21 para Windows admite este tipo: la columna «Proyección» del cuadro «Sistemas de referencia» muestra «EPSG», las reducciones de distancias aplican el factor de escala de la proyección y los cálculos usan crskit sin pedir las fórmulas de cálculo geodésico. Una versión de Topcal21 para Windows sin el catálogo EPSG no conoce este tipo: muestra «Ninguna» como nombre de la proyección, y sus reducciones de distancias no aplican el factor de escala con el tipo «EPSG».
* **Guardar con Topcal21 para Windows.** Topcal21 para Windows escribe el bloque de cada sistema que tiene datum y calcula su suma de control con el nombre y el elipsoide del registro. Al guardar el archivo, una versión de Topcal21 para Windows sin el catálogo EPSG escribe en los bytes 224 a 255 del nombre datos sin inicializar. La web y Topcal21 para Windows comprueban una suma de control (CRC32) que cubre los bytes 0 a 251 del registro (el nombre y el bloque) y los bytes 516 a 531 (el semieje mayor y la excentricidad al cuadrado del elipsoide). Si la suma de control guardada no coincide con la calculada, la web y Topcal21 para Windows ignoran el bloque. La suma tampoco coincide si una versión de Topcal21 para Windows sin el catálogo EPSG cambia el nombre o el elipsoide del sistema. Cuando la suma no coincide, la web y Topcal21 para Windows ignoran el código EPSG y el datum guardados y tratan el sistema así:
  * Un sistema de tipo UTM, Lambert 1 paralelo o Lambert 2 paralelos se calcula con los parámetros del registro. El datum de un sistema de tipo UTM, Lambert 1 paralelo o Lambert 2 paralelos es ED50 si el elipsoide es Internacional y ETRS89 si el elipsoide es GRS 1980; con otro elipsoide no tiene datum hasta que lo eliges en la lista «Datum» del cuadro «Sistema de referencia nuevo».
  * Un sistema de tipo Mercator o Estereográfica Polar sin un código EPSG válido no se calcula con los parámetros del registro, porque crskit solo crea esas proyecciones desde un código EPSG. La exportación a KML de un croquis con una nube de puntos con uno de estos sistemas muestra el error «El sistema de referencia «…» tiene la proyección … sin un código EPSG válido de un sistema de referencia de coordenadas proyectado, y Topcal21 no puede convertir sus coordenadas a geográficas. Elige el sistema en «Sistemas de referencia», con «Desde EPSG...».» En el lugar de la segunda elipsis, el error escribe «Mercator» o «Estereográfica Polar». Los asistentes «Entre sistemas de referencia...» y «Entre sistemas de referencia utilizando rejilla NTV2...» rechazan los tipos Mercator y Estereográfica Polar en el paso 1 con el mensaje «La proyección … no se admite».
  * Un sistema de tipo «EPSG» sin código no se puede calcular. Los cálculos muestran un error que indica el nombre del sistema: «El sistema de referencia «…» es de tipo EPSG y no tiene código EPSG de un sistema de referencia de coordenadas proyectado, así que no se puede calcular con él. Elige de nuevo el sistema en «Sistemas de referencia», con «Desde EPSG...», o elige otro tipo de proyección.» Si el sistema de tipo «EPSG» conserva un código guardado que no corresponde a un sistema de referencia proyectado que Topcal21 admita con el datum y el elipsoide del sistema, el error es: «El sistema de referencia «…» es de tipo EPSG y su código EPSG:… no corresponde a un sistema de referencia de coordenadas proyectado que Topcal21 admita con el datum y el elipsoide del sistema, así que no se puede calcular con él. Elige de nuevo el sistema en «Sistemas de referencia», con «Desde EPSG...», o elige otro tipo de proyección.» Para volver a asignar un código EPSG válido al sistema, ejecuta **Editar...** en el sistema y elige de nuevo el sistema con **Cambiar sistema EPSG...**.
* **Importar del escritorio…** carga un `Sistema de Referencia.dat`. Un archivo guardado con Topcal21 para Windows tiene los códigos EPSG de los sistemas que tienen datum; un archivo guardado con una versión sin el catálogo EPSG no los tiene.
