# IR\_A\_PUNTO\_ORIGEN
<!-- id: ir-a-punto-origen -->

La orden IR_A_PUNTO_ORIGEN mueve el restituidor al centro del modelo estereoscópico.

## Parámetros

No admite parámetros.

## Observaciones

Utiliza la orden **IR\_A\_PUNTO\_ORIGEN** para mover el restituidor al punto origen del modelo cuando el restituidor esté fuera del modelo o quieras desplazarlo a ese punto.

## Punto de origen en el terreno

Al abrir un modelo del sensor **Cónico (estereoscópico)** o **Satélite RPC (estereoscópico)** que no tiene una posición memorizada, Digi3D.AI busca, por correlación de las dos imágenes, un punto del terreno próximo al punto de origen del modelo y, si la búsqueda encuentra un punto, mueve el cursor a las coordenadas X, Y y Z del punto encontrado. Un modelo no tiene una posición memorizada la primera vez que lo abres, ni cuando la opción [Memorizar parámetros](/digi3d-ai/referencia/cuadros-de-dialogo/configuracion/ventana-fotogrametrica/memorizar-parametros.md) está desactivada.

* La búsqueda empieza en el punto de origen del modelo. Si el punto de origen del modelo queda fuera de alguna de las dos imágenes, la búsqueda empieza en el centro de la zona cubierta por ambas imágenes.
* Digi3D.AI prueba puntos a distancias crecientes del punto inicial de la búsqueda, hasta un máximo de 480 píxeles medidos en la imagen izquierda, y descarta los puntos en los que las dos imágenes no coinciden, por ejemplo en el agua o en las nubes.
* La búsqueda se cancela si mueves el cursor, pulsas un pedal, bloqueas la Z o activas la Z automática.
* Si Digi3D.AI no encuentra ningún punto, el cursor permanece en el punto de origen del modelo. Si cierras el modelo sin que la búsqueda haya encontrado un punto y sin haber movido el cursor del punto de origen, Digi3D.AI no memoriza la posición del cursor y repite la búsqueda la próxima vez que abras el modelo.

Si la búsqueda encuentra un punto y la orientación del modelo no cambia después de la búsqueda, la orden **IR\_A\_PUNTO\_ORIGEN** mueve el restituidor al punto encontrado.

## Características de la orden

| Tipo de orden | Orden inmediata |
| :--- | :--- |
| Repite automáticamente | No |
| Opción del menú donde aparece la orden | Ventana fotogramétrica/Ir a punto origen |
| Barra de herramientas en la que aparece la orden | _Esta orden no tiene asociado ningún botón en ninguna barra de herramientas_ |
| Extensión | Digi3D.CommonCommands.dll |
| Implementación | Nativa |
| Variables relacionadas | No tiene variables relacionadas |
| Órdenes relacionadas | [IR\_A\_PUNTO\_APOYO](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/i/ir-a-punto-apoyo.md), [IR\_A\_COORDENADA\_GRABADA](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/i/ir-a-coordenada-grabada.md) |
| Nombre interno | {20CA2596-E778-4d10-9AF6-5B7EBFD70E0A} |



