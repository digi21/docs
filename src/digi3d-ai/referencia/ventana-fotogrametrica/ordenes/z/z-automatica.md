# Z\_AUTOMATICA
<!-- id: z-automatica -->

Activa o desactiva la Z automática del sensor de la ventana fotogramétrica.

Con los sensores **Cónico (estereoscópico)** y **Satélite RPC (estereoscópico)** (RPC: coeficientes polinómicos racionales), la Z automática calcula por correlación de las dos imágenes la altura de la superficie en la posición del cursor y asigna esa altura a la coordenada Z. No necesita un modelo digital del terreno (MDT) ni un modelo digital de superficies (MDS) cargado.

Los sensores [Modelos 3D](/digi3d-ai/referencia/ventana-fotogrametrica/sensores/modelos-3d.md), [PointCloud](/digi3d-ai/referencia/ventana-fotogrametrica/sensores/point-cloud.md) y [Ortofoto estereoscópica](/digi3d-ai/referencia/ventana-fotogrametrica/sensores/ortofoto-estereoscopica.md) también admiten la orden, pero obtienen la Z de sus propios datos. El resto de esta página describe el cálculo por correlación.

## Parámetros

La orden admite un parámetro opcional.

| Parámetro | Efecto |
| :--- | :--- |
| Sin parámetro | Alterna la Z automática entre activada y desactivada. |
| `0` | Desactiva la Z automática. |
| Un número distinto de `0` | Activa la Z automática. |

## Activar y desactivar la función

Utiliza uno de estos dos métodos:

* Ejecuta la orden **Z\_AUTOMATICA**.
* Pulsa el botón **Z automática** de la barra de herramientas del sensor. El botón aparece marcado mientras la función está activada.

Al abrir un modelo, la Z automática está desactivada. Si cambias de modelo desde el panel Proyecto fotogramétrico o con el cambio automático de modelo y los dos modelos usan el sensor **Cónico (estereoscópico)** o **Satélite RPC (estereoscópico)**, la Z automática mantiene en el modelo nuevo el estado de activación que tenía en el modelo anterior.

## Comportamiento del cursor

El cálculo se realiza en la ventana fotogramétrica activa.

* **Al mover el cursor**, Digi3D.AI usa un nivel piramidal de las imágenes acorde con el zoom de la ventana. Si hay una altura calculada para la posición del cursor, la asigna a la Z.
* **Al detener el cursor**, cuando el cursor lleva 150 ms en la misma posición, Digi3D.AI solicita la altura a resolución completa y la asigna cuando termina de calcularla, sin que muevas el cursor. La orden activa y el puerto serie reciben la Z nueva con el siguiente movimiento del cursor o la siguiente pulsación de un pedal.
* **Al pulsar el pedal de datos**, si todavía no hay altura a resolución completa, Digi3D.AI espera como máximo 300 ms a que termine el cálculo. El punto se registra con la altura más detallada disponible. Si no hay ninguna altura, el punto conserva la Z del cursor.
* **Mientras mantienes el pedal pulsado**, Digi3D.AI no cambia la Z del cursor en la misma posición. Si mueves el cursor mientras mantienes pulsado el pedal de datos, Digi3D.AI asigna a la Z la altura disponible en cada posición sin esperar a que termine el cálculo.

Si una espera al pulsar el pedal dura los 300 ms sin que termine el cálculo de ninguna zona, Digi3D.AI omite la espera en las pulsaciones posteriores del pedal de datos; la espera vuelve a aplicarse cuando termina el cálculo de alguna zona.

## Modelos cónicos sin puntos de apoyo con Z

Con el sensor **Cónico (estereoscópico)**, Digi3D.AI busca las alturas en un intervalo que calcula con los puntos de apoyo con Z de la orientación absoluta. Si el modelo no tiene esos puntos, por ejemplo un modelo de Pix4D, Digi3D.AI calcula el intervalo con las propias imágenes:

