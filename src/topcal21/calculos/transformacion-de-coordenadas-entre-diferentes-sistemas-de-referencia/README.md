# Transformación de coordenadas entre diferentes sistemas de referencia
<!-- id: transformacion-de-coordenadas-entre-diferentes-sistemas-de-referencia -->

Esta herramienta permite transformar un conjunto de puntos definido en un sistema de coordenadas a otro sistema de coordenadas. Para ello, el programa calcula las coordenadas geográficas de los puntos y realiza el cambio de sistema.

El programa compara el datum de los dos sistemas de referencia. El datum es el modelo que fija la posición del elipsoide respecto a la Tierra. Hay tres casos:

* Si los dos sistemas tienen el mismo datum, o el mismo elipsoide y al menos uno de los datums es desconocido, el cálculo solo cambia la proyección, por ejemplo, para pasar de coordenadas UTM en el elipsoide de Hayford a coordenadas geocéntricas cartesianas referidas al mismo elipsoide.
* Si los datums son distintos, el programa aplica una operación de EPSG entre los dos datums, que el usuario elige en el paso 2. EPSG es un catálogo público de sistemas de referencia de coordenadas y de operaciones entre ellos que mantiene IOGP (International Association of Oil & Gas Producers). Si el sistema de entrada o el de salida no tiene proyección (tipo de proyección «Ninguna», coordenadas geocéntricas), el programa no permite cambiar de datum.
* Si los elipsoides son distintos y el datum de alguno de los sistemas es desconocido, el programa no permite avanzar. Hay que definir el datum de ese sistema en [Sistemas de referencia](../../otros-comandos/sistemas-de-referencia/listado-de-sistemas-de-referencia.md).

La herramienta está estructurada en tres pasos, o en cuatro si los datums de los dos sistemas son distintos:

* [Paso 1: Selección de los sistemas de referencia](paso-1-seleccion-de-los-sistemas-de-referencia.md)
* [Paso 2: Selección de la operación entre datums](paso-2-seleccion-de-la-operacion-entre-datums.md) (solo si los datums son distintos)
* [Paso 2: Selección de puntos](paso-2-seleccion-de-puntos.md) (paso 3 si los datums son distintos)
* [Paso 3: Configurar salida de datos](paso-3-configurar-salida-de-datos.md) (paso 4 si los datums son distintos)

Use los botones **Siguiente** y **Anterior** para cambiar de paso y modificar los datos o las selecciones.
