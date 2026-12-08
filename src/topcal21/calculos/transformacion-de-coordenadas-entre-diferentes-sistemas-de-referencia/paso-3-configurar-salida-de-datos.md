# Paso 3: Configurar salida de datos
<!-- id: topcal21-transformacion-de-coordenadas-entre-diferentes-sistemas-de-referencia-paso-3-configurar-salida-de-datos -->

Este es el último paso en el cambio de sistema de referencia (el tercero, o el cuarto si los datums de los dos sistemas son distintos) donde, a parte de un listado con las coordenadas de los puntos transformados, se muestran los siguientes campos:

![Transformación de coordenadas entre diferentes sistemas de referencia — Paso 3](../../../images/cambio-de-sistema-de-referencia-paso3.jpg)

* **Fichero TopCal de resultados**: Se podrá seleccionar el nombre del fichero TopCal donde se almacenarán los puntos. Se podrá elegir alguno de los archivos existentes o generar un archivo nuevo. Si se desea generar un archivo nuevo, se podrá elegir añadir o no el fichero al proyecto actual.
* **Modo de añadir puntos**: Si el fichero de puntos ya existe, puede elegir **Modificar puntos existentes** o **No modificar puntos existentes** para los puntos del fichero de salida cuyo número coincide con el de los puntos calculados.

Una vez que se hayan configurado los datos de salida, se podrá terminar el proceso pulsando el botón **Calcular** o volver al paso anterior [Paso 2: Selección de puntos](paso-2-seleccion-de-puntos.md) pulsando el botón **Anterior**.

Cada vez que se entra en este paso, Topcal21 calcula los puntos transformados. Si algún punto no se puede calcular o si dos puntos seleccionados para la transformación tienen el mismo número, Topcal21 muestra un cuadro con el título «Advertencia». El cuadro indica, con los textos siguientes, cuántos puntos hay en cada caso y sus números (como máximo 20 números, seguidos de «, ...» si hay más):

* Si los datums de los dos sistemas son distintos: «Puntos no calculados porque están fuera del rectángulo del ámbito de la operación, porque la operación no puede transformarlos o porque no se pueden proyectar en el sistema de salida».
* Si los datums no son distintos: «Puntos no calculados porque no se pueden proyectar en el sistema de salida».
* «Puntos no calculados porque un punto seleccionado anteriormente tiene el mismo número».
