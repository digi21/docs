# IR\_A\_COORDENADA\_GRABADA
<!-- id: ir-a-coordenada-grabada -->

La orden IR_A_COORDENADA_GRABADA lleva el cursor de la ventana fotogramétrica a la coordenada del terreno grabada con la orden [GRABAR\_COORDENADA](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/g/grabar-coordenada.md).

## Parámetros

No admite parámetros.

## Observaciones

La orden lleva el cursor a la coordenada grabada desde cualquier posición, sin registrar ningún punto en la orden activa, y emite un pitido. Si está activado el [desplazamiento animado](/digi3d-ai/referencia/cuadros-de-dialogo/configuracion/ventana-fotogrametrica/duracion-minima-del-desplazamiento-animado.md), la ventana fotogramétrica anima el desplazamiento.

La coordenada Z final del cursor puede ser distinta de la Z grabada si está activa la [Z automática](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/z/z-automatica.md), si está [bloqueada la Z](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/b/bloquea-z.md) o si los [modelos digitales del terreno modifican la Z](/digi3d-ai/referencia/ventana-de-dibujo/ordenes/m/mdt-mueve-digi3d.md) del cursor.

Por ejemplo, en un par de imágenes muy grande puedes grabar la posición del cursor antes de ir a mirar otra zona y, a continuación, volver a esa posición sin alejar el zoom.

La orden no tiene opción de menú ni botón. Puedes asignar la orden a una tecla con la orden [TECLA](/digi3d-ai/referencia/ventana-de-dibujo/ordenes/t/tecla.md).

## Avisos

En estos casos, la orden muestra el globo **Ir a la coordenada grabada**:

| Caso | Aviso | Efecto |
| :--- | :--- | :--- |
| No hay ninguna coordenada grabada | **No hay ninguna coordenada grabada. Ejecuta GRABAR\_COORDENADA antes de ejecutar IR\_A\_COORDENADA\_GRABADA.** | La orden no mueve el cursor y emite el sonido de error |
| La descripción del sistema de coordenadas del modelo cargado no coincide con la del modelo en el que se grabó la coordenada | **La descripción del sistema de coordenadas del modelo cargado no coincide con la del modelo en el que se grabó la coordenada. Comprueba que el cursor está en el punto grabado.** | La orden mueve el cursor y emite un pitido |

Dos modelos con el mismo sistema de coordenadas pueden tener descripciones distintas: por ejemplo, un par de imágenes cónicas cuya orientación absoluta indica el sistema de coordenadas y una sola imagen cónica del mismo proyecto. Si los dos modelos usan el mismo sistema de coordenadas, el cursor queda en las coordenadas X e Y grabadas. Si los dos modelos están en sistemas de coordenadas distintos, por ejemplo en dos husos de la proyección universal transversal de Mercator (UTM), el cursor queda en otro punto del terreno, porque la orden no transforma la coordenada.

Si la ventana fotogramétrica no tiene un modelo cargado, Digi3D.AI emite el sonido de error sin mostrar ningún globo.

## Características de la orden

| Tipo de orden | [Orden inmediata](/digi3d-ai/referencia/ordenes/ordenes-no-interactivas.md) |
| :--- | :--- |
| Repite automáticamente | No |
| Opción del menú donde aparece la orden | _Esta orden no tiene asociada ninguna opción de menú_ |
| Barra de herramientas en la que aparece la orden | _Esta orden no tiene asociado ningún botón en ninguna barra de herramientas_ |
| Extensión | Digi3D.CommonCommands.dll |
| Implementación | Nativa |
| Variables relacionadas | No tiene variables relacionadas |
| Órdenes relacionadas | [GRABAR\_COORDENADA](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/g/grabar-coordenada.md), [IR\_A\_PUNTO\_ORIGEN](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/i/ir-a-punto-origen.md) |
| Nombre interno | {E4C96F28-3D17-4B8A-B0F1-7A52D8E6190C} |
