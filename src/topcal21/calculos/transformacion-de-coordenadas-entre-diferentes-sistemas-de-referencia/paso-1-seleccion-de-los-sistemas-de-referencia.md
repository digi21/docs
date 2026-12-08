# Paso 1: Selección de los sistemas de referencia
<!-- id: topcal21-transformacion-de-coordenadas-entre-diferentes-sistemas-de-referencia-paso-1-seleccion-de-los-sistemas-de-referencia -->

En el primer paso para el Cambio de sistema de referencia, se muestran los sistemas de entrada y de salida. El sistema de referencia de entrada corresponde con el definido para el archivo actual que se va a transformar.

![Transformación de coordenadas entre diferentes sistemas de referencia — Paso 1](../../../images/topcal21-cambio-de-sistema-paso-1-datums.png)

El sistema de referencia de salida se puede elegir de la lista disponible al efecto.

Si el sistema de referencia deseado no está disponible en la lista se puede pulsar el botón **Definir** para crear uno nuevo. El programa, entonces, mostrará el cuadro de diálogo [Sistemas de referencia](../../otros-comandos/sistemas-de-referencia/listado-de-sistemas-de-referencia.md).

Debajo del sistema de salida, el programa compara el datum de los dos sistemas y muestra uno de estos textos:

* «Los dos sistemas tienen el datum *datum*: el cálculo solo cambia la proyección.»
* «Los dos sistemas tienen el mismo elipsoide y el datum de al menos uno de los sistemas es desconocido: el cálculo solo cambia la proyección.»
* «Los datums son distintos (*datum de entrada* y *datum de salida*): en el paso siguiente se elige la operación EPSG que transforma las coordenadas entre ellos.»
* «Con coordenadas geocéntricas no se puede cambiar de datum: las operaciones EPSG entre sistemas de referencia de coordenadas geográficas 2D no transforman la altura elipsoidal.» El programa escribe este texto en rojo cuando los datums son distintos y el sistema de entrada o el de salida tiene el tipo de proyección «Ninguna». El botón **Siguiente** está desactivado.
* «Defina el datum del sistema «*nombre*» en Sistemas de referencia». El programa escribe este texto en rojo cuando los elipsoides son distintos y el datum de uno de los sistemas es desconocido; *nombre* es el nombre del sistema sin datum. El botón **Siguiente** está desactivado.

El botón **Siguiente** también está desactivado si el sistema de salida es igual al sistema de entrada.

Si el sistema de entrada tiene la proyección UTM o Lambert de un paralelo con factor de escala 1, o el sistema de salida tiene la proyección UTM, el programa muestra al pulsar **Siguiente** el cuadro [Fórmulas de cálculo geodésico](../../otros-comandos/formulas-de-calculo-geodesico.md) si todavía no hay una elección guardada. Si el usuario pulsa **Cancelar** en el cuadro **Fórmulas de cálculo geodésico**, Topcal21 muestra un mensaje y mantiene el asistente en el paso 1.

Una vez introducidos estos datos se podrá pulsar el botón **Siguiente** para acceder al [Paso 2: Selección de la operación entre datums](paso-2-seleccion-de-la-operacion-entre-datums.md), si los datums son distintos, o al [Paso 2: Selección de puntos](paso-2-seleccion-de-puntos.md), en otro caso.