1. Empieza a calcular alturas en un intervalo inicial, en el que se solapan las dos imágenes.
2. A la vez, busca puntos homólogos en toda la zona común de las dos imágenes y calcula con ellos un intervalo de alturas más estrecho.
3. Cuando termina la búsqueda, empieza a calcular alturas en el intervalo nuevo.

Digi3D.AI utiliza las alturas del intervalo inicial hasta que, con el cursor quieto, se cumple alguna de estas condiciones:

* No hay altura del intervalo inicial para la posición del cursor.
* La altura del intervalo nuevo tiene una resolución igual o mayor que la del intervalo inicial.
* El cálculo con el intervalo nuevo ha terminado con una altura para esa posición.

Cuando se cumple alguna de estas condiciones, Digi3D.AI utiliza las alturas del intervalo nuevo.

La búsqueda se inicia al activar la Z automática. Mientras Digi3D.AI busca el intervalo de alturas y no hay altura para la posición del cursor, la barra de estado muestra `(calculando el intervalo de alturas)`. Si la búsqueda no encuentra puntos suficientes, Digi3D.AI sigue utilizando el intervalo inicial.

Digi3D.AI conserva el resultado de la búsqueda del intervalo de alturas mientras la ventana fotogramétrica está abierta. Repite la búsqueda si cambian las imágenes, las cámaras o las orientaciones del modelo, y al volver a activar la Z automática si un error interrumpió la búsqueda anterior y han pasado 30 segundos.

## La barra de estado

Cuando la barra de estado muestra las coordenadas del terreno (orden [VER\_COORDENADAS](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/v/ver-coordenadas.md)), Digi3D.AI añade estos textos detrás de las coordenadas:

