# Sistema de referencia nuevo
<!-- id: sistema-de-referencia-nuevo -->

El sistema de referencia indica al programa qué tipo de coordenadas está utilizando en cada fichero. Es muy importante elegir adecuadamente el sistema de referencia para cada trabajo. El programa no podrá mezclar coordenadas procedentes de diferentes sistemas de referencia en sus cálculos.

![Sistema de referencia nuevo](../../../images/topcal21-sistema-de-referencia-nuevo-manual.png)

Cuando se decide crear o editar un sistema de referencia, la aplicación muestra un cuadro de diálogo, donde se muestran los siguientes parámetros que permitirán al usuario editar el sistema de referencia adecuado para las coordenadas de sus ficheros de puntos:

* **Nombre del sistema de referencia**: Se indicará un nombre único para el sistema creado que ayude a su elección en los listados posteriores. Por tanto, deberá ser referencia de la proyección que contiene en su definición. El nombre puede ocupar como máximo 223 bytes en la codificación Windows-1252 si el sistema tiene datum, y 255 bytes si no lo tiene. Si el nombre supera ese máximo, Topcal21 muestra un mensaje con el número de bytes del nombre y el máximo.
* **Sistema EPSG**: Este grupo solo aparece si el sistema tiene el código de un sistema de referencia de coordenadas proyectado de EPSG o el tipo de proyección EPSG, es decir, cuando el sistema se crea con **Desde EPSG...** en el cuadro [Sistemas de referencia](listado-de-sistemas-de-referencia.md) o cuando se edita o duplica un sistema de ese tipo.

  ![Sistema de referencia nuevo con un sistema EPSG](../../../images/topcal21-sistema-de-referencia-nuevo-epsg.png)

  Mientras el sistema tiene código EPSG, el grupo muestra el código y el nombre de EPSG, por ejemplo «EPSG:25830 - ETRS89 / UTM zone 30N», y el texto «El tipo de proyección, los parámetros, el elipsoide y el datum son de solo lectura. Solo se puede cambiar el nombre.» En ese caso, solo se puede editar el nombre. El grupo tiene dos botones:
  * **Cambiar sistema EPSG...**: Abre el [Catálogo EPSG](catalogo-epsg.md). Si el usuario elige otro sistema, Topcal21 sustituye el tipo de proyección, los parámetros, el elipsoide y el datum por los del sistema elegido. Topcal21 conserva el nombre escrito, salvo que esté vacío o sea el nombre de EPSG del sistema anterior; en esos casos, usa el nombre de EPSG del sistema elegido.
  * **Definir manualmente**: Quita el código EPSG del sistema. El tipo de proyección, los parámetros, el elipsoide y el datum vuelven a poder editarse con los valores que tienen, y Topcal21 guarda el sistema sin código EPSG.

  Si el sistema no tiene código EPSG y el tipo de proyección es EPSG, el grupo indica: «Elija un sistema de referencia de coordenadas (CRS) proyectado del catálogo EPSG. Los parámetros, el elipsoide y el datum del CRS elegido se guardan en el sistema de referencia.» Si el usuario pulsa **Aceptar** en esa situación, Topcal21 muestra el mensaje «Elija un sistema EPSG con "Cambiar sistema EPSG..." o elija otro tipo de proyección.»
* **Proyección**
  * *Tipo de proyección*: Se elegirá el tipo de proyección. Si el tipo de proyección elegido es **Ninguna**, se desactivarán el resto de campos, por entenderse que las coordenadas no responden a ninguna proyección cartográfica. Este es el caso de coordenadas locales. Además, se podrá indicar si se desea que el programa no *reduzca las distancias a la cuerda del elipsoide*. Las proyecciones disponibles son UTM, Cónica conforme de Lambert con dos paralelos o Cónica conforme de Lambert con un paralelo. Si el sistema tiene el tipo de proyección **EPSG**, la lista también contiene ese tipo, y el cuadro muestra, en lugar de los parámetros, el método de proyección del sistema EPSG y sus parámetros, de solo lectura.
  * *Parámetros de la proyección*: En función del tipo de proyección seleccionada se activarán unos parámetros u otros para definir la proyección.
    * Para la proyección UTM:
      * Huso
      * Hemisferio
    * Para la proyección Cónica conforme de Lambert con dos paralelos:
      * Longitud origen
      * Latitud origen
      * Falso Este
      * Falso Norte
      * Paralelo 1
      * Paralelo 2
    * Para la proyección Cónica conforme de Lambert con un paralelo:
      * Longitud origen
      * Latitud origen
      * Falso Este
      * Falso Norte
      * Escala
* **Elipsoide**
  * *Nombre del elipsoide*: Se indicará el nombre del elipsoide. Aparece una lista con elipsoides almacenados por defecto en la aplicación o podrá ser definido por el usuario. Si se elige algún elipsoide de la lista, no se podrán editar los valores de la definición del elipsoide.
  * *Semieje mayor*: Valor del semieje mayor del elipsoide en metros.
  * *Aplanamiento*: Valor del denominador que define el aplanamiento del elipsoide.
  * *Datum*: Lista de los sistemas de referencia de coordenadas geográficas 2D de EPSG cuyo elipsoide es el que muestran los campos **Semieje mayor** y **Aplanamiento**. El datum es el modelo que fija la posición del elipsoide respecto a la Tierra. Cuando el usuario elige otro elipsoide, Topcal21 vuelve a calcular la lista y conserva el datum anterior si el elipsoide de ese datum coincide con el elipsoide elegido; si no coincide, elige el datum predeterminado de ese elipsoide, si lo hay, y si no hay ninguno, deja la opción en blanco hasta que el usuario elija uno. Con la opción «Definido por el usuario» en el nombre del elipsoide, Topcal21 vuelve a calcular la lista cada vez que el usuario edita el semieje mayor o el aplanamiento y los dos campos contienen números. Si ningún sistema de EPSG tiene ese elipsoide, la lista contiene solo el texto «(sin datum: ningún CRS geográfico de EPSG tiene este elipsoide)» y Topcal21 guarda el sistema sin datum. Si la lista tiene datums y ninguno está elegido, **Aceptar** muestra el mensaje «Elija un datum para el elipsoide.»