| Texto | Significado |
| :--- | :--- |
| `(correlación)` | La altura de la posición del cursor está calculada por correlación. |
| `(calculando el intervalo de alturas)` | No hay altura para la posición del cursor y Digi3D.AI está buscando el intervalo de alturas de un [modelo cónico sin puntos de apoyo con Z](#modelos-cónicos-sin-puntos-de-apoyo-con-z). El cursor conserva la Z. |
| `(sin altura)` | No hay altura para la posición del cursor: el cálculo está pendiente o ha terminado sin un resultado. El cursor conserva la Z. |
| `[último punto: Z provisional]` | El último punto registrado con el pedal de datos tiene una altura que no es de resolución completa. |
| `[último punto: sin altura]` | El último punto registrado con el pedal de datos no tiene una altura calculada. |

Los dos textos sobre el último punto se muestran mientras el cursor sigue en la posición de ese punto.

## Cuándo la Z automática no modifica la coordenada Z

* La coordenada Z está bloqueada con la orden [BLOQUEA\_Z](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/b/bloquea-z.md).
* La opción **Ventana fotogramétrica/Proyectar la coordenada Z usando los MDT cargados** está activada y un MDT o MDS cargado proporciona la Z en la posición del cursor. Fuera de ese MDT o MDS actúa la Z automática.
* No hay una altura calculada para la posición del cursor.
* Está en curso una orientación interna, relativa o absoluta, una medida de aerotriangulación, la modificación de los parámetros del modelo o un ajuste en bloque de RPCs.

## Requisitos del modelo

* **Orientación**. El sensor Cónico (estereoscópico) necesita las dos cámaras, la orientación interna de las cámaras analógicas, la orientación relativa, la orientación absoluta y las dos imágenes. El sensor Satélite RPC (estereoscópico) necesita los coeficientes RPC de las dos imágenes y la orientación absoluta.
* **Solape**. Las dos imágenes tienen que ser distintas y solaparse.
* **Sistema de referencia de coordenadas (SRC)**. El SRC de la orientación absoluta tiene que ser proyectado o local en horizontal y usar el metro en horizontal y, si define la vertical, también en vertical. No necesita código EPSG (European Petroleum Survey Group). El sensor Cónico admite un modelo sin SRC y supone que sus coordenadas están en metros. El sensor Satélite RPC necesita un SRC definido y, si el SRC es local, una orientación absoluta calculada o leída de un archivo.
* **Imágenes**. Las imágenes necesitan niveles piramidales. La Z automática no se puede activar si el intervalo de alturas del modelo supera el que permiten los niveles piramidales de la imagen izquierda. En un modelo cónico sin puntos de apoyo con Z, Digi3D.AI espera al resultado de la búsqueda del intervalo antes de mostrar el aviso de que el intervalo de alturas supera el que permiten los niveles piramidales de la imagen izquierda. Una imagen remota tiene que ser un TIFF teselado o un GeoTIFF optimizado para acceso remoto (COG, *Cloud Optimized GeoTIFF*).

## Límites

La altura puede ser errónea en el agua, en zonas sin textura, en zonas con elementos repetidos y en los bordes de los edificios. Digi3D.AI no indica ese error. Comprueba la Z en estéreo antes de registrar un punto.

## Avisos

Cuando Digi3D.AI no puede activar la función, la desactiva y muestra un globo con el título **Z automática**.

| Aviso | Causa | Solución |
| :--- | :--- | :--- |
| El sensor activo no admite Z automática | Has ejecutado la orden con un sensor que no tiene Z automática. | Abre un modelo de un sensor que la admita. |
| La Z automática no se puede activar. *motivo* | El modelo no cumple un requisito o una imagen no se puede leer. El motivo es uno de los textos de las dos tablas siguientes. | Aplica la solución del motivo. |
| La Z automática no se puede activar porque el modelo tiene la misma imagen en los dos ojos. | Las dos imágenes del modelo son la misma. | Abre un modelo con dos imágenes distintas. |
| La Z automática no se puede activar porque el intervalo de alturas del modelo es demasiado amplio para los niveles piramidales de la imagen izquierda. Crea más niveles piramidales de las dos imágenes o mide puntos de apoyo con Z en la orientación absoluta. | Sensor Cónico: el intervalo de alturas supera el que permiten los niveles piramidales. | Crea más niveles piramidales de las dos imágenes o mide puntos de apoyo con Z en la orientación absoluta. |
| La Z automática no se puede activar porque el intervalo de alturas del modelo es demasiado amplio para los niveles piramidales de la imagen izquierda. Crea más niveles piramidales de las dos imágenes. | Sensor Satélite RPC: el intervalo de alturas supera el que permiten los niveles piramidales. | Crea más niveles piramidales de las dos imágenes. |
| La Z automática no se puede activar porque las dos imágenes no se solapan o sus orientaciones no permiten calcular alturas. Revisa las orientaciones del modelo. | Las imágenes no se solapan o las orientaciones son erróneas. | Revisa las orientaciones del modelo. |
| La Z automática no se puede activar por un error inesperado: *descripción* | Se ha producido un error que no corresponde a los avisos anteriores. | Comunica la descripción al soporte de Digi21. |

Digi3D.AI también puede mostrar un globo con el texto «Z automática: se buscan alturas entre *mínima* m y *máxima* m.». El globo indica que Digi3D.AI ha reducido el intervalo de alturas; la función sigue activada. Fuera de ese intervalo, la altura no se calcula correctamente.

Si falla la lectura de una imagen mientras la función está activada, Digi3D.AI no muestra ningún aviso: utiliza las alturas que ya ha calculado y repite la lectura si vuelve a necesitar esa zona de la imagen y han pasado al menos 2 segundos desde el último fallo de lectura en esa zona.

### Motivos sobre el modelo

| Motivo | Causa | Solución |
| :--- | :--- | :--- |
| No se puede calcular la correlación densa porque el modelo no tiene cargadas las dos cámaras, la orientación relativa, la orientación absoluta y las dos imágenes. | Sensor Cónico: falta alguno de esos datos. | Abre un modelo que tenga cargadas las dos cámaras, las dos orientaciones y las dos imágenes. |
| No se puede calcular la correlación densa porque la orientación interna de una cámara analógica del modelo no está calculada. Mide las marcas fiduciales de las dos imágenes. | Falta la orientación interna de una cámara analógica. | Mide las marcas fiduciales de las dos imágenes. |
| No se puede calcular la correlación densa porque la orientación relativa del modelo no está calculada. | Falta la orientación relativa. | Calcula la orientación relativa. |
| No se puede calcular la correlación densa porque la orientación absoluta del modelo no está calculada, así que el modelo no está en coordenadas del terreno. | Falta la orientación absoluta. | Calcula la orientación absoluta. |
| No se puede calcular la correlación densa porque la coordenada Z de cámara del origen del modelo no es finita o es cero. Revisa las orientaciones del modelo. | Las orientaciones no son válidas. | Revisa las orientaciones del modelo. |
| No se puede calcular la correlación densa porque las coordenadas del terreno del centro de proyección de una cámara no son válidas. Revisa las orientaciones del modelo. | Las orientaciones no son válidas. | Revisa las orientaciones del modelo. |
| No se puede calcular la correlación densa porque las coordenadas del terreno de la orientación absoluta no están en metros. El sistema de referencia de coordenadas tiene que ser proyectado o local en horizontal y usar el metro en horizontal y, si define la vertical, también en vertical. | Sensor Cónico: el SRC no usa el metro o es geográfico. | Asigna a la orientación absoluta un SRC proyectado o local en metros. |
| No se puede calcular la correlación densa porque al modelo le falta el RPC de alguna de las dos imágenes o la orientación absoluta. | Sensor Satélite RPC: falta alguno de esos datos. | Carga el RPC o la orientación absoluta que falta. |
| No se puede calcular la correlación densa porque el sistema de referencia de coordenadas del terreno de la orientación absoluta no está definido, no usa el metro o es local y la orientación absoluta no está calculada. Tiene que ser proyectado o local en horizontal y usar el metro en horizontal y, si define la vertical, también en vertical. | Sensor Satélite RPC: el SRC no cumple los requisitos. | Asigna a la orientación absoluta un SRC proyectado en metros o, si el SRC es local, calcula la orientación absoluta. |
| No se puede calcular la correlación densa porque ocurrió un error inesperado al crear la geometría del par: *descripción* | Se ha producido un error al preparar el cálculo. | Comunica la descripción al soporte de Digi21. |
| No se puede calcular la correlación densa porque ocurrió un error inesperado al crear la geometría del par. | Se ha producido un error sin descripción al preparar el cálculo. | Comunica el aviso al soporte de Digi21. |

### Motivos sobre las imágenes

| Motivo | Causa | Solución |
| :--- | :--- | :--- |
| No se puede abrir la imagen *nombre*: no existe, su formato no está admitido o está dañada. | La imagen no se puede abrir. | Comprueba que la imagen existe y tiene un formato admitido. |
| La imagen *nombre* es un TIFF organizado en tiras, que la correlación densa no lee. Conviértela a un TIFF teselado. | La imagen es un TIFF en tiras. | Convierte la imagen a un TIFF teselado. |
| No se puede leer la imagen remota *nombre*. | Hay un error de red, el servidor rechaza el acceso, el archivo no existe o ha cambiado durante la lectura. | Comprueba la dirección de la imagen y la conexión con el servidor. |

## Características de la orden

| Tipo de orden | Conmutador |
| :--- | :--- |
| Repite automáticamente | No |
| Opción del menú donde aparece la orden | _Esta orden no tiene asociada ninguna opción de menú_ |
| Barra de herramientas en la que aparece la orden | Barra de herramientas del sensor, botón **Z automática** |
| Extensión | Digi3D.CommonCommands.dll |
| Implementación | Nativa |
| Variables relacionadas | No tiene variables relacionadas |
| Órdenes relacionadas | [BLOQUEA\_Z](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/b/bloquea-z.md)<br>[VER\_COORDENADAS](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/v/ver-coordenadas.md) |
| Nombre interno | {5E7C7E1B-8035-4051-B03D-89342CA92012} |
